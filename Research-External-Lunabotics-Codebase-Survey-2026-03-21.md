# Research: external Lunabotics codebase survey (March 21, 2026)

## Why this note exists

This note pulls together what we can learn from six external Lunabotics repositories:

- Purdue Lunabotics
- GOFIRST Robotics
- College of DuPage
- UR Robotics Club
- Utah Robotics
- Chicago Robotics / EDT

The point is not to judge them, rank them, or pretend there is one perfect codebase hiding somewhere online. It is much more practical than that. Each of these teams has made different trade-offs. Some have spent more time on localisation. Some have spent more time on mission control. Some clearly care a lot about tooling and operations. Some are easier to read than others. Put together, they give us a fairly useful picture of what student Lunabotics software tends to look like once it starts growing into a real rover stack.

I am also very aware that reading other teams' code can be slightly intimidating. It is easy to mistake repository size for maturity, or polish for correctness. I do not think that is a good way to read these projects. The more useful approach is to ask a smaller question: what are they trying to do, which parts seem to help, and which ideas are worth carrying into `innex1-rover`?

That is what this note is trying to answer.

## How the survey was approached

The survey looked at the repos in layers rather than file by file. First, the broad stack shape: localisation, navigation, perception, control, and operator tooling. Then the more specific pieces: excavation and deposition logic, telemetry, simulation, field bringup, and safety handling. That makes it easier to separate one team's general architecture from the exact implementation details they happened to choose.

There is also an important difference between "this idea is good" and "this code should be copied". In most cases, the code itself should not be copied directly. The value is in the structure, the separation of concerns, and the engineering instincts behind it.

## What shows up repeatedly across the better repos

The first clear pattern is that localisation is usually split into local and global responsibilities. The local part keeps the robot smooth and drivable. The global part keeps it tied to the field. College of DuPage does this with Point-LIO, a UKF, RTAB-Map, and Nav2. Utah does something similar with local odometry, global AprilTag anchoring, and a local-to-global offset. EDT does the same thing in a more conventional ROS 2 stack, with staged bringup and clear ownership of `odom` and `map -> odom`.

That is reassuring for us, because it means the direction we have already taken is sensible. The current `innex1-rover` approach of local filtering plus AprilTag-backed global correction fits the same general pattern. The work we still need to do is not really about replacing it. It is about finishing it properly, exposing the right state, and making relocalisation more deliberate.

The second common pattern is separation between mission logic and mechanism logic. The stronger repos do not try to hide excavation, deposition, and navigation inside one sprawling state machine. GOFIRST is the clearest example of the mission shape, even though the code itself needs to be read carefully. College of DuPage has separate action servers for homing, excavation, and depositing. EDT also separates travel to the zone from the mechanism routines that run once the rover arrives.

That matters because `innex1-rover` still has the outline of that design rather than the finished version. We already have useful action contracts and the beginnings of a mechanism layer. What we do not yet have is a proper cycle-level mission executive that ties travel, relocalisation, excavation, and deposition together cleanly.

The third pattern is operational discipline. The teams that feel most field-ready have spent time on things that are easy to postpone: logging, replay, health checks, launch tooling, and runtime visibility. Utah is the strongest example here. College of DuPage also takes this seriously. Even GOFIRST, which is lighter on structured telemetry, still has practical match-day conveniences such as camera recording and startup scripts.

This is worth saying plainly: a rover stack can be technically clever and still be painful to operate. These repos make it obvious that operations work is not secondary. It is part of the software.

## What each repo contributes

### Purdue

Purdue is most useful as a systems integration reference. Their repository shows how a rover stack can be divided into sensible packages for perception, localisation, control, embedded firmware, and simulation. The multi-camera RGB-D setup, the RTAB-Map pipeline, and the dedicated map-frame pose republisher are all good ideas to study. The `EffortFactory` pattern is also useful because it makes command arbitration very explicit when more than one part of the stack wants to influence the rover.

What I would take from Purdue is not a finished autonomy cycle. It is the general engineering shape: hardware and firmware boundaries are visible, sensor launch is thought through, and controller-facing state is kept cleaner than raw TF lookups everywhere. Their tag-bundle idea is also worth noting, even though it is not wired all the way through.

The main practical lesson from Purdue is that a codebase can be very useful even if not every package is equally mature. For us, the perception and systems parts are the useful ones to borrow from.

### GOFIRST

GOFIRST is most useful as a mission-control and field-ops reference. Their most interesting idea is the shape of the mission layer: larger actions composed from navigation and subsystem calls. That lines up closely with what `innex1-rover` still needs. They also have a useful idea around field-anchored AprilTag relocalisation and some very practical low-level interlocks around drivetrain and digging geometry.

Another helpful part of this repo is the way it treats terrain products as inputs to task selection. Their costmap generation and dig-location work are relevant to the kind of crater and terrain reasoning we have already started. Even if the exact implementation is not what we want, the idea is sound: perception should eventually influence where the rover chooses to work, not just what it avoids.

I would be cautious about copying implementation details directly from GOFIRST. There is some obvious drift between interfaces and code. Even so, the architectural ideas are valuable. In our case, the right move is to reuse the mission shape, the relocalisation idea, the interlock idea, and the record/replay instincts, then implement them cleanly in our own stack.

### College of DuPage

College of DuPage is probably the closest match to what I would call a mature ROS 2 rover stack. The strongest part is the layering. LiDAR odometry, UKF fusion, RTAB-Map mapping, Nav2, action servers, GUI, and launch management are all separated cleanly enough that the whole stack is understandable. There is also a lot to like on the operator side: bandwidth monitoring, image compression, power telemetry, and service-managed launches.

This repo is a particularly good reference for `innex1-rover` because it sits in roughly the same design space that we do. It is not trying to be a completely different ecosystem. It is a ROS 2 rover stack with the usual competition pressures, and it has clearly spent time on the seams between subsystems.

The parts I would most want to borrow are the launch separation, the local-odometry-plus-map-correction layering, and the lightweight operator telemetry. It also reinforces the point that mapping, navigation, and mission sequencing should stay separate as long as possible.

### UR-Lunabotics

UR-Lunabotics is older and technically simpler than the others, but that simplicity is useful. Their planner, controller, executive, and simulator are easy to read. The debug surfaces are easy to follow. The whole thing has a clarity that is easy to underestimate. There is a lot of value in code that makes state visible and easy to reason about, even if the algorithms themselves are not what we would choose now.

For us, the value here is not in copying the planner or localisation approach. It is in copying the habit of exposing the right internal state. UR-L publishes planner state, lookahead state, map state, and simulation state in ways that make debugging straightforward. That is something `innex1-rover` can use immediately.

This repo also makes a good argument for a lighter-weight simulator path for certain kinds of testing. Gazebo is useful, but it does not need to be the answer to every debugging question.

### Utah

Utah is the most interesting repo in the survey from a systems point of view. The most useful parts are not the unfinished autonomy behaviours themselves, but the software around them. Their localisation architecture is very strong. Their rolling local depth-based mapping is strong. Their asynchronous autonomy execution model is strong. Their replay and visualisation tooling is strong. Their hotplug and recovery handling for devices is also well thought through.

What I keep coming back to with Utah is that they have built a stack that expects reality to be messy. Sensors disconnect. Devices need to be rediscovered. Paths need to be replanned while a controller is already running. Logs need to be replayed. Operators need to see what the system thought, not just whether it moved.

I do not think we should try to turn `innex1-rover` into Utah's architecture. That would be the wrong lesson. The right lesson is that robust systems work matters. In practical terms, the most relevant things for us are the local/global localisation split, rolling terrain mapping, better replay, and better runtime introspection.

### EDT

EDT is a useful ROS 2 control and bringup reference. Their staged startup graph is sensible, their Nav2 tuning is serious, and their low-level controller shows the kind of timeout, heartbeat, actuator, and motor-health thinking that field robots need. Their use of watchdogs and explicit motor health is especially relevant for us.

They also show the sort of drift that can creep into a growing repository: configs and launch files do not always stay aligned with runtime behaviour. That is not unusual. It just underlines the need to keep contracts, launch files, and diagnostics in sync.

For `innex1-rover`, the main things worth taking from EDT are the staged bringup discipline, the actuator-side safety patterns, and the habit of publishing explicit health information for the operator and the rest of the stack.

## The main conclusions for innex1-rover

The first conclusion is that our current localisation direction is broadly right. We do not need a fresh philosophical reset. We need to finish the current design properly. That means getting better observability around global correction freshness, adding a deliberate relocalisation path, and keeping the local and global responsibilities clean.

The second conclusion is that our mission layer now matters more than another round of low-level architecture changes. We have enough of the foundations in place that the missing piece is coordination. Navigation, relocalisation, excavation, deposition, and recovery need an owner. The external repos make that pretty clear.

The third conclusion is that terrain perception should connect to mission behaviour rather than stay isolated as a local hazard output. GOFIRST and Utah both point in this direction from different angles. It is not enough to publish hazards. Over time, the rover should be able to use terrain information to decide where to dig, where not to dig, and how to approach those areas.

The fourth conclusion is that low-level safety and operator visibility deserve more attention than they usually get in a student project. Several repos in this survey show why. The teams that seem best prepared are the teams that treat watchdogs, health topics, relaunch paths, recording, and debug surfaces as part of the rover rather than as optional extras.

## What we should take now

There are five things I think we should actively build from this survey.

The first is a real mission executive. We already have action definitions and the beginnings of the right subsystem boundaries. The next step is to add the piece that owns the cycle. It should be able to call relocalisation, send travel goals, trigger excavation, trigger deposition, and react to failure in one place.

The second is an explicit relocalisation action or service. This keeps turning up for a reason. A rover that can deliberately request a fresh global fix has a cleaner recovery story than one that waits passively for the map to settle.

The third is a stronger terrain product. The crater work is the natural place to start, but the end goal should be bigger than local hazard points. We should be building towards a local terrain representation that can eventually support task decisions as well as avoidance.

The fourth is low-level interlocks and health reporting. Unsafe mechanism geometry, stale commands, suspicious actuator states, and drive inhibition should be handled close to the hardware interface. Those checks should also be visible to operators and to higher-level autonomy code.

The fifth is better observability. We should expose more of the rover's thinking in a way that is cheap to inspect. Planner state, controller state, relocalisation age, action state, motor health, and terrain outputs should all be easy to find.

## What we should take later

Some ideas are clearly valuable but do not need to happen immediately. Purdue's multi-camera RGB-D structure becomes more interesting once our second OAK-D is in play. Utah's replay and visualisation tooling is worth serious attention, but we do not need to replicate it all at once. College of DuPage's operator tooling is also attractive, though we should decide what kind of interface we actually want before building one.

Simulation is another area where the survey gives more direction than immediate tasks. The better repos generally try to keep simulation contracts close to their real robot contracts. That is worth continuing in our own stack.

## What we should avoid

The biggest thing to avoid is interface drift. Several of these repos have it in one form or another. Messages, launch files, docs, and runtime behaviour start to diverge. Once that happens, the repo becomes harder to trust even when the core ideas are still sound.

We should also avoid copying hard-coded coordinates, fixed offsets, and field assumptions as if they were general solutions. Those are usually placeholders for a more configurable design. The useful part is the behaviour pattern, not the literal constants.

And we should avoid importing complexity just because it looks sophisticated. Some of the strongest ideas in this survey are fairly modest ones: clean local/global frame ownership, mission composition, replay, terrain products that feed decisions, and solid device recovery.

## A practical next-step plan

If I had to turn the survey into a queue, I would group it like this.

The first block is mission and localisation. Build the mission executive. Add relocalisation as an explicit action or service. Make the current mission behaviour tree do real work rather than sitting beside the default path.

The second block is terrain and cycle logic. Keep building the crater and terrain pipeline, but connect it to future task decisions as well as avoidance. That starts the move from "we can avoid bad terrain" to "we can use terrain information intelligently".

The third block is control and safety. Add actuator-side interlocks, better health topics, and clearer arbitration between teleop, autonomy, and mechanism outputs.

The fourth block is operations. Tighten the doctor and preflight tools so they match the current graph. Add more useful runtime telemetry. Add a replay path good enough to explain failures after a run.

That is still a substantial amount of work, but it is focused work. More importantly, it is work that follows naturally from what other teams have already found important.

## Final view

The most useful thing about this survey is not that it points to one repo and says "do that". It does not. What it does show is that a few themes keep coming back once teams start taking rover software seriously.

Good rover stacks keep local and global state separate. They treat mission sequencing as its own problem. They put some safety decisions close to hardware. They give operators decent visibility into system state. They make room for replay and post-run debugging. They do not rely on one magical component to solve the whole competition.

That, more than any individual implementation detail, is what I think we should take forward into `innex1-rover`.

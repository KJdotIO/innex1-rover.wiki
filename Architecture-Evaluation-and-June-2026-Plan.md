# Architecture evaluation and June 2026 plan

Date: 15 March 2026

## Why this report exists

This report pulls together the rulebook, the local wiki, the recent research and handoff pages, the current repository state, the electrical planning documents, Purdue Lunabotics' public stack, and Luxonis' current OAK-D and DepthAI documentation.

The point is not to produce one more grand strategy document. The point is to stop the project from arguing with itself.

Right now the project has three different stories running at once:

- the code on `main`
- the newer research notes and handoffs
- the competition reality the team will actually face in June

Those stories overlap, but they are not the same. This report is the attempt to pin them back together.

## Sources reviewed

### Local project sources

- `UKLunabotics_RuleBook_v0.3_20_10_2025.pdf`
- core wiki pages: architecture, localisation, planning, perception, state management, contracts
- recent research and handoff pages, especially:
  - `Research-Competition-Nav-Stack-2026-03-15.md`
  - `Experimental-RGBD-Stability-Handoff-2026-03-14.md`
  - `Research-VIO-Nav-Pipeline-Stabilisation-2026-03-14.md`
  - `Research-Camera-Only-Odometry-Strategy-RTAB-Map-Stereo-and-Alternative-Backends.md`
  - `Research.md`
- current repository state on `main`
- electrical and comms planning documents

### External references

- Purdue Lunabotics public repository and public documentation
- Luxonis OAK-D Pro product and pricing information
- Luxonis DepthAI documentation, including Device and Record/Replay docs

## Executive judgement

The project is not dead, and it is not secretly one clean merge away from being done either.

The honest position is this:

- the team should not treat full-cycle autonomy as the June delivery baseline
- the right competition baseline is robust teleop plus stacked partial autonomy
- travel automation is the most important autonomy target by some distance
- the simulation stack needs simplifying, not embellishing
- the Leo-based rover model should be replaced with a simpler four-wheel skid-steer stand-in
- the heavy arena should stop being the default world
- AprilTag needs to be treated as a serious subsystem, not a lucky extra
- crater handling is still the main technical hole in autonomy
- the contracts need to grow up

There is good news hidden in that. The path forward is narrow, but it is clear.

## The rulebook in plain English

The rulebook gives you several ways to score, but they are not all equal in difficulty or value.

### Fixed-point scoring that matters most

Autonomy points are available as:

- Excavation automation: 75
- Dump automation: 50
- Travel automation: 250
- Full autonomy, one cycle: 450
- Full autonomy, full run: 600

The important combination rule is that excavation, dump, and travel automation can be combined, even across separate passes in the run. That means the practical "partial autonomy" stack is worth 375 points.

That single fact changes the strategy.

A perfect partial stack gives 375. A perfect one-cycle full-autonomy run gives 450. The gap is only 75 points.

That is a small gap for a very large jump in complexity.

### Productivity still matters more than people like to admit

The fixed-point autonomy story is only part of the run score.

The rulebook also gives you:

- berm productivity normalised by robot mass
- berm productivity normalised by energy
- arena camera score, with the example values 120 for zero cameras, 60 for one, and 0 for two

The productivity terms are formula-based and not capped in the rulebook. In the example scoring table, they dwarf most of the fixed-point items.

That means a team can obsess over autonomy and still lose to a rover that simply moves more regolith, more steadily, with less drama.

### Hands-free rules are unforgiving

The Mission Control judge has to be told before each autonomy attempt begins. If the team does not clearly announce the attempt in advance, the score is zero for that attempt.

If a team member touches the control equipment before the autonomy attempt has been declared complete or failed, the score is zero.

That sounds obvious, but it means your software and your operations procedures have to match. If the stack depends on an operator clicking a goal at the wrong moment, the software is not just clumsy. It is risking a hard zero.

### Start-zone localisation is legal and important

The robot may move within the start zone only to localise before a travel or full-autonomy attempt. This is not a footnote. It is one of the most useful allowances in the rulebook.

The team should lean on it.

### Walls are off-limits for autonomy

The rulebook is unusually explicit about walls. You cannot use them for mapping, autonomous navigation, or collision avoidance.

That matters twice:

- you cannot architect a wall-based localisation shortcut
- your software explanation to the judges needs to be clean and honest

### Beacons and fiducials are allowed

The rulebook allows a passive fiducial or beacon at the designated start-zone mounting point. This is the cleanest legal global anchor in the whole arena.

That is why the architecture should treat AprilTag as first-class, not as a side experiment.

## What the competition strategy should actually be

The June baseline should be stacked partial autonomy, not full-cycle autonomy.

That means the target capability set is:

1. reliable teleop
2. reliable travel automation
3. reliable excavation automation
4. reliable dump automation
5. full-cycle autonomy only if the first four stop being stressful

This is not being timid. It is being numerate.

Travel automation alone is worth 250 points. Excavation and dump together are worth 125. A full one-cycle run is only 75 points better than a perfect partial stack.

Once penalties are factored in, that gap gets even less flattering. A messy one-cycle run can very quickly end up worth little more than a clean partial-autonomy stack.

Over two competition runs, consistency matters even more. Two clean partial-autonomy runs can beat one heroic full-autonomy success and one collapse.

## Where the current stack stands

The repo is not in chaos, but it is arguing with itself.

### What `main` currently does

On `main`, the active stack still:

- launches stereo visual odometry
- gates that VO
- fuses gated VO into both EKFs
- feeds raw `/camera_front/points` directly into the Nav2 costmaps
- uses the stock Nav2 `navigate_to_pose` tree rather than the mission BT shell
- keeps excavation and dump as action stubs rather than real integrated mechanism control

### What the newer research pages argue for

The newer research and handoff pages are pointing toward a different competition-first baseline:

- wheel odom and IMU as the continuous local backbone
- AprilTag as the global anchor
- RTAB-Map kept for map building or real-hardware experiments
- lighter simulation assets
- more explicit readiness and diagnostics

Those pages are directionally useful, but not every part of those branches should be merged wholesale.

### The real state of affairs

The current position is not "the wiki is right and the code is wrong" or vice versa.

The honest version is:

- `main` still carries older experiments that have not been retired
- the wiki had started to jump ahead to a new baseline without fully documenting the gap
- the team needed one plain story it could actually build around

That is what the recent wiki edits were meant to fix.

## Localisation assessment

### The safest June baseline

The safest localisation baseline for June is:

- local EKF from wheel odom and IMU
- global EKF corrected by `/tag_pose`
- AprilTag board or beacon as the main global anchor
- RTAB-Map kept optional

There is nothing glamorous about this. That is part of the appeal.

It is easier to explain, easier to hand over, easier to test in short sessions, and far less dependent on simulation looking like a moon yard instead of a beige spreadsheet.

### Why visual odometry should not be the baseline promise

Visual odometry may still prove useful on real hardware. It might. The trouble is that the June plan cannot be built around a "might" that still has not been tested on the real rover and the real camera.

The current simulation evidence, the team's time limits, and the rulebook all point the same way: visual odometry should be treated as an experiment, not as the one thing keeping the navigation stack alive.

### AprilTag is now a serious subsystem

The current AprilTag setup is useful but not yet hardened enough to carry the full burden implied by the strategy.

To make it competition-worthy, the system needs:

- a rigid tag board or bundle if the rules allow it
- a camera mounting geometry chosen with tag acquisition in mind
- a start-zone localisation ritual that is scripted and time-boxed
- gated fusion based on a short window of detections rather than a single noisy hit
- a clear explanation for the judges

If this is done well, it becomes one of the most valuable parts of the stack. If it is done casually, it becomes a source of false confidence.

## Perception assessment

Perception needs to be split into the jobs that actually matter.

### Robot video for teleop

This is not a side concern. Teleop is still part of the plan, and operator video quality will affect real scoring through berm productivity and general run performance.

The team should aim to run without arena cameras if possible, but that should be tested rather than assumed. A 60-point camera hit may still be worth paying if it improves actual run output enough.

### Positive obstacles

Boulders are the straightforward half of the travel problem. The current raw point-cloud costmap path is a defensible baseline here.

That is why the obstacle-avoidance story is not hopeless. The stack already has a workable positive-obstacle path; it just is not the whole story.

### Negative obstacles

Craters remain the serious gap.

This is the bit that needs to stop being described as "a bit of tuning". It is a real perception problem. Standard obstacle marking is not naturally good at depressions, drop-offs, or missing ground.

If the rover can avoid rocks and still drive into craters, travel automation is not done.

That is the clearest remaining autonomy blocker in the project.

### RTAB-Map in perception

RTAB-Map still has a role, especially once the physical hardware is available. It can help with mapping and analysis. It may even be useful for real-hardware loop closure.

But the project should stop writing as if RTAB-Map must be central to June travel automation. It does not need to be, and that assumption creates more fragility than benefit.

## Planning and navigation assessment

### What is already in decent shape

Nav2 itself is not the weak link here. The repo already has solid Nav2 foundations, raw point-cloud costmaps, and travel primitives that can be built on.

### What still needs work

The work is mostly around:

- the lighter arena and rover model
- local costmap tuning under the simplified world
- crater or traversability integration
- mission supervision above Nav2

### Mission BTs are not the first thing to worry about

The project already has a mission BT shell, but that should not become a distraction.

Right now the team does not need an elegant cathedral of behaviour trees. It needs a small supervisor that can manage travel, excavate, dump, safe stop, and teleop handback without creating new mysteries.

That can start as a compact state machine. It does not need to be pretty. It needs to be understandable.

## Teleop, bandwidth, and arena cameras

The cleanest target is still robot-video-only teleop.

The rulebook limits average bandwidth to 4,000 Kbps and scores arena camera usage, not robot-camera usage. That means compressed onboard video is the sensible path.

The practical implications are:

- use hardware encoding if possible
- send one primary driving feed, not a fireworks display of raw camera topics
- keep perception onboard
- leave comfortable headroom under the average bandwidth limit

The OAK-D Pro helps here because it supports onboard encoding. That said, the right mindset is still practical rather than pious.

The team should aim for zero arena cameras, practise with one, and let test results decide whether the extra 60 points are worth the extra operator pain.

## Hardware assessment

### OAK-D Pro choice

The strongest recommendation remains:

- buy one front-facing OAK-D Pro before the 3 April price increase
- choose the standard field-of-view model
- choose fixed focus rather than auto-focus for the rover

The logic is simple:

- fixed focus is safer on a vibrating skid-steer platform
- standard FOV keeps better pixel density for tags and obstacle detail
- the Pro version brings active stereo, IR illumination, and onboard encoding

### Second camera

A second camera is useful, but it is not the first purchase to optimise. If budget allows after securing the front Pro, a cheaper rear depth camera is more attractive than a second Pro.

That helps the teleop and shuttle story more than it helps academic neatness.

### LiDAR sponsorship

LiDAR sponsorship is worth chasing, but the competition baseline should not depend on it arriving.

If a LiDAR appears, it becomes an additive branch. It should not be allowed to become the excuse for not finishing the camera-first baseline.

## DepthAI without hardware

The short answer is yes, but only up to a point.

Based on the current Luxonis docs, you can:

- install the `depthai` package
- build and inspect pipelines
- work on host-side code structure
- use Luxonis record/replay features to replay recorded source streams
- use host replay nodes for prerecorded video and metadata

What you cannot do honestly without hardware is validate the real device path.

Luxonis' Device API is built around connecting to an actual OAK device and uploading a pipeline to it. Their own docs describe `Device` as the representation of an OAK device and explain that creating the device uploads firmware and the pipeline to the hardware. They also document holistic record/replay and replay-video features, which are useful for development without the camera, but those are stand-ins, not substitutes.

So the practical answer is:

- yes, you can prepare a fair bit of the software without the camera
- no, you cannot treat that as equivalent to validating the real OAK-D behaviour

That distinction matters. It means the team can get ahead on integration and replay-driven development now, but it should not kid itself that DepthAI support is "done" before the first real hardware session.

## Simulation and rover model assessment

### Replace Leo

The current Leo-based wrapper is no longer doing you any favours. It adds complexity and drags the sim toward the wrong shape.

The best move now is to replace it with a simple four-wheel skid-steer stand-in that matches the real rover at the level that matters:

- footprint
- wheelbase
- wheel radius
- skid-steer behaviour
- camera placement
- IMU and mechanism placeholder frames

Purdue's public rover model is a good pattern here. Their sim uses a straightforward four-wheel skid or diff-drive style robot. That is close enough to borrow from for simulation structure without pretending it is your real rover.

### Arena simplification

The heavy arena should stop being the default. Keep it in the repo for reference if you want, but do not make day-to-day development depend on it.

The competition-default world should be:

- lightweight
- procedural or texture-based for the ground
- close enough to the real arena dimensions to be useful
- built around stable obstacle layouts for repeatable tests

The team is trying to debug navigation, not win a polygon competition.

## Contracts assessment

The old contracts were too small for the real system.

The interface truth table needed to grow in three directions:

- it needed to include the actual baseline topics and actions that matter
- it needed to distinguish required from optional experimental interfaces
- it needed to stop pretending that deferred mission-state topics were a harmless future detail

The practical contract shift is this:

- freeze a small required June baseline
- keep optional experimental paths clearly marked as optional
- make mission state visible enough to debug and hand over

The most important contracts to lock are:

- `/imu/data_raw`
- `/odom`
- `/camera_front/points`
- the mono tag-detection camera interface
- `/odometry/filtered`
- `/tag_pose`
- `/odometry/global`
- `map -> odom`
- `odom -> base_footprint`
- `/cmd_vel`
- `/navigate_to_pose`
- `/mission/excavate`
- `/mission/deposit`
- mission state and autonomy mode topics once the supervisor lands

This is less exciting than adding another clever node, but it is exactly the sort of boring clarity the repo needs.

## Team and handoff reality

This part matters as much as the code.

The software lead's availability drops hard from April onwards, with more pressure again in late May and a second internship beginning on 15 June, just before the competition on 16 and 17 June.

That means the architecture has to be shaped for handover, not just for elegance. Any plan that depends on one person holding the whole thing in their head through June is not a plan.

That is another reason the stack needs to narrow down now:

- fewer moving parts
- clearer contracts
- simpler rover model
- lighter default sim
- smaller mission supervisor
- a report and wiki that new contributors can actually follow

## What the team should do next

The best work order from here is:

1. replace the Leo-based rover with a simple four-wheel skid-steer stand-in
2. switch the default arena to the lighter procedural or texture-based ground world
3. get boulder avoidance stable again under the lighter setup
4. harden AprilTag as a proper start-zone localisation subsystem
5. design and implement the crater or traversability path
6. wire a small competition-first mission supervisor
7. expand the CI contracts to match the new baseline
8. build the handoff pack as you go instead of leaving it for the end

That order is not glamorous, but it is honest.

## Things the team should not do

A few things are especially likely to waste time from here.

### Do not do a total rewrite

A total rewrite will feel therapeutic for a day or two, then it will turn into lost weeks.

A clean new integration branch from `main` makes sense. Starting the whole software stack again does not.

### Do not merge the big experimental branches whole

Branches like `feat/competition-nav-stack` and the mission-orchestration branch contain useful work, but they bundle too many ideas at once.

Use them as donor branches. Cherry-pick or reimplement the parts you actually want.

### Do not treat crater handling as a minor tuning task

It is not. It is one of the main remaining problems.

### Do not let the report become the project

This report should support implementation. It should not replace it.

## Open risks

A few risks are still unresolved even after the architecture is narrowed down.

- real sand may expose wheel slip or camera-noise behaviour that sim does not show
- AprilTag detectability depends heavily on real camera mounting and board design
- crater handling may take more time than hoped
- teleop usability may still force one arena camera in practice
- the real rover build schedule may constrain what can be tested in May

These are not reasons to panic. They are reasons to stop pretending the project has infinite slack.

## Final position

The project should now be treated as a competition-delivery exercise rather than a broad architecture exploration.

The baseline is:

- robust teleop
- travel automation
- excavation automation
- dump automation
- AprilTag-first global anchoring
- wheel odom and IMU for continuous motion
- simple skid-steer rover model
- lightweight default arena
- RTAB-Map optional
- full-cycle autonomy as a stretch branch

That is not a small amount of work. It is just a survivable amount.

## Useful links

- [SoftwareArchitecture](SoftwareArchitecture)
- [Localisation](Localisation)
- [Perception](Perception)
- [Planning](Planning)
- [StateManagement](StateManagement)
- [Contracts](Contracts)
- [AutonomousNavigationStrategy](AutonomousNavigationStrategy)
- [Research-Competition-Nav-Stack-2026-03-15](Research-Competition-Nav-Stack-2026-03-15)
- [Experimental-RGBD-Stability-Handoff-2026-03-14](Experimental-RGBD-Stability-Handoff-2026-03-14)

## External sources

- Purdue Lunabotics repository: https://github.com/PurdueLunabotics/purdue_lunabotics
- Luxonis OAK-D Pro product page: https://shop.luxonis.com/products/oak-d-pro
- Luxonis pricing update page: https://shop.luxonis.com/pages/pricing-change
- Luxonis DepthAI docs: https://docs.luxonis.com/software-v3/depthai/
- Luxonis Device docs: https://docs.luxonis.com/software-v3/depthai/depthai-components/device/
- Luxonis holistic record and replay docs: https://docs.luxonis.com/software-v3/depthai/tutorials/holistic-record-replay/
- Luxonis replay video node docs: https://docs.luxonis.com/software-v3/depthai/depthai-components/host_nodes/replay_video/

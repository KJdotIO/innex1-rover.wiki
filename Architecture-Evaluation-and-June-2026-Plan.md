# Architecture evaluation and June 2026 plan

Date: 15 March 2026

## Why this page exists

This page exists because the project had started to split into different versions of itself, and they were no longer close enough to pretend that was fine.

One version lives on `main`. Another lives in the research notes and handoff pages. The third is the one that actually has to survive the UK Lunabotics competition in June. Those versions overlap, but they are not the same. That is where a lot of the recent confusion came from. People were not always disagreeing about the same system. They were arguing from different baselines.

So this page is meant to pin the thing down properly. Not with a grand vision statement. Just with a clear read of what the rulebook rewards, what the stack actually does today, what is still weak, and what the team should build from now until the competition.

## What I reviewed

I went through the rulebook, the main architecture pages in the wiki, the recent research pages, and the handoff notes. The recent pages mattered quite a lot because they show where the thinking had moved even when `main` had not caught up yet. The most useful ones were `Research-Competition-Nav-Stack-2026-03-15.md`, `Experimental-RGBD-Stability-Handoff-2026-03-14.md`, `Research-VIO-Nav-Pipeline-Stabilisation-2026-03-14.md`, `Research-Camera-Only-Odometry-Strategy-RTAB-Map-Stereo-and-Alternative-Backends.md`, and `Research.md`.

I also checked the current repository state, the electrical planning material, the comms bandwidth note, Purdue Lunabotics' public repository, and Luxonis' OAK-D Pro and DepthAI documentation. That mix matters. If you only read the repo, you miss the intent. If you only read the wiki, you miss the reality.

## Where this leaves the project

The project is not cooked. It is also not one clever merge away from being done. Those are the two extremes people tend to bounce between when they are stressed, and neither is especially useful.

The sensible June baseline is still this: robust teleop, travel automation, excavation automation, dump automation, wheel odom plus IMU as the continuous local backbone, AprilTag-first global anchoring, a simpler rover model, and a lighter default arena. RTAB-Map can stay in the repo, and it probably should, but as an experiment and a real-hardware bonus rather than the thing the whole competition strategy quietly leans on.

That is a serious amount of work. It is not ridiculous. That distinction matters.

## What the rulebook actually rewards

The biggest scoring mistake teams can make here is to look only at the autonomy table, get hypnotised by the words "full autonomy", and forget that the construction score has uncapped parts. The rulebook does not reward elegance. It rewards points.

There are two different scoring families. The first is the fixed-point family: autonomy and arena camera use. The second is the uncapped family: berm construction productivity normalised by robot mass and by energy. The fixed points are easier to talk about, so they get all the attention. The uncapped ones are where the score can quietly get away from you.

The berm terms are written in the rulebook as:

```text
BCP_mass   = 4.4 × (berm volume cm3 / run minutes / robot mass kg)
BCP_energy = 1.5 × (berm volume cm3 / run minutes / energy used Wh)
```

The rulebook's own example uses `77551 cm3 / 15 min / 66 kg` for the mass-normalised term and `77551 cm3 / 15 min / 36 Wh` for the energy-normalised term. That gives:

```text
BCP_mass   = 4.4 × (77551 / 15 / 66) = 344.6
BCP_energy = 1.5 × (77551 / 15 / 36) = 215.4
```

That is `560.0` productivity points before you even touch autonomy. It is worth pausing on that. The rulebook's own example productivity subtotal is already bigger than the `450` for one-cycle full autonomy, and not far off the `600` for full-run full autonomy. So yes, autonomy matters. No, it is not the whole game.

The fixed autonomy points are:

```text
Excavation automation  =  75
Dump automation        =  50
Travel automation      = 250
Full autonomy, 1 cycle = 450
Full autonomy, full run= 600
```

The useful rulebook detail is that excavation, dump, and travel automation can be combined across separate passes in the same run. The rulebook is explicit on this. It also says those three do not combine with full autonomy or full autonomy one cycle. So the real "stacked partial autonomy" score is:

```text
75 + 50 + 250 = 375
```

That number is the centre of the whole strategy discussion. A perfect stacked partial run is `375`. A perfect one-cycle full-autonomy run is `450`. The gap is `75` points. In other words, stacked partial autonomy already captures `375 / 450 = 83.3%` of the one-cycle full-autonomy score. The premium for taking on the full one-cycle chain is only `20%` over stacked partial. That is a lot of extra system risk for not much extra score.

The full-run version is a different beast. `600 - 375 = 225`, so full-run full autonomy is `60%` more than stacked partial autonomy. Put the other way round, stacked partial is `62.5%` of full-run full autonomy. That is a real jump, but it also demands at least two complete autonomous cycles in one run, plus berm construction points, plus a hands-free chain that never falls apart. That is very obviously not the June baseline for this team.

Travel automation is the big fixed-point prize. It is worth `250` on its own, which means it is `250 / 375 = 66.7%` of the entire stacked partial bundle. Excavation and dump together are `125`, or one-third. Travel is worth twice those two combined. That is why I keep coming back to the same point: if June is the partial-autonomy year, travel is the centre of gravity, not excavation and not dumping.

The penalties sharpen this further. One obstacle-zone contact penalty is `30` points. That is `12%` of travel automation, `8%` of the full stacked partial bundle, `6.7%` of one-cycle full autonomy, and a rather nasty `60%` of dump automation. The travel breadcrumb penalty is `50`, so if you remote-control across the obstacle field first and only then try your hands-free attempt, you have thrown away `20%` of the travel score before the robot has done anything wrong.

There is an even uglier full-autonomy comparison hiding in the rulebook. One-cycle full autonomy can lose up to `90` points from obstacle-zone contacts. `450 - 90 = 360`. That is lower than a perfect stacked partial run at `375`. So a full one-cycle run that "mostly works" but clips enough rocks or craters can score worse than simply doing the three partial attempts cleanly. That is the sort of detail that stops the conversation drifting into theatre.

The arena camera score is also worth real maths rather than hand-waving. The example table gives `120` for zero arena cameras, `60` for one camera, and `0` for two cameras. So using one arena camera instead of none costs `60` points. That `60` is `80%` of excavation automation, `120%` of dump automation, `24%` of travel automation, `16%` of the whole stacked partial bundle, and `13.3%` of one-cycle full autonomy.

That sounds like a strong argument for zero arena cameras, and in one sense it is. But it is not the whole story. If one arena camera improves the operator's real performance enough to recover more than `60` points elsewhere, then it has paid for itself. Using the rulebook's example productivity subtotal of `560.0`, losing `60` points to one camera means you need roughly `60 / 560.0 = 10.7%` more productivity to break even. Under the same example efficiency assumptions, that is only about `8.3` extra litres of berm volume. Two arena cameras instead of none need about twice that.

The same logic is useful for the autonomy gap. The difference between perfect stacked partial and one-cycle full autonomy is `75` points. Under the rulebook's example productivity rate, that is about `10.4` extra litres of berm. So if a simpler and more robust strategy lets the robot place roughly another bucketful of useful material with the same efficiency, it can make up the whole autonomy gap without touching one-cycle full autonomy at all.

The uncapped terms also reward boring engineering in a way that people often underestimate. In the rulebook example, every extra `10,000 cm3`, so every extra `10` litres of berm, is worth:

```text
Mass term:   4.4 × (10000 / 15 / 66) = 44.4 points
Energy term: 1.5 × (10000 / 15 / 36) = 27.8 points
Total:                                   72.2 points
```

So another `10` litres at the same mass and energy efficiency is worth about `72` points. That is almost the whole gap between stacked partial autonomy and one-cycle full autonomy. It is more than the entire score for excavation automation. It is also more than the one-camera penalty. That is why a reliable construction machine with decent teleop can be surprisingly dangerous on the scoreboard, even if its autonomy story is less glamorous.

Mass and energy matter in exactly the way the formulas say they do. If you take the same rulebook example and imagine a lighter rover, say `50 kg` instead of `66 kg`, the mass-normalised term jumps from `344.6` to about `455.0`. That is a gain of roughly `110` points from the same berm volume over the same time, simply because the robot is lighter. If the same run used `25 Wh` instead of `36 Wh`, the energy-normalised term jumps from `215.4` to about `310.2`. That is another `95` points. None of that means "build the lightest possible toy and ignore everything else". It does mean the rulebook numerically rewards a machine that is not hauling around dead weight or wasting power for fun.

The clean strategic conclusion is this. The rulebook does reward autonomy, especially travel autonomy, but the margin between stacked partial autonomy and one-cycle full autonomy is smaller than people assume, and the productivity terms are large enough to swamp that gap if the rover actually moves material well. For June, that points very hard towards a competition strategy built around reliable teleop, reliable travel automation, bounded excavation and dump automation, and a machine that can keep producing rather than trying to land one perfect hero run.

## What "partial autonomy" really means here

The word "partial" can make this sound looser than it is. The rulebook is not saying "do a bit of autonomy whenever you fancy it". Each autonomy bucket has a specific hands-free boundary.

For excavation automation, the team may manually position in the excavation zone, but hands-free operation must begin before the mechanism touches the sand. The robot must perform the excavation itself, collect a discernible amount of sand, and the mechanism must be fully out of the sand before the team takes control back. So this is not just "press a button for the scoop". It is a bounded autonomous excavation attempt.

For dump automation, the team may remote-control through the obstacle zone, but before crossing into the construction zone they must declare the hands-free dump attempt. From there, the robot has to align and place a discernible amount of regolith at the berm location by itself. Again, the rulebook is narrower and stricter than the casual phrase "partial autonomy" makes it sound.

Travel automation is the most demanding of the partial buckets. The team may only move within the start zone to localise. They must declare hands-free while still in the start zone, and the robot must stay hands-free while crossing the obstacle field and entering the excavation zone. The rulebook also says the judges will lay out the obstacle field to force a slalom route and explicitly says teams must not architect a "point and traverse" solution.

That last bit matters. It means travel automation is not just an action server around `NavigateToPose`. It is a legal and scoring problem as much as a software one. If the system quietly depends on operator nudges, or on a path that only works because the obstacles were friendly that day, it is not robust enough to bank the `250`.

## What the June strategy should actually be

June should be treated as a stacked partial-autonomy competition, not as a dress rehearsal for next year's full autonomy push.

That means the capability order is still the same. First comes robust teleop, because if teleop is brittle then everything else sits on sand. Then comes travel automation, because it is worth the most fixed points and forces the team to solve the hardest navigation problem. After that come excavation and dump automation, which are smaller prizes but still worth having. Full one-cycle autonomy only becomes worth serious attention if the first four stop feeling fragile.

That is not a timid plan. It is the plan the rulebook actually pays for.

Over two competition runs, consistency matters even more. Two clean stacked partial runs are worth `750` autonomy points across the event. One perfect one-cycle full-autonomy run followed by one dead run is worth `450`. One perfect full-run autonomy success followed by one dead run is `600`. So even across the event, consistency can beat heroics. That is another reason to keep the June baseline grounded.

## Where the current stack really stands

The repo is not chaos. It is just carrying two different architectural stories at once, and they have started to drift far enough apart to waste time.

`main` still carries the older stereo visual-odometry story. Stereo VO is launched. The VO gate still exists. Both EKFs still fuse `/visual_odometry/gated`. RTAB-Map is still wired in. At the same time, Nav2's obstacle path already takes raw `/camera_front/points` directly into the costmaps, and the excavation and deposit actions are still bounded stubs rather than fully realised competition behaviours.

The newer research and handoff pages were drifting somewhere more competition-first: wheel odom plus IMU as the continuous local backbone, AprilTag as the main legal global anchor, lighter simulation assets, better readiness checks, and RTAB-Map pushed to the side unless real hardware proved it deserved more. That newer direction makes sense. The trouble is that it ran ahead of the code, the contracts, and the issue board.

So the answer is not "trust the wiki" or "trust `main`". The answer is to stop pretending they already agree. The repo needs one clear baseline, and that baseline should be the June competition stack rather than whichever research branch happened to be interesting at the time.

## Localisation

The safest June localisation baseline is still local EKF from wheel odom and IMU, global EKF corrected by `/tag_pose`, and a start-zone AprilTag board or fiducial as the main global anchor. RTAB-Map and visual odometry can stay available, but they should not be the thing the rest of the competition stack needs in order to feel complete.

This is a bit boring. That is a point in its favour. Boring localises. Boring can be handed over. Boring can be explained to judges without crossing your own wires.

Visual odometry may still prove useful on real hardware. It might even end up being quite good. The problem is timing. Right now the team does not have the rover in hand, does not have the OAK in hand, and has limited space for real-world testing before June. That is not the moment to make VO the centre of the promise. So the right treatment is simple: keep it available, do not delete it, but do not put it on the critical path either.

AprilTag needs to be treated as a real subsystem rather than a neat demo. The start-zone fiducial allowance is one of the best gifts in the rulebook, and the team should use it properly. That means a rigid board or bundle if the rules allow it, camera placement chosen with acquisition in mind, a deliberate start-zone localisation routine, outlier rejection before a pose reset is accepted, and a clear operator script. If that gets done properly, it becomes one of the strongest parts of the stack. If it stays casual, it becomes a source of false confidence.

## Perception

Perception is easier to reason about if you stop treating it as one big blob and split it into jobs.

Operator video is one job. It matters because teleop is still part of the strategy. If the operator view is laggy, unstable, or badly framed, the run quality will suffer long before anyone gets to enjoy an argument about SLAM settings.

Positive obstacle handling is another job. Boulders are the easier half of the navigation problem, and the current raw point-cloud path into the Nav2 costmaps is a decent baseline here. That matters because it means the project is not starting from nothing on obstacle avoidance. There is already a working skeleton.

Negative obstacle handling is the awkward job. Craters are not just "low obstacles". They are missing ground. Standard obstacle marking is not naturally good at that. If the rover can avoid boulders but still drives into craters, travel automation is not done. Full stop. This is still the clearest technical hole in the June autonomy stack.

RTAB-Map still has a place inside perception and localisation, especially once the real camera and rover exist. It can help with mapping, replay analysis, and maybe loop closure on real hardware. What it should not be is the thing the June navigation story quietly leans on. It has not earned that role yet.

## Planning and navigation

Nav2 itself is not the part that worries me most. The bones are fine. What keeps biting the team is everything around it: the heavy world, the awkward rover model, costmap behaviour near real obstacles, crater handling, startup assumptions, and the lack of a small readable supervisor above the navigation stack.

This is why I would not make behaviour trees the first fire to put out. There is already a mission BT shell in the repo, and that is fine, but the team does not need a cathedral of behaviour trees right now. It needs a small competition-first supervisor that can manage travel, excavate, dump, safe stop, and teleop handback without turning every failure into a small detective novel. That can start life as a compact state machine. It does not need to be elegant. It needs to be readable by someone who did not write it.

## Teleop, comms, and arena cameras

The clean target is still robot-video-only teleop. The rulebook scores arena camera usage, not robot camera usage, and it limits the average comms link to `4,000 Kbps` rather than imposing a peak cap. So compressed onboard video is the sane default.

In practice that means one main driving feed, hardware encoding if possible, and no streaming of raw perception data back to mission control unless there is a very good reason. The OAK-D Pro helps here because it supports onboard encoding. That said, zero arena cameras should be treated as a target rather than a religion. If one arena camera genuinely improves operator performance enough to win back more than `60` points in real construction output, then it has done its job. That decision should come from testing rather than pride.

## Hardware

The hardware recommendation still holds. Buy one front-facing OAK-D Pro before the `3 April 2026` price rise, choose the standard field of view, and choose fixed focus rather than auto-focus. Fixed focus is the safer choice on a vibrating skid-steer platform, and the standard field of view keeps better pixel density for AprilTags and obstacle detail than the wide version.

If budget allows after that, a cheaper rear depth camera is more attractive than a second Pro. That helps shuttle behaviour and teleop recovery more than it helps theoretical neatness. LiDAR sponsorship is still worth chasing, but it should not be allowed to hold the rest of the project hostage. If a sponsor comes through, good. It becomes an additive branch. If not, the June baseline still has to stand up.

## DepthAI without hardware

The short answer is yes, but only up to a point. The team can still get useful work done now: installing `depthai`, building pipelines, sorting out host-side code structure, and using Luxonis record or replay tooling to develop against captured streams. What the team cannot do, honestly, is claim the real device path works before a real OAK device is plugged in.

Luxonis' own docs are quite clear on this. `Device` means a real OAK device, with firmware and pipeline upload going to the hardware. Record and replay are useful stand-ins. They are still stand-ins. That distinction is worth keeping sharp because it stops the project congratulating itself too early.

## Simulation and rover model

The Leo-derived rover model has outlived its usefulness here. It carries too much baggage, and it keeps pulling the simulation towards a shape that no longer helps. For June, the better move is a simple four-wheel skid-steer stand-in with the bits that actually matter: footprint, wheelbase, wheel radius, skid-steer behaviour, camera placement, IMU frame, and placeholder mechanism frames. Purdue's public rover model is a good reference for this sort of thing because it is simple in the right places.

The same argument applies to the arena. The heavy world can stay in the repo as a reference, but it should not be the daily-driver development world. The default world should be lighter, procedural or texture-based on the ground, close enough to the real arena dimensions to stay useful, and stable enough that repeated navigation tests are actually comparable. The team is trying to debug navigation. It does not need a sculpture garden every time Gazebo starts.

## Contracts

Contracts are one of the quieter problems in the repo, but they matter more than they look. The old contract JSON was far too small for the real system. Worse, it was still enforcing one of the wrong things first. The June baseline needs to lock down the small set of interfaces that actually support teleop, travel automation, excavation automation, and dump automation. Anything else should be treated as experimental until it proves it belongs.

The biggest contract lessons from this review are simple. The project-facing interfaces need to stay hardware-agnostic. Custom motors do not justify inventing a new top-level drive command when `cmd_vel` already does the job. The OAK's onboard IMU can absolutely be used, but at the project boundary it should still look like `/imu/data_raw`, not a vendor-specific curiosity. Sim and hardware should expose the same outer contract, with adapters doing the ugly work underneath.

The updated contract page goes into the full detail. It now matters more than it used to, because async work depends on it.

## Team reality and handover

This matters just as much as the code. Software leadership availability drops sharply from April onwards, then gets squeezed again in late May, with a second internship starting on `15 June 2026`, the day before the competition. Any architecture that depends on one person still holding the whole thing in their head in mid-June is fantasy.

That is another reason to narrow the stack now. Fewer moving parts. Clearer contracts. A simpler rover model. A lighter default sim. A smaller mission layer. Documentation that people can actually follow without sitting through a private lecture first. If the project is going to survive the handover pressure, it needs to stop being so person-dependent.

## Recommended work order

The cleanest order from here is still to replace the Leo-derived rover with a simple skid-steer stand-in, make the lightweight procedural arena the default, get boulder avoidance stable again in that lighter setup, harden AprilTag into a proper start-zone localisation subsystem, sort out crater or traversability handling, wire the small competition-first supervisor, expand CI contracts to match the agreed baseline, and keep building the handoff pack as the work happens rather than pretending that can all be done in one miserable week near the end.

That order is not flashy. It is honest. The useful thing about honest sequencing is that it usually survives contact with reality better than impressive sequencing.

## Things that would waste time from here

A total rewrite would waste time. It would feel clean for about half a day and then start eating weeks. A fresh integration branch from `main` makes sense. Restarting the whole stack does not.

Merging the big experimental branches whole would also waste time. Branches like `feat/competition-nav-stack` and the current mission-orchestration branch contain useful material, but they bundle too many ideas together. They should be mined, not merged blind.

Treating crater handling like a tuning footnote would waste time too. It is not one. It is one of the main remaining autonomy problems.

There is one more trap worth saying out loud. This document itself can become a time sink if people admire it instead of acting on it. If it does not help implementation, it has failed.

## Open risks

Even with the architecture cut down, a few real risks remain. Real sand may expose wheel-slip or camera-noise behaviour the sim hides. AprilTag performance will depend heavily on the real mounting and board design. Crater handling may take longer than anyone wants. Teleop may still end up wanting one arena camera in practice. The real rover build schedule may limit what can be tested in May.

None of that means the project is dead. It just means the slack is not infinite, so the team cannot keep reopening settled decisions every few days because full autonomy sounds more exciting in the abstract.

## Final position

The project should now be treated as a competition-delivery job rather than an open-ended architecture exercise.

The June baseline is robust teleop, travel automation, excavation automation, dump automation, AprilTag-first global anchoring, wheel odom plus IMU for continuous motion, a simple skid-steer rover model, a lightweight default arena, and RTAB-Map kept optional. Full autonomy is a next-year target unless it suddenly stops looking risky enough to deserve promotion, and there is no obvious reason to expect that in time for June.

That is still a lot of work. It just is not ridiculous. If the team sticks to this cut, June is still very much alive. If it keeps drifting back into full-autonomy daydreaming every few days, it will get lost.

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

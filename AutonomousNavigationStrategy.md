## Autonomous navigation strategy

This page captures the competition strategy we are actually trying to ship for June 2026, not the one we would design if time, money, and testing access were unlimited.

The short version is blunt:

- full autonomy is still a stretch goal
- stacked partial autonomy is the baseline strategy
- travel automation is the main prize
- teleop quality still matters a lot

## Why the strategy changed

The rulebook rewards autonomy, but it does not reward ambition for its own sake.

A perfect stacked partial-autonomy run gives:

- Travel automation: 250
- Excavation automation: 75
- Dump automation: 50
- Total: 375

A one-cycle full-autonomy run gives 450.

So the gap between a perfect partial stack and a full one-cycle run is only 75 points. That is a small reward jump for a large jump in coupling, testing burden, and failure modes.

For this team, with limited hardware, limited field testing, and a handoff problem in April to June, that trade is not attractive enough to be the baseline.

## June 2026 baseline strategy

The practical strategy is:

1. build robust teleop first
2. secure travel automation next
3. add excavation automation
4. add dump automation
5. treat full-cycle autonomy as extra credit if the first four are already boringly reliable

That aligns with both the scoring and the team reality.

## Travel automation is the main event

Travel automation is worth 250 points by itself, which is more than excavation and dump automation combined.

That means the travel stack should get the best engineering attention:

- localisation that survives random start orientation
- obstacle handling that works on boulders and does not ignore craters
- recoveries that are bounded and measurable
- a mission supervisor that knows when to stop rather than thrash

If travel automation is weak, the rest of the autonomy story is mostly decoration.

## Localisation strategy

The travel strategy should assume this localisation stack:

- wheel odom and IMU for continuous local motion
- AprilTag in the start zone as the primary global anchor
- RTAB-Map as an optional mapping and real-hardware experiment, not a hard competition dependency

That is the cleanest path to something you can explain, test, and hand over.

## Start-zone ritual

The start-zone routine should be explicit. The rules allow limited teleop there to localise before a travel or full-autonomy attempt.

So the rover should:

1. boot with local odom already alive
2. perform a short controlled scan or reposition inside the start zone
3. acquire the tag board or beacon
4. accept pose only after a stable detection window
5. declare hands-free only after localisation is good enough

That ritual needs to be repeatable, not improvised.

## Obstacle handling

The strategy splits the obstacle problem in two.

### Boulders

Boulders are the straightforward part. Raw depth observations into Nav2 can work well enough here if the camera model, costmaps, and clearance tuning are sensible.

### Craters

Craters are the serious open problem.

A standard obstacle layer is not a full negative-obstacle solution, so crater handling remains one of the main risks to travel automation. This needs dedicated work and should be treated as such, not as a small tuning detail.

## Shuttle strategy

A shuttle strategy still makes sense in principle because it reduces unnecessary turns and therefore reduces skid-steer slip.

That said, the strategy should stay honest:

- front-sensor-first travel is the baseline
- rear-sensor-assisted shuttle behaviour is desirable
- a true front-and-back autonomous shuttle should not be treated as solved until the rear sensing and control story is actually in place

In other words, it is a good direction, not yet a banked capability.

## Teleop and arena cameras

The rover should be designed to run from robot-mounted video alone if possible. That is the cleanest way to preserve the arena camera score.

Still, zero arena cameras should be treated as a target, not a religion. If one arena camera improves real run performance enough to offset the 60-point hit, it may be worth using. The team should prove that with tests rather than arguing about it from first principles.

## Validation ladder

The strategy should be validated in this order:

1. teleop with usable, low-latency robot video
2. start-zone localisation from random heading
3. boulder avoidance in the lightweight arena
4. crater-aware travel in the obstacle zone
5. excavation action success and safe handback
6. dump action success and safe handback
7. only then any claim of full-cycle autonomy

If that order feels boring, good. Boring is what you want here.

## Stretch goal

Full-cycle autonomy still belongs in the architecture, but as a stretch branch.

The right way to think about it is:

- the June baseline is stacked partial autonomy
- the full-cycle story is what you grow into if the baseline stops being stressful

That is a much healthier plan than pretending the stretch goal is the baseline and then acting surprised when everything is on fire.

## References and rationale sources

- [SoftwareArchitecture](SoftwareArchitecture)
- [Localisation](Localisation)
- [Planning](Planning)
- [StateManagement](StateManagement)
- [Research-Competition-Nav-Stack-2026-03-15](Research-Competition-Nav-Stack-2026-03-15)

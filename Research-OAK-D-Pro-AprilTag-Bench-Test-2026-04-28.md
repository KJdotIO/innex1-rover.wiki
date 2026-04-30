# OAK-D Pro AprilTag bench test, 2026-04-28

This page records a home bench test of the OAK-D Pro front camera path for AprilTag detection. The aim was not to prove the full rover localisation stack. We were trying to answer a simpler question first:

Can the OAK-D Pro see a printed AprilTag well enough, over a poor USB link, for the rover to use it as a close-range localisation aid?

The short answer is yes. The camera detected `tag36h11` ID `0` reliably from the RGB stream at roughly 29 FPS on a USB2-speed connection. After switching to a proper USB3 cable, the camera reported `SUPER` link speed, RGB stayed close to 30 FPS, and stereo depth became usable. The later USB3 run also showed good agreement between AprilTag PnP range and the depth patch around the tag centre.

## Where this fits in the rover stack

The current repository already has the downstream AprilTag pipeline. `apriltag_ros` consumes:

```text
/camera_front/image
/camera_front/camera_info
```

and publishes:

```text
/camera_front/tags
```

The active config expects:

```yaml
family: 36h11
tag:
  ids: [0]
```

The missing part is the real hardware producer for `/camera_front/*`. Simulation already provides those topics, but the repo does not yet have an OAK-D/DepthAI hardware launch file that publishes the OAK-D Pro streams into the same contract.

This test sits just below ROS. It proves that the camera, the printed tag, and a native AprilTag detector work before we add the ROS driver wiring.

## Test hardware and software

Hardware:

- Luxonis OAK-D Pro
- Mac host
- Initial USB connection reported as `HIGH`, which is USB2-speed rather than USB3
- Later USB3 cable test reported `SUPER`, with the device on a USB 3.1 bus at up to 5 Gb/s
- A4 paper AprilTag printed on a normal home printer

Software:

- OAK Viewer 1.6.3 for initial camera sanity checks
- Native Python test script: `tools/oakd_apriltag_test.py`
- Python packages installed into the local `ros_humble` conda environment, not the global Python install:
  - `depthai`
  - `pupil-apriltags`
  - `numpy`
  - `opencv-python`

Generated artefacts from the test run:

```text
tools/generated/tag36h11_id0_a4_black_edge_190mm.pdf
tools/generated/oakd_apriltag_experiment.csv
tools/generated/oakd_apriltag_depth_experiment.csv
```

The PDF is a single large A4 tag. Its black outer square is intended to be 190 mm wide when printed at 100 percent scale. We did not have a ruler at the time, so the test assumes the printer did not scale the page. For proper rover calibration, we still need to measure the printed black square and put the measured value into the AprilTag config.

For this run, the Python pose estimator used:

```text
tag size = 0.19 m
```

## What was tested

The test started with OAK Viewer. That confirmed the camera was alive, but the viewer was running a Vision AI overlay that was not useful for this work. We then quit OAK Viewer so the Python process could own the camera.

The Python visualiser did three jobs at once:

1. Displayed the live RGB camera feed.
2. Drew a green outline around detected AprilTags.
3. Logged telemetry to CSV for later analysis.

The telemetry included:

- detection result
- tag ID
- decision margin
- tag centre in pixels
- apparent tag side length in pixels
- estimated pose from RGB PnP
- estimated range
- roll, pitch, and yaw
- FPS
- USB speed
- frame brightness statistics
- tag-region contrast
- manually selected test phase, such as `baseline` or `dim_light`

Depth was left off for the first logged run. That was intentional: AprilTag acquisition should not depend on stereo depth being available. A later USB3 run did enable stereo depth and logged depth values around the detected tag centre, which gave us a useful cross-check against the RGB-only pose estimate.

## Overall results

The final experiment CSV contains:

```text
frames logged:       4,724
detected frames:     3,983
detection rate:      84.3 percent
median FPS:          29.2
USB speed reported:  HIGH
```

The range estimated from the AprilTag pose covered roughly:

```text
minimum range: 0.35 m
median range:  0.88 m
maximum range: 1.87 m
```

The maximum range here should not be read as the camera's real limit. It is only the limit of this home setup, with a short cable and an A4 tag. The arena is about 8 m long, so arena-scale detection still needs a larger target or a proper long-distance test.

The detector's decision margin was generally strong:

```text
minimum margin: 10.8
median margin:  58.6
95th percentile: 66.4
maximum margin: 70.8
```

The low end matters. Margins around 10 to 20 did happen during poor lighting or awkward geometry. The tag could still be detected there, but that is not the kind of signal the rover should trust blindly.

## Lighting behaviour

The room lighting was changed during the run. The script logged whole-frame brightness and tag-region contrast, so we can see the effect in the data rather than guessing from memory.

Overall brightness mean:

```text
minimum: 10.9
median:  93.8
maximum: 122.4
```

Tag contrast:

```text
minimum: 42
median:  148
maximum: 180
```

The darkest useful stretch was roughly:

```text
brightness mean: 20 to 34
tag contrast:    43 to 50
decision margin: about 17 to 22
```

The detector still saw the tag in that condition, which is encouraging, but the margin was much lower. Once brightness recovered to around 90 to 110, the margin came back to the 60s.

By manually marked phase:

```text
baseline:
  frames:          2,912
  detection rate:  88.5 percent
  median margin:   58.9

dim_light:
  frames:          1,812
  detection rate:  77.6 percent
  median margin:   57.9
```

The `dim_light` phase includes both very dim frames and frames after the room brightness recovered, so the median margin hides the worst bit. The worst bit is more interesting: the detector still worked, but margins near 20 should be treated as degraded.

For the rover, a sensible policy is:

```text
decision_margin >= 35: usable
decision_margin >= 50: high confidence
decision_margin < 30: degraded
decision_margin < 20: risky
```

Those thresholds are not final. They are a starting point for the start-zone localiser.

## Angle and pose behaviour

The tag was moved and tilted during the run. The detector continued to find it at fairly sharp angles, including cases where the pose solver reported large pitch or yaw.

Observed pose ranges:

```text
roll:  -85.5 deg to +24.9 deg
pitch: -75.9 deg to +24.3 deg
yaw:   -81.7 deg to +18.6 deg
```

That does not mean the rover should trust a single extreme-angle pose. It means the detector can still identify the target when it is far from square-on, which is useful during search and approach.

There were also `WRN: Matrix is singular` messages during the test. They appeared around awkward geometry, which is not surprising. A planar fiducial target gives you a neat pose estimate when the geometry is healthy, but the maths can get touchy when the tag is small, near the image edge, blurred, or at a steep angle.

For rover behaviour, the safe rule is simple: do not accept a single AprilTag pose as truth. Use a short stable window.

Suggested first-pass acceptance gate:

```text
decision_margin >= 35
tag side >= 70 px
detected for at least 5 consecutive frames
range estimate stable over roughly 0.3 s
```

For a high-confidence start-zone pose:

```text
decision_margin >= 50
tag side >= 90 px
detected for at least 10 consecutive frames
range and bearing variance low over the window
```

## Range behaviour

The apparent tag size and estimated range behaved as expected: when the tag moved closer, the pixel side length grew and the range estimate fell.

Range bin summary:

```text
0.00-0.50 m: median margin 59.4, median side 224 px
0.50-0.75 m: median margin 59.0, median side 144 px
0.75-1.00 m: median margin 58.3, median side  93 px
1.00-1.25 m: median margin 37.7, median side  86 px
1.25-1.50 m: median margin 22.5, median side  72 px
1.50-2.00 m: median margin 56.1, median side  61 px
```

The 1.25-1.50 m bin had a lower median margin than the 1.50-2.00 m bin, which looks odd at first. That is probably because the test was not a controlled range sweep. Distance, lighting, blur, and angle were changing at the same time. The takeaway is not "1.8 m is better than 1.3 m". The takeaway is that range alone is not enough. Margin, pixel size, lighting, and pose stability need to be considered together.

The home setup could not test anything near 8 m because the cable and room layout limited movement. For arena-scale use, an A4 tag is probably too small. A larger rigid board, or multiple tags, should be tested later.

## USB3 and depth follow-up

A second bench run used a new USB-C cable rated well above what the OAK-D Pro needs. The host reported the camera on a USB 3.1 bus at up to 5 Gb/s, and DepthAI reported:

```text
USB speed: SUPER
Device:    OAK-D-PRO
RGB:       IMX378
Stereo:    OV9282 left/right
```

The important point is not the cable's advertised 20 Gbps rating. The OAK-D Pro just needed a real USB3 link. Once it had that, the results were much cleaner:

```text
RGB stream:          about 29.66 FPS at 640x480
stereo depth stream: about 14.89 FPS at 320x200 output
RGB + depth together: about 15 FPS each
median valid depth fraction: about 0.79
```

The depth-enabled AprilTag run logged 6,572 rows. The tag was detected in 4,049 of them, giving a detection rate of 61.6 percent. That rate is lower than the earlier RGB-only run because the movement pattern was different and included longer far-range sections. It should not be read as USB3 making tag detection worse.

Where depth was available, it agreed well with the AprilTag pose estimate:

```text
depth available for detected frames: 95.7 percent
median pose Z:                      2.30 m
median centre depth:                2.31 m
median depth-pose delta:            about 0.00 m
far detections:                     around 3.0 m on the A4 tag
far median decision margin:         about 29.5
far median absolute depth delta:    about 0.032 m
```

By manually marked phase, the median absolute difference between centre depth and pose Z was:

```text
baseline: 0.013 m
angle:    0.026 m
dim:      0.038 m
far:      0.032 m
near:     0.027 m
```

That is a better result than I expected from a paper A4 target in a home setup. It does not make depth mandatory for start-zone localisation, but it does make depth a useful confidence check once the rover is on a proper USB3 connection. A simple gate such as "depth and PnP range broadly agree over a short window" would catch some bad single-frame tag poses.

## What this means for the rover

The useful result is that AprilTag detection does not depend on stereo depth. Even with depth unavailable, the RGB stream can give:

- tag ID
- bearing from image position
- approximate range from PnP
- orientation estimate
- quality metrics for confidence gating

That is enough for a start-zone acquisition routine. The rover can scan slowly, find the tag, wait for a stable detection window, and use the pose estimate to correct or initialise localisation.

The test also suggests that USB2 is not a disaster for RGB-only tag detection. The final stack should still use USB3. The USB3 follow-up showed why: RGB stayed stable, depth became usable, and depth agreed closely enough with the tag pose to be useful as a sanity check.

For close-range localisation, this looks promising. For long-range arena acquisition, it is unproven.

## Practical limits and caveats

The tag was printed on ordinary A4 paper. It was not mounted to a rigid board. Paper curl, printer scaling, and slight warping all affect pose. For rover testing, the tag should be printed at a known size, measured, and mounted flat.

The tag size used in the Python script was assumed to be 0.19 m. That should be checked with a ruler or calipers before any serious pose calibration.

The test ran on macOS, not on the rover's final Linux environment. It proves the camera and detector path, but not the ROS driver integration.

The first camera run was connected at USB2 speed. That was fine for RGB tag detection but not enough evidence for RGB-D operation. The later USB3 run is better evidence for depth, although it was still a Mac bench test rather than a rover/Linux acceptance test.

The pose estimates should be treated as approximate until the camera intrinsics, tag size, and camera mounting transform are all verified.

## Suggested next steps

The next software task is to add a hardware launch path for the OAK-D Pro. It should publish into the existing project-facing contract:

```text
/camera_front/image
/camera_front/camera_info
/camera_front/depth_image      optional at first
/camera_front/points           optional at first
```

The AprilTag config should be made easy to switch between:

```text
home A4 tag:       size ~= 0.19 m
competition board: measured size, not guessed
```

The start-zone localiser should use quality gates rather than treating every detection as equal. At minimum it should check:

- decision margin
- consecutive detection count
- apparent tag size in pixels
- range variance over a short window
- bearing variance over a short window

The next physical test should use a larger, rigid tag board and the USB3 cable. If the rover needs to detect the tag from several metres away, A4 is probably the wrong target. It was good enough for bench work, but the arena needs its own test.

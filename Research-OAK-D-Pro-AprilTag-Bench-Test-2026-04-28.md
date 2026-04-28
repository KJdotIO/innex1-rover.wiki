# OAK-D Pro AprilTag bench test, 2026-04-28

This page records a home bench test of the OAK-D Pro front camera path for AprilTag detection. The aim was not to prove the full rover localisation stack. We were trying to answer a simpler question first:

Can the OAK-D Pro see a printed AprilTag well enough, over a poor USB link, for the rover to use it as a close-range localisation aid?

The short answer is yes. The camera detected `tag36h11` ID `0` reliably from the RGB stream at roughly 29 FPS on a USB2-speed connection. It also produced usable pose estimates from the tag alone, without stereo depth. That matters because depth did not work in this setup, and because the rover should not depend on depth being present just to acquire the start-zone tag.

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
- USB connection reported as `HIGH`, which is USB2-speed rather than USB3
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

Depth was left off for the final logged run. A stereo depth attempt was not useful on this setup, most likely because the link was only USB2-speed and the test was being run through the Mac rather than the final rover Linux environment. That is not a blocker for AprilTag acquisition because tag pose can be estimated from RGB plus camera intrinsics.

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

## What this means for the rover

The useful result is that AprilTag detection does not depend on stereo depth. Even with depth unavailable, the RGB stream can give:

- tag ID
- bearing from image position
- approximate range from PnP
- orientation estimate
- quality metrics for confidence gating

That is enough for a start-zone acquisition routine. The rover can scan slowly, find the tag, wait for a stable detection window, and use the pose estimate to correct or initialise localisation.

The test also suggests that USB2 is not a disaster for RGB-only tag detection. The final stack should still aim for USB3, especially for depth and point clouds, but AprilTag acquisition can be kept as a low-bandwidth fallback path.

For close-range localisation, this looks promising. For long-range arena acquisition, it is unproven.

## Practical limits and caveats

The tag was printed on ordinary A4 paper. It was not mounted to a rigid board. Paper curl, printer scaling, and slight warping all affect pose. For rover testing, the tag should be printed at a known size, measured, and mounted flat.

The tag size used in the Python script was assumed to be 0.19 m. That should be checked with a ruler or calipers before any serious pose calibration.

The test ran on macOS, not on the rover's final Linux environment. It proves the camera and detector path, but not the ROS driver integration.

The camera was connected at USB2 speed. That is fine for RGB tag detection, but it is not enough evidence for RGB-D operation, point clouds, or stereo depth performance.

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

The next physical test should use a larger, rigid tag board. If the rover needs to detect the tag from several metres away, A4 is probably the wrong target. It was good enough for bench work, but the arena needs its own test.

## How to reproduce the bench test

Use the local conda environment, not global Python:

```bash
/Volumes/externalssd/lunabotics_work/miniforge3/envs/ros_humble/bin/python \
  /Volumes/externalssd/lunabotics_work/innex1-rover/tools/oakd_apriltag_test.py \
  --display \
  --csv /Volumes/externalssd/lunabotics_work/innex1-rover/tools/generated/oakd_apriltag_experiment.csv
```

Useful keys while the visualiser is open:

```text
0 baseline
1 bright_light
2 dim_light
3 distance_sweep
4 angle_sweep
5 motion_blur
6 edge_of_frame
7 occlusion
8 far_range
9 near_range

b begin_segment
e end_segment
m manual_marker
d toggle depth view if depth is enabled
q or Esc quit
```

For RGB-only AprilTag testing, do not pass `--enable-depth`. Depth can be tested separately once the camera is on a better USB link and the rover Linux environment is available.

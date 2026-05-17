# Competition comms and operations

UK Lunabotics comms and Mission Control decisions need to be rehearsed as part of the rover, not treated as admin around the rover. Detailed launch commands live in [[Operations]] and package READMEs.

## Competition communications baseline

The competition link is **2.4 GHz Wi-Fi**.

Use the assigned competition SSID, broadcast it visibly, enable WPA2/WPA3, keep the 2.4 GHz channel width at `20 MHz`, and do not add power amplifiers. Hidden networks are not acceptable. The UK rulebook limits the average communications data rate to `4,000 Kbps`; older NASA/UCF public material uses `5,000 Kbps`, but that is not the number for this competition.

The router should be placed at mission control where practical, raised and given clear line of sight to the rover. The rover joins that network as a client. Keep the router accessible so it can be checked, reset, or reconfigured without touching the rover.

The ground-control controller should be plugged into the laptop over USB. The laptop sends teleop commands over Wi-Fi to the Jetson. Avoid Bluetooth controllers during competition runs; they add another 2.4 GHz transmitter without improving the control path.

The rover should be tested and documented as a 2.4 GHz system. Keep 5 GHz for lab use or emergency fallback only.

2.4 GHz is the plan because it gives better range and obstacle tolerance than 5 GHz at the data rates we need. We are not trying to stream a rich debugging desktop over the field link; we need reliable control, low-rate state, and one compressed operator view.

## Comm check checklist

The comm check should be rehearsed exactly as a short inspection, not as a casual network test.

Before the check:

- set the router to the assigned SSID and broadcast the SSID;
- set the 2.4 GHz channel width to `20 MHz`;
- use the organiser's required channel, including Channel 1 when directed;
- confirm encryption is enabled;
- disable 5 GHz unless it is explicitly being used as an approved fallback;
- turn off phone hotspots, tethering, ad-hoc networks, and spare radios;
- print manufacturer datasheets for any Bluetooth or non-Wi-Fi radio part.

During the check, be ready to show all wireless equipment on the rover and in Mission Control, prove wireless control of the rover, and demonstrate that the 2.4 GHz radio can be turned off after control has been proven. If any Bluetooth or non-Wi-Fi radio is fitted, the printed documentation must show the part number, frequency, output power, and that it is not Class 1 Bluetooth.

## Bandwidth discipline

Treat the `4,000 Kbps` average limit as a design constraint from the start.

The operator video feed should be compressed and rate-limited. Debug streams should be off in the competition profile unless they are needed for safety or scoring evidence. Point clouds, raw images, costmaps, and RViz-style visualisation traffic should not be sent over the competition link by default.

The expected competition profile is:

- one compressed operator video feed;
- ROS control, status, and mission telemetry;
- low-rate health and safety topics;
- no continuous raw point-cloud streaming to mission control.

## Controller path

Manual control is still required even if autonomy is the goal.

The normal path is:

```mermaid
flowchart LR
    controller["USB controller"]
    laptop["Ground-control laptop"]
    teleop["ROS teleop command"]
    wifi["2.4 GHz Wi-Fi"]
    jetson["Jetson"]
    safety["Velocity safety chain"]
    drivetrain["Drivetrain"]

    controller --> laptop --> teleop --> wifi --> jetson --> safety --> drivetrain
```

This keeps the operator hardware in mission control and the rover control stack in ROS. It also means manual takeover uses the same safety gates as autonomous motion.

## Hands-free boundaries

Autonomy attempts must be declared clearly before they start and after they finish. During the hands-free period, team members must not touch laptops, game controllers, or other mission-control equipment brought into the MCC.

If autonomy fails, announce the failure before resuming manual control. Do not quietly take over and then describe it as an autonomous attempt afterwards. The scoring boundary is part of the system behaviour.

Mission Control should only contain mission-critical equipment and the allowed team members. Do not bring phones, spare laptops, tablets, watches, or personal radios into the MCC. External communications are not allowed during the run, except for the organiser-provided setup-period radio path when the rules allow it.

Arena staff and the arena team must not tell Mission Control where rocks, craters, or other field conditions are. The operator view should come from robot-originating data and the official competition monitors.

## Wall rule

The rover must not use arena walls for mapping, autonomous navigation, collision avoidance, or sensing for autonomy.

The intended implementation is to remove wall returns before they reach localisation, LIO, mapping, or costmap layers used for autonomy. A planner keepout mask may be used to represent legal or unsafe regions, but it must not become a localisation feature.

The inspection explanation should be simple:

```mermaid
flowchart LR
    raw["Raw sensor data"]
    filter["Remove wall-region returns"]
    evidence["Legal terrain and obstacle evidence"]
    autonomy["Autonomy planning and control"]

    raw --> filter --> evidence --> autonomy
```

Filtered wall data is absent from the autonomy pipeline. It cannot become a landmark, obstacle, or map feature.

The same principle applies to obstacle locations. The team must not upload, type in, draw, or tune around judged obstacle positions after seeing the arena. Evidence bags can prove what the robot did; they are not a route-planning input for a later autonomy attempt.

## End-of-run inhibit

When the timer ends, the rover must stop taking further action. If an autonomy attempt is still running, send the agreed inhibit/stop command immediately and then wait for the Mission Control Judge's instruction before disconnecting anything.

The current safe fallback is to publish a zero velocity command and keep `/safety/motion_inhibit` visible in Mission Control. The repo should grow a clearer competition end-of-run inhibit command, but the operating rule is already fixed: stop first, then preserve the evidence and comms state until the judge releases the team.

## Rulebook checks to rehearse

Before competition, rehearse these as ordinary operations:

- show the assigned SSID and encryption settings;
- show the 2.4 GHz channel width is `20 MHz`;
- show there are no power amplifiers;
- show average data rate stays below `4,000 Kbps`;
- show no hidden network, hotspot, tethering, or extra smart-device path is active;
- show autonomy start, completion, and failure callouts;
- show that wall data is filtered before autonomy consumers use it;
- show no manual obstacle-location upload path is used for autonomy;
- show manual takeover after declared autonomy failure.

## Sources

- Local rulebook PDF: `/Users/dot/Downloads/UKLunabotics_RuleBook_v0.3_20_10_2025.pdf`
- UK rulebook PDF: https://uklunabotics.co.uk/Lunabotics/UKLunabotics_RuleBook_v0.3_20_10_2025.pdf
- Intel Wi-Fi range summary: https://www.intel.com/content/www/us/en/products/docs/wireless/2-4-vs-5ghz.html
- Nav2 keepout filters: https://docs.nav2.org/tutorials/docs/navigation2_with_keepout_filter.html

---
title: ROS 2 Foundations
context: Course projects · Embedded Systems in Robotics, Northwestern
org: Northwestern
summary: My first two ROS 2 systems, built from scratch in Python. A robot that tracks a loop of waypoints with feedback control, and one that decides whether it can catch a falling brick.
order: 5
thumb: /assets/img/projects/brickbot/cover.png
preview: /assets/video/previews/brickbot-drops.mp4   # plays on the home-page card while hovered
timeline: Oct 2026
tags: [ROS 2, Python, Feedback control, Automated testing]
results:
  - "**Waypoint tracking:** a 100 Hz feedback controller drives a full loop of waypoints despite noise on every velocity command"
  - "**Brick catching:** the robot decides if it can reach a falling brick in time, then catches it and tips it off, steering only from odometry"
  - "**Built like real ROS 2 systems:** separate nodes, custom services and messages, and automated tests"
---

These were the first two projects in Northwestern's Embedded Systems in Robotics class. The second builds on the first, so they live together here. Each one has its own full write-up.

<div class="split split--narrow-media" markdown="1">
<div markdown="1">

## Closed-Loop Waypoint Tracking

A simulated robot drives a loop of six waypoints with a feedback controller at 100 Hz, while a second node injects noise into its motor commands. It still reaches every waypoint, finishing one lap in 19.13 s. I also wrote custom ROS 2 interfaces: a service to load waypoints and a message that reports distance, error, and time each lap.

[Full write-up →](/projects/ros2-waypoint-follower/)

</div>
<div>
<figure>
<video class="demo-media" style="aspect-ratio: 1 / 1" src="/assets/video/turtle/waypoints.mp4" poster="/assets/video/turtle/waypoints.jpg" muted loop playsinline controls preload="metadata" data-autoplay></video>
<figcaption>One full lap through six waypoints (2× speed while moving)</figcaption>
</figure>
</div>
</div>

<div class="split split--narrow-media" markdown="1">
<div markdown="1">

## Brick-Catching Robot

When a brick is dropped, the robot decides from its fall time whether it can drive under it in time. If it can, it catches the brick and tips it off. The controller never sees its true position. It estimates it from wheel angles. The physics, control, and decision-making run as separate nodes, with unit tests for the physics and launch tests that drop a brick and check that it lands, slides off, and freezes in place.

[Full write-up →](/projects/brick-catcher/)

</div>
<div>
<figure>
<video class="demo-media" style="aspect-ratio: 1 / 1" src="/assets/video/brickbot/drops.mp4" poster="/assets/video/brickbot/drops.jpg" muted loop playsinline controls preload="metadata" data-autoplay></video>
<figcaption>Five drops in a row: it catches the three it can reach in time and skips the other two</figcaption>
</figure>
</div>
</div>

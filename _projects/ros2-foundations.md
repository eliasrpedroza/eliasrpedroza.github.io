---
title: ROS 2 Foundations
context: Course projects · Embedded Systems in Robotics, Northwestern
org: Northwestern
summary: My first two ROS 2 systems, built from scratch in Python. A robot that tracks a loop of waypoints with feedback control, and one that decides whether it can catch a falling brick.
order: 5
thumb: /assets/img/projects/brickbot/cover.png
preview: /assets/video/previews/brickbot-drops.mp4   # plays on the home-page card while hovered
timeline: Oct 2026
tags: [ROS 2, Python, Feedback control, URDF, tf2, Automated testing, Linux]
results:
  - "**Closed-loop control at 100 Hz** reaches every waypoint despite noise on every velocity command"
  - "**One lap in 19.13 s:** drove 32.86 m vs. the 33.19 m straight-line loop, cutting corners within the 0.04 m arrival tolerance"
  - "**Custom ROS 2 interfaces:** a service to load waypoints and a message reporting distance, error, and time each lap"
  - "**Catch or skip?** The robot decides from the brick's fall time vs. how far it can drive in that time"
  - "**Odometry-based control:** the controller never sees the robot's true position. It estimates it from wheel angles and drives at 100 Hz"
  - "**Automated tests:** unit tests for the physics + launch tests that drop a brick and verify that it lands, slides off, and freezes in space"
---

These were the first two projects in Northwestern's Embedded Systems in Robotics class. The second builds on the first, so they live together here.

## Closed-Loop Waypoint Tracking

<div class="split split--narrow-media" markdown="1">
<div markdown="1">

The first ROS 2 project in the class. The [Brick-Catching Robot](#brick-catching-robot) below builds on it.

A ROS 2 system that drives a simulated robot through a loop of waypoints with a feedback controller, while a second node injects noise into its motor commands. Built from scratch in Python with custom services and messages.

</div>
<div>
<figure>
<video class="demo-media" style="aspect-ratio: 1 / 1" src="/assets/video/turtle/waypoints.mp4" poster="/assets/video/turtle/waypoints.jpg" muted loop playsinline controls preload="metadata" data-autoplay></video>
<figcaption>Load, start, pause, and resume through the /toggle service, then one full lap through six waypoints (2× speed while moving). Pink markers point to the next waypoint. Orange is the path driven.</figcaption>
</figure>
</div>
</div>

### System

<figure>
  <a href="/assets/img/projects/turtle/rqt-graph.png"><img src="/assets/img/projects/turtle/rqt-graph.png" alt="rqt_graph of the running system: waypoint, corrupt, and turtlesim nodes and the topics between them"></a>
  <figcaption>The running system in rqt_graph. The waypoint node also calls turtlesim's <code>reset</code>, <code>set_pen</code>, and <code>teleport_absolute</code> services to draw the markers.</figcaption>
</figure>

- **waypoint:** loads waypoints through a custom `LoadWaypoints` service, starts and stops on `/toggle`, and steers toward the current target using pose feedback
- **corrupt:** sits between the controller and the robot and adds Gaussian noise proportional to each command, like motors that don't quite do what they're told
- **Launch file:** starts all three nodes and sets each node's parameters (control rate, arrival tolerance, noise level, background color)

### Running It

**Start / stop:** each `/toggle` call flips the robot between moving and stopped, and the lap timer pauses while it's stopped.

<figure><img src="/assets/img/projects/turtle/terminal-toggle.png" alt="Terminal showing a /toggle service call and its response"></figure>

**Lap metrics:** after each lap the node publishes its custom `ErrorMetric` message: here 32.86 m driven, −0.33 m vs. the ideal loop, in 19.13 s of moving time.

<figure><img src="/assets/img/projects/turtle/terminal-metrics.png" alt="ros2 topic echo /loop_metrics showing complete_loops 1, actual_distance 32.86, error -0.33, time 19.13"></figure>

### Controller

- **Heading:** the error to the target is wrapped to ±π so the robot always turns the short way, and the turn rate is 6× that error
- **Speed:** it only drives forward once it's pointed within 0.2 rad of the target, at 1.5× the remaining distance, so it slows as it arrives
- **Arrival:** within 0.04 m, it moves on to the next waypoint. Finishing the loop publishes the lap's distance, error, and time

### Drawing the Markers

When waypoints load, the node resets the sim and draws a triangle at each one, pointing toward the next. It chains turtlesim's `set_pen` and `teleport_absolute` services with **async service calls in their own callback group**, so the node can wait on turtlesim from inside a service callback without deadlocking. I worked out the geometry by hand first: forward along the heading (cos θ, sin θ) for the tip, and sideways (−sin θ, cos θ) for the base corners.

<div class="demo-grid">
  <div class="demo">
    <video class="demo-media" style="aspect-ratio: 1 / 1" src="/assets/video/turtle/drawing.mp4" poster="/assets/video/turtle/drawing.jpg" muted loop playsinline controls preload="metadata" data-autoplay></video>
    <div class="demo-text"><h3>Markers being drawn</h3><p>Slowed down 2.5×: the turtle teleports with the pen up and down to trace each triangle.</p></div>
  </div>
  <div class="demo">
    <a class="demo-media-link demo-media-link--fit" style="aspect-ratio: 1 / 1" href="/assets/img/projects/turtle/triangle-sketch.jpg"><img class="demo-media" src="/assets/img/projects/turtle/triangle-sketch.jpg" alt="Hand sketch of the triangle-drawing geometry and pen-up/pen-down sequence"></a>
    <div class="demo-text"><h3>Planning sketch</h3><p>The pen-up/pen-down sequence and the geometry for each triangle.</p></div>
  </div>
</div>

## Brick-Catching Robot

<div class="split split--narrow-media" markdown="1">
<div markdown="1">

The second project in the class, after [Closed-Loop Waypoint Tracking](#closed-loop-waypoint-tracking). This time the robot, the physics, and the visuals were all mine to build.

A simulated robot in ROS 2 that decides if it can reach a falling brick in time, catches it, and tips it off. The physics, control, and decision-making run as separate nodes.

</div>
<div>
<figure>
<video class="demo-media" style="aspect-ratio: 1 / 1" src="/assets/video/brickbot/drops.mp4" poster="/assets/video/brickbot/drops.jpg" muted loop playsinline controls preload="metadata" data-autoplay></video>
<figcaption>Five drops in a row. The robot catches the three it can reach in time and skips the other two. Drops 1 and 2 are the same spot, but from 5 m there isn't enough fall time to get there.</figcaption>
</figure>
</div>
</div>

### System

- **simulation:** the "mock hardware." It's the only node that knows where the robot and brick really are. It steps the physics at 100 Hz, publishes the wheel and platform joint angles, and offers `place` and `drop` services for the brick
- **control:** turns wheel angles into a position estimate (odometry), then drives toward goal poses. It only accepts goals in the world frame and converts them through tf
- **catcher:** watches the brick through tf, decides whether a falling brick is catchable, sends the robot under it, and tilts the platform to dump it
- **physics module:** plain Python with no ROS in it, that way the falling and sliding math can be unit tested on its own

### Catching

When the brick starts falling, the catcher has one shot at the decision. The time to fall to the platform is t = √(2(z − h)/g), and in that time the robot can drive 95% of its top speed × t. If that covers the distance to the brick (within half a platform), it goes for it! Otherwise it shows **Unreachable** and stays still. A small state machine handles the rest: waiting -> catching -> dumping -> waiting.

<div class="demo-grid">
  <div class="demo">
    <a class="demo-media-link" href="/assets/img/projects/brickbot/unreachable.png"><img class="demo-media" src="/assets/img/projects/brickbot/unreachable.png" alt="RViz showing the robot far from a brick on the ground, with an Unreachable label in the air"></a>
    <div class="demo-text"><h3>Out of reach</h3><p>The brick lands too far away for the robot to get there in time, so it doesn't bother to try.</p></div>
  </div>
  <div class="demo">
    <div class="demo-media slideshow" data-interval="3000">
      <a class="slide is-active" href="/assets/img/projects/brickbot/big-robot-zero.png" data-label="big_robot.yaml"><img src="/assets/img/projects/brickbot/big-robot-zero.png" alt="The larger robot configuration in RViz next to the joint state sliders, all at zero"></a>
      <a class="slide" href="/assets/img/projects/brickbot/big-robot-moved.png" data-label="Moving the joints"><img src="/assets/img/projects/brickbot/big-robot-moved.png" alt="The larger robot with the platform tilted, stem turned, and wheel rotated using the joint state sliders"></a>
    </div>
    <div class="demo-text"><h3>Same code, bigger robot</h3><p>Platform height, size, wheel radius, and top speed live in one YAML file. The URDF and every node read it, so swapping in <code>big_robot.yaml</code> changes everything at once. The sliders move the platform tilt (alpha), steering (theta), and wheel (phi).</p></div>
  </div>
</div>

### Robot Model

- **URDF in xacro:** a platform on a tilting hinge (alpha), a steering stem (theta), and a wheel (phi), built with a reusable link macro
- **tf tree:** world -> odom (where the robot started) -> base_link (the odometry estimate) -> stem -> wheel, plus world -> brick
- **RViz:** the arena walls and brick are drawn with markers, and the robot model updates live from the joint states

### Testing

`colcon test` runs style checks, unit tests for the physics (driving, free fall, and sliding down a tilted platform), and two launch tests that start the real nodes. One checks that control publishes at 100 Hz, and the other drops a brick, tilts the platform, and checks that the brick lands, slides off the edge, and stays where it stopped.

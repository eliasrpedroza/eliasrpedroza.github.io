---
title: Flipping Differential Drive Robot
context: Course project · Embedded Systems in Robotics, Northwestern
group: ROS 2 Foundations   # small card in the "ROS 2 Foundations" stack on the home page
summary: A two-wheeled robot in Gazebo that never turns. It drives back and forth along a line by braking hard enough to flip end over end.
order: 7
pdf: false
thumb: /assets/img/projects/flip/thumb-gazebo.jpg
preview: /assets/video/previews/flip-gazebo.mp4   # plays on the home-page card while hovered
hero_video: /assets/video/flip/flip.mp4
hero_poster: /assets/video/flip/flip.jpg
hero_portrait: true
hero_side: true
hero_caption: "The robot in Gazebo (top) and RViz (bottom), reversing every 1.5 s. Each reversal flips it onto its other caster and it drives back the other way. The red arrows are its odometry."
timeline: Nov 2026
tags: [ROS 2, Gazebo, URDF, Python]
results:
  - "**Flips instead of turning:** both wheels always get the same speed, and reversing them every 1.5 s at 2.5 m/s throws the body up and over the axle"
  - "**Sized with physics, not trial and error:** the rear only lifts if the braking deceleration beats a > g·d/h, so the wheels get high friction (μ = 10) and the body is short (d/h = 1)"
  - "**Full Gazebo + ROS 2 setup:** a custom world, a robot built from xacro macros and one YAML of dimensions, the ros_gz bridge, and odometry in RViz"
---

The third project in the class, after [Closed-Loop Waypoint Tracking](/projects/ros2-waypoint-follower/) and the [Brick-Catching Robot](/projects/brick-catcher/). This time the robot runs in Gazebo with real physics instead of a simulator I wrote myself.

## How the Flip Works

The `flip` node gives both wheels the same speed and reverses it every `flip_period` seconds. When the robot is driving wheels first and the wheels suddenly reverse, it brakes hard. Kind of like slamming the front brake on a bike, where the rear (caster end) swings up and over the axle.

- **When it lifts:** the rear only lifts if the braking deceleration beats gravity's hold, a > g·d/h, where d is how far the body's center of mass sits behind the axle and h is the axle height
- **Making it possible:** friction limits braking to a ≤ μg, so the wheels have high friction (μ = 10), the casters have none, and the body is short (d/h = 1)
- **After the flip:** the robot lands upside down on its other caster and drives back the other way

The control is open loop and the wheels can never steer, so small heading errors add up and it starts to wander after about 20 seconds.

## System

- **World:** an SDF world with Gazebo Fuel models loaded by URL, plus a local jersey barrier model installed through a colcon env-hook
- **Robot model:** a URDF in xacro built from reusable box, cylinder, and sphere link macros. Every dimension and mass comes from `physical.yaml`, so changing the robot means editing one file
- **Gazebo tags:** the DiffDrive plugin and friction settings live in a separate xacro that's only included when running in Gazebo, so the same model also loads in RViz alone
- **Launch:** one launch file starts the Gazebo server, the ros_gz bridge in the same container, and RViz, then spawns the robot from `robot_description` and starts the `flip` node with its speed and flip period as parameters
- **flip node:** publishes `cmd_vel` at 50 Hz and counts timer ticks instead of reading the clock, so with sim time the flips stay in step with Gazebo even if it runs slower than real time

AI assistance (Claude) for Gazebo setup questions, the node's docstring, and the README layout is cited in my submission.

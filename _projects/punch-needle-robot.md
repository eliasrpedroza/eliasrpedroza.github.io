---
title: Robotic Punch-Needle Embroidery
context: Final Project · Embedded Systems in Robotics, Northwestern
summary: A UR7e arm that does punch-needle embroidery on its own. It finds the hoop with AprilTags, feels for the fabric with its force-torque sensor, and stitches a built-in shape, a picture, a mouse sketch, or a Sharpie line it traces with a camera.
order: 1
wide: true
thumb: /assets/img/projects/stitch/thumb-19.jpg
preview: /assets/video/previews/stitch.mp4   # plays on the home-page card while hovered
role: "System Integrator: the pattern pipeline (pattern.py + pattern_node), connecting the vision, GUI, and stitching nodes into one flow, and the GUI's sketch and image modes"
timeline: Nov – Dec 2026
team: ["Oliver Sterling-Angus", "Shengyang (Simon) Wang", "Phillip Crumm"]
team_note: "Oliver built the stitching and fabric-height probing, Simon built the camera calibration and AprilTag platform tracking, and Phillip built the vision pipeline that traces drawings and the fabric tensioner."
tags: [ROS 2, MoveIt, OpenCV, Python, UR7e]
# repo: https://github.com/eliasrpedroza/punch-needle-embroidery   # uncomment once the public fork exists
results:
  - "**Four ways to make a pattern:** a built-in shape, a picture, a mouse sketch, or a Sharpie line traced by a camera. All four become the same list of stitches for one stitching loop"
  - "**Finds the fabric on its own:** AprilTags locate the hoop, and the UR7e's force-torque sensor stops the needle the moment it touches the fabric"
  - "**Move the hoop, keep the design:** patterns live in the hoop's own frame, so after moving the tensioner and re-running setup, a design lands in the same spot on the fabric"
  - "**One continuous thread:** a punch needle can't jump without cutting the thread, so even filled designs are planned as a single path that never leaves the fabric"
gallery:
  - src: /assets/img/projects/stitch/rig-hd.jpg
    caption: The UR7e, the hoop, and a table full of thread
  - src: /assets/img/projects/stitch/tensioner-hd.jpg
    caption: The hoop and Phillip's fabric tensioner
  - src: /assets/img/projects/stitch/poppy-hd.jpg
    caption: "Up close: the poppy's outline and fill rows"
  - src: /assets/img/projects/stitch/underside-hd.jpg
    caption: "The back of the fabric: every punch leaves a loop"
---

## Why Embroidery?

Picture it: broke grad students, the holidays coming up, and access to a UR7e. Why not build a robot that makes the gifts?

Punch-needle embroidery pushes a hollow needle through fabric, and every punch leaves a loop of thread on the back. It turns out to be a great fit for a robot arm, since there's no knot to tie and no needle to pull through. The arm just has to punch, lift, turn the needle to face its next stitch, and punch again a few millimeters over. We presented the finished system to Northwestern's Center for Robotics and Biosystems.

## How It Works

1. **Find the hoop.** A scene camera tracks two AprilTags on the tensioner and broadcasts a `platform` frame, so the hoop can sit anywhere the arm can reach
2. **Feel the fabric.** The needle moves down at four points and stops on contact to measure the fabric height
3. **Make a pattern.** The GUI loads a pattern, and `pattern_node` turns it into ordered stitches, each pointing the needle along its direction of travel
4. **Stitch.** `stitch_node` places the pattern on the fabric and runs each stitch: lift, turn, slide, and punch

## See It Run

Calibration first, then the four ways to make a pattern. Pick a tab, or let each clip roll into the next.

<div class="video-tabs">
  <figure class="video-tab" data-label="Calibrate">
    <video src="/assets/video/stitch/calibration-hd.mp4" poster="/assets/video/stitch/calibration-hd.jpg" muted playsinline controls preload="metadata"></video>
    <figcaption><b>Fabric-height calibration (2×).</b> The needle probes four points, and the force plot in the corner spikes at each contact.</figcaption>
  </figure>
  <figure class="video-tab" data-label="1 · Shape">
    <video src="/assets/video/stitch/shape-mode-hd.mp4" poster="/assets/video/stitch/shape-mode-hd.jpg" muted playsinline controls preload="none"></video>
    <figcaption><b>Shape.</b> A line, circle, square, star, heart, or the Northwestern N, with its size, rotation, and position set in the GUI. The preview turns red if any stitch would leave the fabric.</figcaption>
  </figure>
  <figure class="video-tab" data-label="2 · Image">
    <video src="/assets/video/stitch/image-mode-hd.mp4" poster="/assets/video/stitch/image-mode-hd.jpg" muted playsinline controls preload="none"></video>
    <figcaption><b>Image.</b> Pick a picture and the outline of its biggest shape is traced. With Fill inside, rows fill it back and forth too.</figcaption>
  </figure>
  <figure class="video-tab" data-label="3 · Sketch">
    <video src="/assets/video/stitch/sketch-mode-hd.mp4" poster="/assets/video/stitch/sketch-mode-hd.jpg" muted playsinline controls preload="none"></video>
    <figcaption><b>Sketch.</b> Draw on the fabric view with the mouse, or replay a saved sketch file. The poppy is a replayed sketch, stitched in a thicker yarn.</figcaption>
  </figure>
  <figure class="video-tab" data-label="4 · Traced drawing">
    <video src="/assets/video/stitch/drawing-mode-hd.mp4" poster="/assets/video/stitch/drawing-mode-hd.jpg" muted playsinline controls preload="none"></video>
    <figcaption><b>Traced drawing.</b> Draw one line on the fabric with a Sharpie. The scene camera finds it, shows the skeleton for approval, and the robot stitches right over it. The tracer looks for dark marks across the whole fabric, so we covered the finished designs with paper first.</figcaption>
  </figure>
</div>

## Planned vs. Stitched

<figure style="max-width: 720px; margin: 0 auto">
<div class="demo-media slideshow" style="aspect-ratio: 4 / 3; background: #1b1b1f" data-interval="3000">
  <a class="slide slide--contain is-active" href="/assets/img/projects/stitch/rviz-patterns.png" data-label="Planned in RViz"><img src="/assets/img/projects/stitch/rviz-patterns.png" alt="RViz view of the four planned patterns, with an arrow for every stitch pointing along the needle heading"></a>
  <a class="slide" href="/assets/img/projects/stitch/fabric-photo.jpg" data-label="Stitched"><img src="/assets/img/projects/stitch/fabric-photo.jpg" alt="The finished fabric with the star, poppy, labradoodle, and cloud"></a>
</div>
<figcaption>The plan in RViz (each arrow is one stitch, pointing the way the needle faces) and the finished fabric. Hover to pause.</figcaption>
</figure>

## My Part: pattern_node

Every pattern goes through `pattern_node`. The GUI loads a shape, mouse sketch, or picture through `select_pattern`, a Sharpie drawing comes from Phillip's `get_skeleton` service, and Simon's `fabric_bound` says where the fabric is. Out comes one list of stitches, each with an (x, y) and a heading, latched so `stitch_node` gets it even if it starts later. If a new pattern can't be built (it leaves the fabric, or a drawing has more than one stroke), nothing changes and the GUI shows why.

<figure>
  <a href="/assets/img/projects/stitch/pattern-flow-v2.svg"><img src="/assets/img/projects/stitch/pattern-flow-v2.svg" alt="Block diagram of pattern_node. It serves select_pattern to the GUI, calls and awaits get_skeleton from edge_extraction, subscribes to fabric_bound from platform_node, and publishes pattern to stitch_node and the GUI and pattern_marker to RViz"></a>
  <figcaption>How pattern_node talks to the rest of the system: the service it provides, the service it calls (and waits on), what it subscribes to, and what it publishes. Green is mine.</figcaption>
</figure>

Each source arrives messy in a different way, and the pattern library (`pattern.py`) cleans it up into stitches the robot can follow.

- **Corners stay sharp:** stitches are spread evenly between corners, with a stitch placed exactly on any turn over 30°, so a star keeps its points instead of rounding off
- **Loops close cleanly:** closed shapes finish by re-entering the first hole without punching it twice
- **Camera drawings:** the skeleton arrives as an unordered cloud of pixels. I order them with a nearest-neighbor walk, drop stray specks, and straighten pixel staircases with Ramer–Douglas–Peucker before resampling
- **Filled pictures:** fill rows go back and forth like a lawnmower, split into regions so the path doesn't zigzag across gaps. When the next row can't be reached in a straight line (a dog's legs, the poppy's center), the path follows the shortest route through the shape with Dijkstra instead of crossing bare fabric
- **Fabric check:** a pattern that puts any stitch within 5 mm of the fabric edge is rejected with how far over it is, before the robot moves
- **Tests:** `pattern.py` and `pattern_node` have 71 unit tests between them

As System Integrator, I also brought Phillip's vision branch into the main system (turning skeleton pixels into meters on the fabric), rotated patterns by the platform's yaw, and added the GUI's mouse-sketch, image, and sketch-replay modes.

## How the Pieces Fit

**Fabric height (Oliver).** Between stitches the needle slides just 2 mm above the fabric, then punches 34 mm deep, so it has to know exactly where the fabric is. `stitch_node` probes four points using the UR7e's force-torque sensor and `tool_contact_controller`, which stops the move the moment the needle touches. Stretched fabric isn't perfectly flat (the probes spread 3.7 mm on demo day), and the highest contact wins. Set any lower, and the needle would drag through the high spots while sliding. A low spot just gets a punch a few millimeters shallower, which the 34 mm depth easily covers. Oliver also set up motion planning with the needle tip as the tool and unwinds the last wrist joint before it hits its limit mid-pattern.

**Calibration and the fabric bound (Simon).** `platform_node` builds a `platform` frame between the two AprilTags and publishes `fabric_bound`, the fabric's square in that frame. That one box is what my fabric check tests against, what the GUI draws, and what the vision node uses to turn pixels into meters. Since patterns live in the platform frame, the tensioner can move anywhere the arm reaches, and after re-running setup the design still lands in the same spot on the fabric. Simon also set up the UR7e workspace, recalibrates the scene camera in one call from a Kabsch fit on AprilTag corners seen by both cameras (0.8 mm mean residual on demo day), and plans the needle turn the long way around when the short way would hit a wrist limit.

**Drawing vision (Phillip).** `edge_extraction` pulls a Sharpie line off textured fabric with background normalization, adaptive thresholding, and cleanup, then thins it to a 1-pixel skeleton and asks the operator to approve it. Once approved, `get_skeleton` hands `pattern_node` every skeleton pixel as a point in meters, in no particular order, and putting them back in order is step 1 in my pipeline. Phillip also built the fabric tensioner that keeps the fabric taut in the hoop.

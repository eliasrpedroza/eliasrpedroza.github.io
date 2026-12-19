---
title: Robotic Punch Needle Embroidery
context: Final Project · Embedded Systems in Robotics, Northwestern
org: "Northwestern"
summary: A UR7e arm that does punch needle embroidery on its own. It finds the hoop with AprilTags, feels for the fabric with its force-torque sensor, and stitches a built-in shape, a picture, a mouse sketch, or a Sharpie line it traces with a camera.
order: 1
wide: true
compact_top: true
thumb: /assets/img/projects/stitch/thumb-19.jpg
preview: /assets/video/previews/stitch.mp4   # plays on the home-page card while hovered
role: "System Integrator: the pattern pipeline (pattern.py + pattern_node), tying vision, GUI, and stitching into one flow, and the GUI's sketch and image modes"
timeline: Nov – Dec 2026
team: ["Oliver Sterling-Angus", "Shengyang (Simon) Wang", "Phillip Crumm"]
team_links:
  "Oliver Sterling-Angus": https://www.linkedin.com/in/oliver-sterling-angus-76469b236/
  "Shengyang (Simon) Wang": https://www.linkedin.com/in/shengyang-wang-98b009255/
  "Phillip Crumm": https://www.linkedin.com/in/phillip-crumm/
team_note: "Oliver: stitching + height probing · Simon: calibration + AprilTag tracking · Phillip: drawing vision + fabric tensioner"
tags: [ROS 2, MoveIt, OpenCV, Python, UR7e]
repo: https://github.com/eliasrpedroza/punch-needle-embroidery
results:
  - "**Four ways to make a pattern:** a shape, a picture, a mouse sketch, or a Sharpie line traced by a camera, all turned into the same list of stitches"
  - "**Finds the fabric on its own:** AprilTags locate the hoop, and the force-torque sensor stops the needle the moment it touches the fabric"
  - "**Move the hoop, keep the design:** patterns live in the hoop's own frame, so after moving the tensioner and re-running setup, a design lands in the same spot"
  - "**One continuous thread:** the needle can't jump without cutting the thread, so even filled designs are one path that never leaves the fabric"
---

<div class="split" markdown="1">
<div markdown="1">

## Why Embroidery?

Picture it: broke grad students, the holidays coming up, and access to a UR7e. Why not build a robot that makes the gifts?

Punch needle embroidery pushes a hollow needle through fabric, and every punch leaves a loop of thread on the back. It turns out to be a great fit for a robot arm, since there's no knot to tie and no needle to pull through. The arm just has to punch, lift, turn the needle to face its next stitch, and punch again a few millimeters over. We presented the finished system to Northwestern's Center for Robotics and Biosystems.

</div>
<div>
<figure>
<div class="demo-media slideshow" style="aspect-ratio: 3 / 2" data-interval="3500">
  <a class="slide is-active" href="/assets/img/projects/stitch/rig-hd.jpg" data-label="The setup"><img src="/assets/img/projects/stitch/rig-hd.jpg" alt="The UR7e beside the purple fabric tensioner, with a table full of embroidery thread"></a>
  <a class="slide" href="/assets/img/projects/stitch/tensioner-hd.jpg" data-label="Phillip's fabric tensioner"><img src="/assets/img/projects/stitch/tensioner-hd.jpg" alt="The hoop held in the purple fabric tensioner, with an AprilTag on each side"></a>
  <a class="slide" href="/assets/img/projects/stitch/poppy-hd.jpg" data-label="The poppy, up close"><img src="/assets/img/projects/stitch/poppy-hd.jpg" alt="Close-up of the stitched poppy, a yellow outline filled with orange rows"></a>
  <a class="slide" href="/assets/img/projects/stitch/underside-hd.jpg" data-label="The back: a loop per punch"><img src="/assets/img/projects/stitch/underside-hd.jpg" alt="The back of the fabric, where every punch left a loop of thread"></a>
</div>
</figure>
</div>
</div>

## Four Ways to Make a Pattern

Each clip is a full run, from loading the pattern in the GUI to the finished design. Use ⤢ to watch full screen and read the GUI.

<div class="demo-grid">
  <div class="demo">
    <video class="demo-media" style="aspect-ratio: 16 / 9" src="/assets/video/stitch/shape-mode-hd.mp4" poster="/assets/video/stitch/shape-mode-hd.jpg" muted loop playsinline controls preload="metadata" data-autoplay></video>
    <div class="demo-text"><h3>1 · Shape</h3><p>A line, circle, square, star, heart, or the Northwestern N, sized, rotated, and placed in the GUI. The preview turns red if a stitch would leave the fabric.</p></div>
  </div>
  <div class="demo">
    <video class="demo-media" style="aspect-ratio: 16 / 9" src="/assets/video/stitch/image-mode-hd.mp4" poster="/assets/video/stitch/image-mode-hd.jpg" muted loop playsinline controls preload="metadata" data-autoplay></video>
    <div class="demo-text"><h3>2 · Image</h3><p>Pick a picture and the outline of its biggest shape is traced. With <b>Fill inside</b>, rows fill it back and forth too.</p></div>
  </div>
  <div class="demo">
    <video class="demo-media" style="aspect-ratio: 16 / 9" src="/assets/video/stitch/sketch-mode-hd.mp4" poster="/assets/video/stitch/sketch-mode-hd.jpg" muted loop playsinline controls preload="metadata" data-autoplay></video>
    <div class="demo-text"><h3>3 · Sketch</h3><p>Draw on the fabric view with the mouse, or replay a saved sketch file. The poppy is a replayed sketch, in a thicker yarn.</p></div>
  </div>
  <div class="demo">
    <video class="demo-media" style="aspect-ratio: 16 / 9" src="/assets/video/stitch/drawing-mode-hd.mp4" poster="/assets/video/stitch/drawing-mode-hd.jpg" muted loop playsinline controls preload="metadata" data-autoplay></video>
    <div class="demo-text"><h3>4 · Traced drawing</h3><p>Draw one line with a Sharpie. The camera finds it, shows the skeleton for approval, and the robot stitches over it. We covered the finished designs with paper so the tracer only saw the new line.</p></div>
  </div>
</div>

<div class="split" markdown="1">
<div markdown="1">

## How It Works

1. **Find the hoop.** A scene camera tracks two AprilTags on the tensioner and broadcasts a `platform` frame, so the hoop can sit anywhere the arm can reach
2. **Feel the fabric.** The needle moves down at four points and stops on contact to measure the fabric height (right, at 2×)
3. **Make a pattern.** The GUI loads a pattern, and `pattern_node` turns it into ordered stitches, each pointing the needle along its direction of travel
4. **Stitch.** `stitch_node` places the pattern on the fabric and runs each stitch: lift, turn, slide, and punch

</div>
<div>
<figure>
<video class="demo-media" style="aspect-ratio: 16 / 9" src="/assets/video/stitch/calibration-hd.mp4" poster="/assets/video/stitch/calibration-hd.jpg" muted loop playsinline controls preload="metadata" data-autoplay></video>
<figcaption>Height calibration. The force plot spikes at each contact.</figcaption>
</figure>
</div>
</div>

<div class="split split--narrow-media" markdown="1">
<div markdown="1">

## My Part: pattern_node

Every pattern goes through `pattern_node`. The GUI loads a shape, mouse sketch, or picture through `select_pattern`, a Sharpie drawing comes from Phillip's `get_skeleton` service, and Simon's `fabric_bound` says where the fabric is. Out comes one list of stitches, each with an (x, y) and a heading, latched so `stitch_node` gets it even if it starts later.

If a new pattern can't be built (it leaves the fabric, or a drawing has more than one stroke), nothing changes and the GUI shows why.

</div>
<div>
<figure>
<div class="demo-media slideshow" style="aspect-ratio: 900 / 959" data-interval="3000">
  <a class="slide is-active" href="/assets/img/projects/stitch/rviz-panels.png" data-label="Planned in RViz"><img src="/assets/img/projects/stitch/rviz-panels.png" alt="RViz view of the four planned patterns, with an arrow for every stitch pointing along the needle heading"></a>
  <a class="slide" href="/assets/img/projects/stitch/fabric-photo-13.jpg" data-label="Stitched"><img src="/assets/img/projects/stitch/fabric-photo-13.jpg" alt="The finished fabric with the poppy, star, cloud, and labradoodle"></a>
</div>
<figcaption>Planned in RViz on the 160 mm fabric (one arrow per stitch, pointing along the needle heading) vs. stitched</figcaption>
</figure>
</div>
</div>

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

<div class="demo-grid demo-grid--3">
  <div class="demo"><div class="demo-text">
    <h3>Fabric height · Oliver</h3>
    <p>Between stitches the needle slides just 2 mm above the fabric, then punches 34 mm deep, so it has to know exactly where the fabric is. <code>stitch_node</code> probes four points with the UR7e's force-torque sensor and <code>tool_contact_controller</code>, which stops the move on contact.</p>
    <p>Stretched fabric isn't flat (the probes spread 3.7 mm on demo day), so the highest contact wins. Any lower and the needle would drag through the high spots, while a low spot just gets a slightly shallower punch. Oliver also planned motion with the needle tip as the tool and unwinds the wrist before it hits its limit.</p>
  </div></div>
  <div class="demo"><div class="demo-text">
    <h3>Calibration · Simon</h3>
    <p><code>platform_node</code> builds a <code>platform</code> frame between the two AprilTags and publishes <code>fabric_bound</code>, the fabric's square in that frame. That one box is what my fabric check tests against, what the GUI draws, and what the vision node uses to turn pixels into meters.</p>
    <p>Since patterns live in the platform frame, the tensioner can move anywhere the arm reaches. Simon also set up the UR7e workspace, recalibrates the scene camera from a Kabsch fit on AprilTag corners (0.8 mm mean residual on demo day), and turns the needle the long way around near a wrist limit.</p>
  </div></div>
  <div class="demo"><div class="demo-text">
    <h3>Drawing vision · Phillip</h3>
    <p><code>edge_extraction</code> pulls a Sharpie line off textured fabric with background normalization, adaptive thresholding, and cleanup, thins it to a 1-pixel skeleton, and asks the operator to approve it.</p>
    <p>Once approved, <code>get_skeleton</code> hands <code>pattern_node</code> every skeleton pixel as a point in meters, in no particular order, and putting them back in order is step 1 in my pipeline. Phillip also built the fabric tensioner that keeps the fabric taut in the hoop.</p>
  </div></div>
</div>

## Punch Needling Tips from a Non-Crafty Engineer

<div class="split split--narrow-media-left" markdown="1">
<div>
<figure>
<a href="/assets/img/projects/stitch/northwestern-n.jpg"><img class="demo-media" style="aspect-ratio: 800 / 1000" src="/assets/img/projects/stitch/northwestern-n.jpg" alt="A pink Northwestern N stitched by the robot in a wooden embroidery hoop, with fill rows packed close together"></a>
<figcaption>The built-in Northwestern N, with fill rows 1.5 mm apart</figcaption>
</figure>
</div>
<div markdown="1">
I'm not very crafty or artsy (I wish I were), so I learned punch needling right alongside the robot. If you want to try it yourself, here's what I picked up.

- **Pull the fabric drum-tight.** Tight fabric lets the needle pierce cleanly, and friction from the weave is the only thing holding each loop in place. That's what Phillip's tensioner is for
- **Punch to the same depth every time.** Consistent depth gives consistent loops. It's why the robot measures the fabric height before it starts
- **Keep stitches evenly spaced.** Even spacing keeps the tension between stitches even, so the robot resamples every pattern to a fixed stitch length
- **Leave the loose thread loose.** The stitches behind you are only held by friction, so a tug on the thread can pull them right back out. That's also why the robot never makes long jumps between stitches
- **Point the open side of the needle toward your next stitch.** It's why every stitch in the pattern carries a heading, and why the robot turns the needle before each slide
- **Thicker yarn holds better, and tighter spacing looks fuller.** Thicker yarn grips the weave with more friction, so its loops stay put. Stitches packed closer together make a fuller, plusher shape, like the built-in Northwestern N (left), whose fill rows are 1.5 mm apart. Our filled picture and sketch used 3 mm, and I wish we'd had time to tighten them. It's one number to change: `stitch_length` in `config/stitching.yaml` sets the spacing along a line, and `FILL_SPACING` in `gui.py` sets the spacing between fill rows (it follows the stitch length by default)

</div>
</div>

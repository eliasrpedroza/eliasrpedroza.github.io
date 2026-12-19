---
title: Tumbling Jack Simulation
context: Final Project · Lagrangian Dynamics (ME 314), Northwestern
org: "Northwestern"
summary: A Python simulation of a jack bouncing around inside a box that is being shaken and spun, built up from the equations of motion.
order: 8
thumb: /assets/img/projects/jack/thumb-grid.jpg
preview: /assets/video/previews/jack.mp4   # plays on the home-page card while hovered
hero_video: /assets/video/jack/sim.mp4
hero_poster: /assets/video/jack/sim.jpg
hero_portrait: true
hero_side: true
hero_caption: "The full 10-second simulation. The box (blue) shakes and spins counterclockwise, and the jack (green) bounces off all four walls."
timeline: Dec 2026
tags: [Python, SymPy, NumPy, Matplotlib]
results:
  - "**Equations of motion from scratch:** a Lagrangian for the box and the jack, solved symbolically with SymPy"
  - "**Every wall hit modeled:** 16 contact checks, one for each wall and tip, with a bounce computed at each hit"
  - "**44 bounces in 10 s:** the jack hits all four walls as the box shakes and turns"
---

This was the class's default final project: a jack (four point masses on two crossed sticks) inside a square box that gets shaken and spun. The setup is shared, but the derivation and the code are mine.

<div class="split split--narrow-media" markdown="1">
<div markdown="1">

## How It Works

- **Energy:** each body has a frame at its center of mass. Their velocities and inertia give the kinetic energy, gravity gives the potential energy, and L = KE − V
- **Motion:** SymPy solves the Euler-Lagrange equations for the six accelerations, and RK4 steps them forward in time
- **Shaking:** two forces and a torque make the box follow a small, quick shake while turning at 2 rad/s, loosely enough that the jack's hits visibly push it around
- **Bounces:** when a tip would cross a wall, that step is redone in smaller pieces, and the impact update laws give the velocities right after the hit. Energy is the same before and after, so every bounce is elastic

</div>
<div>
<figure>
<a href="/assets/img/projects/jack/frames.png"><img class="demo-media demo-media--plot" style="aspect-ratio: 1000 / 1108" src="/assets/img/projects/jack/frames.png" alt="Hand-drawn sketch of the box, the jack, and every frame used in the code"></a>
<figcaption>My sketch of the parameters and every frame in the code</figcaption>
</figure>
</div>
</div>

*The animation's styling (colors and layout) was AI-assisted and is cited in my report.*

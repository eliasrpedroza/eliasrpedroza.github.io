---
title: Learning to Sort
context: Final Project · Machine Learning (EE 375/475), Northwestern
summary: A camera, a small robot arm, and a classifier I trained from scratch. A RealSense camera spots 3D-printed parts on a mat, my own softmax regression names each shape, and a PincherX 100 drops it in the right bin. Every model was tested on lighting it never trained on.
order: 2
wide: true
compact_top: true
thumb: /assets/img/projects/sort/thumb.jpg
preview: /assets/video/previews/sort.mp4   # plays on the home-page card while hovered
role: "Solo project: dataset, segmentation, features, softmax regression with my own gradient descent, the experiments, camera-to-arm calibration, and the sorting robot"
timeline: Oct – Dec 2026
tags: [Machine Learning, NumPy, OpenCV, Python, RealSense]
repo: https://github.com/eliasrpedroza/learning_to_sort
results:
  - "**93.1% on lighting it never saw:** the best of four models, scored with leave-one-lighting-out cross-validation on 432 crops (chance is 25%)"
  - "**Learning written from scratch:** softmax regression and gradient descent in NumPy, matching a numerical gradient check to 2e-11 and scikit-learn's accuracy"
  - "**Sorted 9 of 13 parts in one continuous run:** 1 went in the wrong bin, and 3 were still outside the arm's reach when the run ended"
  - "**Pixel to gripper in 3.3 mm:** mean error of the camera-to-arm calibration over 12 points (5.5 mm max)"
---

<div class="split" markdown="1">
<div markdown="1">

## The Question

Sorting parts sounds like a robotics problem, but the hard part is the classifier. Will a small model trained on a few hundred photos still work when the lights change? That's what the robot faces every time the room gets darker or someone turns on a lamp.

So every model here is trained on three lighting conditions and tested on a fourth it has never seen. The robot is the payoff: photo, segment, classify, pick the most confident part it can reach, and drop it in its shape's bin.

</div>
<div>
<figure>
<video class="demo-media" style="aspect-ratio: 16 / 9" src="/assets/video/sort/demo.mp4" poster="/assets/video/sort/demo.jpg" muted loop playsinline controls preload="metadata" data-autoplay></video>
<figcaption>One continuous run, sped up 2–16× (shown top right). Top left is what the classifier sees.</figcaption>
</figure>
</div>
</div>

<div class="split split--narrow-media" markdown="1">
<div markdown="1">

## The Data

Four shapes, all white PLA so color can't give the answer away: squares, cylinders, hexagonal prisms, and triangular prisms, each sized for the gripper.

**Segmentation.** I first tried depth, since a part sits higher than the mat. At this distance, though, depth noise made blobs bigger than a part on an *empty* mat, and it kept missing the triangles. I switched to brightness against an empty-mat reference: a pixel counts as a part if it's at least 40 gray levels brighter than the median of 30 empty frames. Morphological open and close clean it up, and blobs under 300 px are dropped. Shadows are darker than the mat, so they never count.

**Collection.** 4 lighting sessions × 4 shapes × 27 crops (9 photos of 3 parts, moved and rotated between photos) = **432 crops**, each checked by eye on review sheets.

</div>
<div>
<figure>
<a href="/assets/img/projects/sort/crop-overview.jpg"><img class="demo-media" style="aspect-ratio: 1506 / 1600" src="/assets/img/projects/sort/crop-overview.jpg" alt="Grid of sample crops: four shapes in rows, four lighting sessions in columns"></a>
<figcaption>Sample crops: one shape per row, one lighting session per column</figcaption>
</figure>
</div>
</div>

## Two Ways to Describe a Part

- **8 hand-designed features,** all from the mask so lighting-sensitive color is never used: size and outline length corrected for distance, circularity, corner count (`approxPolyDP`), extent, aspect, solidity, and how well the part fills its enclosing circle
- **30 PCA features:** each mask resized to 64×64 and projected onto the top 30 components of the training masks (83% of their variance). Unlike my features, PCA has no idea what a shape is. It just finds where masks vary most

<figure>
  <a href="/assets/img/projects/sort/features.png"><img src="/assets/img/projects/sort/features.png" alt="Strip plots of the eight hand-designed features for each shape"></a>
  <figcaption>How the 8 features separate the shapes. Cylinders and hexagons overlap on most of them, which turns out to be the main source of mistakes.</figcaption>
</figure>

<div class="split split--narrow-media" markdown="1">
<div markdown="1">

## Softmax Regression, From Scratch

The class builds things from the ground up, so I wrote the learning myself in NumPy: softmax, the cross-entropy cost with an L2 penalty, its gradient, and full-batch gradient descent. A central-difference gradient check agrees with my analytic gradient to about **2e-11**, and scikit-learn's logistic regression gets the same accuracy on the same folds (used only as a check).

For a nonlinear version, I add every square and pairwise product of the features (8 → 44 columns for hand features, 30 → 495 for PCA) and train the same model. Standardization, the PCA basis, and the penalty λ all come from the training sessions only, with λ picked by an inner leave-one-session-out loop.

</div>
<div>
<figure>
<a href="/assets/img/projects/sort/cost-history-hand.png"><img class="demo-media demo-media--plot" style="aspect-ratio: 1119 / 808" src="/assets/img/projects/sort/cost-history-hand.png" alt="Gradient descent cost falling from about 1.1 to 0.37 over 2000 iterations"></a>
<figcaption>Gradient descent converging on the hand features</figcaption>
</figure>
</div>
</div>

## Results

<figure style="max-width: 760px; margin-left: auto; margin-right: auto">
  <a href="/assets/img/projects/sort/results-summary.png"><img src="/assets/img/projects/sort/results-summary.png" alt="Test accuracy by model: hand softmax 87.3%, hand poly2 90.3%, PCA softmax 81.2%, PCA poly2 93.1%"></a>
  <figcaption>Test accuracy on the held-out lighting. Dots are the 4 folds, bars are the mean ± 1 std, and the dashed line is chance.</figcaption>
</figure>

<div class="split split--narrow-media-left" markdown="1">
<div>
<figure>
<a href="/assets/img/projects/sort/confusion-grid.png"><img class="demo-media demo-media--plot" style="aspect-ratio: 1600 / 1564" src="/assets/img/projects/sort/confusion-grid.png" alt="Confusion matrices for the four models"></a>
<figcaption>Where each model gets confused</figcaption>
</figure>
</div>
<div markdown="1">

- **PCA only wins once the boundary can curve.** Linear softmax on PCA (81.2%) is worse than on my 8 features (87.3%). With the polynomial features the order flips, and PCA + poly2 comes out on top (93.1%)
- **How sure is "best"?** The gap to hand + poly2 (2.8 points) is smaller than the fold-to-fold spread, so I compared fold by fold: PCA + poly2 is ahead on all 4 lighting conditions
- **It overfits a little.** PCA + poly2 has 495 features for 324 training crops and hits 100% training accuracy. More data would likely help more than a stronger penalty
- **Cylinder vs. hexagon is the main confusion.** Polynomial features fix most of it: hex recall goes from 76% to 90% (hand) and 62% to 88% (PCA)
- **The flashlight session is hardest for every model** (73–84%). Strong side light leaves shaded faces below the brightness threshold, so the masks get notches. The errors are segmentation first, classification second ([every mistake of the best model](/assets/img/projects/sort/errors-best-model.jpg))

</div>
</div>

<div class="split" markdown="1">
<div markdown="1">

## The Robot

**Calibration.** The mat is flat, so a homography fit by least squares maps pixels to table positions. My first try recorded where I guided a limp arm (1.3 mm fit), but the commanded arm then landed 2–3 cm off, from sag under its own weight and a base that had shifted slightly. So I flipped it: the arm *commands itself* to 12 points, I slide a part under the gripper, and the camera records where it is. The map then goes straight from pixel to command, and the sag is absorbed: 3.3 mm mean error, 5.5 mm max.

**The demo run.** 9 of 13 parts landed in the right bin, 1 in the wrong bin, and 3 were still out of reach when the run ended. The wrong one is my favorite: a triangle knocked onto its side, a pose the model never trained on, called "hex" with only **55%** confidence. A 75% threshold would have turned that into a skip instead of a mistake.

**What's hard for the arm.** A parallel gripper needs two parallel faces, and a triangular prism has none. With no wrist rotation, the arm can't pick a better angle, so triangles sometimes took a few tries. Straight-down grasps only work 9–17 cm from the base, so `sort.py` skips anything outside that band.

</div>
<div>
<figure>
<div class="demo-media slideshow" style="aspect-ratio: 4 / 3" data-interval="3500">
  <a class="slide is-active" href="/assets/img/projects/sort/demo-frame.jpg" data-label="What the classifier sees"><img src="/assets/img/projects/sort/demo-frame.jpg" alt="Camera view of the mat with each part outlined and labeled with its predicted shape and confidence"></a>
  <a class="slide" href="/assets/img/projects/sort/setup-43.jpg" data-label="The setup"><img src="/assets/img/projects/sort/setup-43.jpg" alt="The PincherX 100 arm, the RealSense on a tripod, the green mat with white parts, and the bins"></a>
</div>
</figure>
</div>
</div>

## What I'd Do Next

- **Better masks:** combine depth and brightness, so harsh side light doesn't cut notches into parts
- **More variety:** more lighting sessions, and parts lying on their sides
- **Know when to ask:** a confidence threshold, so the robot skips and asks instead of guessing

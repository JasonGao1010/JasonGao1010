## SERVE

Can a LiDAR detector learn to spot unfamiliar road obstacles from normal driving scenes alone?

[![SERVE learns a bank of normal LiDAR returns and checks the retrieved matches against the surrounding scene.](https://raw.githubusercontent.com/JasonGao1010/SERVE/main/assets/method.png)](https://raw.githubusercontent.com/JasonGao1010/SERVE/main/assets/method.png)

[Repository](https://github.com/JasonGao1010/SERVE)　·　[Trace one prediction](https://github.com/JasonGao1010/JasonGao1010/blob/main/SERVE.md)　·　[Results and ablations](https://github.com/JasonGao1010/SERVE/blob/main/results.md)

## Stress-Transfer

A 1° yaw error shifts the box around the pedestrian. Does the same scene challenge other 3D detectors?

[![BEVFusion on nuScenes scene 0332. The blue and orange boxes show the same view before and after a one-degree camera yaw shift.](https://raw.githubusercontent.com/JasonGao1010/Stress-Transfer/main/assets/scene.png)](https://jasongao1010.github.io/transfer/)

[Repository](https://github.com/JasonGao1010/Stress-Transfer)　·　[Explore the experiment](https://jasongao1010.github.io/transfer/)　·　[Reproduce the comparison](https://github.com/JasonGao1010/Stress-Transfer/blob/main/results.md#when-more-overlap-catches-fewer-failures)

## Range-Verification

The blue point lies at a depth boundary. Can 33 neighboring LiDAR returns predict its range?

<p>
<a href="https://github.com/JasonGao1010/Range-Verification/blob/main/results.md#one-scan-two-held-out-returns">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JasonGao1010/Range-Verification/1c7118b1ec955fe84e2c41852d735970b9b11a63/figures/neighborhood-dark.png">
  <img src="https://raw.githubusercontent.com/JasonGao1010/Range-Verification/1c7118b1ec955fe84e2c41852d735970b9b11a63/figures/neighborhood.png" alt="A blue marker locates the withheld LiDAR return at the edge of a surface in STU sequence 206, frame 224.">
</picture>
</a>
</p>

[Repository](https://github.com/JasonGao1010/Range-Verification)　·　[Inspect the scan](https://github.com/JasonGao1010/Range-Verification/blob/main/results.md#one-scan-two-held-out-returns)　·　[Run the example](https://github.com/JasonGao1010/Range-Verification#cpu-example)

## Camera–LiDAR calibration

[**Calib-Trigger**](https://github.com/JasonGao1010/Calib-Trigger)　Use recent nuScenes observations to decide when to recalibrate.

[**Calib-Guard**](https://github.com/JasonGao1010/Calib-Guard)　Compare a proposed transform with the current one before updating.

## Tracking and signal processing

[**Drone-Track**](https://github.com/JasonGao1010/Drone-Track)　Track small drones and compare center distance with box overlap.

[**RHX-Control**](https://github.com/JasonGao1010/RHX-Control)　Track spectral power against individual baselines across 128 channels.

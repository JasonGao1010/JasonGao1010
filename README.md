[![Jinze Gao · 高金泽 — 3D Perception and Multimodal Learning at Huazhong University of Science and Technology](assets/street.png)](https://jasongao1010.github.io/)

[**Research website**](https://jasongao1010.github.io/)　·　[**Research notes**](https://github.com/JasonGao1010/JasonGao1010/blob/main/SERVE.md)　·　[**中文主页**](https://github.com/JasonGao1010/JasonGao1010/blob/main/README.zh-CN.md)　·　[Email](mailto:u202315082@hust.edu.cn)

I’m **Jinze Gao**, an undergraduate in Automation at **Huazhong University of Science and Technology** (Class of 2027). I work with Prof. Jie Ma on 3D perception for autonomous driving and robotics.

I started by aligning four fisheye cameras on a vehicle. That led me to ask how a small error in sensor geometry changes what a detector sees, and how we can catch those failures before deployment.

## Selected manuscripts

### [SERVE: Semantic Evidence from Return Verification for LiDAR Segmentation](https://github.com/JasonGao1010/JasonGao1010/blob/main/SERVE.md)

**Jinze Gao** and Jie Ma &ensp;·&ensp; Submitted to ICLR 2027

<a href="https://github.com/JasonGao1010/JasonGao1010/blob/main/SERVE.md"><img align="left" width="28%" src="assets/serve-query.png" alt="An STU obstacle labeled car by the segmentation network."></a>

A small obstacle lies in the road. The network calls it a **car**. Its LiDAR features retrieve four entries from a memory of normal scans. What gives it away?

I use the **identities of the retrieved references**. SERVE asks whether a model of the surrounding surfaces would predict those same matches. Swapping neighborhoods while keeping the matches fixed lets us test how much the detector relies on context.

[Read the method and ablation](https://github.com/JasonGao1010/JasonGao1010/blob/main/SERVE.md) · [See where it fails](https://github.com/JasonGao1010/JasonGao1010/blob/main/SERVE.md#where-the-two-signals-disagree)

<br clear="left">

### [When Does a Model-Mined Stress Set Transfer? A Utility- and Reference-Aware Audit in 3D Detection](https://github.com/JasonGao1010/stress-set-transfer)

**Jinze Gao** and Jie Ma &ensp;·&ensp; Submitted to AAAI 2027

<a href="https://github.com/JasonGao1010/stress-set-transfer#when-more-overlap-catches-fewer-failures"><img align="left" width="28%" src="assets/nu0332.png" alt="BEVFusion detections on nuScenes scene 0332 under a one-degree yaw shift."></a>

Which driving scenes should we replay after a detector update? Under a one-degree yaw error, DeepInteraction recovered **eight** of SparseFusion’s ten hardest scenes. BEVFusion recovered **seven**, yet exposed more missed detections.

I separated **scene overlap** from **failure coverage** and traced the difference to three scenes in each list. You can reproduce the reversal from the released records with Python’s standard library.

[Work through the example](https://github.com/JasonGao1010/stress-set-transfer#when-more-overlap-catches-fewer-failures) · [Code and data](https://github.com/JasonGao1010/stress-set-transfer) · [Reproduction guide](https://github.com/JasonGao1010/stress-set-transfer/blob/main/REPRODUCE.md)

<br clear="left">

## From calibration to tracking

- **[Surround-view calibration](https://jasongao1010.github.io/#calibration) · Dongfeng Motor × HUST** — I refined feature matches across four 200° fisheye cameras. Two stages of bundle adjustment reduced RMS reprojection error from **3.254 to 2.762 px** on vehicle data.
- **[Online calibration for BEV lane detection](https://jasongao1010.github.io/#lane)** — My policy blocked **23 of 24 harmful updates** and accepted 77 of 300 candidate updates in OpenLane trials with PersFormer.
- **[Small drone tracking](https://jasongao1010.github.io/#tracking)** — I combined tiled YOLOv8n detection, motion prediction and local searches to recover tracks after missed detections.

## Engineering experience

**Lingang Laboratory** &ensp;·&ensp; Apr–Jun 2026<br>
I helped develop a 128-channel Intan RHX signal pipeline. We verified data parsing, channel mapping and control transitions with simulations, device trials and 59 automated tests.

**PhiGent Robotics** &ensp;·&ensp; Jul–Aug 2025<br>
I wrote C++ unit tests for automated parking, from Hybrid A* path search to model predictive control. Test scope grew from about 5,000 to 25,000 executable lines.

[Research interests](https://jasongao1010.github.io/#direction) &ensp;·&ensp; [Education & experience](https://jasongao1010.github.io/#background) &ensp;·&ensp; [u202315082@hust.edu.cn](mailto:u202315082@hust.edu.cn)

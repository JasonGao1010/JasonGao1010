[![Jinze Gao · 高金泽 — 3D Perception and Multimodal Learning at Huazhong University of Science and Technology](assets/street.png)](https://jasongao1010.github.io/)

[**Research website**](https://jasongao1010.github.io/)　·　[**Interactive experiment**](https://jasongao1010.github.io/transfer/)　·　[**中文主页**](https://github.com/JasonGao1010/JasonGao1010/blob/main/README.zh-CN.md)　·　[Email](mailto:u202315082@hust.edu.cn)

I’m **Jinze Gao**, an undergraduate in Automation at **Huazhong University of Science and Technology** (Class of 2027). I work with Prof. Jie Ma on 3D perception for autonomous driving and robotics.

I started by aligning four fisheye cameras on a vehicle. That led me to ask how a small error in sensor geometry changes what a detector sees, and how we can catch those failures before deployment.

## First-author research

### [SERVE · Detecting unfamiliar obstacles with LiDAR](https://jasongao1010.github.io/#serve)

**Jinze Gao** and Jie Ma &ensp;·&ensp; Submitted to ICLR 2027

How can a vehicle flag an obstacle it has never seen? I built a memory bank from normal LiDAR scans. SERVE checks each point’s match against local geometry and semantic context at multiple scales.

On the **Spotting the Unexpected** hidden test set, SERVE gained **8.78 percentage points** in average precision over LIDO and reduced the false positive rate by **75.6%** at the same 95% recall.

[![STU hidden test. Average precision rose from 14.99% to 23.77%. False positive rate at 95% recall fell from 34.29% to 8.37%.](assets/stu.svg)](https://jasongao1010.github.io/#serve)

### [Can one 3D detector’s hardest scenes test another?](https://github.com/JasonGao1010/stress-set-transfer)

**Jinze Gao** and Jie Ma &ensp;·&ensp; Submitted to AAAI 2027

I tested **BEVFusion, SparseFusion and DeepInteraction** under 12 camera–LiDAR calibration shifts on nuScenes. When choosing by scene overlap at a 20% testing budget, missing scenes in the candidate sets accounted for **87.6–96.3%** of the mean gap to the best target-specific selection.

[![Efficiency when BEVFusion selects ten scenes to test SparseFusion. Opposite 10 cm shifts on the Z axis yield 57.4% and 85.4% of the best possible coverage.](assets/shifts.svg)](https://jasongao1010.github.io/transfer/)

Here, efficiency measures how many lost detections the reused scenes capture compared with the best ten scenes for SparseFusion. [**Try all 216 comparisons →**](https://jasongao1010.github.io/transfer/) &ensp; [Code & data](https://github.com/JasonGao1010/stress-set-transfer) &ensp; [Reproduce](https://github.com/JasonGao1010/stress-set-transfer/blob/main/REPRODUCE.md)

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

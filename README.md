## [Range-Verification](https://github.com/JasonGao1010/Range-Verification)

Can a LiDAR model predict the distance to the blue point from neighboring rays? The model hides the target cell, predicts a range distribution for each object class, then checks the measured return against those predictions.

[![A LiDAR scan of a street. The blue marker locates the return withheld from the predictor.](https://raw.githubusercontent.com/JasonGao1010/Range-Verification/main/figures/neighborhood.png)](https://github.com/JasonGao1010/Range-Verification/blob/main/results.md#one-scan-two-held-out-returns)

[Inspect the scan](https://github.com/JasonGao1010/Range-Verification/blob/main/results.md#one-scan-two-held-out-returns)　·　[Run the example](https://github.com/JasonGao1010/Range-Verification#cpu-example)　·　[Model](https://github.com/JasonGao1010/Range-Verification/blob/main/src/normal.py)

## [Stress-Transfer](https://github.com/JasonGao1010/Stress-Transfer)

Can one 3D detector’s hardest scenes expose another detector’s failures? In a ten-scene replay, the list with less overlap caught more missed detections. Explore how the answer changes across detectors, calibration shifts and test budgets.

[![BEVFusion on nuScenes scene 0332. Compare the pedestrian’s blue box on the left with its orange box after a one-degree yaw shift on the right.](https://raw.githubusercontent.com/JasonGao1010/Stress-Transfer/main/assets/scene.png)](https://jasongao1010.github.io/transfer/)

[Explore the experiment](https://jasongao1010.github.io/transfer/)　·　[Reproduce the result](https://github.com/JasonGao1010/Stress-Transfer/blob/main/results.md#when-more-overlap-catches-fewer-failures)　·　[Analysis](https://github.com/JasonGao1010/Stress-Transfer/tree/main/analysis)

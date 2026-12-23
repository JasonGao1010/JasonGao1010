# Profile graphics

[Street illustration source](https://github.com/JasonGao1010/JasonGao1010.github.io/blob/main/assets/source/street.html) draws the synthetic point cloud. Use the `?banner` view at 2× scale for the profile.

- [STU comparison](../stu.svg) shows hidden-test AP and false positive rate at 95% recall on a common 0–40% scale.
- [Transfer example](../shifts.svg) shows raw efficiency from the [development data](https://github.com/JasonGao1010/stress-set-transfer/blob/main/results/development.json). Select lost clean detections, the 20% fraction, BEVFusion as source and SparseFusion as target. Each bar is the reused loss divided by the optimal target loss at the same budget, on a 0–100% scale.

## Previous banner

`research.svg` is the editable banner, with Times New Roman lettering.
The published SVG uses vector outlines; the PNG is exported at twice the source
resolution (2560 × 720).

The [figure renderer](https://github.com/JasonGao1010/JasonGao1010.github.io/blob/main/scripts/render_figures.py)
exports both formats using Times New Roman and Chromium. From this repository:

```sh
python /path/to/render_figures.py assets/source/research.svg assets/research.svg --png assets/research.png
```

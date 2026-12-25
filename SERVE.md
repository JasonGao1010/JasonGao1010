# When a road obstacle looks like a car

**SERVE: Semantic Evidence from Return Verification for LiDAR Segmentation**<br>
**Jinze Gao** and Jie Ma

[Source code](https://github.com/JasonGao1010/SERVE) · [Method figure](https://github.com/JasonGao1010/SERVE/blob/main/assets/method.png) · [Research overview](https://jasongao1010.github.io/#serve) · [Profile](https://github.com/JasonGao1010)

<p align="center"><img src="assets/serve-query.png" width="440" alt="A point on an obstacle in a traffic lane is classified as car. The camera and LiDAR views mark the same return."></p>

*Spotting the Unexpected (STU), sequence 125, frame 16. Both rings mark the same return. The camera image gives the reader context. SERVE operates on LiDAR alone.*

The segmentation network assigns the marked return to **car**. That answer makes sense within its vocabulary of known classes. But it leaves a second question open: **would a normal point in these surroundings retrieve the same examples?**

## What the nearest distance leaves out

Imagine two points with equally close matches in a memory of normal scans. One retrieves references typical of a road surface. The other retrieves references that usually occur around vehicles. A distance threshold treats the two matches alike. Their identities let us ask which match fits the surrounding scene.

I use a frozen LitePT encoder to retrieve four distinct memory entries for each query. Call this fixed set $J_i$. On normal scans, the identities of the retrieved entries become training targets for a second predictor. Its inputs include the point’s range and the semantics and occupancy of neighboring cells at **0.75 m** and **2.25 m**. The center cell is excluded from those neighborhood averages.

The verifier compares how much probability each distribution assigns to the same four entries.

$$
c_i = \log \frac{\sum_{j\in J_i}p(j\mid B_i)}{\sum_{j\in J_i}p(j\mid h_i,r_i)} .
$$

Here $B_i$ denotes the range band, $h_i$ the neighborhood descriptor and $r_i$ the measured range. A positive value means the neighborhood model gives the retrieved entries less support than the range prior does. If both neighborhoods are empty, the model falls back to the prior and $c_i=0$.

For the return pictured above, the four entries receive **1.28%** of the probability under the range prior and **0.0316%** with the observed neighborhood. The calibrated discrepancy contributes to the anomaly score alongside distance, feature prediction error, local shape, appearance and geometry. The final score crosses the threshold while the semantic prediction stays **car**.

## Does the neighborhood actually matter?

I held the query features, reference identities and checkpoint fixed. Within a scan, I swapped neighborhood descriptors between points matched on predicted class and range band. This changes what the verifier knows about the surroundings while preserving what the query retrieved.

In one example selected because the decision changed, the score fell from **3.926 to 2.926** across a fixed cutoff of **3.386**. Across the full STU validation set, the complete detector’s pointwise AP fell from **50.51% to 43.99%** under the matched swap. The intervention tests sensitivity to the descriptor. Physically moving an object would also change its returns and encoder features.

## Where the two signals disagree

![Two STU point clouds with a normal sidewalk return on the left and a road obstacle on the right. The lower row magnifies each query.](assets/serve-cases.png)

A feature predictor can make a large error at a perfectly ordinary road boundary. On the left, the retrieved identities still make sense for the sidewalk. On the right, the feature residual misses an obstacle whose retrieved identities are unusual in context. These two cases explain why I compared the readouts separately.

![Two obstacles missed by a distance-based detector. The full detector recovers one and misses the other.](assets/serve-miss.png)

The distance-based detector missed both boxed obstacles. The complete detector recovered the left one. On the right, every return stayed below threshold. A question I want to pursue is whether earlier scans can supply context when a single frame contains too little evidence.

### Evaluation

On the STU hidden test set, training on normal LiDAR examples yielded **23.77% AP** and **8.37% FPR at 95% recall**. LIDO obtained 14.99% and 34.29%, respectively. The hidden-test result was recorded separately from the manuscript.

*Figures and method adapted from our SERVE manuscript, Figs. 1, 4 and 5, Table 4 and the neighborhood swap analysis. Sensor data from Spotting the Unexpected (Nekrasov et al., 2025).*

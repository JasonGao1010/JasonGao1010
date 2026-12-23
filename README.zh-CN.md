[![高金泽 · 华中科技大学 · 三维感知与多模态学习](assets/street.png)](https://jasongao1010.github.io/)

[**个人网站**](https://jasongao1010.github.io/)　·　[**交互实验**](https://jasongao1010.github.io/transfer/)　·　[**English**](https://github.com/JasonGao1010)　·　[邮箱](mailto:u202315082@hust.edu.cn)

我是**高金泽**，华中科技大学人工智能与自动化学院自动化专业（卓越工程师计划）2027 届本科生，在马杰老师指导下开展自动驾驶与机器人三维感知研究，目前在上海。

我最初在东风实车项目中做四路鱼眼相机的外参标定。后来，我开始关注标定误差对下游感知的影响。一次新的标定，真的能让车道检测更准吗？一个模型容易出错的场景，换一个模型还值得测吗？

## 第一作者研究

### [SERVE · 如何发现训练时没见过的道路障碍物？](https://jasongao1010.github.io/#serve)

**高金泽**、马杰　·　投稿 ICLR 2027

我用正常驾驶场景的激光雷达点云构建特征记忆库。面对新的点云，SERVE 结合多尺度语义上下文与局部几何，判断每个点与记忆库中已有特征的匹配是否可信，从而分割出未知障碍物。

在 **Spotting the Unexpected（STU）隐藏测试集**上，SERVE 的平均精度（AP）比 LIDO 高 **8.78 个百分点**。在同为 95% 召回率的条件下，误报率相对降低 **75.6%**。

[![STU 隐藏测试集上，AP 从 14.99% 升至 23.77%，95% 召回率下的误报率从 34.29% 降至 8.37%。](assets/stu.svg)](https://jasongao1010.github.io/#serve)

### [多模态 3D 目标检测 · 测试场景能否跨模型复用？](https://github.com/JasonGao1010/stress-set-transfer)

**高金泽**、马杰　·　投稿 AAAI 2027

如果预算只够重测 50 个场景中的 10 个，直接沿用旧模型最容易出错的 10 个场景，能发现新模型的多少问题？

我在 nuScenes 上模拟了 12 种相机与激光雷达外参偏差，对比 BEVFusion、SparseFusion 和 DeepInteraction。在 20% 的测试预算下，与目标模型自身最优选集相比，按场景重合度挑选复用集产生的平均测试效用差距中，**87.6%–96.3%** 来自候选场景覆盖不足。

[![用 BEVFusion 选出的 10 个场景测试 SparseFusion，Z 轴偏差分别为负、正 10 厘米时，测试效率为 57.4% 和 85.4%。](assets/shifts.svg)](https://jasongao1010.github.io/transfer/)

图中用 BEVFusion 选场景，测试 SparseFusion。测试效率是复用场景捕获的漏检数，除以直接为 SparseFusion 选择最优 10 个场景所能捕获的漏检数。

[**切换模型与标定偏差，查看全部 216 组结果 →**](https://jasongao1010.github.io/transfer/)　[代码与数据](https://github.com/JasonGao1010/stress-set-transfer)　[复现指南](https://github.com/JasonGao1010/stress-set-transfer/blob/main/REPRODUCE.md)

## 项目经历

- **[车载多相机与激光雷达外参标定](https://jasongao1010.github.io/#calibration) · 东风汽车 × 华中科技大学**　完成激光雷达与相机投影对齐，改进四路 200° 鱼眼相机的跨视图匹配。通过两阶段光束法平差，将实车数据的 RMS 重投影误差从 **3.254 px 降至 2.762 px**，降低 15.1%。
- **[BEV 车道感知的在线标定维护](https://jasongao1010.github.io/#lane) · 独立研究**　结合车道线几何、时序稳定性与修正不确定性决定是否更新外参。在 OpenLane 与 PersFormer 的 300 次验证中，策略接受 77 次更新，拦截了 **24 次有害更新中的 23 次**。
- **[无人机小目标检测与跟踪](https://jasongao1010.github.io/#tracking) · 独立项目**　基于 YOLOv8n 实现分辨率自适应切片检测，结合置信度加权关联、运动预测和局部重检测，找回短时漏检的目标。

## 工程实习

**临港实验室 · 脑机接口与闭环控制**　2026.04–2026.06<br>
参与开发基于 Intan RHX 的 128 通道神经信号处理软件，涉及 TCP 采集、Welch 功率谱估计和在线基线更新。通过仿真、设备通信与 59 项自动化测试，验证数据解析、通道映射和状态切换。

**鉴智机器人 · 自动泊车规划与控制**　2025.07–2025.08<br>
为量产泊车系统编写 C++ 单元测试，覆盖 Hybrid A*、Reeds–Shepp 曲线生成、轨迹优化及模型预测控制。使用 Parasoft CppTest 将测试范围从约 5,000 行扩展至 25,000 行可执行代码，所测模块行覆盖率接近 100%。

[研究方向](https://jasongao1010.github.io/#direction)　·　[教育背景](https://jasongao1010.github.io/#background)　·　[u202315082@hust.edu.cn](mailto:u202315082@hust.edu.cn)

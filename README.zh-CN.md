[![高金泽 · 华中科技大学 · 三维感知与多模态学习](assets/street.png)](https://jasongao1010.github.io/)

[**个人网站**](https://jasongao1010.github.io/)　·　[**研究笔记**](https://github.com/JasonGao1010/JasonGao1010/blob/main/SERVE.md)　·　[**English**](https://github.com/JasonGao1010)　·　[邮箱](mailto:u202315082@hust.edu.cn)

我是**高金泽**，华中科技大学人工智能与自动化学院自动化专业（卓越工程师计划）2027 届本科生，在马杰老师指导下开展自动驾驶与机器人三维感知研究，目前在上海。

我最初在东风实车项目中做四路鱼眼相机的外参标定。后来，我开始关注标定误差对下游感知的影响。一次新的标定，真的能让车道检测更准吗？一个模型容易出错的场景，换一个模型还值得测吗？

## 第一作者研究

### [SERVE：如何识别被模型当成汽车的未知障碍物？](https://github.com/JasonGao1010/JasonGao1010/blob/main/SERVE.md)

**高金泽**、马杰　·　投稿 ICLR 2027

<a href="https://github.com/JasonGao1010/JasonGao1010/blob/main/SERVE.md"><img align="left" width="28%" src="assets/serve-query.png" alt="STU 路面障碍物及被判为汽车的激光雷达回波"></a>

路中央有一个小障碍物。语义分割网络把其中一个激光雷达回波判成了“汽车”，它在正常点云记忆库里也找到了相似的特征。怎样才能发现异常？

我关注的是**这个点具体匹配到了哪些正常样本**。SERVE 用周围点的语义和空间分布预测可能匹配到的参考项，再检查实际检索到的四个参考项是否符合预期。固定检索结果、替换邻域信息，就能检验模型对局部上下文的依赖。

[方法与对照实验](https://github.com/JasonGao1010/JasonGao1010/blob/main/SERVE.md)　[误报与漏检分析](https://github.com/JasonGao1010/JasonGao1010/blob/main/SERVE.md#where-the-two-signals-disagree)

<br clear="left">

### [多模态 3D 目标检测：为什么测试场景重合更多，发现的漏检却更少？](https://github.com/JasonGao1010/stress-set-transfer#when-more-overlap-catches-fewer-failures)

**高金泽**、马杰　·　投稿 AAAI 2027

<a href="https://github.com/JasonGao1010/stress-set-transfer#when-more-overlap-catches-fewer-failures"><img align="left" width="28%" src="assets/nu0332.png" alt="nuScenes 场景 0332，偏航角偏移 1° 后的 BEVFusion 检测结果"></a>

以 SparseFusion 为测试对象，在偏航角偏移 +1° 时，DeepInteraction 选中了它最难的十个场景中的八个，BEVFusion 只选中七个。实际重测时，后者却多发现了八次漏检。

我把**场景是否重合**和**场景能暴露多少漏检**分开衡量。逐个检查两组各自独有的三个场景，就能找到结论反转的原因。仓库中附有原始统计记录和可直接运行的复核代码。

[逐场景分析](https://github.com/JasonGao1010/stress-set-transfer#when-more-overlap-catches-fewer-failures)　[代码与数据](https://github.com/JasonGao1010/stress-set-transfer)　[复现指南](https://github.com/JasonGao1010/stress-set-transfer/blob/main/REPRODUCE.md)

<br clear="left">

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

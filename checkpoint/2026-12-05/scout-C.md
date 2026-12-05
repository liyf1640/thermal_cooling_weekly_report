# 角度 C · 仿真方法（scout 回传原样）

**本期 arXiv API 可见最大 submittedDate = 2026-12-03**（cs.LG / cs.CE / physics.flu-dyn / physics.comp-ph 四分类降序取最新，各自最新一条均为 12-03）。
窗口内 11-26~12-03 已覆盖，**上期挂账 3 的 11-26~11-28 漏收已补扫，无命中**。12-04、12-05 在 API 中尚不可见 → 下期须补扫 12-04~12-05。

arXiv 结果：按 heat sink、cold plate、electronics cooling、microchannel、conjugate heat transfer、liquid cooling、immersion cooling、
two-phase cooling、thermal+neural operator、thermal+chiplet/3D IC 等逐一检索 2026-11-25~12-06，**无命中任何同时带电子散热字面与 ML-for-CFD 方法学的预印本**。
唯一含 cold plate 字面者为 2611.36821（Hotspot-Aware Evolutionary Cold Plate for Pouch-Cell Thermal Management）→ 电池热管理，排除。

Crossref 结果：10 组关键词、created 限 11-29~12-05，仅下列 3 条标题或摘要带 chip / data center / microelectronic 字面且含 ML 方法。
三条 Crossref 均无 abstract，摘要全部靠 OpenAlex 还原。

### 候选 1 · 芯片瞬态温度场 ConvLSTM 代理模型（约 10^4 倍加速）
- DOI：10.1109/icta70310.2026.11809937 ；created：2026-12-03 ；URL：https://doi.org/10.1109/icta70310.2026.11809937
- 标题：Multi-Branch Frequency Enhanced ConvLSTM for Fast Transient Chip Temperature Field Prediction
- 作者（Crossref 交存串）：Zhangyin Gong(sequence first)；Jun Wang(additional, 末位)。is_corresponding 未取。
- 单位（交存原串）：两人均为 "College of Smart Materials and Future Energy, Fudan University"
- 摘要：Crossref 无；OpenAlex 还原有。关键原句：
  - "Over 10 time steps, it achieved a held out test MAE of 0.27 K."
  - "predicts 10 future time steps within approximately 20 milliseconds, providing approximately 10,000 times acceleration compared with
    COMSOL 6.3 transient simulations (approximately 1.35 million elements and approximately 5 minutes per simulation)."
  - "Long term prediction over 1,000 steps also demonstrated stable performance."
- 覆盖面：标题与摘要有 "Chip Temperature Field"、"chip analysis"、"hotspot evolution"。
- 疑点：**相关性弱**——摘要无冷板、无对流换热、无流体域，是芯片内固体导热场瞬态预测；是否收录由调用方按「方法学价值」判断。
  单位串含 "College of Smart Materials and Future Energy"，**不得据此推定覆盖面**。训练数据来源与芯片几何摘要未说明。

### 候选 2 · 数据中心数字孪生的稀疏热场重建（不确定性感知）
- DOI：10.1109/tim.2026.3760121 ；created：2026-12-03 ；URL：https://doi.org/10.1109/tim.2026.3760121
- 标题：Uncertainty-Aware Sparse Thermal Field Reconstruction with Control-Informed Virtual Measurements for Data-Center Digital Twins
- 作者（Crossref 交存串）：Xumeng Mo(first)；Le Zhang；Tenghui Feng；Lei Su(末位)。is_corresponding 未取。
- 单位（交存原串）：Mo = "Xinjiang University"；Zhang = "Xinjiang Shusuandian Technology Co Ltd"；Feng = "Hami Power Supply Company"；Su = "Xinjiang University"
- 摘要：Crossref 无；OpenAlex 还原有（末句被截断）。关键原句：
  - "On a CFD-generated data-center dataset, UQ-CI-RV-GP achieves the lowest aggregate reconstruction errors."
  - "Compared with fixed-weight CI-RV-GP, it reduces the relativeL2error by 16.01% and the hotspot RMSE by 9.38%."
  - "On the public OpenFOAM data-center layout, the proposed method achieves lower full-field relativeL2…"（截断）
- 覆盖面：标题与摘要有 Data-Center Digital Twins / thermal field / CFD-generated data-center dataset / hotspot。
- 疑点：**机房/机架尺度气流热场重建，不是冷板内换热**，对冷板对流快速建模只有间接参考价值，相关性弱。
  16.01% 与 9.38% 是**相对固定权重变体 CI-RV-GP** 的降幅，不是相对 CFD 的误差。末句需取全文。

### 候选 3 · 微通道（微电子散热）CFD+ML 多目标优化框架
- DOI：10.18280/ijht.440506 ；created：2026-12-03 ；URL：https://doi.org/10.18280/ijht.440506
- 标题：Thermal-Hydraulic Optimization of Surface-Modified Microchannel Heat Exchangers Using Nanofluids and AI-Based Numerical Modeling
- 作者：Muhamed Abdelhameed Bakhet Abdallah（唯一作者，first 兼末位）。单位：Crossref 未交存。
- 摘要：Crossref 无；OpenAlex 还原有。关键原句：
  - "Nusselt number by 47.3% and yields a thermal performance factor (TPF) of 1.68 at Re = 500, relative to pure water in smooth channels."
  - "The optimized configuration improves the performance evaluation criterion by 23.5% over baseline designs and increases the second-law efficiency by 18.7%."
  - 条件：Re = 100–1200，纳米颗粒体积分数 0.5%–4%，Al₂O₃-TiO₂/水混合纳米流体，dimple-rib 复合微通道。
- 覆盖面：摘要有 "thermal management demands of microelectronic devices" 与 "three-dimensional conjugate heat transfer model"，另有 ML+CFD。
- 疑点：**摘要对象是通用 Microchannel Heat Exchangers，电子散热只出现在背景句，无 chip / cold plate / heat sink 字面**
  → 按「通用热流体算例不收」可能判不合格。ML 只是优化环节代理，非神经算子或 ROM 类方法。
  47.3% / 1.68 以光滑通道纯水为基准，23.5% 以优化前基线设计为基准，**两个基准不同**。单位未交存，不得推定。

### 已检但不收
- 10.1109/etecom71863.2026.11811298（AioT-RISE-DC，数据中心冷却预测与数字孪生）：Crossref 与 OpenAlex 均无摘要，只有标题，无法核数字。
- 10.1016/j.mejo.2026.107632（热感知布图规划 GCN+DQN）：Crossref 查询失败，无摘要，与冷板几乎无关。
- 10.1615/jenhheattransf.2026063257、10.1007/s11630-026-2392-6：无摘要；标题显示为纳米流体与激光加热微通道热沉，非 ML 方法，不属本角度。

### 第六节遗留条目重试（本角度）
- 10.1109/indin68935.2026.11802527、10.1016/j.icheatmasstransfer.2026.113229：Crossref 查询失败（ERR），OpenAlex 无摘要。
- THERMINIC 15 条与其余 Elsevier 条目本角度未逐条重试。

未再报：上期否决的 7 条通用神经算子 / PINN 预印本（2611.32274 等）。去重清单未命中以上任一候选。

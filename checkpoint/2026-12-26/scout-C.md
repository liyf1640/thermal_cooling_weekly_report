# Scout C（仿真方法）· 窗口 2026-12-20 ~ 12-26

### 候选 1 · 微通道液冷冷板：可解释 ML 加物理关联式的设计代理
- 类型: 论文（Research Square 预印本，未经同行评审）
- 标题原文: Interpretable Machine Learning and Physics-Based Correlations for the Design of Micro-Channel Cold Plates
- 作者/单位: Ece Aylı（原串 "Gazi University"）；Eyup Kocak / Koçak（原串 "Cankaya University"）
- 日期: 2026-12-23（Crossref created 与 posted 一致）
- 关键数字:
  - 方法：单胞共轭传热仿真（对已发表实验数据做过验证），结合物理关联式与可解释 ML。
  - 同流量下，通道高度 0.4→1.4 mm：热阻降约 40%，压降降约 80%。同泵功下热阻降约 57%。
  - 铝代铜：中等设计热阻代价 4–10%，最优设计 13–25%。
  - 物理关联式（热阻 3 个、压降 2 个拟合系数）平均误差：热阻 4.5%，压降 7.2%。
  - ARD Matérn-5/2 高斯过程代理：热阻 2.3%，压降 3.2%。
  - 加速比摘要未给。误差基准按摘要语境应为 CFD，需看全文确认。
- 与冷板相关性: 强。对象就是液冷冷板内的对流换热；但只是标量性能代理，不重建流场或温度场。
- 去重: 新增
- 来源: https://doi.org/10.21203/rs.3.rs-11985174/v1
- 核验状态: 摘要与元数据已经 Crossref/OpenAlex API 核对，全文未读

### 候选 2 · ThermArena：AI 智能体自主研发芯粒热代理模型
- 类型: 论文（arXiv 预印本）
- 标题原文: From Design Automation to Research Automation: A Thermal Modeling Case Study in Advanced Packaging
- 作者/单位（PDF 首页）: Zhen Hang、Kuiye Ding（University of Technology Sydney, Australia；两人标共同标记 *）；Hongshang Liao（Shenzhen University, China）；Jack Wei（Shanghai Jiao Tong University, China）；Wei Xing（The University of Sheffield, UK）
- 日期: 2026-12-21
- 关键数字:
  - 任务 S4：64×64 网格稳态温度场，测试集 3,000 个场。
  - 21 次自主研究运行提交的模型全部优于 9 个人工设计基线及最强基线的四模型集成。
  - RMSE 中位数 0.434 K，对比最强单模型基线 FSU-FNO 的 0.595 K，降 27.0%。
  - 峰值温度误差 0.355→0.167 K，降 53.0%。最佳单模型 RMSE 0.387 K。
  - 21 个模型配方中 14 个在重训后于布局和材料变化任务上胜过最强基线。
  - 短板：未见过的封装上零样本泛化差（S5 任务 RMSE 中位数 23.15 K，对比 FSU-FNO 23.38 K）。
  - 加速比未在所读部分出现。
- 与冷板相关性: 中。是芯粒封装热代理（含 FNO 类基线），但冷却只以换热系数和对流热阻作输入，不解冷板内流动。数据由 HotSpot 生成（S2–S5 原文明确；S4 来自 OpenTherm 数据集）。
- 去重: 新增
- 来源: https://arxiv.org/abs/2612.34105（arXiv:2612.34105；代码 https://github.com/Day333/ThermArena，未打开核对）
- 核验状态: arXiv API 摘要已核，PDF 抽取文本部分核读

### 候选 3 · CUTh-Solver：3D IC 高分辨率热仿真的 GPU 稀疏求解器
- 类型: 论文（同行评审，IEEE TCAD）
- 标题原文: CUTh-Solver: GPU-Accelerated Sparse Matrix Solver for High-Resolution Thermal Simulation of 3D ICs
- 作者/单位: Chenghan Wang、Zhen Zhuang、Shui Jiang、Siyuan Liang、Xiaoman Yang（The Chinese University of Hong Kong；OpenAlex 将末者写作 Xiaomin Yang）；Kai Zhu（EPFL）；Darong Huang（EPFL；OpenAlex 另列 The University of Hong Kong）；Luis Costero（Universidad Complutense de Madrid）；Rongmei Chen（Peking University）；Tsung-Wei Huang（University of Wisconsin at Madison）；David Atienza（EPFL）；Tsung-Yi Ho（CUHK）
- 日期: 2026-12-21（Crossref created）
- 关键数字:
  - 预条件共轭梯度框架：自适应细粒度混合精度、压缩 DIA 存储、Chebyshev 多项式预条件，覆盖稳态与瞬态。
  - 摘要称相对 GPU 版 COMSOL Multiphysics 6.4、NVIDIA 通用稀疏库和结构化 stencil 学术求解器有显著加速，但**摘要未给任何倍数**，引用数字须读全文。
- 与冷板相关性: 中偏弱。芯片热仿真求解器，解对称正定系统（导热），不含冷却液对流。
- 去重: 新增
- 来源: https://doi.org/10.1109/tcad.2026.3766289（代码链接见摘要 https://github.com/Chenghan-Wang/CUTh-Solver）
- 核验状态: 摘要经 OpenAlex、元数据经 Crossref API 核对，全文未读

### 候选 4 · FreqTherm：3D IC 温度场的频域增强双域预测器
- 类型: 论文（SSRN 预印本，未经同行评审）
- 标题原文: FreqTherm: Physics-Aware Dual-Domain Thermal Field Prediction for 3D-ICs
- 作者/单位: Shixin Wang、Qian Ma、Zihang Zhou、Yabin Lei、Hui Li、Xinnian Wang、Shikai Guo（均为 Dalian Maritime University）
- 日期: 2026-12-24（Crossref created；首次公开日是否更早无法确认）
- 关键数字: 摘要**没有定量数字**。只称在公开 HotSpot 数据集和工业 3D-IC 封装基准上，温度误差与热点刻画优于 Therm-FM 等方法。方法：功率条件仿射调制，加全局频域与局部的双域模块，基于 Therm-FM 预训练先验。
- 与冷板相关性: 中偏弱。芯片温度场代理，固定封装配置，不涉及冷板流动。
- 去重: 新增
- 来源: https://doi.org/10.2139/ssrn.7820718
- 核验状态: 摘要与元数据经 Crossref/OpenAlex API 核对，全文未读

### 候选 5 · 微针肋表面射流冲击沸腾冷却芯片的 ML 预测与敏感性分析
- 类型: 论文（同行评审，Scientific Reports）
- 标题原文: A data-driven statistical and machine-learning framework for optimizing jet impingement boiling on micro-pin-fin surfaces
- 作者/单位: Seyed Hamed Godasiaei（Xi'an Jiaotong University；University of Manchester）；Pouyan Talebizadehsardari（Manchester Simulations Ltd；University of Nottingham）；Amir Keshmiri（Manchester Simulations Ltd；University of Manchester）
- 日期: 2026-12-21
- 关键数字: HP-1 冷却液；实验数据训练 GRU、LSTM、RNN、CNN 四种模型。GRU 最优：MAE 0.3406，RMSE 0.5409，SMAPE 4.89%。摘要未给 MAE/RMSE 的单位和预测目标量纲，不宜直接引用。壁面过热度是影响最大的参数。
- 与冷板相关性: 中偏弱。面向大功率芯片冷却，但属实验数据回归，不是高保真场建模方法。
- 去重: 新增
- 来源: https://doi.org/10.1038/s41598-026-84945-7
- 核验状态: 摘要经 Crossref/OpenAlex API 核对，nature.com 403，全文未读

### 候选 6 · （线索/供参考）复合材料热黏弹性问题的 POD 加速多尺度方法，含冷板算例
- 类型: 论文（arXiv 预印本）
- 标题原文: A POD-Accelerated High-Order Multiscale Method and Error Analysis for Nonlocal-in-Time Thermo-Viscoelastic Coupled Problems of Composite Materials
- 作者/单位: Gehao Wang、Hao Dong；单位待确认
- 日期: 2026-12-21
- 关键数字: 两级 POD；三维算例含一个真实复合材料冷板，称运行时间与峰值内存大幅降低。摘要无具体倍数或误差。
- 与冷板相关性: 弱。摘要字面含 cold-plate，但解的是固体热黏弹耦合，不含冷板内对流。
- 去重: 新增
- 来源: https://arxiv.org/abs/2612.34615（arXiv:2612.34615）
- 核验状态: arXiv API 摘要已核

---

**本角度结论**
窗口内未检出"神经算子、可微分求解器、PINN 或湍流闭合直接用于冷板对流换热"的新作。最贴题的只有候选 1（标量代理，预印本）。建议正文最多收 1、2，酌情收 3。

**未收条目（按规矩排除，供调用方知悉）**
- 摘要零获取，且标题无 chip / electronics / cold plate 字面：
  - IJTS 微通道热沉"实验+CFD+代理优化"：https://doi.org/10.1016/j.ijthermalsci.2026.111622 。IIT Madras 与 ISRO U R Rao Satellite Centre，Crossref created 12-24。它是本批中题目最贴近的一条，若后续能取到摘要且字面涉及电子散热，值得补收。
  - IJHMT 超薄热管 ANN 优化：https://doi.org/10.1016/j.ijheatmasstransfer.2026.129984
  - IJHFF 受限槽射流冲击 CFD 代理：https://doi.org/10.1016/j.ijheatfluidflow.2026.110904
  - ICECCE 数据中心 ML 代理：https://doi.org/10.1109/icecce72073.2026.11840511
- 其他：
  - 硅微通道纳米流体沸腾熵产（IJMPB，https://doi.org/10.1142/s0217979227500470）：提到电子器件，但以实验和熵产分析为主，仿真方法价值弱。
  - 倒装芯片底部填充 LBM（https://doi.org/10.1002/joep.70011）：是填充流动，不是散热。
  - 芯片封装 NSGA-III+GPR（https://doi.org/10.56028/ijpe.1.1.1438-1445.2026）：作者单位为中学，可信度低，不建议收。
  - GaN FET 瞬态热阻实测与紧凑热模型（Energies，https://doi.org/10.3390/en19246281）：偏实验表征，不属本角度，可转给其他侦察兵。
  - arXiv:2612.40875（SPH 相变与共轭传热）：验证算例为液氮贮箱，与电子散热无关。
- 相关方法（线索，相关性弱，只看到标题）：Case Studies in Thermal Engineering 翅片管换热器降阶模型 https://doi.org/10.1016/j.csite.2026.108849

**扫描范围**
- Crossref：按 created 2026-12-19 至 12-26 做关键词检索，并扫了 IJHMT、ATE、ICHMT、IJTS、IJHFF、PoF、JCP、CMAME、TCPMT、TCAD、Case Studies in Thermal Engineering 等期刊。
- arXiv API：冷板、微通道、芯片与电子散热、共轭传热、神经算子、降阶、chiplet 等组合查询。
- WebSearch 仅做补充，未带来新增。部分请求遇 429 后已重试。

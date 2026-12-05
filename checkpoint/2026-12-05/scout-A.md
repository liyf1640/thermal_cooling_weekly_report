# 角度 A · 冷板仿真与设计 + 原位测量（scout 回传原样）

扫描：Crossref created 2026-11-29~12-05，18 组关键词（cold plate、microchannel heat sink、chip cooling、electronics cooling、
liquid cooling chip、topology optimization heat sink、manifold microchannel、two-phase cold plate、jet impingement chip、
direct-to-chip、TIM bond line、in-situ thermal resistance、data center liquid cooling、heat sink electronics、immersion、pin fin 等）
+ 热工期刊 DOI 前缀过滤。junction-to-coolant 一条查询报错（ERR），未重跑。
arXiv 2026-11-26~12-05 约 30 组查询，只命中 2 条：2611.36821（软包电池冷板，BTMS，排除）与 2611.35524（候选 20）。
去重：以下全部不在去重清单内。

## 重点一 · 必做条目 113229
`10.1016/j.icheatmasstransfer.2026.113229` **本期再次无摘要**（Crossref 与 OpenAlex 均 null）。
标题 Electrothermal co-characterization of high-power GaN HEMT with embedded near-junction microchannel cooling；created 2026-11-28。
作者（Crossref 交存，无单位字段）：Yu He(first)、Mengkai Jia、Shuhui Liang、Xiaoji Ding、**Weiqiang Niu**、Qiang Li、Jiaqi Li。
OpenAlex raw_affiliation_strings 全为 "MIIT Key Laboratory of Thermal Control of Electronic Equipment, School of Energy and Power
Engineering, Nanjing University of Science and Technology, Nanjing 210094, China"。is_corresponding=True：Qiang Li 与 Jiaqi Li。
⚠️ OpenAlex 把第 5 位归一为 "Wenlu Niu"，Crossref 为 "Weiqiang Niu"，按规则采 Crossref。摘要拿不到 → 不能写「原位测量」结论。

## 重点二 · 上期遗留重试结果
- **THERMINIC 15 条全部出摘要（OpenAlex）**，Crossref created 均为 2026-11-19（早于本期窗口，按 rules 第 5 条如实写原始日期）→ 候选 1~10。
- `10.1109/indin68935.2026.11802527` 仍无摘要。
- 其余 Elsevier 遗留条目（113215、113259、113218、129960、129918、129866、129924、energy 143227/143202、
  applthermaleng 134111/134152/134169/134127/134045、ijthermalsci 111493/111490）OpenAlex 全部 null，标题可读。

---

### 候选 1 · TIM 相变界面：封装翘曲导致热性能退化（HPC 冷板 + 16 个 RTD 实测）
- DOI 10.1109/therminic70452.2026.11779788 ；created 2026-11-19 ；https://doi.org/10.1109/therminic70452.2026.11779788
- 标题：Experimental Investigation of Warpage-Induced Thermal Performance Degradation in HPC Packages Using …（Crossref 标题截断于 100 字符，**需补全**）
- 作者：David L. Saums(first)、Dan R. Wargulski、Maik Sternberg、Mohamad Abo Ras(末位)。is_corresponding 无。
- 单位：DS&A LLC（Saums）；Berliner Nanotest und Design GmbH（其余三位）。OpenAlex 补充城市：Amesbury, MA, USA / Berlin, Germany。
- 摘要（OpenAlex）关键原句：
  - "At 40 psi, the average cycle-maximum temperature across the 16 integrated RTDs increased by approximately 7.5°C for the TTV10
    between 2,000 and 24,000 cycles, compared with only 2.3°C for the TTV10Pro."
  - "the corner RTDs of the TTV10 increased by approximately 11.4°C on average, whereas the central RTDs increased by approximately 5.0°C.
    The corresponding changes for the TTV10Pro were approximately 3.7°C and 0.9°C"
  - 条件："1200 W power cycling with 10s on and 10s off"，接触压力 40 与 80 psi，"assembled against liquid-cooled cold plates"
- 覆盖面证据：PCM 界面、HPC/AI 处理器封装、液冷冷板、热测试载体 TTV。
- 核验重点：契合「原位 BLT / TIM 热阻」要点，但摘要只说翘曲改变 BLT，**没有直接测 BLT，不要写成 BLT 实测**；完整题名需补全。

### 候选 2 · TIM 垫片压缩：BLT–Rth–keff 耦合表征（顶侧冷却功率电子）
- DOI 10.1109/therminic70452.2026.11779785 ；created 2026-11-19
- 标题：Coupled Thermo-Mechanical Characterization of a Thermal Interface Material Gap Pad for Top-Side-Cooled …（截断，需补全）
- 作者：Ismail Recepi(first)、Faruk Kapidzic、Philip Matzick、Stefan Mollov
- 单位：Crossref 仅交存 "Division Power Electronics"；OpenAlex 补 "Division Power Electronics, Graz, Austria"。**公司名未取到，勿猜。**
- 摘要（OpenAlex，**无数字**）："Displacement-controlled compression establishes the relationship between applied load and BLT, while
  transient thermal measurements at prescribed quasi-static compression states are used to extract the steady-state thermal resistance,
  Rth, and derive the apparent effective thermal conductivity, keff." / "Post-test optical inspection indicates increasing
  retained-material coverage with compression and more extensive crack-like features at the highest investigated load."
- 核验重点：直接命中 BLT 测量要点，但**摘要零定量数字**，只能写方法与结论，不得编数字。

### 候选 3 · 底侧冷却封装结到壳瞬态热阻测量方法（GaN）
- DOI 10.1109/therminic70452.2026.11779765 ；created 2026-11-19
- 标题：A Method for Measuring Junction-to-Case Thermal Resistance in Bottom-Side-Cooling Packages
- 作者：Julio Brandelero(first)、Robin Jung、Alfio Pappalardo、Christale Crouard
- 单位：STMicroelectronics SA（Crossref）。OpenAlex 城市：Toulouse, France；Pappalardo 为 Catania, Italy。
- 摘要（OpenAlex，无数值）：比较"two transient thermal impedance evolutions measured under the same thermal conditions but with
  different soldered areas on the bottom surface of the device"；以静态导通电阻为温敏参数，GaN 器件验证，封装 PF 8x8 / TOLL / DPAK；
  "Realistic multi-interface cooling conditions were used like SMI substrate and a graphite-based thermal interface material"；
  "good agreement with thermal simulations"。
- 核验重点：热阻原位表征，但属**器件级电学法**，非冷板系统级，相关性中。

### 候选 4 · 两相冷板垂直安装的端口与通道设计（R134a 铝冷板）
- DOI 10.1109/therminic70452.2026.11779739 ；created 2026-11-19
- 标题：Enhancement of Vertical Flow Boiling Performance Through Port and Channel Design
- 作者：Hanyang Ye(first)、Sreeram Barathula、Teck Neng Wong、Jin Yao Ho
- 单位：School of Mechanical and Aerospace Engineering, Nanyang Technological University（Crossref）
- 摘要（OpenAlex）："saturated flow boiling of R134a in vertically mounted minichannel cold plates. Two aluminum cold plates were tested
  under discrete-source-heating and uniform-heating conditions." / "temperature non-uniformity of up to 12° C"；出口上移加弯曲通道后
  "significantly improved the flow distribution"。
- 核验重点：**「up to 12 °C」是原有设计的温度不均匀性，不是改进后的收益**，别写错。

### 候选 5 · 硅微通道热沉与针肋热沉的流动沸腾不稳定性对比
- DOI 10.1109/therminic70452.2026.11779756 ；created 2026-11-19
- 标题：Experimental Comparison of Flow Boiling Instabilities in Two Increasing Density Heatsink Designs
- 作者：Jaume Camarasa(first)、Montse Vilarrubí、David Beberide、Pol Rosell、Manel Ibáñez、Jérôme Barrau
- 单位：Sustainable Energy, Machinery and Buildings (SEMB), Research Group University of Lleida（Crossref）。OpenAlex 城市 Lleida, Spain。
- 摘要（OpenAlex）：去离子水 75 °C，100 与 200 ml/min；"PF increased critical heat flux by 23% and 16% at 100 and 200 ml/min,
  respectively."；共同 28 W/cm² 工况下 PF 平均压降最多低 32%、压降振荡最多衰减 38%。覆盖面证据："high heat flux electronics"、硅热沉。
- 核验重点：CHF 提升的基准是 S-SVW-Mchs（短阶梯变宽微通道）。

### 候选 6 · 混合浸没服务器：D2C 水冷 + 介电浴上部区域取热（热分层控制）
- DOI 10.1109/therminic70452.2026.11779742 ；created 2026-11-19
- 标题：Localized Upper-Zone Heat Extraction for Thermal Stratification Control in Hybrid Immersio…（截断，需补全）
- 作者/单位：Crossref/OpenAlex 均未读取，**待确认**
- 摘要（OpenAlex）：处理器 "direct-to-chip water cooled"，其余部件自然对流到介电浴；"Preliminary tests reduced the top-to-bottom
  fluid-temperature difference from 7.2° C to 0.5° C."；30 °C 进水、1.3 L/min 下平均介电液温从 43.4 °C 降到 41.2 °C，CFD 预测 43.8 / 41.3 °C。
- 核验重点：作者单位待补取。

### 候选 7 · AI 驱动非参数化热沉几何优化（生成式设计 + GPU CFD，SoC 冷却）
- DOI 10.1109/therminic70452.2026.11779745 ；created 2026-11-19
- 标题：AI-Driven, Non-Parametric Geometry Optimization for Heat Sink Design
- 作者：Achref Rabhi(first)、Daniel Haase、Sivasubramani Krishnaswamy、Julio Benavides Rodriguez、Tobias Berg
- 单位：Synopsys Inc.（Crossref）。OpenAlex 城市：Stockholm / Weimar / Stuttgart / Madrid / Gothenburg。
- 摘要（OpenAlex）："Relative to the baseline, the AI-generated design reduces the maximum operating temperature by 4°C and the
  heat-sink mass by 13%." / "executed in less than one day on a workstation equipped with a single GPU."
  基线为铝直翅片，工况为非均匀热负荷的 SoC 冷却。覆盖面：heat sink、system-on-chip cooling、共轭传热 CFD、隐空间优化。
- 核验重点：厂商工作流，算法细节有限；基线是铝直翅片。

### 候选 8 · 铝-氨热管用于大功率电子（TTV + 液冷冷板叠层）
- DOI 10.1109/therminic70452.2026.11779760 ；created 2026-11-19
- 标题：Thermal Performance Evaluation of Aluminum—Ammonia Heat Pipes for High-Power Electronics Cooling（Crossref 题名用长破折号，照抄核对）
- 作者：Reyhan Athalla(first)、Van-Hoan Vu、Ho-Chuan Lin。单位：EW JET PRODUCTS Co., Ltd.（Crossref）。OpenAlex：New Taipei City, Taiwan。
- 摘要（OpenAlex）："Under +3° tilt, the assembly operated to 1900 W at −10°C and 1200 W at +30°C with evaporator-to-condenser
  temperature difference below 4.2°C."；热管阻值趋近 0.002 °C/W；"The heat pipe contributed 4%-5% of the source-to-coolant thermal
  resistance under tilt and 8% horizontally"；水平放置最大稳态负荷下降 0 °C 为 47%、30 °C 为 25%。
  覆盖面：热管装配在 "liquid-cooled cold-plate stack"，来源到冷却液热阻分解。
- 核验重点：2000 倍等效导热系数是「等效实心几何基准」，需带条件引用。

### 候选 9 · 螺栓连接电子封装-热沉的空间变化接触热导建模
- DOI 10.1109/therminic70452.2026.11779804 ；created 2026-11-19
- 标题：Modelling of Spatially Varying Thermal Contact Conductance in Bolted Electronic Package He…（截断，需补全）。作者/单位未读取，**待确认**。
- 摘要（OpenAlex，无数字）："non-uniform clamping pressure generated by applied bolt torque produces significant spatial variations in
  true contact area"，AA6061 铝螺栓接头。
- 核验重点：强度弱到中（航空电子界面热阻建模，非冷板）。

### 候选 10 · 其余 THERMINIC 遗留条目（摘要已出，相关性中偏弱，作备选；均 created 2026-11-19，作者/单位本期未读取）
- `11779806`：两相冷却单元对比振动影响。"vapor chamber and pulsating heat pipes solutions have a significant lower thermal resistance in
  comparison to the aluminum heat spreader"；随机振动（MIL STD 810H）对热阻 "no influence"。题名 Evaluation of the Cooling Behavior of
  Different Cooling Concepts for Two-Phase Approaches…（截断）
- `11779807`：PCM 热沉集总参数网络模型 + 水乙二醇冷却实验验证（Lumped-Parameter Modelling of PCM-Integrated Heat Sinks with Experimental Validation）
- `11779754`：半导体开关参数化 MOR 紧凑热模型，经 CFD 与实测验证（Validated Parametric MOR Approach for Thermal Modeling of Semiconductor
  Switches）。方法学价值：MOR 对冷却条件参数化，可迁移到冷板代理模型，相关性中。
- `11779729`：真空腔蒸汽腔等效导热模型，LHS 实验库校准（A Comparative Study of Heat Conduction-Based Numerical Models for Vapor Chamber Thermal An…，截断）
- `11779787`：微型环路热管，最优充液率 59%，最小热阻 "1.00 ± 0.08 °C/W"，稳定到 8 W/cm²（Thermal-Hydraulic Analysis of Miniaturized Loop Heat Pipe）
- `11779746`：小热源厚板热扩散解析模型，已用仿真验证（Heatspreading from a Small Source on a Thick Plate）
- 核验重点：摘要均无 BLT 原位测量内容，仅备选。

---
以下为窗口内（Crossref created 2026-11-29~12-05）候选。

### 候选 11 · 歧管微通道热沉：通道深度导致的流动重组（共轭传热 CFD）
- DOI 10.3390/mi17121400 ；created 2026-11-30 ；https://doi.org/10.3390/mi17121400
- 标题：Channel-Depth-Dependent Flow Reorganization and Thermal–Hydraulic Performance in Manifold Microchannel Heat Sinks
- 作者：Ran Gao(first)、Yi Huang、Sihang Liu、Haiwang Li、Weidong Fang(末位)
- 单位（Crossref，五位相同）：National Key Laboratory of Science and Technology on Aero-Engine Aero-Thermodynamics, Research Institute of
  Aero-Engine, Beihang University, Beijing 100191, China
- 摘要（Crossref 有、OpenAlex 有）："considering five depths ranging from 1 to 5 mm and volumetric flow rates of 60–600 mL/min." /
  "Increasing channel depth from 1 to 5 mm reduces the overall pressure drop by 6.80%, accompanied by a 20.18% decrease in the
  heat-transfer coefficient and a 15.40 K increase in the maximum heated-base temperature. The operating-condition-averaged temperature
  nonuniformity increases from 3.85% to 5.59%"
- 核验重点：**摘要无芯片/电子字面，只有 "high-heat-flux cooling"**，按规则属边界，请核验员定夺；3D 共轭传热模型。

### 候选 12 · 全逆流歧管微通道热沉
- DOI 10.1016/j.applthermaleng.2026.134192 ；created 2026-12-01
- 标题：Fully counter-flow manifold microchannel heat sink for significantly enhanced temperature uniformity and reduced pressure drop
- 作者：Yucheng Li(first)、Shuo Wang、Jian Luo、Yongjia Wu、Hao Ma。is_corresponding=True：Shuo Wang、Yongjia Wu、Hao Ma。
- 单位（OpenAlex 原串，Crossref 未交存）：University of Science and Technology of China, Hefei（Li/Wang/Luo/Ma，系 Department of Thermal
  Science and Energy Engineering 与 Institute of Micro-nano Thermal Energy Transport and Conversion）；Wuhan University of Technology（Wu）
- 摘要：**Crossref 无、OpenAlex 无** → 不能写数字；是否针对电子/芯片未确认。

### 候选 13 · 混合翅片-柱歧管微通道热沉，非均匀激光加热工况
- DOI 10.1007/s11630-026-2392-6 ；created 2026-12-03
- 标题：Performance Evaluation and Operating Parameter Optimization of a Hybrid Fin-Pillar Manifold Microchannel Heat Sink under
  Non-Uniform Laser Heating
- 作者：Yuxuan Wei(first)、Xin'gang Zhu、Bo Yang、Bin Chen、Youjun Lu、Dengwei Jing、Zhifu Zhou(is_corresponding=True)
- 单位（OpenAlex 原串）：State Key Laboratory of Multiphase Flow in Power Engineering, Xi'an Jiaotong University, Xi'an, 710049, China
- 摘要：**无** → 激光加热对象是否为激光器件冷却需正文确认。

### 候选 14 · 层级树形构型引导的微通道热沉拓扑优化
- DOI 10.1615/heattransres.2026065759 ；created 2026-12-04
- 标题：Topology Optimization Design of Microchannel Heat Sinks Guided by Hierarchical Tree Configurations
- 作者（Crossref 交存串，大小写原样）：lunye Sun(first)、mengyao Sun、biaobiao Xu、yonggang Hou、dali Liu。单位：**未取到**（两源均空）
- 摘要：**无**

### 候选 15 · 三角分流层对歧管微通道热沉影响（数值）
- DOI 10.1016/j.icheatmasstransfer.2026.113308 ；created 2026-12-01
- 标题：Numerical analysis of triangular diversion layer effects on manifold microchannel heat sinks
- 作者：Kunyan Wang(first)、Kaihua Zhang、Xiaohu Wu。is_corresponding=True：Kaihua Zhang、Xiaohu Wu。
- 单位（OpenAlex 原串）：Henan Key Laboratory of Infrared Spectrum Measures and Applications, School of Optoelectronic Engineering,
  Henan Normal University（Wang/Zhang）；School of Integrated Circuits, Hubei University / Thermal Science Research Center, Shandong
  Institute of Advanced Technology / Yangtze Laboratory（Wu）
- 摘要：**无**。核验重点：**不得以 School of Integrated Circuits 推定覆盖面**。

### 候选 16 · 堆叠电子器件双层蛇形微通道多目标构造设计（ANN + NSGA-II）
- DOI 10.1016/j.ijheatmasstransfer.2026.129995 ；created 2026-12-04
- 标题：Multi-objective constructal designs of a double-layer serpentine microchannel in a stacked electronic device via
  composite-function, ANN and NSGA-II
- 作者：Tingfang Ming(first)、Huijun Feng、Lingen Chen、Yanlin Ge、Shaojun Xia。单位：**未取到**（两源均空）。摘要：**无**
- 覆盖面证据：标题含 stacked electronic device、microchannel。

### 候选 17 · 金刚石-熔融石英嵌入式微流道液冷热沉（超快激光全光制造）
- DOI 10.21203/rs.3.rs-11942663/v1（**Research Square 预印本**）；created 2026-12-03
- 标题：All-Optical Ultrafast Laser Fabrication of Diamond-Fused Silica Heat Sink for On-Chip Thermal Management
- 作者（Crossref）：Weina Han(first)、Luna Han、Lingtao Zhang、Shikun Han、Xuan Shi、Hongming Zhang、Qing Cao、Jie Hu、Dejin Yan、
  Nai Lin、Yingzheng Yin、Qian Cheng(末位)
- 单位：Beijing Institute of Technology（多数；第一作者串带乱码 "Beijing Institute of Technology&#xFF0C"）；
  China Electronics Technology Group Corporation (CETC) The 10th Research Institute（Yan、Nai Lin、Yin）
- ⚠️ OpenAlex 把第一作者记为 Furong Liu（is_corresponding=True），与 Crossref 不一致 → 按规则采 Crossref，核验员留意。
- 摘要（Crossref 有、OpenAlex 有）："a maximum aspect ratio of 11.67 was achieved with a taper angle of less than 2°."；直微通道 +
  Tesla 阀混合构型；"coefficient of performance (COP) of 10*5"（原文如此）；"The maximum shear strength reached 106MPa."
  后文在检索截断处未读完。覆盖面："embedded liquid cooling of high-heat-flux-density chips"
- 核验重点：预印本未同行评审；**COP 写法 "10*5" 疑为 10^5，需核对**；摘要有截断部分未读全。

### 候选 18 · 多微通道热沉低质量流量下流动不稳定性抑制（纳米涂层 + 入口节流）
- DOI 10.18280/ijht.440527 ；created 2026-12-04
- 标题：Experimental Investigation of Instability Suppression at Low Mass Flux in Multi-Microchannel Heat Sinks via a Novel Combined Technique
- 作者：Amin Sami Altawwash(first)、Ekhlas Mohammed Fayyadh、Moayed Razzoki Hasan
- 单位（OpenAlex 原串）：Refrigeration Technology Department, College of Modern Technologies, University of Warith Al-Anbiyaa, Karbala（Altawwash）；
  College of Mechanical Engineering, University of Technology-Iraq, Baghdad（Fayyadh、Hasan）
- 摘要（OpenAlex）：去离子水，质量流量 60 kg/m²·s，1 bar，过冷度 20 K，热流 5–200 kW/m²；"The combined GNP with IPR delivered the best
  overall performance, achieving a 19.4% HTC enhancement, 16.1% pressure drop reduction, delayed CHF by 20%, and an 87% reduction in flow
  instability."；单独 IPR "reducing flow and temperature fluctuations by 82% and 73%, lowering pressure drop by 55.1%"
- 核验重点：**摘要仅 multi-microchannel heat sink，无芯片/电子字面** → 覆盖面边界；涂层为 GNP 与 MWCNT，MWCNT 反而更早 CHF。

### 候选 19 · 非周期 TPMS 热沉（Voronoi 剖分）
- DOI 10.1080/19942060.2026.2768619 ；created 2026-12-03
- 标题：Design of non-periodic TPMS heat sink structures based on Voronoi tessellation and convective heat transfer characterization
- 作者：Qingyu Xu(first)、Jie Chen、Jing Liu。is_corresponding=True：Jie Chen、Jing Liu。单位：Xinjiang University（Crossref，三位相同）
- 摘要（OpenAlex）："High-heat-flux applications, such as aerospace thermal management and data-center cooling"；
  "T-V2-4 exhibits the best overall performance, with average PEC values of 1.488 and 1.132 relative to the Gyroid and Diamond reference structures."
- 核验重点：**数据中心冷却仅出现在应用背景中，无冷板/芯片字面** → 覆盖面边界；PEC 基准为 Gyroid 与 Diamond。

### 候选 20 · 液冷 DRAM 边缘键合立方体 + 逻辑芯片（arXiv，体系结构）
- arXiv 2611.35524 ；submittedDate 2026-11-26 ；https://arxiv.org/abs/2611.35524
- 标题：Upright DRAM on Logic: Edge-Connected Memory Cubes for Bandwidth-Bound LLM Inference
- 作者：Yichen Long、Xiaoyu Hao、Hongyang Pan、Jianyi Cheng、Chen Bai、Keren Zhu。单位：arXiv 元数据无，**未取到**
- 摘要："places liquid-cooled cubes of edge-bonded DRAM dies on a reticle-scale logic die"、"cooling gaps"；
  "the coarse edge contacts hold the processor at 2.6 TB/s against 8.9 TB/s for HBM beside the logic"；投射间距下 "45.2 TB/s ... against 14.9 TB/s"；
  解码吞吐为 HBM 方案的 2.1–2.4×
- 核验重点：相关性弱到中，**主题是体系结构，冷却只是约束，不是冷板论文**。

### 候选 21 · 拓扑优化 SLM 增材风冷热沉（电子冷却，含实验）
- DOI 10.1007/s12206-026-1127-7 ；created 2026-12-03
- 标题：Numerical and experimental investigation of a topology-optimized SLM-fabricated air-cooled heat sink for electronic cooling
- 作者：Linjie Kan(first)、Yuxuan He、Jian Mao(is_corresponding=True)、Han Sun、Dazhi Wang
- 单位（OpenAlex 原串）：Key Laboratory of Intelligent Manufacturing of Large and Complex Thin-Walled Parts for Aeronautics in Machinery
  Industry, Shanghai；School of Mechanical and Automotive Engineering, Shanghai University of Engineering Science, Shanghai
- 摘要：**无**。核验重点：**风冷，不是液冷冷板**，相关性弱到中。

### 候选 22 · 变晶格密度针肋热沉优化（高 Re）
- DOI 10.1016/j.applthermaleng.2026.134173 ；created 2026-11-30
- 标题：Variable-lattice-density optimization of pin-fin heat sinks under high-Reynolds-number flow conditions
- 作者：Yoshikatsu Furusawa(first, is_corresponding=True)、Kunitaka Shintani、Shunsuke Hirotani、Kentaro Yaji
- 单位（OpenAlex 原串）：Nature Architects, Inc., Tokyo（前三位）；The University of Osaka, Suita（Yaji）
- 摘要：**无**。电子散热指向不明。

### 候选 23 · 其余窗口内仅标题/弱相关备选（均无摘要，除注明）
- `10.1016/j.icheatmasstransfer.2026.113336`（2026-12-02）：Heat transfer characteristics of a vapor chamber coupled with a microchannel
  phase-change cold plate under ste…（截断，需补全）。作者：Zongyu Jie（Beijing Jiaotong University，Beijing Key Laboratory of Flow and Heat
  Transfer of Phase Changing in Micro and Small Scale）；Qingliang Meng（Center for Space Application Engineering and Technology, CAS，
  is_corresponding=True）；Chao Dang（Beijing Jiaotong University，is_corresponding=True）；Yong Ding（School of Aerospace Engineering,
  Guizhou Institute of Technology）。Crossref 本条失败，作者/单位取自 OpenAlex。**标题含 cold plate，是本期最直接的冷板标题，但无摘要。**
- `10.1016/j.icheatmasstransfer.2026.113301`（12-03）：Numerical investigation of thermal-hydraulic analysis of an Interconnected Diverging
  Microchannel Heat Sink。单位 University of South Carolina（Titan C. Paul 为 University of South Carolina Aiken，is_corresponding=True）。无摘要。
- `10.1016/j.icheatmasstransfer.2026.113299`（12-02）：Thermoelectric-assisted liquid cooling for thermal management of β-Ga2O3 Schottky
  barrier diode rectifier circuits。Xidian University（Longbing Yi first；Xuefeng Zheng is_corresponding=True）。无摘要。
- `10.1016/j.ijheatfluidflow.2026.110823`（12-01）：Transient thermal performance of Gyroid-enhanced PCM heat sinks integrated with liquid
  cooling。Harbin Institute of Technology（Yu Feng is_corresponding=True）。无摘要。
- `10.1016/j.applthermaleng.2026.134297`（12-04）：Numerical investigation of heat transfer and flow characteristics in bioinspired and
  object-inspired pin-fin heat sinks with variable profiles and perforations。University of Mississippi / University of Minnesota Duluth /
  Ahsanullah University。无摘要。
- `10.1016/j.microrel.2026.116368`（12-05）：The effect of annular solder layer degradation on thermal resistance evolution in StakPak
  PP-IGBTs。第一作者 Hongyu Sun。无摘要、无单位。
- `10.1109/tcpmt.2026.3759467`（12-02）：Design and Fabrication Method of 100μm Pitch μBump-based Orthogonal Chip Stacking for Direct
  DRAM-SoC Stacking。University of Tokyo（Huang first、Kawano、Mitarai、Hamada、Kosuge）、Tohoku University（Fukushima）。摘要 OpenAlex 有：
  "Under an extremely high GPU power density of 90 W/cm2, thermal simulations indicate a permissible chip height of up to 8 mm and a
  reference die thickness of 120 μm, which allows about 40% more dies"。**偏封装/堆叠，非冷板，相关性弱。**
- `10.1615/jenhheattransf.2026063257`（12-01）：Thermal-Hydraulic Performance and Optimization of a Hybrid Multi-Jet Impingement and
  Micro-Pin-Fin Heat Sink Using Hybrid Nanofluids（Mahrukh Mahrukh first；Crossref 无单位）。无摘要，纳米流体，边界。
- 另有 `10.1016/j.ijthermalsci.2026.111538`（pin-fin 位置，北京工业大学，created 未取到，Crossref 失败）、
  `10.1016/j.applthermaleng.2026.134238`（可变形微通道两相压降）、`10.1016/j.ijthermalsci.2026.111520`（弯曲多孔 XGBoost）、
  `10.1016/j.ijthermalsci.2026.111519`（甲虫形针肋 + ML）—— 均只扫到标题，未核摘要，未进候选。

## 未检出与去重说明
- **窗口内未见直接做「原位 BLT 测量」或「冷板内嵌传感器原位热阻」的新论文**；最贴近者只有候选 1、2、3（THERMINIC，11-19）与 113229（无摘要）。
- 窗口内未扫到 DOI 或标题与去重清单重复的条目。
- 未检出但已扫的主题：扩散模型/GAN/VAE 生成式设计论文（arXiv 与 Crossref 均无）、神经算子共轭传热代理（无）、直触芯片 D2C 专文（仅候选 6）。

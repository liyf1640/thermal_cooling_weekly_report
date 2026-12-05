# 角度 D · 英文期刊 in-press / online-first 专项（scout 回传原样）

**上期遗留重试结果：IEEE 15/16 取到摘要（`indin68935.2026.11802527` 仍无，created 2026-11-26）、Elsevier 0/17 取到摘要。**

扫描：判窗用 Crossref `created` 2026-11-29~12-05。按刊 ISSN 扫 IJHMT、ATE、ICHMT、ECM、IJTS、IJHFF、Energy、ASME JEP、
IEEE TCPMT、**TED、TPEL、Wiley htj、Frontiers HMT**（本期必加四本）。结果：TED 18 条、TPEL 31 条均无热管理相关标题；
htj 5 条无冷板/电子散热；Frontiers HMT 仅 1 条（fhmt.2026.094196 船用柴油机气体交换，不相关）；
另有 Wiley `10.1002/jhmt.70002` 一条（功能梯度多孔介质热弹性，不相关）。ASME JHMT 用 ISSN 2832-8450（未验证）返回 1 条不相关。
跨出版商关键词检索 14 组词 + 前缀 `10.1109/`、`10.1115/`、`10.1002/`、`10.3390/`、`10.1007/`、`10.1063/`、`10.32604/` 各扫一轮。
Elsevier 条目 Crossref 摘要与单位均空；窗口新条目未逐条查 OpenAlex。窗口内新条目 DOI 均未命中去重清单。

## A. 窗口内新增 · 有摘要 · 较高价值

### 候选 1 · 嵌入式硅微通道：单相 PG25 与两相 HFE-7100 在芯片温度 <85 °C 下重评
- DOI 10.1002/dro2.70115（*Droplet*）；created 2026-12-04 ；https://doi.org/10.1002/dro2.70115
- 标题：Electronics-aware thermal management: Designing single and two phase liquid cooling in microchannels
- 作者：Feifei Wu[first]、Dylan Boylan、Kuwin Wyke、Fangying Chen、Mary E. Boogaard 等，末位 Dai（中间人员未逐一列出）
- 单位（交存串）：Department of Engineering Technology and Industrial Distribution, Texas A&M University, College Station Texas USA；
  Department of Mechanical Engineering, Texas A&M University；Department of Mechanical Engineering, The University of Texas at Dallas, Richardson Texas USA
- 摘要（Crossref 有）："At an inlet liquid temperature of 25°C, single-phase PG25 shows higher coefficient of performance than two-phase
  HFE-7100 across tested microchannel structures and chip temperatures." / "At an inlet liquid temperature of 45°C, single-phase PG25
  remains superior in plain-wall microchannels, whereas two-phase HFE-7100 outperforms single-phase PG25 in wicked microchannels at
  average chip temperatures of 75°C and 85°C." 另有 "required by the high-bandwidth memory"。
- 覆盖面证据："chip temperature below 85°C"、"embedded silicon microchannels"、"microelectronics"
- 疑点：摘要无 COP 具体数值，需核全文；is_corresponding 未查。

### 候选 2 · 金刚石-熔融石英集成微通道液冷热沉的超快激光全光制造（同角度 A 候选 17）
- DOI 10.21203/rs.3.rs-11942663/v1（Research Square 预印本，非同行评审）；created 2026-12-03
- 作者：Weina Han[first]、Luna Han、Lingtao Zhang、Shikun Han、Xuan Shi、Hongming Zhang、Qing Cao、Jie Hu（均 Beijing Institute of
  Technology）；Dejin Yan、Nai Lin、Yingzheng Yin（CETC The 10th Research Institute）；Qian Cheng[末位，Beijing Institute of Technology]
- 摘要（Crossref 有）：aspect ratio 11.67 / taper <2° / "coefficient of performance (COP) of 10*5"（原文如此，疑 10^5 排版丢失）/
  "The maximum shear strength reached 106MPa"（激光焊接键合）
- 覆盖面："embedded liquid cooling of high-heat-flux-density chips"、"microchannel liquid-cooling heat sink"

### 候选 3 · GaN 功率模块：歧管微通道陶瓷基板 NSGA-III 优化（会议）
- DOI 10.1109/compel69601.2026.11798373 ；created 2026-12-01（Crossref 标题为空，标题取自 OpenAlex）
- 标题：Optimization of Manifold Microchannel Ceramic Substrate for GaN Power Module（2026 IEEE 27th Workshop on Control and Modeling for Power Electronics）
- 作者（OpenAlex，Crossref 未取到）：Kangqi Li(首位)、Longyang Yu、Haobin Wei、Qiao Du、Zhongxu Wang、Xiufeng Song、Yachao Zhang、
  Shenglei Zhao、Yue Hao、Jincheng Zhang(末位)
- 单位（OpenAlex raw）："Semiconductor Devices and Integrated Technology Xidian University, Xi'an, China"
- 摘要（OpenAlex）："The structural parameters of the manifold microchannel ceramic substrate are optimized by NSGA-III, and the
  temperature rise is 19.23%% of that of the conventional ceramic substrate."
- 疑点：**原文 "19.23%%" 含排版错误，是「降至 19.23%」还是「降低 19.23%」需核**。

### 候选 4 · 双面冷却 SiC 功率模块：低寄生电感 + 热性能
- DOI 10.1109/tcpmt.2026.3758639 ；created 2026-11-30
- 标题：A Low-Parasitic-Inductance Double-Sided Cooling SiC Power Module With Enhanced Thermal Performance
- 作者：Ru Wang[first]、Xiangbo Huang、Zhixin Chen、Zhihao Zhou、Sihui Hong、Zan Wu[last]。单位（交存串）：Zhejiang University
- 摘要（Crossref 有）："parasitic inductance as low as 1.99 nH"；1.2 kV，0.05 mm 聚酰亚胺 FPC 绝缘夹层，拱形铜块增加导热路径
- 疑点：摘要只有定性 "favorable thermal performance"，**无热阻数值**；覆盖面偏封装。

### 候选 5 · 歧管微通道热沉槽深对流动重组与热-水力性能的影响（同角度 A 候选 11）
- DOI 10.3390/mi17121400 ；created 2026-11-30 —— 数据同角度 A 候选 11。覆盖面证据仅 "high-heat-flux cooling"，偏弱。

### 候选 6 · 光模块 TEC + 液冷：双向并联微通道冷板
- DOI 10.1088/1742-6596/3361/1/012011（*J. Phys.: Conf. Ser.*）；created 2026-12-04
- 标题：Design and implementation of a thermal dissipation system for optical modules based on TEC and liquid cooling technology
- 作者：Yuchen Fu[first]、Wenxuan Zhang、Shirui Liu、Yurui Bu、Yujie He、Kefei Zhang。单位（交存串）：Southwest University of Science and Technology
- 摘要（Crossref 有）："a parallel bi-directional microchannel cold plate with 3 mm fins that removes the TEC hot-side heat with a 40%
  lower pressure drop"；Flotherm 三维模型优化 TEC 布局、翅片结构与流量
- 覆盖面："cold plate"，面向 400G 及以上光模块。疑点：**40% 的比较基准未取到**（摘要后半未读全）。

### 候选 7 · 单相浸没冷却低功耗 CPU：开放与封闭槽数值对比
- DOI 10.3390/app162311957（*Applied Sciences*）；created 2026-12-02
- 标题：Single-Phase Immersion Cooling of Low-Power CPUs: A Thermo-Fluid Dynamic Comparison Between Open and Closed Baths
- 作者：Massimo Corcione[first]、Giovanni De Bellis、Giovanni Di Bono、Alessandro Quintino
- 单位（交存串）："Department of Electrical and Energy Engineering (DIEE), Sapienza Università di Roma, Via Eudossiana 18, 00184 Roma, Italy"
- 摘要（Crossref 有）：FC-40 介电液、三维腔体、OpenFOAM 类开源平台、温度相关黏度经初步实验验证；**读到的部分无具体数值**
- 覆盖面："direct liquid immersion cooling"、electronic devices

### 候选 8 · 多喷孔射流 + 微针肋热沉混合纳米流体（Research Square 预印本）
- DOI 10.21203/rs.3.rs-11689683/v1 ；created 2026-12-04（标题、作者未经 Crossref 核）
- 标题（检索页）：Experimental and Numerical Investigation of Heat Transfer Enhancement Using Hybrid Nanofluids in Jet Impingement Cooling
  Systems for Electronics Thermal Management
- 摘要（OpenAlex）：Al2O3–CuO/水混合纳米流体，射流速度 5–20 m/s，浓度 0.1–1.0 vol.%，H/D 2–8，热流 5–20 kW/m²，Taguchi L16 + ANOVA
- 疑点：预印本；**作者缺失**；热流密度偏低，价值有限。

### 候选 9 · 非周期 TPMS 热沉（Voronoi 分区）
- DOI 10.1080/19942060.2026.2768619 ；created 2026-12-03 —— 同角度 A 候选 19。覆盖面仅 "data-center cooling" 一处背景字面，偏弱。

### 候选 10 · 多微通道热沉低质量流速下的流动沸腾不稳定抑制
- DOI 10.18280/ijht.440527 ；created 2026-12-04 —— 同角度 A 候选 18。覆盖面弱；热流 200 kW/m² 即 20 W/cm²，偏低。

### 候选 11 · IGBT 多芯片模块 Cauer 热模型（热扩散边界偏移 + 芯片间热耦合）
- DOI 10.1002/joep.70001 ；created 2026-12-01
- 标题：A Cauer Model Considering Heat Diffusion Boundary Offset and Thermal Coupling of Multichip Insulated-Gate Bipolar Transistor Modules
- 作者：Qi Li[first]、Mingxing Du[last]。单位（交存串）：Tianjin Key Laboratory of New Energy Power Conversion, Transmission and Intelligent
  Control, Tianjin University of Technology, Tianjin, China
- 摘要（Crossref 有，读到部分无数值）。覆盖面："junction temperature"、multichip IGBT module。疑点：偏结温估计，不是冷板。

### 候选 12 · 半导体封装热管理材料综述
- DOI 10.4313/jeem.2026.39.6.5 ；created 2026-11-30
- 标题：Recent Advances in Materials for Thermal Management and Thermomechanical Reliability in Advanced Semiconductor Packaging
- 作者：Gohyeon Lee[first]、Seungmin Baek、Donghwan Yun、Jihun Kim、Jung-Woo Son、Chae-Hui Oh、Gi-hwan Kim 等；单位 Gyeongsang National University
- 摘要（Crossref 有）：覆盖 TIM、热边界电阻 TBR、CTE 失配。疑点：综述。

### 候选 13 · 数据中心液冷系统离线多智能体强化学习节能
- DOI 10.1109/tsusc.2026.3760403 ；created 2026-12-04
- 标题：Energy Efficiency Optimization of Data Center Liquid Cooling Systems via Offline Multi-Agent Reinforcement Learning
- 作者：Kaile Zhou[first]、Yue Niu；单位 Hefei University of Technology。摘要：**无**。疑点：偏系统控制，非冷板本体。

## B. 窗口内新增 · 仅标题（摘要与单位均无）
- `10.1016/j.applthermaleng.2026.134192`（12-01）Fully counter-flow manifold microchannel heat sink…；Yucheng Li[first] 等。标题未写 chip。
- `10.1016/j.ijheatmasstransfer.2026.129995`（12-04）Multi-objective constructal designs of a double-layer serpentine microchannel in a
  stacked electronic device via composite-function, ANN and NSGA-II；Tingfang Ming[first] 等。标题含 stacked electronic device。
- `10.1016/j.icheatmasstransfer.2026.113336`（12-02）Heat transfer characteristics of a vapor chamber coupled with a microchannel
  phase-change cold plate under steady and transient heating power conditions；Zongyu Jie[first]、Qingliang Meng、Chao Dang、Yong Ding。
  **标题含 cold plate，相关性强，建议优先核。**
- `10.1016/j.enconman.2026.122490`（12-03）Air cooling kilowatt class AI chips through a parallel loop heat pipe with capillarity relay；
  Jiawei Yu[first]、Ji Li[last]
- `10.1016/j.icheatmasstransfer.2026.113299`（12-02）Thermoelectric-assisted liquid cooling for thermal management of β-Ga2O3 Schottky
  barrier diode rectifier circuits；Longbing Yi[first]、Xuefeng Zheng、Wen Hong、Danmei Lin、Xiaohua Ma、Yue Hao[last]
- ICHMT 三条：`113308`（12-01，三角导流层歧管微通道；Kunyan Wang[first]、Kaihua Zhang、Xiaohu Wu）、
  `113301`（12-03，互联发散微通道热沉；Md. Mahmud-Or-Rashid[first]、Jamil A. Khan、Titan C. Paul）、
  `113304`（12-01，正弦微通道不同周期长度流动沸腾实验；Yuyan Ma[first]、Ao Ma、Zhanxiu Chen、Mingchao Chen、Liyao Xie）。三条标题均未写芯片/电子。
- `10.1016/j.icheatmasstransfer.2026.113309`（12-02）Thermal performance prediction and optimization of graphene-enhanced PCM/copper-foam
  heat sinks for electronic cooling；Yang Zhang[first] 等
- `10.1016/j.icheatmasstransfer.2026.113328`（12-03）Geometric Jacobian transformation based parameterized physics-informed neural
  networks…；Jingzheng Wang[first]、Guang Xi、Tongsheng Wang。**标题无电子/冷板字样，覆盖面弱。**
- `10.1016/j.applthermaleng.2026.134156`（12-01）Design and performance optimization of sugar alcohol phase change composites for
  electronic thermal management；Xibing Gao[first] 等
- `10.1016/j.applthermaleng.2026.134134`（12-01）A coupled thermo-fluidic model for the analysis of vapor chambers with varying heat
  source size and orientation；作者未取到
- `10.1016/j.applthermaleng.2026.134297`（12-04）bioinspired/object-inspired pin-fin heat sinks…；Tanjid Khan Saad[first] 等
- `10.1016/j.applthermaleng.2026.134173`（11-30）Variable-lattice-density optimization of pin-fin heat sinks…；Yoshikatsu Furusawa[first] 等
- `10.1016/j.ijthermalsci.2026.111538`（12-02）Effects of pin-fin locations on thermal and hydraulic performance in complicated
  microchannel heat sinks；L. Xu[first]、G.D. Xia、Z. Zhang、D.D. Ma
- `10.1016/j.ijheatfluidflow.2026.110823`（12-01）Transient thermal performance of Gyroid-enhanced PCM heat sinks integrated with liquid
  cooling；Qinghang Lv[first] 等
- `10.1016/j.ijheatfluidflow.2026.110814`（12-01）Coupled modeling of wick liquid saturation and capillary-fed boiling in high-heat-flux
  vapor chambers；Zhicheng Li[first]、Chao Dang、Hongwei Jia、Qingliang Meng

## B2. Springer / 其他出版商仅标题条目
- `10.1007/s11630-026-2392-6`（12-03）混合翅片-柱歧管微通道热沉，非均匀激光加热；Yuxuan Wei[first] 等。**可能属激光设备冷板，需核摘要。**
- `10.1007/s12206-026-1127-7`（12-03）拓扑优化 SLM 风冷热沉（electronic cooling）；Linjie Kan[first] 等。风冷。
- `10.1615/heattransres.2026065759`（12-04）层级树形微通道热沉拓扑优化；lunye Sun[first] 等（Crossref 交存为小写）
- `10.1615/jenhheattransf.2026063257`（12-01）多射流 + 微针肋混合纳米流体；MAHRUKH MAHRUKH[first] 等
- `10.1063/5.0357867`（*Physics of Fluids*，12-02）Flow and heat transfer enhancement characteristics of flexible helical-electrode
  electrohydrodynamic pumps for electronics cooling；Dong-Lin Liu[first]、Wei-Shuai Wang、Hong-Jia Li、Xue-Lin Gao、Kang Luo、Jian Wu、
  Hong-Liang Yi。**摘要有**：10 kV 下最大测得循环流量 685.9 ml/min，零流量静压 1849 Pa。**为 EHD 泵，非冷板本体。**
- `10.1007/s10404-026-02962-4`（12-02）侧向热耦合并联微通道两相流稳定性与分配的微尺度入口效应；Yuanhang Li[first] 等。覆盖面弱。

## C. 上期遗留 THERMINIC 15 条 · 本期取到 OpenAlex 摘要（created 均 2026-11-19）
1. `11779739` Enhancement of Vertical Flow Boiling Performance Through Port and Channel Design。Hanyang Ye[first]，School of Mechanical and
   Aerospace Engineering, Nanyang Technological University，末位 Ho。摘要："temperature non-uniformity of up to 12° C"；
   "Relocating the outlet port upward and introducing curved channels enhanced vapour discharge and significantly improved the flow distribution."
2. `11779788` Experimental Investigation of Warpage-Induced Thermal Performance Degradation in HPC Packages Using **Thermal Test Vehicles**
   （**完整题名**）。David L. Saums[first]，DS&A LLC，末位 Ras。1200 W 功率循环、40 psi；TTV10 平均循环最高温在 2,000~24,000 次循环间升约 7.5 °C，
   TTV10Pro 仅 2.3 °C；TTV10 角部 RTD 平均升约 11.4 °C。
3. `11779760` Thermal Performance Evaluation of Aluminum–Ammonia Heat Pipes for High-Power Electronics Cooling。Reyhan Athalla[first]，
   EW JET PRODUCTS Co., Ltd.，末位 Lin。"operated to 1900 W at −10°C and 1200 W at +30°C"（+3° 倾斜）；热管热阻趋近 0.002 °C/W；
   热管占源到冷却液总热阻 4%–5%（倾斜）、8%（水平）；测试在热测试载体与**液冷冷板组件**之间。
4. `11779756` Experimental Comparison of Flow Boiling Instabilities in Two Increasing Density Heatsink Designs。Jaume Camarasa[first]，
   SEMB Research Group, University of Lleida，末位 Barrau。针肋 PF vs 短阶梯变宽微通道 S-SVW-Mchs；去离子水 75 °C，100 与 200 ml/min；
   PF 的 CHF 分别高 23% 与 16%；28 W/cm² 下 PF 压降低达 32%、压降振荡衰减达 38%。
5. `11779742` Localized Upper-Zone Heat Extraction for Thermal Stratification Control in **Hybrid Immersion-Cooled Servers**（完整题名）。
   **Ayoub Ruichek[first]，ITHEMM, OVHcloud, University of Reims Champagne-Ardenne，末位 Maalouf**。上下温差 7.2 °C → 0.5 °C；
   30 °C 进水、1.3 L/min 下平均介电液温 43.4 °C → 41.2 °C；CFD 预测 43.8 / 41.3 °C。
6. `11779785` Coupled Thermo-Mechanical Characterization of a Thermal Interface Material Gap Pad for **Top-Side-Cooled Power Devices**（完整题名）。
   Ismail Recepi[first]，Division Power Electronics，末位 Mollov。BLT–Rth–k_eff 压缩依赖关系，**摘要无具体数值**。
7. `11779765` A Method for Measuring Junction-to-Case Thermal Resistance in Bottom-Side-Cooling Packages。Julio Brandelero[first]，
   STMicroelectronics SA，末位 Crouard。GaN 器件，PF 8x8 / TOLL / DPAK；**无具体数值**。
8. `11779745` AI-Driven, Non-Parametric Geometry Optimization for Heat Sink Design。Achref Rabhi[first]，Synopsys Inc.，末位 Berg。
   SoC 散热算例；相对铝直翅基准最高温降 4 °C、质量减 13%。
9. `11779807` Lumped-Parameter Modelling of PCM-Integrated Heat Sinks with Experimental Validation。**Michiel De Paepe**
   （Crossref 交存首位同时为末位）、Ghent University。分布式冷却模型使平均绝对误差 0.2470 °C → 0.1524 °C，均方根误差 0.3270 °C → 0.2163 °C。
10. `11779729` A Comparative Study of Heat Conduction-Based Numerical Models for Vapor Chamber Thermal Analyses。Ahmet ÇÖMEZ[first]
    （Crossref 单位串为空），末位 Uysal。
11. `11779806` Evaluation of the Cooling Behavior of Different Cooling Concepts for Two-Phase Approaches Under the Influence of
    Mechanical Vibrations。Plamen Ernst[first]，HENSOLDT Sensors GmbH，末位 Rohmann。脉动热管平均热阻 0.15 K/W。
12. `11779754` Validated Parametric MOR Approach for Thermal Modeling of Semiconductor Switches。Lorenzo Codecasa[first]，
    Politecnico di Milano, DEIB，末位 D'Amore。
13. `11779787` Thermal-Hydraulic Analysis of Miniaturized Loop Heat Pipe。Kelvin Guessi Domiciano[first]，Federal University of Santa
    Catarina，末位 Henriques Mantelli。最优充液率 59%，最小热阻 1.00 ± 0.08 °C/W。
14. `11779804` Modelling of Spatially Varying Thermal Contact Conductance in Bolted Electronic Package Heat Sink Joints（完整题名）。
    Ajul E[first]，Indian Institute of Technology Kanpur，末位 Chanda。
15. `11779746` Heatspreading from a Small Source on a Thick Plate。Wendy Luiten[独著]，WLC。解析模型。

说明：15 条摘要可得性均为 OpenAlex 有、Crossref 未逐条核。去重核对均不在已报清单。

## 排除说明
窗口内另有大量电池热管理、光伏、涡轮叶片、通用换热器、建筑 HVAC、数据中心电网/网络调度类条目，按覆盖面规则未收；
数据中心类 IEEE（`naps73692` 等）全为电网侧，未收。**窗口内没有分析师数字类条目。**

# Scout A（冷板仿真与设计）· 第 19 期候选清单

**检索与核验口径**
- 日期一律为 Crossref `created`，全部落在 2026-12-20 至 12-26。候选已与 `reported-index.md` 比对，均为新增。
- 摘要和单位取自 Crossref 或 OpenAlex 单篇元数据（脚本拉取，非检索页摘要）。没有读任何全文。
- 标「摘要零获取」的条目只有题录，不能引用任何性能数字。
- 扫过的前缀：10.1016、1109、1002、3390、1063、1088、1007、1080、1038、2139、21203、1021、1049、2514、1108、32604、3389、1177、1017、1103、47176。10.1115（ASME）窗口内为 0 条。
- arXiv 扫了 physics.flu-dyn、cs.CE 等，未检出与冷板直接相关的新稿。
- 原位 TIM BLT 测量、冷板结到液热阻原位测量：本期未检出专门论文。

## 一、强相关（有摘要和数字）

**A1 · 几何不确定性下微通道热沉流道的鲁棒拓扑优化**
- 标题：Robust Topology Optimization of Fluid Channels in Microchannel Heat Sinks Under Geometric Uncertainty
- 作者：Liangbing Guo; Zhan Kang
- 单位：State Key Laboratory of Structural Analysis, Optimization and CAE Software for Industrial Equipment Dalian University of Technology Dalian China
- 10.1002/nme.70520 | created 12-26 | Int. J. for Numerical Methods in Engineering（同行评审）
- 要点：制造误差用空间随机阈值投影表征，EOLE 降维，稀疏网格 PCE 传播，对平均基板温度的均值和标准差做伴随灵敏度。摘要无量化性能数字，只有数值算例。
- https://doi.org/10.1002/nme.70520 | 相关性：强

**A2 · 翼型针肋液冷热沉多目标优化**
- 标题：Multi-objective optimisation of airfoil pin-fin heat sinks for compact electronics cooling
- 作者：Karan Kumar; Mahmoud Eltaweel; Hamza Babar
- 单位：School of Physics, Engineering and Computer Science, University of Hertfordshire, Hatfield AL10 9AB, UK
- 10.1016/j.icheatmasstransfer.2026.113458 | 12-23 | Int. Comm. Heat Mass Transfer
- 要点：三维共轭传热 CFD 加 RSM，18 组设计；建模方法用自建直通道热沉实验验证（优化构型本身是否实测，摘要未说）。相对直翅基线：热最优 Nu +17.06%、压降 +51.58%；水力最优压降 -18.73%、Nu -12.52%；折中精修 Nu +4.17%、压降 -7.18%、PEC 1.068。
- https://doi.org/10.1016/j.icheatmasstransfer.2026.113458 | 相关性：强

**A3 · 可解释 ML 加物理关联式的微通道冷板设计（预印本）**
- 标题：Interpretable Machine Learning and Physics-Based Correlations for the Design of Micro-Channel Cold Plates
- 作者：Ece Aylı; Eyup Kocak
- 单位：Gazi University；Cankaya University
- 10.21203/rs.3.rs-11985174/v1 | 12-23 | Research Square，未经同行评审
- 要点：单元胞共轭传热仿真，用已发表实验数据验证。同流量下通道高度 0.4 增至 1.4 mm，热阻约 -40%、压降约 -80%；同泵功下热阻约 -57%。铝替铜热阻代价：中等设计 4–10%，最优设计 13–25%。物理关联式平均误差 4.5%（热阻）和 7.2%（压降），高斯过程代理 2.3% 和 3.2%。
- https://doi.org/10.21203/rs.3.rs-11985174/v1 | 相关性：强

**A4 · TSV 嵌入微针肋的 3D 层间液冷**
- 标题：Toward Ultra-High-Density Interconnects in 3D Interlayer Chip Cooling Using Segmented TSV-Embedded Micropin-Fins
- 作者：Geyu Yan; Muhannad S. Bakir
- 单位：Georgia Institute of Technology, Atlanta, GA, USA
- 10.1109/tcpmt.2026.3765930 | 12-21 | IEEE TCPMT（letter）
- 要点：分层硅片混合键合后刻蚀，在 TSV 周围形成微针肋。TSV 密度最高可提升 100 倍、氧化层电容降低 12.5 倍（原文措辞为 potential，是潜力值）。两层原型实验只确认结构和流道连续性，摘要没有热性能数据。
- https://doi.org/10.1109/tcpmt.2026.3765930 | 相关性：强

**A5 · SiC 固态断路器的直接接触两相冷却**
- 标题：Direct-Contact Two-Phase Cooling for Enhanced Overcurrent Capability of SiC MOSFET-Based Solid-State Circuit Breakers
- 作者：Zhihao Zhou; Ziyu Yu; Sihui Hong; Zan Wu
- 单位：Zhejiang University, Hangzhou, China
- 10.1109/tpel.2026.3767905 | 12-24 | IEEE TPEL（letter）
- 要点：封装集成、氟化液近芯片沸腾。实验：3 倍额定电流下耐受时间从 0.069 s 到 3.406 s（近 50 倍）。
- https://doi.org/10.1109/tpel.2026.3767905 | 相关性：强（瞬态工况）

**A6 · SiC 模块 Shower Power 热沉按热点分区优化**
- 标题：Hotspot-Guided Regionalized Multi-Objective Optimization of Shower Power Heat Sinks for Automotive SiC Power Modules
- 作者：Huidong Huang; Jun Zhao; Chunyang Man; Wubin Kong; Tong Wu; Yong Kang
- 单位：Huazhong University of Science and Technology, Wuhan, China；On Semiconductor Corporation Scottsdale
- 10.1109/ciycee72717.2026.11829450 | 12-21 | 会议 CIYCEE 2026
- 要点：热点区缩小过流截面提速，冷区放宽降阻。实验称可降低结到流体热阻和结温不均（前提是热点识别准确），摘要无数字。
- https://doi.org/10.1109/ciycee72717.2026.11829450 | 相关性：强

**A7 · 高速温敏漆热成像用于相变传热原位测温（表征角度）**
- 标题：High-speed temperature-sensitive paint thermography for phase change studies: Droplet impact and pool boiling of a dielectric fluid
- 作者：Zhongqi Liu; Yan Yan; Wenxuan Pu; Xiaolong Ma; Dongsheng Wen
- 单位：Technical University of Munich
- 10.1016/j.ijheatmasstransfer.2026.129942 | 12-23 | IJHMT
- 要点：ITO/蓝宝石加热器加 TSP 和金膜；4000 Hz，15.5 µm/像素，有效空间分辨率约 45 µm；工质 Novec 649；分辨约 0.5 ℃ 温度振荡；气泡合并时局部热流 +87%。
- https://doi.org/10.1016/j.ijheatmasstransfer.2026.129942 | 相关性：中（浸没沸腾测量方法，非冷板）

## 二、强或中相关，但摘要零获取

以下 ScienceDirect 条目 Crossref 和 OpenAlex 均无摘要。

| # | 标题 | 作者 | 单位原串 | DOI / created / 期刊 | 相关性 |
|---|---|---|---|---|---|
| B1 | Thermo-hydraulic optimisation of a parallel microchannel heat sink using experiments, CFD, and surrogate-based design | Md Motiur Rahaman; Harikrishnan K.; Nishan N.S.; A.R. Anand; Sarit K. Das; Arvind Pattamatta | IIT Madras 机械系；Thermal Systems Group, U R Rao Satellite Centre, ISRO | https://doi.org/10.1016/j.ijthermalsci.2026.111622 / 12-24 / IJTS | 强 |
| B2 | Subcooled flow boiling heat transfer and interlayer gap effects in an ultrathin manifold micro pin-fin channel heat sink | Jihanlin Tan; Luyao Liu; Shengzhi Yu; Hongtao Liu; Jing Luo; Jiguo Tang | Sichuan University 水利国重；Wuhan Second Ship Design and Research Institute | https://doi.org/10.1016/j.icheatmasstransfer.2026.113476 / 12-24 / ICHMT | 强（MMC 两相） |
| B3 | InstaEvent: Event-based mapping of flow boiling instabilities and pressure drop | Sanghyeon Chang; Yoonjin Won | UC Irvine（机械与航空航天系、电气与计算机系） | https://doi.org/10.1016/j.applthermaleng.2026.134397 / 12-21 / ATE | 中（两相不稳定性测量；标题未提芯片或冷板） |
| B4 | Thermal design of chip modules: From single-chip thermal resistance control to multi-chip layout optimization | Rui-Qi Zhang; Ben-Hao Yin; Da Shi; Jia-Hao Zhu; Shen Du | Xi'an Jiaotong University 能动学院热流科学与工程教育部重点实验室 | https://doi.org/10.1016/j.applthermaleng.2026.134523 / 12-21 / ATE | 中 |
| B5 | Thermal performance of aluminum–water vapor chambers with a hierarchical perforated mesh wick for high heat flux electronics | Zhiwen Zhou; Yong Tang; Runxing Cai; Shiwei Zhang; Jianguo Lei; Heng Tang | 待确认（元数据无单位） | https://doi.org/10.1016/j.ijthermalsci.2026.111637 / 12-26 / IJTS | 中（均热板） |
| B6 | Multi-Objective Optimization of Rib Geometry in Venturi Microchannels for Al₂O₃ Nanofluid Cooling of High-Heat-Flux Electronics | Yi Jin; ping liu; Yusheng Qiu | 待确认 | https://doi.org/10.1016/j.tca.2026.180595 / 12-25 / Thermochimica Acta | 中 |
| B7 | Thermo-hydraulic characteristics of confined jet impingement cooling with an inclined orifice plate | Mehmet Berkant Özel 等 7 人 | Sakarya University；Tarsus University | https://doi.org/10.1016/j.icheatmasstransfer.2026.113477 / 12-22 / ICHMT | 弱至中（标题未提电子，按覆盖面规则建议慎收） |

## 三、中或弱相关（有摘要，备选）

- **C1** Synergistic enhancement of chip–heat sink contact heat transfer by conical protrusion microstructure arrays and thermal interface materials: Thermal bottleneck migration
  - Qingsong Song; Yinuo Di; Yifei Shi; Hongtao Li; Yunguang Ji | School of Mechanical Engineering, Hebei University of Science and Technology
  - https://doi.org/10.1016/j.csite.2026.108835 | 12-21 | Case Studies in Thermal Engineering
  - 仿真（COMSOL 6.2，与已发表功率模块实测最大偏差 3.25%）。20 W、21×21 阵列，TIM 导热 0.5 到 3.0 W/(m·K)，芯片最高温 -34.72 K，接触区热阻占比 45.6% 降到 11.3%；铜热沉薄 TIM 对照下峰值温度仅 -1.487 K、热阻 -2.134%。
  - 相关性：中（TIM 与界面）
- **C2** A data-driven statistical and machine-learning framework for optimizing jet impingement boiling on micro-pin-fin surfaces
  - Seyed Hamed Godasiaei; Pouyan Talebizadehsardari; Amir Keshmiri | Xi'an Jiaotong University；University of Manchester；Mansim；University of Nottingham
  - https://doi.org/10.1038/s41598-026-84945-7 | 12-21 | Scientific Reports
  - 工质 HP-1，实验数据训练 GRU/LSTM/RNN/CNN，GRU 最好：MAE 0.3406、RMSE 0.5409、SMAPE 4.89%（摘要未给物理单位）。壁面过热度影响最大。
  - 相关性：中
- **C3** Junction Temperature Prediction Method for IGBT Modules Based on Thermal State-space Module
  - Peng Yang; Ran Yao; Hui Li; Francesco Iannuzzo; Wei Lai; Xin Chen; Fusheng Wang | Chongqing University；Politecnico di Torino
  - https://doi.org/10.1109/pset70807.2026.11834048 | 12-22 | 会议 PSET
  - 模态截断降阶，对比有限元平均相对误差 0.32%（恒定热源）、0.53%（功率循环）。
  - 相关性：中（ROM）
- **C4** SiC Power-Device Junction Temperature Monitoring for High-Power-Density Aviation Motor Drives
  - Bin Luo; Hongling Guo | Shaanxi University of Science & Technology
  - https://doi.org/10.1109/ciycee72717.2026.11829703 | 12-21 | 会议 CIYCEE
  - 三维热仿真辨识低阶热网络，仅数值验证，无数字。相关性：弱至中
- **C5** Triplet‐Triplet Annihilation Upconversion Thermometric Film for Thermal Imaging of Microelectronic Devices
  - Shuwei Sun 等 10 人 | 中科院大学、中科院新疆理化所、新疆大学等（原串较长，元数据截断，需复核）
  - https://doi.org/10.1002/adom.72240 | 12-24 | Advanced Optical Materials
  - 强度比测温灵敏度 5.01% K⁻¹（30–350 K），寿命法 11.86% K⁻¹（300–350 K），80×80 µm 视场原位测温。相关性：弱至中
- **C6** Numerical Investigation on Thermal Management of Modern 5.5D Architecture in Electronic Packaging
  - Siddharth Nagarajan; Kondapalli Venkatasubbaiah | Becton Dickinson Technology Campus India；IIT Hyderabad
  - https://doi.org/10.1002/jtse.70042 | 12-24
  - Icepak 共轭传热。8 W、5 CFM 风冷下结温超 250 °C；加冷板最高温最多 -38%，板侧导热约增 2.4 倍。相关性：中（以风冷为主）
- **C7** Flow boiling heat transfer and pressure drop in a wavy minichannel heat sink: An experimental study
  - Fadi Alnaimat; Abdul Hanan; Bobby Mathew | United Arab Emirates University
  - https://doi.org/10.1016/j.tsep.2026.105071 | 12-20 | TSEP
  - 去离子水，入口 80–90 °C，质量流速 54–135 kg/m²·s，热流 11.61–29.67 kW/m²；最大平均换热系数超 7.45 kW/m²·K。热流很低。相关性：弱
- **C8** Latent Thermal Energy Storage for Passive Electronics Cooling: Numerical Investigation of a Novel Through-Fin Heat Sink with Salt-Hydrate Phase Change Materials
  - Selman Djeffal 等 6 人 | National Polytechnic School of Constantine；CRTI；University of Kerbala；University of Gävle 等
  - https://doi.org/10.3390/en19246253 | 12-21 | Energies
  - 树莓派 5、8.2 W，9.4 g 盐水合物相变材料使不降频时间从 12.5 到 25.9 min（25 °C）。相关性：弱（被动散热）
- **C9 电池液冷板（视本期是否需要）**
  - Thermal Management of Prismatic Lithium-Ion Battery Module Using a Leaf-Vein Liquid Cooling Configuration。Haiyan Dai; Qingwei Cheng; Xizhi Hu | Guangzhou City University of Technology；South China University of Technology。https://doi.org/10.3390/wevj17120676，12-21。仿真，优化后峰值 313.52 K、温差 0.27 K。
  - 以下三篇摘要零获取：https://doi.org/10.1016/j.est.2026.126438（骨小梁点阵液冷板，12-21）；https://doi.org/10.1016/j.est.2026.126536（龟甲流道，12-24）；https://doi.org/10.1016/j.applthermaleng.2026.134562（微通道纳米流体与相变浆料，12-21）。相关性：弱至中

## 四、已看过、建议不收
- 10.1109/access.2026.3766915（COMSOL-PPO 拓扑优化）：对象是钨热控结构的电热与辐射响应，不是冷板或芯片散热。
- 10.1016/j.applthermaleng.2026.134560、ijheatmasstransfer.2026.130005、130064（TPMS 主动冷却与换热器）、130069（转弯通道自组织结构）：标题未涉及冷板或电子散热，且无摘要。
- 10.1109/ei271793.2026.11830708：农用无人车电控箱风冷。
- 10.3390/en19246281（GaN FET 瞬态热阻抗，风冷与自然对流）、10.1109/ames69632.2026.11839457（铝基板直写电路加热沉拓扑减重 23%）：有实验，但与冷板关系很弱。
- 10.1016/j.ijheatmasstransfer.2026.130043（双亲疏水表面池沸腾）、icheatmasstransfer.2026.113501（HFE-7100 激光表面池沸腾，无摘要）、ijheatmasstransfer.2026.129984（超薄热管，无摘要）：属沸腾表面或热管研究，需要时可补。
- 10.1016/j.micrna.2026.209095（SiC/GaN 热界面材料，无摘要）：偏材料综述方向，体裁未核实。

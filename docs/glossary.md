# 术语表

散热方案周报中常见的缩写与术语。随各期内容持续补充。

| 缩写 | 全称 | 说明 |
| --- | --- | --- |
| TO | Topology Optimization | 拓扑优化，用于生成高效流道 / 结构布局 |
| ECAM | Electrochemical Additive Manufacturing | 电化学增材制造，可室温成形纯铜复杂流道 |
| AM | Additive Manufacturing | 增材制造（3D 打印）总称 |
| LPBF | Laser Powder Bed Fusion | 激光粉末床熔融，金属 3D 打印工艺 |
| MCHS | Microchannel Heat Sink | 微通道散热器 |
| MLCP | Microchannel Liquid Cold Plate | 微通道液冷板 |
| MIMO | Multiple-Input Multiple-Output | （冷板语境）多进多出流道构型 |
| SISO | Single-Input Single-Output | 单进单出流道构型 |
| CDU | Coolant Distribution Unit | 冷却液分配单元 |
| TDP | Thermal Design Power | 热设计功耗 |
| PEC | Performance Evaluation Criterion | 综合换热性能评价指标 |
| CNC | Computer Numerical Control | 数控加工 |
| CTO | Convective heat transfer Topology Optimization | 对流换热拓扑优化：以场协同理论显式刻画换热系数的 TO（第 6 期） |
| D2C | Direct-to-Chip (liquid cooling) | 直触芯片液冷，冷板贴合芯片封装 |
| FSW | Friction Stir Welding | 搅拌摩擦焊，固相焊接冷板/盖板，热变形小 |
| CHT | Conjugate Heat Transfer | 共轭传热：固体导热与流体对流耦合求解 |
| PINN | Physics-Informed Neural Network | 物理信息神经网络，将控制方程残差并入损失函数 |
| BTMS | Battery Thermal Management System | 电池热管理系统；其液冷板热源为面状电芯，与芯片冷板工况不同（第 7 期） |
| Fc | Field Synergy Number | 场协同数：以速度场与温度场夹角刻画对流换热的协同程度（第 6/7 期） |
| M-FFF | Metal Fused Filament Fabrication | 金属熔融沉积成形：金属丝材挤出成形后脱脂烧结，可成形铜冷板（第 7 期） |
| BESS | Battery Energy Storage System | 电池储能系统；NVIDIA DSX Ready 首批两品类之一（另一为 CDU，第 7 期） |
| RDHx | Rear Door Heat Exchanger | 后门换热器，机柜门内置液-气换热盘管（第 7 期） |
| D2S | Direct-to-Silicon (liquid cooling) | 直触硅液冷：冷却液直接接触芯片背面微结构，跳过 TIM 与盖板（第 7 期） |
| MPF | Micro-Pin-Fin | 微针肋：冷板/热沉内的微尺度柱状扰流结构，截面可为圆形、菱形等（第 8 期） |
| ATD | Approach Temperature Difference | 趋近温差：CDU 一二次侧的进出口温差指标，CDU 制冷量必须连同 ATD 工况一起引用才有意义（第 8 期） |
| GWP | Global Warming Potential | 全球变暖潜能值；低 GWP 制冷剂如 R1233zd(E)、R1234ze(E)、R1234yf（第 8 期） |
| NPN | NVIDIA Partner Network | NVIDIA 合作伙伴网络；「电源与散热解决方案」为其品类之一（第 8 期） |
| 㶲耗散 | Entransy Dissipation | 传热能力耗散，用于刻画换热过程不可逆性的判据，常与场协同、熵产并用（第 8 期） |
| minichannel | Minichannel | 小通道：水力直径量级大于微通道（microchannel），二者非同义，不可混用（第 8 期） |
| HTMMC | Hierarchical-Tapered Manifold Microchannel (cold plate) | 分级渐缩歧管微通道冷板：歧管分级 + 流道渐缩的组合构型（第 9 期） |
| TMC | Traditional/straight MicroChannel | 常规直微通道，作为冷板构型寻优的对照基准（第 9 期） |
| HBM | High Bandwidth Memory | 高带宽存储；与逻辑芯片并置于 2.5D 封装内，形成非均匀热源（第 9 期） |
| CHF | Critical Heat Flux | 临界热流密度：两相冷却器失效前可承受的最大热流（第 9 期） |
| ONB | Onset of Nucleate Boiling | 核态沸腾起始：两相冷板裕量取法的关键位置量（第 9 期） |
| CIO | Copper Inverse Opal | 铜反蛋白石：多孔铜吸液芯结构，用于毛细驱动两相冷却（第 9 期） |
| CWM | Copper Wire Mesh | 铜丝网：充当三维歧管，把供液与排汽解耦（第 9 期） |
| POD | Proper Orthogonal Decomposition | 本征正交分解：把温度场压缩为少数模态，供代理模型快速重构（第 9 期） |
| MTL-ANN | Multi-Task Learning Artificial Neural Network | 多任务学习人工神经网络：一网同时输出多个目标与场量（第 9 期） |
| TPMS | Triply Periodic Minimal Surface | 三周期极小曲面：换热器常用的周期性曲面结构（第 9 期） |
| FVM | Finite Volume Method | 有限体积法：CFD 常用离散方法，常作代理模型误差的真值基准（第 9 期） |
| GP | Gaussian Process | 高斯过程：代理建模与寻优常用的概率回归方法（第 9 期） |
| AOP | Advance Online Publication | 在线先行发表：已接收上线但尚无卷期（第 9 期） |
| ORv3 | Open Rack v3 | OCP 的第三代开放机架规范；机架内 CDU 与电源架按该规范给容量档（第 10 期） |
| OSFP | Octal Small Form-factor Pluggable | 八通道可插拔光模块封装；其功耗已逼近风冷极限，成为冷板新的覆盖对象（第 10 期） |
| QD | Quick Disconnect | 快接头：液冷回路的可插拔流体接口件，与冷板并列为接口层（第 10 期） |
| L2L | Liquid-to-Liquid | 液-液型（CDU），一二次侧均为液体，区别于液-气型（第 10 期） |
| UTVC | Ultrathin Vapor Chamber | 超薄均热板：厚度亚毫米级，内部吸液芯厚度受限（第 10 期） |
| SOA | Safe Operating Area | 安全工作区：器件在给定温度限值下可用的功率-工况区域（第 10 期） |
| cGAN | Conditional Generative Adversarial Network | 条件生成对抗网络：按工况条件直接生成拓扑与场的生成式模型（第 10 期） |
| FiLM | Feature-wise Linear Modulation | 逐特征线性调制：把工况等条件注入网络中间层的条件化手段（第 10 期） |
| IoU | Intersection over Union | 交并比：衡量生成拓扑与参考拓扑的几何重合度（第 10 期） |
| SSIM | Structural Similarity Index Measure | 结构相似性指数：衡量生成温度场与参考场的结构一致度（第 10 期） |
| AR | Aspect Ratio | 宽高比：微通道截面的宽与高之比，是降阶模型适用性的主要分界量（第 10 期） |
| VTLM | Versatile Two-Layer Model | 两层降阶模型：把三维共轭传热降为两层耦合二维场，高度方向用封闭式补偿（第 10 期） |
| AO-ABPF | Alternating-Orientation Arched-Bridge Pin-Fin | 交替取向拱桥形针肋：混合微通道热沉的针肋构型（第 10 期） |
| ICs | Interconnectors | 互连通道：在相邻微通道之间开通的横向流道，使横流成为强化手段（第 10 期） |
| SLM | Selective Laser Melting | 选区激光熔化：金属粉末床激光逐层熔化成形，常用 AlSi10Mg（第 11 期） |
| BCC | Body-Centered Cubic (lattice) | 体心立方点阵：增材冷板内用于减重与扰流的点阵单胞（第 11 期） |
| VOF | Volume of Fluid | 流体体积法：两相界面追踪的主流数值方法（第 11 期） |
| CSF | Continuum Surface Force | 连续表面力模型：把表面张力折算为体积力源项（第 11 期） |
| SST | Shear Stress Transport | 剪应力输运：k–ω 湍流模型的一种变体（第 11 期） |
| TSV | Through-Silicon Via | 硅通孔：3D-IC 中贯穿硅片的垂直互连，兼作热通路（第 11 期） |
| RDL | Redistribution Layer | 再布线层：芯片/封装内重新分布 I/O 的金属布线层（第 11 期） |
| HB | Hybrid Bonding | 混合键合：介质与金属同时直接键合的无凸点互连（第 11 期） |
| TDTR | Time-Domain Thermoreflectance | 时域热反射：泵浦-探测法测薄膜与界面热性质（第 11 期） |
| SSTR | Steady-State Thermoreflectance | 稳态热反射：稳态加热下由反射率变化反演热导率（第 11 期） |
| DLC-2 | Direct Liquid Cooling, 2nd gen | Supermicro 的第二代直接液冷栈名称（厂商命名，第 11 期） |
| BBU | Battery Backup Unit | 机架级电池备电单元，用于替代常规 UPS（第 11 期） |
| ODP | Ozone Depletion Potential | 臭氧消耗潜值：制冷剂/介电液对臭氧层破坏能力的相对指标（第 12 期） |
| BPE | Bound Powder Extrusion | 粘结粉末挤出：金属粉末与粘结剂混合挤出成形，再脱脂烧结；与 M-FFF 同一路线（第 12 期） |
| NPC | Neutral-Point Clamped | 中点钳位：三电平功率变换器的一种拓扑（第 12 期） |
| DPWM | Discontinuous Pulse-Width Modulation | 断续脉宽调制：影响功率模块损耗分布的调制策略（第 12 期） |
| ORW | Open Rack Wide | OCP 的宽机架规格，用于双宽 AI 机架（第 12 期） |
| DCEC | (two-phase) Direct-to-Chip Evaporative Cooling | 两相直触芯片蒸发冷却：冷却液在贴芯片的冷板内蒸发相变带走热量（第 13 期；**原文全称带 two-phase**） |
| NITEC | Nanofluidic Ionic Thermoelectric energy Conversion | 纳流体离子热电能量转换：靠纳流道内离子的热扩散产生电势，用于余热取能（第 13 期） |
| MCJHS | Microchannel array Jet impingement Heat Sink | 阵列射流冲击与微通道复合热沉（第 13 期原文缩写） |
| TPF | Thermal Performance Factor | 热性能因子：换热增益与流动阻力代价的综合评价量（第 13 期） |
| LBM | Lattice Boltzmann Method | 格子 Boltzmann 方法：以离散速度分布函数演化求解流动与相变的介观方法（第 13 期） |
| l.u. | lattice unit | 格子单位：LBM 中的无量纲长度单位，**不经换算不等于物理尺寸**（第 13 期） |
| pPUE | partial Power Usage Effectiveness | 局部能源使用效率：只统计某一边界（如服务器级）内的总功耗与 IT 功耗之比（第 13 期） |
| WUE | Water Usage Effectiveness | 水使用效率：数据中心年耗水量与 IT 能耗之比（第 13 期） |
| VPD | Vertical Power Delivery | 垂直供电：供电模块置于负载正下方以缩短供电路径的板级架构（第 13 期） |
| OAC | Open Adapter Card | OCP 的开放适配卡规格（第 13 期） |
| UQD | Universal Quick Disconnect | 通用快断接头：液冷回路免工具插拔、断开自密封的接头（第 13 期） |
| RCU | Rack Containment Unit | 机架容纳单元：在机架处捕获残余热并送入冷却回路的风冷封闭单元（第 13 期） |
| RPP | Remote Power Panel | 远程配电盘：机房内二次配电盘，向机架分路供电（第 13 期） |
| MCCB | Molded Case Circuit Breaker | 塑壳断路器（第 13 期） |
| PFAS | Per- and Polyfluoroalkyl Substances | 全氟与多氟烷基物质：受监管的含氟化合物族，冷却液合规的关键约束（第 13 期） |
| HT1 | NSF Category HT1 | NSF 对**可能偶发接触食品**的传热流体设立的注册类别，**不等同于可食用**（第 13 期） |
| TIM | Thermal Interface Material | 热界面材料：填充芯片与冷板之间空隙以降低接触热阻（第 13 期） |
| MEMS | Micro-Electro-Mechanical Systems | 微机电系统：以半导体工艺制作的微型传感器与执行器（第 13 期） |
| TGV | Through-Glass Via | 穿玻璃通孔：贯穿玻璃转接板的导电/导热通道，填铜后可强化垂直导热（第 14 期） |
| RPI 壁面沸腾模型 | Rensselaer Polytechnic Institute wall boiling model | CFD 中常用的壁面沸腾热流分配模型，把壁面热流分为对流、淬火与蒸发三部分（第 14 期） |
| PG25 | 25% Propylene Glycol–Water Mixture | 25% 丙二醇水溶液：液冷二次侧常用工质，兼顾防冻与传热（第 14 期） |
| Ra / Rz | Roughness Average / Maximum Height of Profile | 表面粗糙度参数：Ra 为轮廓算术平均偏差、Rz 为轮廓最大高度；冷板接触面常需同时标注（第 14 期） |
| DBC | Direct Bonded Copper | 直接键合铜基板：功率模块中兼任电气绝缘与导热的陶瓷覆铜基板（第 14 期） |
| AMB | Active Metal Brazed (substrate) | 活性金属钎焊基板：功率模块陶瓷基板的另一种工艺路线，与 DBC 并列（第 14 期） |
| CMM | Coordinate Measuring Machine | 三坐标测量机：冷板平面度等几何量的尺寸检验手段，非热性能测试（第 14 期） |
| PoC | Proof of Concept | 概念验证：尚未量产、未发货的验证性样机或展品（第 14 期） |
| ATS | Automatic Transfer Switch | 自动切换开关：CDU 等设备内置的双路供电自动切换部件（第 14 期） |
| W–Cu | Tungsten–Copper | 钨铜合金：高热导率且热膨胀系数可调，用作大功率半导体激光 bar 封装的热扩展基板（第 14 期） |
| LDL | Liquid Delivery Layer | 液体输送层：两相直触蒸发冷板中位于微柱阵列供液侧的一层，其高度与润湿性决定液体分配（第 15 期） |
| DPC | Direct-Plated Copper | 直接镀铜：在陶瓷基板上以电镀方式长出铜层/铜微通道的加成工艺路线，区别于减材加工后再贴合（第 15 期） |
| LTCC | Low-Temperature Co-fired Ceramic | 低温共烧陶瓷：可内埋流道与布线的陶瓷基板工艺（第 15 期） |
| SLA | Stereolithography Apparatus | 立体光固化增材制造；本刊语境用于氧化铝陶瓷热沉成形（第 15 期，原文即写作 SLA） |
| SLS | Selective Laser Sintering | 选择性激光烧结；⚠️ 用于金属还是非金属须按原文判定，不可默认金属（第 15 期） |
| MCPM | Multi-Chip Power Module | 多芯片功率模块（第 15 期） |
| TPICS | Two-Phase Immersion liquid Cooling System | 两相浸没液冷系统（第 15 期） |
| TPI | Thermal Performance Index | 热性能指数：⚠️ **非通用指标**，第 15 期固-固 PCM 一文为作者自定义的六项指标归一化加权合成量，分等权与应用导向两套权重，权重数值未公开 → 不具跨文献可比性（第 15 期） |
| RSM | Response Surface Methodology | 响应面法：以少量样本拟合响应面后再寻优（第 15 期） |
| NSGA-II | Non-dominated Sorting Genetic Algorithm II | 带非支配排序的多目标遗传算法（第 10 期 cGAN 文、第 15 期两文） |
| TOPSIS | Technique for Order Preference by Similarity to an Ideal Solution | 逼近理想解排序法：从 Pareto 前沿里挑单一折中解的常用决策方法（第 15 期） |
| ANN | Artificial Neural Network | 人工神经网络（第 15 期；另见 MTL-ANN） |
| BTE | Boltzmann Transport Equation | （声子）玻尔兹曼输运方程：亚连续尺度导热的控制方程（第 15 期线索条目） |
| SS-PCM | Solid–Solid Phase Change Material | 固-固相变材料：相变不经液相，无泄漏与封装问题（第 15 期） |
| RTD | Resistance Temperature Detector | 热电阻温度传感器，可内嵌在热测试载体中做原位测温（第 16 期）|
| TTV | Thermal Test Vehicle | 热测试载体，模拟芯片发热的标准试件（第 16 期）|
| BLT | Bond Line Thickness | 键合层厚度，TIM 装配后的实际厚度（第 16 期）|
| CTE | Coefficient of Thermal Expansion | 热膨胀系数，与封装翘曲直接相关（第 16 期）|
| TEC | Thermoelectric Cooling / Cooler | 热电制冷（帕尔贴），可双向加热/制冷（第 16 期）|
| COP | Coefficient of Performance | 性能系数，制冷量与耗功之比（第 16 期）|
| EHD | Electrohydrodynamic | 电流体动力，以电场驱动介电液流动（第 16 期）|
| TCC | Thermal Contact Conductance | 接触热导，界面单位面积传热能力（第 16 期）|
| LHS | Latin Hypercube Sampling | 拉丁超立方抽样，多参数实验/仿真取样法（第 16 期）|
| QSFP-DD / QSFP-28 | Quad Small Form-factor Pluggable Double Density / 28 | 光模块封装规格（第 16 期）|
| MOR | Model Order Reduction | 模型降阶，用于紧凑热模型（第 16 期）|
| PF | Pin-Finned (surface) | 针肋面（第 16 期，与既有 Fc 场协同判据无关）|
| S-SVW-Mchs | Short Stepwise Varying Width Microchannel heat sink | 短阶梯变宽微通道热沉（第 16 期）|
| Tesla 阀 | Tesla valve | 无活动件的单向流阻结构，用于微流道整流（第 16 期）|
| NTC | Negative Temperature Coefficient (thermistor) | 负温度系数热敏电阻，本期用于功率模块片上测温（第 17 期）|
| PEC | Performance Evaluation Criterion | 性能评价准则，权衡换热增益与流阻代价（第 10 期起沿用，第 17 期再现）|
| CSAM | Cold Spray Additive Manufacturing | 冷喷涂增材制造，固态沉积、不熔化基材（第 17 期，候选未收）|
| GNP | Graphene Nanoplatelets | 石墨烯纳米片（第 17 期，候选未收）|
| LP-DED | Laser Powder Directed Energy Deposition | 激光送粉定向能量沉积（第 17 期，候选未收）|
| WEDM | Wire Electrical Discharge Machining | 电火花线切割（第 17 期，挂账条目）|
| IDETC-CIE | International Design Engineering Technical Conferences and Computers and Information in Engineering Conference | ASME 设计工程技术会议（第 17 期）|
| IMECE | International Mechanical Engineering Congress and Exposition | ASME 国际机械工程大会（第 17 期）|

| FNO | Fourier Neural Operator | 傅里叶神经算子：在频域学习算子映射，用于建模进出口间的全局水力耦合（第 18 期）|
| SDF | Signed Distance Function | 符号距离函数：以到壁面的带符号距离编码自由形态几何边界（第 18 期）|
| MAPE | Mean Absolute Percentage Error | 平均绝对百分比误差（第 18 期）|
| FOM | Figure of Merit | 综合评价因子：权衡换热收益与泵功代价的无量纲比值（第 18 期）|
| OHP | Oscillating Heat Pipe | 振荡热管（第 18 期，ThermAvant 主营产品）|
| VC | Vapor Chamber | 均热板（第 18 期）|
| PBF-LB/M | Laser-Based Powder Bed Fusion of Metals | 金属激光粉末床熔融的 ISO/ASTM 规范写法，等同 LPBF（第 18 期）|
| MDC | Modular Data Center | 模块化数据中心（第 18 期，候选未收）|
| SSCB | Solid-State Circuit Breaker | 固态断路器（第 19 期，SiC MOSFET 直接接触两相冷却）|
| SPIC | Single-Phase Immersion Cooling | 单相浸没冷却（第 19 期）|
| TSP | Temperature-Sensitive Paint | 温敏漆：涂覆于加热面、以发光强度随温度变化实现壁面测温（第 19 期）|
| SAT | Sodium Acetate Trihydrate | 三水合醋酸钠，盐水合物相变材料芯材（第 19 期）|
| CFM | Cubic Feet per Minute | 立方英尺每分钟，风量单位（第 19 期，5.5D 封装风冷算例）|
| TME-FOM | Thermal–Mechanical–Economic Figure of Merit | 热-力-经济品质因数（第 19 期）|
| DIA | Compressed Diagonal (storage format) | 压缩对角稀疏矩阵存储格式（第 19 期，CUTh-Solver）|
| SpMV | Sparse Matrix–Vector multiplication | 稀疏矩阵-向量乘（第 19 期）|
| ARD | Automatic Relevance Determination | 自动相关性判定，高斯过程核的各维长度尺度独立学习（第 19 期）|
| FSU-FNO | 全称待确认 | ThermArena 所对标的最强单模型基线，属傅里叶神经算子（FNO）一族；原文仅以该简称出现，未展开全称（第 19 期）|

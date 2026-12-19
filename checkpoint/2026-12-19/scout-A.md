# Scout A 回传（冷板仿真与设计，第 18 期，窗 2026-12-13~12-19，另扫 12-10~12-12）

方法：Crossref 前缀（10.1016/10.1109/10.1115/10.1063/10.1007/10.1002/10.3390/10.1049/10.1080）× 14 个 query.title 关键词拉取后过滤；再用 OpenAlex 单篇端点取摘要与单位；并扫 arXiv。
去重：下列 DOI / arXiv id 均不在 reported-index 里。（该 scout 自述 excluded-numbers 只读到第 857/1056 行。）
⚠️ 判窗注意：**Crossref 对 Elsevier 条目的 created 常早于 OpenAlex 的 created_date，以 Crossref 为准**。OpenAlex 对 134264、134462、143545 报的 created 是 2026-06/08（疑为预印本合并），**Crossref created 才是 12-14~12-18**。
本周窗内 IJHMT / ICHMT / ATE / Energy 条目几乎全是 Elsevier in-press、摘要零获取（已试 OpenAlex 单篇端点 + Crossref；ScienceDirect 不可达）。

## 一、摘要已获取（数字可引）

### 【A1】GeoLGC-Net：微通道冷板拓扑评估的多任务代理模型
- DOI 10.1109/hpcc71871.2026.00208；created 2026-12-18（会议论文，**OpenAlex pub_date 为 2026-10-01，不得写成 12 月会议**）
- 作者与单位（OpenAlex raw）：Junlun Shi — Guangxi Academy of Artificial Intelligence, Nanning, China；Guangxi Normal University, Guilin, China。Zeyu Jiang — Ocean University of China, Qingdao, China。Jiayang Zeng — Guangxi Normal University, Guilin, China。Bing He — Guangxi Normal University。Binghai Wen — Guangxi Academy of Artificial Intelligence；Guangxi Normal University。**通讯作者 OpenAlex 全为 false。**
- 摘要全文：The power density and integration complexity of artificial-intelligence chips continue to increase, making liquid cooling an important constraint in high-performance computing platforms. To accommodate nonuniform heat loads and compact packaging, microchannel cold plates increasingly adopt free-form, non-parametric topologies. Each candidate topology, however, must be evaluated in terms of local flow distribution, low-velocity regions, and overall pressure drop; calling a high-fidelity solver for every candidate is costly for large-scale screening. This paper presents the Geometry-Aware Local–Global Consistent Network (GeoLGC-Net). Multiscale convolutions extract local structures, a Fourier neural operator (FNO) models the hydraulic coupling from inlet to outlet, and a signed distance function (SDF) encodes wall distance. A consistency constraint derived from the definition of low-velocity regions is used to jointly train the velocity and region heads. Supervisory data are generated offline with a lattice Boltzmann method (LBM) solver accelerated on a graphics processing unit (GPU). In controlled comparisons, replacing the convolutional bottleneck with the FNO reduces the pressure-drop mean absolute percentage error (MAPE) from 9.81% to 8.99%, while adding the SDF reduces the relative ℓ2 velocity-field error from 0.1501 to 0.1417. The model jointly predicts local and global flow responses under limited high-fidelity supervision while maintaining a suitable balance between accuracy and computational cost. The model provides a practical surrogate-modeling route between high-fidelity flow simulation and large-scale topology evaluation, supporting rapid screening and design optimization of microchannel cold plates.
- 覆盖面：摘要写明 "AI chips"、"microchannel cold plates"。
- 关键数字：压降 MAPE 9.81% → 8.99%（FNO 替换卷积瓶颈，消融对比）；速度场相对 ℓ2 误差 0.1501 → 0.1417（加入 SDF）。LBM 数据集规模与加速比摘要未给。
- ⚠️ **只预测流动（速度、低速区、压降），不含传热。** 去重：新增。

### 【A2】热驱动自适应结构用于液冷的综述
- A review of thermoactuated self-adaptive structures for liquid cooling applications
- DOI 10.1016/j.ijheatmasstransfer.2026.130041（IJHMT 276），created 2026-12-19（OpenAlex 标 hybrid OA）
- 作者与单位（OpenAlex raw）：Jaume Camarasa（通讯）— Sustainable Energy, Machinery, Buildings and Advanced Computing (SEMBAC) Research Group, Universitat de Lleida, Pere de Cabrera s/n, Lleida 25001, Spain。David Beberide — SEMBAC, Universitat de Lleida；Universal Smart Cooling S.L., Parc de Gardeny s/n, CeDiCo Building, Lleida 25003, Spain。Manel Ibáñez — SEMBAC, Universitat de Lleida。Luc G. Fréchette — UMI-LN2, Institut Interdisciplinaire d'Innovation Technologique (3IT), Université de Sherbrooke, Sherbrooke, Canada；Universal Smart Cooling S.L.。Jérôme Barrau — SEMBAC, Universitat de Lleida；Universal Smart Cooling S.L.。Montse Vilarrubí — SEMBAC, Universitat de Lleida；Universal Smart Cooling S.L.
- 摘要要点：Advanced microprocessors require high-performance cooling…；"emphasis on cold plates where hotspots and transient heat fluxes coexist with pumping power limits"。按驱动族组织：形状记忆合金/聚合物、热响应水凝胶、热膨胀驱动体系、液晶弹性体、形状记忆陶瓷、超材料。两类功能：热阀（把流量重分配到热点）、自适应翅片/涡发生器。结论：**没有任何一族已在宽工况下通过工业认证**；优先方向是混合驱动、泵耦合瞬态测试、代表性冷却液中的长期循环、经实验验证的模型、公差可控的可扩展制造。
- **关键量化数字：摘要无具体数值**（评价指标只列名称）。相关性：强。去重：新增。
- 备注：作者含厂商 Universal Smart Cooling S.L.；Lleida 组此前在第 16 期有 11779756。

### 【A3】LPBF 在硅片上制备 Sn-Al 多材料针肋热沉
- Laser powder bed fusion of Sn-Al multimaterial pin-fin heat sinks on silicon wafer for electronic heat dissipation
- DOI 10.1016/j.matdes.2026.117827（Materials & Design，gold OA）
- created：**Crossref 2026-12-15**；published-online 2026-12（日未知）。**OpenAlex created 为 2026-04-25**，疑为更早预印本合并，⚠️ 需确认首发日期。
- 作者与单位（OpenAlex raw）：Andrea Mistrini — Department of Mechanical Engineering, Politecnico di Milano, Via G. La Masa 1, 20156, Milano, Italy。Amin Hodaei — Department of Design, Production and Management, Faculty of Engineering Technology, University of Twente 7500AE, the Netherlands。Stefano Mangiarotti — Politecnico di Milano。Harish Kumar Lattupalli — Department of Mechanical Engineering, Thomas J. Watson College of Engineering and Applied Science, State University of New York, Binghamton, NY 13902-6000, United States。Martina Meisnar — European Space Agency, ESA-RAL Advanced Manufacturing Laboratory, Harwell-Oxford Campus, Fermi Avenue, Didcot OX110FD, UK。Jussi Hokka — European Space Agency, ESTEC, Keplerlaan 1, NL 2200 AG Noordwijk, the Netherlands。Davoud Jafari — University of Twente。Riccardo Casati（通讯）— Politecnico di Milano
- 摘要要点：用 PBF-LB/M 在硅基板上直接做全金属冷却架构，由 **400 µm 厚 SnAg3 TIM + AlSi10Mg 微针肋热沉**组成；研究无裂纹立柱（直径 0.4–1 mm、高 3–5 mm）的工艺参数；**0.5 mm 立柱在优化工艺下相对密度 >99%**；剪切与拉拔测试中破坏应力随激光功率增加，拉拔失效为硅基板内解理断裂。
- ⚠️ **摘要无任何热阻或散热数值，只有力学与致密度。** 去重：新增。

### 【A4】电动船舶功率电子冷板的㶲经济设计
- DOI 10.1002/est2.70609（Energy Storage 9(1) e70609，Wiley，hybrid OA），created 2026-12-18
- 作者：Crístofer Hood Marques（通讯）— Engineering College, Federal University of Rio Grande (FURG), Rio Grande, Rio Grande do Sul, Brazil。Juan Carlos Ordóñez — Department of Mechanical and Aerospace Engineering FAMU-FSU College of Engineering, Energy and Sustainability Center, Center for Advanced Power Systems, Florida State University, Tallahassee, Florida, USA
- 摘要要点：参数研究变量为板的纵横比、曲率比、冷板质量、压降（⚠️ 摘要里两个比值的符号丢失，"aspect ratio ()"）；结论定性——纵横比增大时能量性能系数升高、但㶲效率因熵产增大而下降，成本随纵横比增大而降低，轻量冷板与平滑流道更优。**无任何绝对数值。**
- 覆盖面：写明 cold plate、power electronic devices。建议：偏弱，可挂账。

### 【A5】EHD 强化电子器件液冷（仿真）
- DOI 10.1016/j.rineng.2026.114798（Results in Engineering 33，gold OA），created 2026-12-17
- 作者：Amir Saadatmand — Faculty of Mechanical Engineering, Sahand University of Technology, Tabriz, Iran。Mohammad Goharkhah（通讯）— 同上。Chi-Chuan Wang（通讯）— Department of Mechanical Engineering, National Yang Ming Chiao Tung University, Hsinchu, 300, Taiwan
- 摘要要点（OpenAlex 摘要末句截断）：介电油流经含发热肋的服务器通道，肋代表电子元件；COMSOL 仿真 Re 200/400/600/800、电极电压 14/16/18/20 kV；**最大换热强化 462%**，在最优电极布置、V0 = 20 kV、Re = 800 时取得，电极靠近第一根肋时最显著。
- ⚠️ **462% 没有交代基准**（摘要未写与无电场工况相比的哪个量）。相关性：中（通道内介电液对流，不是冷板，纯数值无实验）。

### 【A6】石蜡 PCM 翅片热沉 + 间歇微通道冷却（数值）
- Thermal Response and Refreezing Characteristics of a Paraffin-Based Heat Sink with Intermittent Microchannel Cooling
- DOI 10.3390/en19246227（Energies），created 2026-12-19；pub_date 2026-12-18
- 作者：Yoshiya Matsukawa（通讯，唯一作者）— Department of Chemical Engineering, Graduate School of Engineering, Tohoku University, 6-6-07 Aoba, Aramaki, Aoba-ku, Sendai 980-8579, Japan
- 摘要要点：开篇提到 pulsed power electronics、traction inverters、laser diodes、high-performance processors；铝 I 型翅片石蜡热沉 + 水微通道间歇冷却；一至三维共轭焓模型，经 Stefan 解析解验证；摘要自述 **"no experimental data exist yet for this geometry"**；
  周期平均热流 80 kW/m²、周期 5 s、Re = 497：二维网格收敛截面中，峰载占空比 **0.55–0.56** 以内石蜡才完全重凝固（低于 319 K 固相线）；占空比 **0.84–0.85** 时触及 340 K 界面上限；三维共轭以「活塞流上界/抛物线层流下界」夹出区间：上界 0.575–0.600 与 0.850–0.875，下界 0.350–0.375 与 0.750–0.775；
  200 kW/m² 峰值热流、Re 497 下，过早停泵最多困住 **73.7%** 液态石蜡，同时在 16–20 循环内水力泵功比连续主动流动低 **35–52%**（峰/基线时长比 1.5–0.6）。
- 相关性：中到弱（PCM 复合热沉、通用热流量级，非冷板主线，覆盖面靠摘要首句）。

### 【A7】汽车智能功率开关的散热器几何与 TIM 电热优化
- DOI 10.3390/electronics15245892（Electronics 15(24) 5892，MDPI），created 2026-12-16
- 作者（均为 Instituto de Ingeniería y Tecnología, Universidad Autónoma de Ciudad Juárez, Ciudad Juárez 32310, Chihuahua, Mexico）：Javier Antonio Campos Notario、David Luviano Cruz（通讯）、Raymundo Macías González、Diana Ortiz-Muñoz、Luis Asunción Pérez-Domínguez、Francesco Luna、José Omar Dávalos Ramírez（通讯）
- 摘要要点（末句附近有截断）：母线 MOSFET 模块的数值热流建模，仿真对照 2–18 A 下实测封装表面温度；**摘要自述该验证不构成结温的直接实验验证**；翅片数 2→5 稳态结温降 **3.56 °C**，7 翅相对 5 翅仅再降 0.19 °C（0.38%），90% 响应时间约 1183→1360 s（+14.9%），材料体积 +21.1%；翅长 12→20 mm 再降 **3.61 °C**（约 7.25%）；铝换铜仅降 0.30 °C；TIM 热导率 3→8 W/(m·K) 结温降 **6.57 °C**，之后收益很小。
- 相关性：中（风冷散热器 + TIM，汽车功率电子，**无冷板**）。

### 【A8】纳米流体—微通道芯片冷却的颗粒沉积综述
- DOI 10.1016/j.seta.2026.105720（Sustainable Energy Technologies and Assessments 97，hybrid OA），created 2026-12-15
- 作者：Meng Wang — Shenyang National Laboratory for Materials Science, Institute of Metal Research, Chinese Academy of Sciences, Shenyang 110016, China。Ji Wang（通讯）— School of Engineering, Computer & Mathematical Sciences, Auckland University of Technology (AUT), Auckland 1010, New Zealand
- 摘要要点：综述，**无数值**；涵盖沉积机理（单步沉积 vs 全周期框架）、诊断方法、缓解策略（配方、流动、表面工程、微通道设计）。

### 【A9】液态金属复合 TIM 综述
- DOI 10.1016/j.mtcomm.2026.116937，created ⚠️ Crossref 窗口列 12-17、OpenAlex 为 12-18（需确认）；pub_date 2026-12-01
- 作者：Yanfang Dong（College of Energy Engineering and Building Environment, Guilin University of Aerospace Technology, Guilin, Guangxi 541004, China；School of Mechanical and Electrical Engineering, Guilin University of Electronic Technology；University Engineering Research Center of Green upgrade key technology for Energy Industry）；Caihang Liang（通讯，Guilin University of Electronic Technology）；Yukui Men；Zhenxing Li；Yunshen Zhao；Rongrong Cai（School of Chemistry and Chemical Engineering, South China University of Technology, Guangzhou, 510640, China）
- 摘要要点：TIM 界面热阻是瓶颈；机理框架把体热路径、内部热边界、外部接触条件、装配级热性能放在一起；六类实施策略；**无数值**。相关性：弱到中（不涉原位 BLT 测量）。

### 【A10】arXiv 2612.24937：风冷散热器的拓扑优化（含风洞实验）
- arXiv:2612.24937v1（cs.CE，兼 physics.app-ph、physics.flu-dyn），2026-12-15 提交
- 作者：Serouj Djabraian、Fabian Teichmann、Sebastian Müller。**单位待确认**（arXiv API 未给，未读 PDF）
- 摘要要点：6 种 TO 设计（二维、三维；纯导热、导热 + 最大长度尺度约束含新的三维各向异性约束、导热 + 均匀对流汇）；与 8 个同体积分数基准散热器对比，共轭传热仿真评估；8 个散热器用 AlSi12 熔模铸造并在风洞测试；**实测与仿真热阻平均偏差 6.8%**，与实验不确定度同量级，且实验复现了设计排序；无长度尺度约束时 TO 设计被基准击败，有约束时二维与三维设计都落在热阻-压降 Pareto 前沿上；**三维设计相对无约束设计压降降 39%，热阻几乎不变，用材少 26%**。
- ⚠️ **覆盖面风险：摘要全文没有 electronics / chip / cold plate 字样，是通用风冷散热器** → 按角度规则不满足，倾向不收。

## 二、摘要零获取（Elsevier in-press；覆盖面均依标题字面）
- 【B1】A hybrid topology optimization and NSGA-II approach to microchannel heat sink design for slab laser crystal cooling — 10.1016/j.applthermaleng.2026.134264，**Crossref created 2026-12-17**。单位：Yuelei Yin — School of Mechatronics Engineering, Anhui University of Science and Technology, Huainan, Anhui, 232001, China；Peng Qin（通讯）、Xianlong He、X Y Yang、Xinhai Yu、Lijian Ding — Institute of Energy, Hefei Comprehensive National Science Center (Anhui Energy Laboratory), Hefei, Anhui, 230031, China。**本期标题最贴主线之一。**
- 【B2】Multi-hotspot thermal coupling mechanisms in embedded pin-fin microchannel cooling — 10.1016/j.applthermaleng.2026.134462，**Crossref created 2026-12-14**。单位：Linzheng Fu — School of Mechanical and Electrical Engineering, Central South University, Changsha, 410083, China；State Key Laboratory of High-Performance Complex Manufacturing, CSU。Chuangwei Ma、Linwei Cao、Kun Liu — Institute of Electronic Engineering, China Academy of Engineering Physics, Mianyang, 621999；Microsystem & Terahertz Research Center, CAEP, Chengdu, 610200。Yiou Qiu — State Key Laboratory, CSU。Junze Li（通讯）— CAEP。Wenhui Zhu（通讯）— CSU。
- 【B3】Numerical simulation on the dual-side multi-layered microchannel cold plate for commercial CPU cooling — 10.1016/j.ijheatmasstransfer.2026.129999，created 2026-12-19（pub_date 12-18）。单位：Zi-Xing Wang — Key Laboratory of Thermo-Fluid Science & Engineering of MOE, Xi'an Jiaotong University, Xi'an, Shaanxi 710049, PR China。Xiangxiang Dong — China Mobile Group Shaanxi Co., Ltd., Xi'an。Bao-Chang Liu — China Mobile Energy Technology (Beijing) Co., Ltd.；China Mobile Group Design Institute Co., Ltd.。Lin Sen Zhu、Lei Yang — China Mobile Energy Technology (Beijing) Co., Ltd.。Jun Hao（通讯）— China Mobile Group Shaanxi Co., Ltd.；Xi'an Jiaotong University, China Mobile Communications Group Co.,Ltd. Joint Institute。Wen-Quan Tao（通讯）— Xi'an Jiaotong University。**标题含 cold plate、CPU，直接对口。**
- 【B4】Heat transfer and flow characteristics of two-phase cold plate for data center… dual CPUs — 10.1016/j.enconman.2026.122525（ECM 374），created 2026-12-11。单位：Linyi An、Ningbo Wang、Yuzhou Liu — School of Energy and Power Engineering, Huazhong University of Science and Technology, Wuhan 430074。Zuyuan Wei — China-EU Institute for Clean and Renewable Energy, HUST；School of Energy and Power Engineering, HUST。Shuangquan Shao（通讯）— School of Energy and Power Engineering, HUST。**直接对口。**
- 【B5】Hybrid Cold-Plate and Immersion Cooling: Pursuing Ultra-Low PUE in High Performance Computing Systems — 10.1016/j.energy.2026.143545，**Crossref created 2026-12-18**（OpenAlex 称 2026-08-03）。单位：邓增（OpenAlex 归一名，原串待确认）、Yanqiang Sun、Kefan Ma、Shunlu Zhang、Qian Ning、Yumei Ma、Baofeng Li（通讯）— 均为 College of Computer Sciences and Technology, National University of Defense and Technology, China。
- 【B6】Numerical study on the flow and heat transfer characteristics of manifold microchannel heat sinks based on local thermal resistance analysis — 10.1016/j.ijheatmasstransfer.2026.129997，created 2026-12-18。六位作者同单位：Key Laboratory of Thermo-Fluid Science and Engineering, MOE, School of Smart Energy Storage / School of Energy and Power Engineering, Xi'an Jiaotong University。作者：Xiangxiang Li、Zhengyan Li、Bowen Zuo、Zhenghua Huang、Lei Chen（通讯）、Qiuwang Wang。⚠️ **标题无 chip/electronics 字面，属 MMC 通则（曾因此被判从严否决）。**
- 【B7】Directional pin-fin arrays for multi-nozzle jet impingement cooling of high-heat-flux SiC power modules — 10.1016/j.applthermaleng.2026.134481，created 2026-12-17。单位：Seungjae Lee — School of Mechanical Engineering, Chung-Ang University, Seoul, 06974。Nana Kang、Changwoo Han、Dongmin Shin — Research & Development Division, Hyundai Motor Group, Hwaseong, 18280。Gyohoon Geum — Samsung Electronics, Hwaseong, 18448；Chung-Ang University。Haeun Lee — Department of Automotive Engineering, Yeungnam University, Gyeongsan, 38541；Department of Mechanical Engineering, Stanford University, Stanford, CA, 94305。Jungwan Cho — School of Mechanical Engineering, Sungkyunkwan University, Suwon, 16419。Hyoungsoon Lee（通讯）— Chung-Ang University。
- 【B8】A sinusoidal wave rectangular honeycomb-like composite microchannel heat sink… — 10.1016/j.applthermaleng.2026.134479，created 2026-12-19。OpenAlex 404，作者单位未取到。
- 【B9】Thermo-hydraulic performance of a micro pin fin heat sink with globally varying density — 10.1016/j.applthermaleng.2026.134485，created 2026-12-19（pub_date 12-18）。单位：Kang Xu、Guilian Wang（通讯）、Daiqun Ge、Qiu Xu、Yongqi Wang、Hai Zhu — School of Electronic and Electrical Engineering, Shanghai University of Engineering Science, 333 Longteng Road, Shanghai, 201620。Dongdong Xie — John A. Paulson School of Engineering and Applied Sciences, Harvard University, Cambridge, MA, 02138。⚠️ 标题无电子字面。
- 【B10】A CNN–LSTM–Transformer model for heat transfer prediction in 3D-IC microchannel heat sinks with cascade phase change materials — 10.1016/j.energy.2026.143564，created 2026-12-19。作者 Ci Ao、Bo Xu、Zhenqian Chen，**单位两源均空，待确认**。
- 【B11】Data-Driven Machine Learning for Thermal-Fluidic Performance Prediction of Modified Manifold Microchannel Heat Sink — 10.1016/j.mejo.2026.107669（Microelectronics Journal），created 2026-12-19。单位：Hang Zhang — School of Mechanical and Power Engineering, Zhengzhou University, Zhengzhou, 450001。Luqiang Li — Department of Mechanical Design Engineering, BK21 FOUR ERICA-ACE Center, Hanyang University, Ansan 15588。Ming Guo（通讯）— Zhengzhou University。
- 【B12】Numerical study of semi-circular pin fins… for electronic cooling applications — 10.1016/j.ijthermalsci.2026.111601，created 2026-12-14。单位：Mehwish Jan、Adnan Qayoum（通讯）— Turbulence Research Lab, National Institute of Technology Srinagar, Srinagar, 190006, India。
- 【B13】Numerical investigation of two-phase flow boiling in hybrid jet-expanding microchannels with diverse pin-fin topologies — 10.1016/j.icheatmasstransfer.2026.113379，created 2026-12-13。单位：Jiayue Yu（通讯）、Zhenfu Tian — College of Intelligent Robotics and Advanced Manufacturing, Fudan University, Shanghai, 200433。⚠️ 标题无电子字面。
- 【B14】Thermal-hydraulic performance and port sizing of a biomimetic composite-channel cold plate for high-power DC fast chargers — 10.1016/j.applthermaleng.2026.134451，created 2026-12-12。单位：Zimo Wang、Yu Wang（通讯）— College of Urban Construction, Nanjing Tech University, Nanjing, 211816。Xiaolei Yuan — Department of Civil Engineering, School of Energy Systems, LUT University, Lahti, Finland；Department of Civil Engineering, School of Engineering, Aalto University, Espoo, Finland。
- 【B15】Gradient design of Gyroid porous heat sinks… — 10.1016/j.applthermaleng.2026.134464，created 2026-12-16。单位：Zhangquan Wang、Guang Fu、Zhengwen Zhang — School of Mechanical Engineering, Guizhou University, Guiyang, 550025。Tao Zhang（通讯）— Guizhou Provincial Key Laboratory of Nuclear Components and Materials Manufacturing Technology, Zunyi, Guizhou, 563000；Guizhou University。Shijun Chen — Guizhou Aerospace Fenghua Precision Equipment Co., Ltd, Guiyang。Fei Liu — School of Advanced Manufacturing Engineering, Chongqing University of Posts and Telecommunications。Miao Zhao — School of Mechanical and Electrical Engineering, UESTC。⚠️ 标题无电子字面。
- 摘要零获取、覆盖面存疑、不推荐：10.1016/j.applthermaleng.2026.134349（波纹微通道二次流，created 12-11，CUMT）、10.1016/j.icheatmasstransfer.2026.113454（带槽扭曲圆柱翅，created 12-19，Integral University）、10.1016/j.applthermaleng.2026.134354（Mudawar，FC-72 流动沸腾 CHF 的物理辅助 AI，Purdue）。

## 三、检索后判为不收 / 仅记
- 10.1109/peac70599.2026.11827788（TEC 夹在 SiC 模块底板与水冷板之间；IEE CAS 等）：摘要有数值，仅记为边缘线索——水冷单独时结温约 85.2 °C，TEC 电流 22 A 时 69.9 °C，OpenAlex 摘要在其后截断。
- 10.1109/iemt71060.2026.11822379（NXP 老化测试 TCS 热沉压缩机构）：机械良率问题，不收。
- 10.3390/photonics13121200（GaAs 激光功率转换器封装热阻，AlN 81.00±11.52 °C/W、SiC 67.53±10.06 °C/W）：非冷板，不收。
- 10.1109/iemt71060.2026.11822725（石墨烯氧化物取向聚合物 TIM，0.65 vs 0.56 W/m·K）：不收。
- 10.1109/sepoc72189.2026.11822663（IGBT 模块散热器热参数提取）：边缘。
- 10.3390/electronics15245880（压接 IGBT 结温 POD 重构）：功率器件结温，非冷板，不收。
- 10.3390/en19246122（带多孔嵌入的小通道池沸腾，约 2335 kW/m²）：池沸腾通用，摘要无电子字面，不收。
- 10.1016/j.applthermaleng.2026.134444（冷喷涂铜涂层流动沸腾，Padova）：紧凑蒸发器，摘要无电子字面，不收。
- 电池冷板类（10.1016/j.icheatmasstransfer.2026.113329、10.1016/j.ijft.2026.101742、10.1016/j.est.2026.126392）：不在覆盖面。
- 10.1016/j.applthermaleng.2026.134409（电机冷却拓扑优化/增材综述）：电机，不在覆盖面。
- 10.1007/s10973-026-16440-0、10.1016/j.ijheatfluidflow.2026.110881：PCM 热沉，摘要零获取，无冷板/电子字面。
- 10.1109/icsmd71531.2026.11833763（数据中心冷却多智能体控制综述）：机房级，非冷板。
- 10.1080/23744731.2026.2753331（高密度数据中心单相浸没冷却，Hanbat National University，created 12-19）：摘要零获取，浸没，偏角度外。
- arXiv 2612.06815（微晶格热沉拓扑转变）：提交 12-04，窗外。

## 四、原位测量 / 原位 BLT 本期未检出
Crossref created 12-10~12-19 的 6 个 query（in-situ thermal resistance、bond line thickness、thermal interface material、junction-to-case、junction temperature measurement、temperature sensor）逐一过滤，**没有原位热阻 / 原位 BLT / 冷板内嵌传感器类条目**。唯一相近的是 10.3390/electronics15245880（建模，不是测量）。
arXiv 本期只有 2612.24937（A10）一条可能相关；生成式设计 / 扩散模型 / ROM 代理类本周 arXiv 无对口条目（arXiv 全面检索只试了一次，结果可能不全）。

## 五、scout 推荐优先评估
A1（GeoLGC-Net，摘要在手）、A2（自适应热驱动综述，摘要在手）、B3（CPU 冷板，摘要零获取）、B4（两相冷板数据中心，摘要零获取）、B1（激光晶体 MCHS 拓扑优化，摘要零获取）；A3（LPBF 制造）作为制造缺口候选。
**摘要零获取的条目尚无任何数字可上站。**

# 核验员 2 · 窗口内有摘要候选（9 条 / 10 DOI，回传原样要点）

取数：`api.crossref.org`、`api.openalex.org` 均 200。出版商页面全部被代理拦（各试一次即止）：
`onlinelibrary.wiley.com` 000、`www.researchsquare.com` 000/403、`assets-eu.researchsquare.com` 403、`ieeexplore.ieee.org` 403、`pubs.aip.org` 000。
10 个 DOI 均未命中 reported-index / excluded-numbers（逐个 grep）。

## 1 · `10.1002/dro2.70115` —— **通过**（COP 数值一项待确认）
- 标题（照抄）：`Electronics‐aware thermal management: Designing single and two phase liquid cooling in microchannels`
  （"Electronics‐aware" 中为 U+2010 连字符）。*Droplet*，Wiley，**gold OA (CC-BY)**，journal-article。
- 作者（Crossref 交存，**共 6 位，scout 的「中间人员未逐一列出」有误**）：`Feifei Wu`(first)、`Dylan Boylan`、`Kuwin Wyke`、
  `Fangying Chen`、`Mary E. Boogaard`、**`Xianming Dai`(末位，OpenAlex is_corresponding=True，唯一通讯作者)**（scout 只写了姓 "Dai"）。
- 单位（Crossref affiliation[].name 原串，`&amp;` 为交存实体）：Wu/Wyke/Chen = `Department of Engineering Technology and Industrial
  Distribution Texas A&M University` + `Department of Mechanical Engineering Texas A&M University`；Boylan = `Department of Mechanical
  Engineering The University of Texas at Dallas`；Boogaard = 前者；Dai = 三串全有。
- created **2026-12-04**（10:52Z，窗口内）；published-online 2026-12-04。无卷期（online-first）。**已同行评审期刊论文，非预印本。**
- 核到的数字（摘要全文逐字核）：
  - 芯片温度安全限 **85 °C**，原文：`we re-evaluate the single- and two-phase liquid cooling at a chip temperature below 85°C, which is
    required by the high-bandwidth memory` → **85 °C 的依据是 HBM 要求，不是作者自定**。
  - 单相工质 **去离子水 + 25% 丙二醇（PG25）**；两相工质 **HFE-7100**。
  - 进液 **25 °C**：`single-phase PG25 shows higher coefficient of performance than two-phase HFE-7100 across tested microchannel
    structures and chip temperatures.`
  - 进液 **45 °C**：`single-phase PG25 remains superior in plain-wall microchannels, whereas two-phase HFE-7100 outperforms single-phase
    PG25 in wicked microchannels at average chip temperatures of 75°C and 85°C.`
  - 试件：`State-of-the-art embedded silicon microchannels without heat spreading`（**无热扩散层**，定性条件）。
- 覆盖面（原句）：`Thermal management of microelectronics is a physical bottleneck for advanced semiconductor packaging`、
  `chip temperature below 85°C`、`embedded silicon microchannels`、`high-power-density microelectronics` → **证据强**。
- 待确认：① **COP 摘要内无任何数字**（Wiley 全文被拦）；② 吸液芯结构几何、热流密度、泵功口径。
- **禁令**：**不得写出任何具体 COP 数值或倍数**；**不得把结论泛化为「单相优于两相」**——45 °C 进液 + 吸液芯微通道是反向的。

## 2 · `10.3390/mi17121400` —— **否决（覆盖面外）**
- 摘要全文**零次**出现 chip / electronics / electronic / cold plate / CPU / GPU / semiconductor / data center；
  唯一应用语境是 `high-heat-flux cooling`（首句与末句各一次）。单位全部为 `Research Institute of Aero-Engine, Beihang University`
  （航空发动机方向），**不得用来补电子散热语境，字面反而指向航发应用** → **否决**。
- 备查（数字全部与摘要逐位一致，scout 无记错）：作者 `Ran Gao`(first)、`Yi Huang`、`Sihang Liu`、`Haiwang Li`、
  `Weidong Fang`(末位，is_corresponding=True)；created/published-online 2026-11-30，*Micromachines* 17(12) 1400。
  四个数字的基准**全部是「槽深 1 mm 工况」**：1→5 mm 时总压降 −6.80%、传热系数 −20.18%、加热基底最高温 +15.40 K、
  工况平均温度不均匀度 3.85%→5.59%；范围 5 个槽深 1–5 mm、流量 60–600 mL/min。三维共轭传热数值模拟，**摘要无实验验证字面**。
- **禁令（若被推翻而收录时适用）**：这四个数不是「优化收益」，而是**槽深增大带来的性能劣化**；
  **不得写成「降低压降 6.80%」式正面成果**，必须连同 −20.18% HTC / +15.40 K 一起给。

## 3 · `10.21203/rs.3.rs-11942663/v1` —— **待确认（部分）**；覆盖面强
- 类型：Crossref `type: posted-content`，institution Research Square，group-title `In Review` → **预印本、未同行评审（在审中）**。
  posted 2026-12-03，created **2026-12-03**（窗口内）。
- **第一作者之争已定论：Crossref 与 OpenAlex 现均为 `Weina Han`（is_corresponding=True），全记录中不存在 "Furong Liu"**
  （含按标题检索 count=1）→ **scout-A 的「OpenAlex 记为 Furong Liu」不可复现，判为 scout 记录错误，成稿不提、不标分歧。**
- 作者（Crossref 交存，12 位，顺序照抄）：`Weina Han`(first, corr)、`Luna Han`、`Lingtao Zhang`、`Shikun Han`、`Xuan Shi`、
  `Hongming Zhang`、`Qing Cao`、`Jie Hu`、`Dejin Yan`、`Nai Lin`、`Yingzheng Yin`、`Qian Cheng`(末位)。
- 单位（Crossref 原串）：第 1 位 = `Beijing Institute of Technology&#xFF0C`（**交存串末尾带未转义 HTML 实体，即全角逗号，系出版商乱码**；
  机构本体为 Beijing Institute of Technology，**成稿不照抄乱码后缀**）；第 2–8、12 位 = `Beijing Institute of Technology`；
  第 9–11 位（Yan / Nai Lin / Yin）= `China Electronics Technology Group Corporation (CETC) The 10th Research Institute`。
  **无院系信息 → 院系待确认，只写到机构一级。**
- **「COP of 10*5」无法判定**：Crossref abstract 原串逐字 `... yielding a coefficient of performance (COP) of 10*5.`，
  OpenAlex 还原**逐字相同**；Research Square 两个全文入口均 403。**既不能确认为 10⁵，也不能确认为 10×5 或 10.5**；
  原文连 COP 的定义式、基准构型、工况都未给。
- 其余数字（上下文与基准）：`a maximum aspect ratio of 11.67 was achieved with a taper angle of less than 2°` ——
  **11.67 是微通道最大深宽比、<2° 是侧壁锥角，二者均为激光加工几何能力指标**，基准是「优化激光整形与扫描策略后所能达到的最大值」，
  **不是相对任何对照组的提升，也不是传热指标**；`The maximum shear strength reached 106MPa.` ——
  **106 MPa 是超快激光焊接（熔融石英盖板键合到金刚石基底）的最大剪切强度，与散热性能无关**，未给试样数与离散度。
  构型：直微通道 + Tesla 阀混合；材料体系：金刚石基底 + 熔融石英盖板。
- 覆盖面：`embedded liquid cooling of high-heat-flux-density chips`、`microchannel liquid-cooling heat sink`、标题 `On-Chip Thermal
  Management` → **在覆盖面内（冷板制造工艺），证据强。**
- 待确认：① COP 真实值与定义/基准/工况（无法判定）；② 各作者院系；③ 热性能（热阻、芯片温降、压降）全部无数值；④ 是否有实验传热测试。
- **禁令**：**「COP 10⁵」「COP 10 万」「COP 50」一律不得写**。本条只可引用**深宽比 11.67、锥角 <2°、键合剪切强度 106 MPa** 三个数，
  且必须标明前两个是**加工几何能力**、第三个是**键合强度**，不得与散热性能混写。

## 4 · `10.1109/compel69601.2026.11798373` —— **待确认（数字不可判定）**
- **Crossref 标题并非空、作者与单位也都有 —— scout 两处记错。** 标题 `Optimization of Manifold Microchannel Ceramic Substrate for GaN
  Power Module`，与 OpenAlex 一致。作者（Crossref 交存，10 位）：`Kangqi Li`(first)、`Longyang Yu`、`Haobin Wei`、`Qiao Du`、
  `Zhongxu Wang`、`Xiufeng Song`、`Yachao Zhang`、`Shenglei Zhao`、`Yue Hao`、`Jincheng Zhang`(末位)。
  **OpenAlex 10 位 is_corresponding 全 False → 通讯作者未取到，不得按末位推定。**
- 单位（Crossref name 原串，10 位相同）：`Semiconductor Devices and Integrated Technology Xidian University`（place `Xi'an, China`）
  → 前缀系（截断的）重点实验室名，按 rules 第 2 条**成稿只写 Xidian University，院系待确认**。
- **「19.23%%」不可判定 → 定「待确认」**：Crossref **无 abstract 字段**（已核 message keys），唯一来源为 OpenAlex，还原全串：
  `The cooling of GaN module is currently valued, and the manifold microchannel is a method to solve this problem. This paper based on
  the design of full-bridge GaN double-sided heat dissipation module. The structural parameters of the manifold microchannel ceramic
  substrate are optimized by NSGA-III, and the temperature rise is 19.23%% of that of the conventional ceramic substrate.`
  语法上读作「**为**常规陶瓷基板温升的 19.23%」，但 ① 原串含明显排版错误 `%%`；② 全摘要仅 3 句、英文本身不合语法（`This paper based on`），
  交存质量低；③ IEEE Xplore 403 无法核；④ 「降至 19.23%」意味温升减少 80.77%，量级极大 → **不作二选一猜测。**
- 日期：created **2026-12-01**（20:36Z，窗口内，判窗依据）；但 `published-print`/`issued` 为 **2026-07**，会议为
  `2026 IEEE 27th Workshop on Control and Modeling for Power Electronics (COMPEL)` → **成稿不得暗示这是 12 月的新发表成果**。
- 覆盖面：manifold microchannel ceramic substrate、GaN power module、double-sided heat dissipation module → **在覆盖面内。**
- **禁令**：**「温升降低 19.23%」与「温升降至常规陶瓷基板的 19.23%」两种写法均不得采用**；
  本条若收录，**只能写定性结论（NSGA-III 优化使温升低于常规陶瓷基板），不带数字。**

## 5 · `10.1088/1742-6596/3361/1/012011` —— **通过**（40% 的基准待确认）
- 标题：`Design and implementation of a thermal dissipation system for optical modules based on TEC and liquid cooling technology`，
  *Journal of Physics: Conference Series* **3361(1) 012011**（IOP **会议论文集**，评审强度低于常规期刊，成稿宜写明）。
- 作者（6 位）：`Yuchen Fu`(first)、`Wenxuan Zhang`、`Shirui Liu`、`Yurui Bu`、`Yujie He`、`Kefei Zhang`(末位，is_corresponding=True)。
- 单位（Crossref 原串，6 位相同）：`Southwest University of Science and Technology`（**无院系、无城市**）→ 院系原串未交存，不写。
- created **2026-12-04**（13:07Z，窗口内，判窗依据）；published-print/issued 2026-12-01；无 published-online。
- 摘要全文数字（**scout 只读了前半段，漏掉全部后半段**）：
  - `a parallel bi-directional microchannel cold plate with 3 mm fins that removes the TEC hot-side heat with a 40% lower pressure drop`
    —— **基准未给**（未写相对单向/串联/常规冷板，也无绝对压降与流量）→ **基准待确认**。
  - 冷板翅片 **3 mm**（原文只写 "3 mm fins"，**未说明厚度还是高度** → 口径模糊）。
  - 壳温覆盖 **0 °C–65 °C**，控温精度 **±0.5 °C**。
  - 升/降温时间 QSFP-DD **≤110 s**、QSFP-28 **≤60 s**。
  - 体积为**水冷机组（water chiller）的 1/3**；噪声 **≤65 dB**；功耗**低 20%**（后两项基准同为 water chiller，**未指明型号/规格**）。
  - 可靠性：**72 h、−40 °C~85 °C** 循环后无性能退化。对象 **400G 及更高速率光模块**；工具 **Flotherm** 三维模型 + 实验平台验证。
  - TEC 全系统动态控温方案：按壳温反馈在加热/常温/强制冷却三模式间切换并协同调泵速。
- 覆盖面：摘要含 `microchannel cold plate`（**冷板字面在摘要内**）、`data-centre`、`400G ... modules`
  → 按 2026-11-02 裁定（光电器件冷板在覆盖面内）**证据明确**。
- **禁令**：**「压降低 40%」不得单独写**，必须带「基准未给出」的限定，或干脆不写；
  「体积为水冷机组 1/3 / 功耗低 20%」须注明对标物仅写作 "water chiller"、未给规格，**不得与任何厂商 CDU 产品并列比较**。

## 6 · `10.3390/app162311957` —— **通过**（有定量结果，**scout 判断有误**）
- 标题：`Single-Phase Immersion Cooling of Low-Power CPUs: A Thermo-Fluid Dynamic Comparison Between Open and Closed Baths`，
  *Applied Sciences* **16(23) 11957**，MDPI，已刊出期刊论文。
- 作者（4 位）：`Massimo Corcione`(first)、`Giovanni De Bellis`、`Giovanni Di Bono`、`Alessandro Quintino`(末位，is_corresponding=True)。
- 单位（4 位相同）：`Department of Electrical and Energy Engineering (DIEE), Sapienza Università di Roma, Via Eudossiana 18, 00184 Roma,
  Italy` → 成稿写 Sapienza Università di Roma 电气与能源工程系（DIEE），不写街道/邮编/城市。
- created **2026-12-02**（10:12Z）；published-online 2026-12-02。
- 核到的数字与基准：芯片温度上限 **95 °C**（作者设定）；**开放式槽：即使 CPU 低功耗、发热量仅 10 W，芯片也无法保持在 95 °C 以下**；
  **封闭式槽：存在一个最低液位可使芯片保持在最高允许温度以下，功率最高到 30 W**；工质 **Fluorinert FC-40**；
  三维腔体内深浸的平板发热元件。10 W / 30 W 的口径是 heat transfer rate（发热量），**不是芯片 TDP 实测**。
- 口径归属：**纯数值研究（OpenFOAM 控制体法）**；实验只用于**验证流体动力黏度的温度相关性**，**热性能结论本身无实验验证**。
- 待确认：① 最低液位的具体数值（摘要只说「可确定」）；② 腔体尺寸、发热元件面积、热流密度；③ 介电液温升与自然对流 Ra 区间。
- **禁令**：**不得把 10 W / 30 W 写成实测或外推到数据中心 CPU 功率**；结论「开放槽不可行」只在该几何、FC-40、95 °C 限温下成立。

## 7 · `10.1063/5.0357867` —— **待确认（覆盖面内，单位全部未取到）**
- 覆盖面判定：**在覆盖面内，归「前沿散热技术」**。标题即 `for electronics cooling`；摘要首句
  `on-demand active thermal management of microelectronics subjected to high heat fluxes`；且不止做泵件表征，还把泵
  `integrated into a closed circulation loop using a dielectric liquid` 做了加热壁面降温实验（`continuous heating at 10 000 W/m2`）。
  **不是冷板本体，成稿须定位为泵/驱动部件。**
- 标题：`Flow and heat transfer enhancement characteristics of flexible helical-electrode electrohydrodynamic pumps for electronics
  cooling`，*Physics of Fluids* **38(12)**，已刊出期刊论文。
- 作者（7 位）：`Dong-Lin Liu`(first)、`Wei-Shuai Wang`、`Hong-Jia Li`、`Xue-Lin Gao`、`Kang Luo`、`Jian Wu`、`Hong-Liang Yi`(末位)。
- **单位：未取到 → 待确认。** Crossref 每位 affiliation 均为空数组；OpenAlex raw_affiliation_strings **全为空**；pubs.aip.org 000。
  **按 rules 第 2 条直接标「待确认」，不得以人名或合作网络推定任何机构/国别。** is_corresponding 7 位全 False → 未取到。
- created **2026-12-02**（13:51Z，判窗依据）；published-online 2026-12-02；published-print 2026-12-01。
- 原句（限定语必须一起引）：`At 10 kV, the 0.6 mm configuration produced the highest absolute outputs, reaching a maximum measured
  circulating flow rate of 685.9 ml/min and a zero-flow static pressure of 1849 Pa under separate test conditions, whereas the 1.0 mm
  configuration delivered more flow per unit electrical power over most of the medium-to-high voltage range.`
  → 工况 **10 kV、电极丝 0.6 mm**（另测 0.8、1.0 mm）；**两个数是在不同测试条件下分别取得，不是同一工作点**；
  **无对照组**，是该构型的绝对输出峰值；**1.0 mm 构型在中高压区间的单位电功率流量更高**（0.6 mm 并非全面最优）。
- 其余数字（scout 未报）：电极丝 **0.6 / 0.8 / 1.0 mm**；闭式回路降温实验持续加热 **10 000 W/m²（= 1 W/cm²，量级远低于芯片级）**，
  开泵后 `reversed the wall-temperature rise and achieved a maximum wall-temperature-reduction enhancement ratio of 94.87%`
  —— **94.87% 的基准未在摘要中定义 → 基准待确认**；多泵阵列电并联时流体并联阵列总电流近似可加、流体串联阵列非可加；
  制造工艺为牺牲支撑溶解辅助热成形（PVA 刻槽骨架 + 热缩管）。
- **禁令**：**685.9 ml/min 与 1849 Pa 不得写在同一工作点**，不得据此推算 P-Q 工作点或与机械泵扬程比较；
  **「壁温降低强化比 94.87%」基准未定义，不得单独引用**；**10 000 W/m²（1 W/cm²）必须随降温结论一起给出**。

## 8 · `10.1109/tcpmt.2026.3758639` —— **否决（热侧零数值）**
- 摘要**没有任何热阻、温度、热流密度数值**，热性能全为定性（`the arched copper blocks create extra heat conduction paths and reduce the
  module thermal resistance`、`while maintaining favorable thermal performance`）；唯一定量结论是**电气指标**（寄生电感 **1.99 nH**）。
- **scout 两处记错**：① Crossref **无 abstract 字段**（摘要只来自 OpenAlex）；② Crossref 把院系放在结构化 `department` 字段
  （`College of Electrical Engineering`），**按 2026-11-02 裁定不采用** → 单位只写 `Zhejiang University`。
- 备查：作者（6 位）`Ru Wang`(first)…`Zan Wu`(末位)，is_corresponding 全 False；created **2026-11-30**；
  issued 仅到年份 2026、page 1-1 → **early access 无卷期**；另有 steady-state thermal tests 但**未给任何数值**。
- **禁令**：**不得把 1.99 nH 当作散热成果引用；不得给出任何「热阻降低 X%」数值。**

## 9a · `10.18280/ijht.440527` —— **否决（覆盖面外）**
- 摘要**全文零次**出现 chip / electronic(s) / cold plate / CPU / data center / semiconductor，标题亦无；
  内容是黄铜矩形多微通道流动沸腾实验，**连背景句都没有电子散热语境**；热流上限 200 kW/m² = **20 W/cm²**，远低于芯片级 → **否决**。
- 日期需注意：created **2026-12-04**（窗口内），但 published-online/print/issued 均为 **2026-10-31**（*Int. J. Heat and Technology* 44(5)）
  → 若维护者推翻覆盖面判定，日期须写 2026-10-31，**不得写成 12 月新发表**。
- 备查：作者 `Amin Sami Altawwash`(first)、`Ekhlas Mohammed Fayyadh`、`Moayed Razzoki Hasan`(末位)，is_corresponding 全 False；
  Crossref affiliation 全空，OpenAlex raw：Altawwash = University of Warith Al-Anbiyaa（Refrigeration Technology Department, College of
  Modern Technologies）；Fayyadh/Hasan = University of Technology-Iraq（College of Mechanical Engineering）。
  数字（scout 漏两组）：GNP 单独 HTC **+15%**、CHF 延迟 **15.2%**，但压力与温度不稳定性略增；IPR 单独 流量波动 **−82%**、
  温度波动 **−73%**、压降 **−55.1%**，CHF 延迟 **6.5% 与 7.5%**（对应构型未说明）；GNP+IPR 组合 HTC **+19.4%**、压降 **−16.1%**、
  CHF 延迟 **20%**、流动不稳定性 **−87%**；MWCNT 涂层为负面结果。scout 所列七个数与原文一致；**基准（光滑无节流通道）原文未显式写出**。
- **禁令**：IPR 单独的「压降 −55.1%」与组合的「压降 −16.1%」**不得混用或择优引用**；「CHF 延迟 6.5 与 7.5%」含义未定义，不得引用。

## 9b · `10.1080/19942060.2026.2768619` —— **否决（覆盖面外）**
- `data-center cooling` **只出现在摘要第一句的背景列举**（`High-heat-flux applications, such as aerospace thermal management and
  data-center cooling, require efficient and compact heat-transfer structures.`），与 aerospace 并列；
  其余**无 chip / electronics / cold plate 任何字面** → **背景句不算覆盖面证据，否决**。
  另：**第 12 期已报过 TPMS 热沉题材**（功能梯度混合 TPMS 热沉），本条即便过覆盖面也属同题重复、价值低。
- 备查：作者 `Qingyu Xu`(first)、`Jie Chen`、`Jing Liu`(末位)；**is_corresponding=True 为 Jie Chen 与 Jing Liu 两位**；
  单位三位同为 `Xinjiang University`；created **2026-12-03**，published-online 2026-12-02，published-print 2027-12-31（预排，不作依据）；
  Crossref 无 abstract。数字：最优构型 **T-V2-4**，相对 **Gyroid 与 Diamond 两个参考结构**的平均 PEC 分别 **1.488 与 1.132**。
- **禁令**：PEC 1.488 / 1.132 的基准是 Gyroid / Diamond 周期结构，**不得写成「相对常规热沉」**。

## 汇总
通过 3（`dro2.70115`、`1742-6596/3361/1/012011`、`app162311957`）／
待确认 3（`rs-11942663`、`compel...11798373`、`5.0357867`）／
否决 4（`mi17121400`、`tcpmt.3758639`、`ijht.440527`、`19942060.2026.2768619`）

## scout 记录错漏（进 PR「流程备注」，不进正文）
- scout-D 候选 1：称作者「中间人员未逐一列出」，实为全部 6 位已交存；末位全名 **Xianming Dai**。
- scout-A 候选 17：称 OpenAlex 第一作者为 Furong Liu —— 今日复查（含按标题检索 count=1）**不可复现**，第一作者为 Weina Han 且 corr。
- scout-D 候选 3：称「Crossref 标题为空、作者单位未取到」—— 三项 Crossref 全部有交存。
- scout-D 候选 4（tcpmt.3758639）：称「摘要（Crossref 有）」—— Crossref 无 abstract，摘要来自 OpenAlex。
- scout-D 候选 6、7：摘要只读了前半段，漏掉全部后半段数字（JPCS 漏 7 项、app1623 漏全部定量结论）。

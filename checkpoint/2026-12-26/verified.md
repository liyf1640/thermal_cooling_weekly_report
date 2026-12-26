# 第 19 期 · 逐位核验回报汇总（4 批）

公共口径：判窗一律 Crossref `created`；单位按出版商交存原串、只写到大学/学院一级、`department` 字段不采用；
姓名两源冲突采 Crossref；`is_corresponding` 可直接作已核结论。
网络：仅 `api.crossref.org` / `api.openalex.org` / `export.arxiv.org` / `www.prnewswire.com` 可达；
`www.sciencedirect.com`、`ieeexplore.ieee.org`、`www.nature.com`、`onlinelibrary.wiley.com`、`www.tandfonline.com`、
`pubs.acs.org`、`www.researchsquare.com`、`asme.onlinelibrary.wiley.com`、`www.ebi.ac.uk`、`api.semanticscholar.org`
全部 403 → 所有期刊条目的全文均未能直读。

---

## 批次 1（4 条，全部通过）

### 1. 10.1016/j.icheatmasstransfer.2026.113458 —— 通过
翼型针肋液冷热沉多目标优化。*Int. Comm. Heat and Mass Transfer*，**卷 184、文章号 113458**，同行评审。
created **2026-12-23T19:33:24Z**；无 published-online；published-print 2027-02。
作者：① Karan Kumar ② **Mahmoud Eltaweel（通讯，`is_corresponding=True`）** ③ Hamza Babar。
单位（三人同串，Crossref affiliation 空，取 OpenAlex 原串）：`School of Physics, Engineering and Computer Science, University of Hertfordshire, Hatfield AL10 9AB, UK`
→ 落稿：University of Hertfordshire 物理、工程与计算机科学学院（城市邮编不写）。
摘要：Crossref 无，取自 OpenAlex 重建。
数字：热最优 Nu +17.06% / 压降 +51.58%（基准 straight-fin 直肋基线，明确）✅；水力最优 压降 −18.73% / Nu −12.52%（同基线）✅；
折中（refined desirability-based）设计 Nu +4.17% / 压降 −7.18% ✅ 但**该句未重申基准** → 待确认；
PEC **1.068** ✅ 口径为「全部设计中最高的性能评价准则值」，**不是相对基线的增幅**。
⚠️ **关键澄清**：原文 `validates the modelling approach against in-house experiments on a straight-channel heat sink`
—— 自建实验台是**直通道热沉**、验证的是 CFD 建模方法；**翼型构型与 18 组 DOE/RSM 结果全为仿真，无实验**。
**绝不可写「翼型针肋热沉经实验验证」。** 无绝对值（无 °C / kPa / W/cm²）。覆盖面命中。建议论文卡。

### 2. 10.21203/rs.3.rs-11985174/v1 —— 通过（预印本）
微通道冷板的可解释 ML + 物理关联式。Crossref type `posted-content`，**Research Square 预印本（2026-12）、未同行评审**，CC-BY 4.0，无卷期。
created **2026-12-23T06:47:21Z**；issued 2026-12-23。
作者：① **Ece Aylı（通讯，`is_corresponding=True`）**（Gazi University）② Eyup Kocak（Cankaya University）。
⚠️ 姓名两源差异：OpenAlex 作 `Eyup Koçak`（带 ç）→ **采 Crossref 的 Eyup Kocak**。两源单位原串完全一致，无 department、无城市。
摘要：**Crossref 交存出版商原文可得**（本批证据强度最高），与 OpenAlex 重建逐字一致。
数字（全部原文确有）：同流量下通道高度 **0.4 → 1.4 mm**，热阻 **约 −40%**、压降 **约 −80%**（原文 "about"，须写「约」）；
**同泵功下热阻约 −57%** —— 确属**同一组 0.4→1.4 mm 对比**，只是约束条件改为同泵功；
铝替铜热阻代价 中等设计 **4–10%**、最优设计 **13–25%**（机理：最优设计薄高肋壁使肋效率对固体导热系数敏感）；
物理关联式平均误差 热阻 **4.5%** / 压降 **7.2%**（拟合系数：热阻 3 个、压降 2 个）；
ARD Matérn-5/2 高斯过程代理 **2.3%** / **3.2%**。
⚠️ **误差基准**：摘要未逐字写明比对基准，按文意为其 CFD 数据集（关联式与代理用于 "replace costly CFD runs"）→ 待确认。
⚠️ CFD 本身是 "validated against published experimental data"，即对照**他人已发表实验数据**，本工作**无自建实验**。
无绝对值。覆盖面正中（micro-channel liquid cold plates）。建议论文卡。

### 3. 10.1109/tpel.2026.3767905 —— 通过（主体）
SiC MOSFET 固态断路器的直接接触两相冷却。*IEEE Trans. Power Electronics*，**letter，早期访问，无卷无期，page 1-6**，同行评审。
created **2026-12-24T20:44:11Z**；无 published-online；published-print 仅年份 2026。
作者：① Zhihao Zhou ② Ziyu Yu ③ Sihui Hong ④ Zan Wu，四人均 `Zhejiang University`（`place` 杭州、无 department）→ 落稿只写浙江大学。
⚠️ **Zan Wu 的 Lund University 归属：出版商交存元数据里完全没有，不得补写。**
通讯作者：两源均无标注 → **待确认**。摘要：Crossref 无，取自 OpenAlex 重建。
数字：3 倍额定电流下耐受时间 **0.069 s → 3.406 s** ✅，原文明确 "Experimental results demonstrate"，**是实测**；
原文另给 **"improvement of nearly 50 times"**（近 50 倍）✅ 可补。
⚠️ **对照组摘要未给** —— 未说明 0.069 s 对应风冷、单相液冷还是无附加冷却 → 待确认，**不得自行补「相对风冷」**。
⚠️ 工质仅 "a fluorinated liquid"（氟化液），**未给牌号** → 待确认。
⚠️ **结温/热流无任何数值**，只有定性「substantially suppressing the junction-temperature rise」+ 热网络分析显示重度过流下直接接触沸腾成为主导散热通道。
覆盖面明确命中。建议论文卡。

### 4. 10.1109/tcpmt.2026.3765930 —— 通过（主体），但 100×/12.5× 必须写成潜力估算
分段 TSV 嵌入微针肋的 3D 层间芯片冷却。*IEEE TCPMT*，**letter，早期访问，无卷无期，page 1-1**，同行评审。
created **2026-12-21T20:24:13Z**；published-print 仅年份 2026。
作者：① Geyu Yan ② Muhannad S. Bakir，二人均 `Georgia Institute of Technology`，
`department: ["School of Electrical and Computer Engineering"]` → **按 department 不采用规则，不补写院系**；OpenAlex 原串里也无院系。
通讯作者：两源均无标注 → 待确认。摘要：Crossref 无，取自 OpenAlex 重建。
⚠️ 原文：`This approach has the potential to enable up to a 100× increase in TSV density and a 12.5× reduction in oxide capacitance compared to conventional approaches`
—— 三个限定词缺一不可：**has the potential to / up to / compared to conventional approaches**；
**严禁写成已实现或实测**。基准「conventional approaches」具体指哪种常规 TSV 方案，摘要未界定 → 待确认。
⚠️ 实测内容：`Experimental characterization of a two-tier segmented micropin-fin prototype confirms the structural and fluidic continuity`
—— **仅确认结构连续性与流体连通性，无热阻、热流、压降、流量、温升任何数值**。
方法：多层硅片内含中等深宽比 TSV，经**混合键合**后再刻蚀，在 TSV 周围形成微针肋热沉，实现层间微流体冷却。
覆盖面明确命中。建议：可做薄论文卡，**降为线索更稳**（唯二数字均为潜力估算）。

---

## 批次 2（4 条：3 通过 + 1 事实通过但只够线索）

### 1. 10.1016/j.csite.2026.108835 —— 通过
锥形凸起阵列 + TIM 的芯片-热沉接触换热。*Case Studies in Thermal Engineering*，**卷 89、文章号 108835**，published-print 2027-01，同行评审。
created **2026-12-21T14:34:41Z**。
作者：Qingsong Song / Yinuo Di / Yifei Shi / **Hongtao Li（通讯）** / **Yunguang Ji（通讯）**（两位并列，`is_corresponding=True`）。
单位：Crossref 空；OpenAlex 原串五人同为 `School of Mechanical Engineering, Hebei University of Science and Technology, Shijiazhuang, Hebei, 050018, China`
→ 河北科技大学 机械工程学院（城市邮编不写）。摘要取自 OpenAlex 重建。
数字（全部原文确有）：21×21 阵列为代表构型；20 W；
**TIM 导热 0.5 → 3.0 W/(m·K) 时芯片最高温降 34.72 K** —— ⚠️ **基准已查清：同一 21×21 阵列、同在 20 W、只改 TIM 导热**，
**不是**「无凸起 + 低导热 TIM」；
接触区热阻占比 **45.6% → 11.3%**（口径 apparent thermal-resistance decomposition，同一 TIM 扫描区间）；
铜热沉薄 TIM 补充算例：峰值温度降 **1.487 K**、峰值温升等效热阻降 **2.134%**（对照为**薄 TIM 的平面无凸起铜热沉**，
与 34.72 K **不同口径、不可并列**）；
与**已发表文献**功率模块实测在**三个比对点**上最大相对温升误差 **3.25%**（**非作者自测**）；COMSOL Multiphysics 6.2 三维稳态热-结构模型。
可补：归一化 TME-FOM 在 5.0 W/(m·K) 下峰值 **5.81**；拐点分析给出 **3.0 W/(m·K)** 为工程折中。
⚠️ 摘要无自做实验数据（"fabricated" 一词措辞歧义、全文 403 无法排除）→ 按「仿真研究、以文献实测值校核」写，列待确认。
覆盖面明确命中（"reduces the maximum chip temperature"）。建议论文卡。

### 2. 10.1080/15435075.2026.2780876 —— 通过（一项基准归属待确认）
单相浸没冷却服务器的响应面优化。*International Journal of Green Energy*（T&F），**卷 24 期 1、文章号 2780876**，同行评审。
created **2026-12-24T12:30:26Z**；published-online **2026-12-24**；published-print 2027-12-31（名义日期）。
作者（采 Crossref）：Yu-Qing Tang / Tong-Tong Zhou / Hong-Liang Du（均 `Xi'an International University`）/
**Wen-Zhen Fang（通讯）** / **Wen-Quan Tao（通讯）**（均 `Xi'an Jiaotong University`，两位并列 `is_corresponding=True`）。
⚠️ 姓名两源差异：OpenAlex 首位作 `Yuqing Tang`、第四位用 U+2010 连字符 → 采 Crossref。两源均无院系 → 只写到大学一级。
摘要取自 OpenAlex 重建。
数字（全部原文确有）：工质 **FC-40**；CPU **130 W**；进液 **20 °C**；结温 **CPU1 55.72 °C / CPU2 55.48 °C**（须标机位）；
比风冷基线低**约 27 °C**（原文 "approximately 27°C lower than those of the corresponding air-cooled baseline case"）
—— ⚠️ **该风冷基线是本文自算还是引文，摘要未明示** → 待确认，只能写「相对相应风冷基线工况」；
等效对流换热系数 **1277–1287 W/(m²·K)**；优化后 CPU2 **平均温 55.57 → 50.12 °C**、等效热沉热阻 **0.3031 → 0.2563 K/W**。
⚠️ **口径提醒：55.57 °C 是平均温，与 55.48 °C 的结温不是同一指标，不可混用或互证。**
可补：降幅 **9.80%** 与 **15.44%**；响应面 **R² > 0.99**；手段为交错圆柱肋 + 进出口格栅 + 局部导流板，六参数 **Box-Behnken** 优化；
对象为 **modified 1 U server** 的三维共轭传热模型。
⚠️ 摘要全程未提任何实验或样机实测 → 按纯数值研究 + 响应面优化写。覆盖面明确命中。建议论文卡。

### 3. 10.1002/nme.70520 —— 事实通过，但只够线索；**覆盖面交维护者裁定**
几何不确定性下微通道热沉流道的鲁棒拓扑优化。*Int. J. for Numerical Methods in Engineering*（Wiley），
**卷 127 期 24、文章号 e70520**，published-online 2026-12-25、published-print 2026-12-30，同行评审。
created **2026-12-26T07:27:06Z**（正落本期末日）。
作者：Liangbing Guo / Zhan Kang，二人同串 `State Key Laboratory of Structural Analysis, Optimization and CAE Software
for Industrial Equipment Dalian University of Technology Dalian China` → 剥去重点实验室名与城市、原串无院系 → **只写大连理工大学**。
通讯作者：**待确认**（Crossref 无 `is-corresponding`；**OpenAlex 尚未收录本文**，`works/doi:...` 返回 Not Found，无第二源）。
摘要：**取自 Crossref 交存原文**（1611 字符，完整）。
**(a) 摘要无任何量化性能数字** —— 对 `%`、`K`、`°C`、`W` 正则扫描命中为空；收尾只有定性 "demonstrate its effectiveness"。
**(b) 覆盖面字面计数（摘要全文）**：`chip` 0、`electron*` 0、`cold plate` 0、`CPU` 0、`device` 0、`semiconductor` 0、
`thermal management` 0、`heat sink` 1（即 "microchannel heat sinks (MCHSs)"）、`substrate` 2（均为 "average substrate temperature"）。
器件归属只落在 MCHS 与 substrate temperature 两处。→ **本刊未决裁定项 (a) 的又一例。**
方法声明全部属实：空间随机阈值投影（高斯随机场无记忆变换）、EOLE 降维、稀疏网格非侵入式 PCE、
对平均基板温度**均值与标准差**的伴随灵敏度；控制方程 Navier–Stokes + 对流扩散能量方程，稳定化连续 Galerkin 有限元。

### 4. 10.1002/jtse.70042 —— 通过（「降 38%」基准缺失）
5.5D 封装架构热管理的数值研究。
⚠️ **刊名核实结论：Crossref 的 `container-title` 没错，前缀「对不上」是误会。**
ISSN **1948-5085 / 1948-5093** 即 ASME *Journal of Thermal Science and Engineering Applications* 的 ISSN；
OpenAlex `host_organization_name` = American Society of Mechanical Engineers；Crossref `resource.primary.URL` 指向
`asme.onlinelibrary.wiley.com/doi/10.1002/jtse.70042` —— 该 ASME 刊现由 Wiley 平台承载，故前缀 10.1002。
**落稿写「*Journal of Thermal Science and Engineering Applications*（ASME）」，不写成 Wiley 的刊。**
**文章号 e70042，无卷无期**；created **2026-12-24T06:35:33Z**；published-online **2026-12-23**；
Crossref `assertion`：received 2026-04-15 / accepted 2026-08-20 / published 2026-12-23。
作者：① Siddharth Nagarajan — 原串 `Digital Engineering—Simulation and Testing Becton Dickinson Technology Campus India Bengaluru India`
→ 企业写机构名 **Becton Dickinson Technology Campus India**（内部部门与城市不写）；
② **Kondapalli Venkatasubbaiah（通讯，`is_corresponding=True`）** — 原串 `Department of Mechanical and Aerospace Engineering
Indian Institute of Technology Hyderabad Hyderabad India` → **Indian Institute of Technology Hyderabad 机械与航空航天工程系**。
摘要：**取自 Crossref 交存原文**（1688 字符）。
数字：**8 W、5 CFM 下结温 exceeding 250 °C、安全限 ~120 °C** ✅ 摘要原句确有，但⚠️ **摘要未说明该算例的散热构型**
（紧随其后即写「小热沉可安全到 4 W/chiplet，大热沉可从容到 8 W/chiplet」）→ 引用须逐字引并注明构型未给，
**不得写成「5.5D 封装在 8 W/5 CFM 下普遍超 250 °C」**；
**10 W/chiplet 需至少 15 CFM** ✅ 但须补「大热沉前提下」；
**冷板使最高温度最多降 38%** ✅ 表述确有但**原文未给基准** → 按规则 17 **建议不写**，若必写须注明基准未给；
**板侧导热 "∼2.4 more times"** —— 原文措辞含糊（可读作 2.4 倍或增至 3.4 倍）→ **不要径直写「约 2.4 倍」**。
可补：工具 **Ansys Icepak**；小热沉安全上限 4 W/chiplet、大热沉 8 W/chiplet；结论提出需**双面散热**；结-板热阻高于经热沉的结-环境热阻。
⚠️ **(a) 冷板算例确有，但以风冷为主、冷板是「风冷到顶之后怎么办」的升级对照，不是本文主体** → 不要写成一篇冷板/液冷论文。
覆盖面明确命中（电子封装散热）。建议论文卡（38% 与 2.4 倍按限定写或略去）。

---

## 批次 3（6 条：通过 2、待确认 3、降级线索 1）

### 1. arXiv:2612.34105 ThermArena —— 待确认（仅「共同一作」一项）
*From Design Automation to Research Automation: A Thermal Modeling Case Study in Advanced Packaging*。
arXiv Atom `published` **2026-12-21T06:19:29Z**，`updated` 同（**仅 v1**）；21 pages / 12 figures / 12 tables；PDF 首页分类 **cs.CL**；
无 DOI、无 journal-ref → **arXiv 预印本（2026-12）、未同行评审**。
作者（arXiv Atom 无 affiliation，逐位取自 PDF 首页标题块）：
Zhen Hang¹*、Kuiye Ding¹*（University of Technology Sydney）；Hongshang Liao²（Shenzhen University）；
Jack Wei³（Shanghai Jiao Tong University）；Wei Xing⁴（The University of Sheffield）。原串只带国别、无院系 → 只写大学一级。
通讯作者无标注。
⚠️ **与 scout 的唯一出入**：`*` 上标确有，但**全文（含页脚、致谢）检不到 `*` 释义，无 "equal contribution" 字样**
→ **不要写「共同一作」**。
数字（★=摘要内，▲=仅正文）：
- ★ 21 次自主研究运行、七种设置（正文另报共 32 次：21 主搜索 + 反馈搜索 + 3 次干预）
- ★ 全部优于 **9 个**人工基线 + 最强基线的**四模型集成**，在 **3,000** 个留出温度场上
- ★ RMSE / 峰值温度误差分别降 **27.0% / 53.0%**，基准 = **最强单模型基线**（"relative to the strongest single-model baseline"）
- ▲ RMSE 中位数 **0.434 K** vs FSU-FNO **0.595 K**（表 II 作 0.4342 / 0.5951）
- ▲ 峰值误差 **0.355 → 0.167 K**；▲ 最佳单次运行 RMSE **0.387 K**（Solo+Code-2）
- ★ **14 / 21** 个配方重训后在布局与材料变化任务上胜过最强基线
- ▲ S5 零样本中位数 **23.15 K** vs FSU-FNO **23.38 K**；摘要只定性说零样本泛化 "remains challenging"
⚠️ **必补口径**：27.0%/53.0% 基准是最强**单模型**而非四模型集成（集成 test RMSE 0.533 / peak 0.283，对 0.434 / 0.167）；
S5 仅 **11/21** 跑赢基线，且 21 次的 S5 RMSE 跨度 **9.45 K 至 1.7×10⁶ K**（某次 S4 仅 0.433 K 却在 S5 达 1.74×10⁶ K，
Case14 占其五封装误差和 99% 以上）—— 这是比「23.15 vs 23.38」更实的局限。
数据：数据集 = **OpenTherm**，场由 **HotSpot** 生成；**S4 = OpenTherm 的「环境温度与冷却」设置**（覆盖工况最宽故选作开发集）；
规模 10,800 训练 / 1,200 验证 / 3,000 测试；网格 **64×64**；七张输入图 = 芯粒功率、两个空间坐标、热导率、环境温度、换热系数、对流热阻。
⚠️ **(c) 已确证**：冷却只以换热系数/对流热阻形式输入，模型输出写成 `Tamb + Q·Rconv` 加零均值空间场；
**全文无 cold plate / 流道 / 流动求解内容** → 作技术局限写实。覆盖面命中（先进封装/芯粒热代理）。建议论文卡。

### 2. 10.1109/tcad.2026.3766289 CUTh-Solver —— 待确认（可收，但**禁写任何加速倍数**）
*IEEE TCAD*，**提前获取，page 1-1，无卷无期无文章号**，同行评审。created **2026-12-21T20:27:25Z**（OpenAlex `created_date` 2026-06-18 不采）。
⚠️ **scout 正确：摘要里没有任何加速倍数。** 摘要收尾原句（含交存原始拼写错误）：
"Experimental results show that CUTh-Solver achieves **significant speedups** over the GPU-accelerated COMSOL Multuphtsics 6.4,
NVIDIA's native general-purpose sparse libraries, and academic solvers exploting structured stencils."
Crossref 未交存摘要，上述取自 OpenAlex 重建；IEEE Xplore 403 → **一个倍数都不能写**。
作者 12 位（Crossref 原串）：Chenghan Wang / **Zhen Zhuang（通讯，全文唯一）** / Shui Jiang / Siyuan Liang /
**Xiaoman Yang**（⚠️ 两源冲突，OpenAlex 作 "Xiaomin"，**采 Crossref**）/ Xiaoman 等五位为 The Chinese University of Hong Kong；
Kai Zhu / **Darong Huang** / David Atienza 为 EPFL（⚠️ Darong Huang 两源冲突：OpenAlex 另多一条 The University of Hong Kong
→ **按原串 + 冲突采 Crossref，写 EPFL 一个单位**，若要写双聘则标待确认）；
Luis Costero — Universidad Complutense de Madrid；Rongmei Chen — Peking University；
Tsung-Wei Huang — University of Wisconsin at Madison；Tsung-Yi Ho — The Chinese University of Hong Kong。
可写内容（摘要、无数字）：面向 3D IC 高分辨率稳态与瞬态热仿真的 SPD 方程组，GPU 上预条件共轭梯度稀疏求解器；
物理耦合引导的**自适应细粒度混合精度**；压缩对角（DIA）存储 + 逐对角线 SpMV + Chebyshev 多项式预条件子协同设计。
代码 https://github.com/Chenghan-Wang/CUTh-Solver 。覆盖面命中。**只作线索一句话。**

### 3. 10.1109/ciycee72717.2026.11829450 Shower Power 分区优化 —— **降级为线索（禁写数字、禁写「实验」）**
会议全称（Crossref `event`）：**2026 China International Youth Conference on Electrical Engineering (CIYCEE)**，
**中国武汉，2026-10-29 至 2026-11-01**；page 1-6；proceedings-article。created **2026-12-21T20:18:21Z**；issued 2026-10。
作者：Huidong Huang / Jun Zhao / Chunyang Man / Wubin Kong / **Tong Wu（On Semiconductor，原串含 Scottsdale，城市不写）** / Yong Kang；
除 Tong Wu 外五位均为 Huazhong University of Science and Technology。**无通讯作者标注。**
⚠️ **摘要内无任何量化数字** —— 热阻降幅、结温不均降幅、流量、压降全部未提。只有定性句：
"the optimized structure redistributes cooling capacity and can effectively reduce junction-to-fluid thermal resistance
and junction temperature nonuniformity, **provided that hotspots are accurately identified**"。
⚠️ **「实验」不属实／至少无据**：摘要明确优化起点是**仿真温度场**（"Based on the **simulated** temperature field of the baseline structure"），
结论句虽用 "Experimental results show"，但摘要通篇无样机、无测试台、无实测工况字样，IEEE Xplore 403 无法读全文
→ **不得写「实验验证」「实测」**。摘要取自 OpenAlex。覆盖面命中（车用 SiC 功率模块）。

### 4. 10.1016/j.ijheatmasstransfer.2026.129942 高速温敏漆热成像 —— 通过（仅「87%」基准待确认）
*IJHMT* **卷 277、文章号 129942**，created **2026-12-23T19:46:17Z**，在线 2026-12-23，published-print **2027-05**，同行评审。
作者（Crossref 未交存 affiliation，取 OpenAlex 原串）：Zhongqi Liu / Yan Yan / Wenxuan Pu / Xiaolong Ma /
**Dongsheng Wen（通讯，`is_corresponding=True`，原串为德文 Technische Universität München）**，五位同属**慕尼黑工业大学**，原串无院系。
数字（全部摘要内确有）：**4000 Hz**；**15.5 µm/像素**（口径是**采样间距**，不是分辨率）；有效空间分辨率**约 45 µm**；
工质 **Novec 649**；可分辨**约 0.5 °C** 的微弱但可重复温度振荡（限定在**池沸腾**工况）；
气泡合并期间局部热流 **+87%** —— ⚠️ **数值确有、基准未给**（未说明是相对合并前同点、周围区域还是时均值）→ 注明未给基准或不写。
构造要素：透明 ITO/蓝宝石加热片 + TSP 涂层 + **薄金膜**（防气泡污染信号）。
覆盖面命中（"Novec 649, a dielectric fluid of increasing importance for immersion cooling"）。建议论文卡。

### 5. 10.1021/acs.iecr.6c02671 盐水合物相变微胶囊 —— 待确认（主体成立，两项读不到）
*Industrial & Engineering Chemistry Research*（ACS），**网络首发、无卷期页码**，created **2026-12-23T02:02:06Z**，
published-online **2026-12-23**，同行评审。摘要**由 Crossref 交存**（一手，含完整数字）。
作者 13 位，除两位外均 Northwestern Polytechnical University（原串无院系）：
Ke Xu / Cheng Zhu / Ben Li / Tianshuai Wang / Haozhe Wu / Yuxin Shi / Yujie Liu / Zhikai Wang / Xiaofeng Ye /
**Weijie Liang（Ningbo Institute of Northwestern Polytechnical University，原串独立机构，不并进大学名）** / Xule Yang / Qiuyu Zhang /
**Yanhui Chen（通讯，全文唯一；双聘 Ningbo Institute of NPU + NPU）**。
数字（全部 Crossref 交存摘要内确有）：储能密度 **220.7 J/g** —— ⚠️ **限定条件 DSP 掺量 2 wt%**（scout 漏了，必须补）；
过冷度 **1.7 °C**（同一 2 wt% 条件）；200 次热循环焓保持 **>95.6%**；
芯片从 **25 → 70 °C** 用时较**空白对照样品**延长 **462.6%**；可补：焓效率 **95.5%**、冷却时长延长 **212.7%**。
体系：三水合醋酸钠（SAT）+ 三种盐水合物成核剂（DSP / SPM / SCD），W/O 乳液界面聚合成聚氨酯（PU）壳。
⚠️ **两项读不到（pubs.acs.org 403）**：摘要未定义 "blank control" 具体是什么、未说明 "chip" 是真实芯片还是模拟热源
→ 只能写「相对摘要所称的空白对照样品（组成原文摘要未给）」，**不得写成「相对裸芯片」**；不加「实测真实芯片」的定性。
另：相变温度区间摘要未给（SAT 约 58 °C 熔点与 70 °C 判据的关系未交代）→ 入技术局限。覆盖面命中。建议论文卡。

### 6. 10.1109/pset70807.2026.11834048 IGBT 结温预测 —— 通过
会议 **2026 5th International Conference on Power Systems and Electrical Technology (PSET)**，
`event` 记 **日本大阪，2026-08-17 至 2026-08-21**；**页 151–157**；proceedings-article。
created **2026-12-22T20:43:38Z**；issued 2026-08（会议 8 月召开、本周才由 IEEE 交存上线，来源里如实写）。
作者：Peng Yang / Ran Yao / Hui Li / **Francesco Iannuzzo（Politecnico di Torino）** / Wei Lai / Xin Chen / Fusheng Wang，
除 Iannuzzo 外六位均为 Chongqing University。**无通讯作者标注。**
⚠️ **Iannuzzo 单位专项核查**：出版商交存原串明确为 "Politecnico di Torino, Turin, Italy"，Crossref 与 OpenAlex 一致、无冲突
（OpenAlex 原串即派生自 IEEE 交存，非独立第二源）→ **写 Politecnico di Torino，不得改写为 Aalborg University，也不加「疑为」**。
数字：对标**有限元结果**的平均相对误差 **约 0.32%**（恒定热源）与 **约 0.53%**（功率循环），原文均带 "about" → 写「约」；
模态截断降阶属实。⚠️ **口径归属：基准是有限元仿真、非实测** —— 这是本条最主要的技术局限。
⚠️ 降阶后阶数与加速比：摘要只说 "significantly reduced"、"computational efficiency"，**无倍数 → 不得写任何加速倍数**。
摘要取自 OpenAlex。覆盖面命中（多芯片 IGBT 模块结温与芯片表面温度场），无冷板/流体内容。建议论文卡（薄卡）或线索。

---

## 批次 4 · 产业动态：Trane Technologies 收购 Baltimore Aircoil（BAC）—— **否决（无一手来源）**

一手原文全部不可达，**七项数字无一追得到可读 URL**，连交易是否真实存在都无法从任何可读文本确认。
按 rules 第 1 条（检索页摘要不作数）、第 3 条（每个数字必须能追到 URL）、第 4 条（一手优先），**本条不得进本期刊物任何一节**，
也不得降级为「据报道」或「待确认」写法。
逐次尝试与失败形态（全部实测）：
- `curl -sL` + WebFetch 两路试 `https://www.sec.gov/Archives/edgar/data/0001466258/000162828026080525/tttoacquirebacpressrelease.htm`
  → curl http=000 / exit 56，`[agent-proxy] www.sec.gov:443 — connect_rejected, HTTP 403`；WebFetch `getaddrinfo ENOTFOUND`。
- 同样两路试 Business Wire 稿 → curl 403 connect_rejected；WebFetch ENOTFOUND。
  **上期「403 ≠ 不可达」这次不成立：两路均为策略拒绝，不是反爬验证页。**
- `https://data.sec.gov/submissions/CIK0001466258.json` → 403 connect_rejected，**8-K 受理日期与附件清单取不到**。
- `www.tranetechnologies.com`、`investors.tranetechnologies.com`、`www.baltimoreaircoil.com`、`baltimoreaircoil.eu`、
  `www.amsted.com` → 全部 403 connect_rejected。
- `www.prnewswire.com` 可达（HTTP 200），站内 "Baltimore Aircoil" 仅 6 条命中、**全为市场研究机构稿，无 Trane–BAC 交易稿**；
  "liquid cooling"、"cold plate" 列表亦无该稿。
- `www.datacenterdynamics.com` 检索页 HTTP 403（站点自身返回）。
**标的 BAC 做什么**：一手证据未取到，按待确认处理；但现有可读证据一致指向**排热端（冷却塔 / 干式 · 绝热 · 混合冷却器）**，
**不是冷板、不是 CDU、不是液冷分配** —— 即便日后取到一手稿，**绝不能写成「液冷并购」或「冷板并购」**。
（佐证来自 PRN 上的分析师机构稿、窗口外，只作内部判断用，不得进事实节。）
先例一致：`drafts/excluded-numbers.md` 第 226 行记 Eaton 收 Boyd Thermal、Ecolab 收 CoolIT 的交割信息此前即因「未直读一手稿」被排除。
**窗口内（12-20~12-26）PRN 另无任何相关冷板 / 液冷一手新闻稿**（命中 3 条均不相关；Anax×GRC 12-16、QuettaFlow 12-15、
Giga Computing 12-17 等均在窗口外且为浸没而非冷板）。

---

## 去重与更正
四批共核 **15 条**（14 篇文献 + 1 条产业），全部 DOI / arXiv id 与 `drafts/reported-index.md`、`drafts/excluded-numbers.md`、
`docs/briefings/` 比对**均无命中**，无重复报道。
`docs/` 与 `drafts/` 全库 grep `Bakir|micropin|interlayer` 零命中 → 层间冷却/微针肋方向本刊此前未报过。
**四批均未发现与前期已发布内容冲突之处 → 本期无需「更正」节。**

## 受阻项（只进 PR「流程备注」，不进刊物）
为核 CUTh-Solver 的加速倍数与 TSP 的「87%」基准，曾尝试抓取 `api.elsevier.com` 全文接口与 `xplorestaging.ieee.org` 的 PDF，
该次调用被 auto mode 分类器以 Unauthorized Access 拒绝；`pubs.acs.org`、`ieeexplore.ieee.org`、`www.sciencedirect.com` 均为网络策略 403。
核验员未以其他工具或脚本绕行。

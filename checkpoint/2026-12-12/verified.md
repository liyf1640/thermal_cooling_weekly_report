# verifier 回传（第 17 期）· 学术侧 + 产业侧

## 学术侧

去重前置：`pel2.70365`、`imece-india2026-188113`、`imece-india2026-187549`、`detc2026-195024`
及 7 条 Elsevier DOI 尾号，在 docs/ 与 drafts/ 全库 grep 均无命中（候选 4 的 arXiv 前身除外）。

### 候选 1 · SiC 多芯片 MOSFET 模块片上测温热不平衡 —— **通过**
题名原串：Thermal Imbalance in a Multi-Chip SiC MOSFET Power Module Using on-Chip Temperature
Sensors: MOSFET vs. Body-Diode Conduction
作者/单位（Crossref `affiliation[].name` 原串，剥城市/州/国后）：
1. **Nick Baker**（sequence first，ORCID 0000-0003-2599-9386）原串 `Department of Electrical and Computer
   Engineering The University of Alabama Tuscaloosa Alabama USA` ⇒ **The University of Alabama 电气与计算机工程系**
   （院系在 name 原串内、非 department 字段，可写）
2. **Szymon Bęczkowski** 原串 `AAU Energy Aalborg University Aalborg Denmark` ⇒ **只写到 Aalborg University**
   （AAU Energy 为下属系/所级单元，按 rules 第 2 条「拿不准只写到学校」；原串字面入跨期清单）
3. **Francesco Iannuzzo** 原串 `Politecnico Di Torino Turin Italy` ⇒ **Politecnico di Torino**
   （交存串为都灵理工，**不得按作者履历改写为奥尔堡**）
**通讯作者：Nick Baker**（OpenAlex `is_corresponding` 仅他为 true）→ 按 rules 第 2 条直接作已核结论，不标待确认。
数字（Crossref abstract 原文，逐位核到）：
- 1200 V / 400 A rated half-bridge module ✓；4 paralleled chips per switch position ✓
- `On-chip NTC thermistors are **retrofitted**` ✓（后装）
- 硅凝胶口径：原文 `This enables individual chip temperature measurements to be performed with Silicone
  gel present within the module.` → 卖点是**保留硅凝胶条件下仍能逐芯片测温**，不是「模块内有硅凝胶」
- **14.5 → 30.1 °C**：原文 `In the most extreme case, operating in body-diode mode with an altered
  heatsink orientation increases the minimum to maximum chip temperature imbalance **across all chips**
  from 14.5°C to 30.1°C.` ⇒ 口径=全部芯片，且限定 **most extreme case**（候选漏此限定，成稿须补）
- **12.8 vs 2.8 °C**：原文 `across **one switch position** with the same heatsink orientation…
  increases the minimum to maximum chip temperature **spread** to 12.8°C in comparison to 2.8°C in
  MOSFET mode.` ⇒ 单个开关位、同一热沉朝向；原文此处用 spread
- **5%**：原文 `The junction-to-ambient thermal resistance is **estimated** to be up to 5% higher…`
  ⇒ 🔴 **是「估计」不是「测得」，成稿必须改**
- 可补：`The location of the hottest and coldest chip is also altered depending on conduction mode.`；
  数据覆盖 `conduction in MOSFET mode at a lower than recommended gate voltage`
日期/状态：Crossref `type: journal-article`，IET Power Electronics（出版者 IET），
**created 2026-12-08T05:50:03Z（判窗依据，窗内）**，published-online 2026-12-07，卷 19 期 1 文章号 e70365，CC-BY 4.0。
⚠️ `published-print`/`issued` 为 **2026-01**（Wiley/IET 期归属怪癖）—— 不作依据，**切勿当刊出日期写**。
结论：已刊出的同行评审期刊论文，非预印本。
与第 15 期已报 McMaster「SiC 多芯片广义 Fourier 级数热模型」（DOI 10.1109/tpel.2026.3758090）关系：
**确认两项不同工作** —— 作者零重合、机构零重合、方法不同（解析热模型 vs 后装片上 NTC 实验）。可收。
待确认项：无。

### 候选 2 · 非均匀多微通道热沉 —— **通过（通讯作者待确认）**
作者/单位：**Asit Kumar Meher**；**Amit Agrawal**；**Sandip K. Saha** —— 三人 `affiliation[].name` 均为
`Indian Institute of Technology, Bombay , ,`（尾部逗号为 ASME 交存噪声），`place` = Mumbai, India
⇒ 统一写 **Indian Institute of Technology, Bombay**，原串无院系故不写院系，不写 Mumbai。
⚠️ 陷阱已命中并避开：OpenAlex `raw_affiliation_strings` = `Indian Institute of Technology, Bombay,
Mumbai, India`（name + place 扁平拼接），不可直接用。另 OpenAlex 显示第三作者为 `Sandip Kumar Saha`，
**Crossref 原串是 `Sandip K. Saha`**，按出版商原串写后者。
数字（均核到，与候选一致）：Four 27-channel configurations（uniform / converging-diverging / hourglass /
diamond-shaped）✓；heat flux 200 W/cm² ✓；Re 50–250 ✓；
- `At Re = 250, the converging-diverging design achieved approximately 18% higher Nusselt number than
  the uniform case` ⇒ **基准 = uniform 构型，须写明**
- `The **maximum substrate temperature** was reduced from 365 K (uniform) to 360 K` ⇒ 确为最高基底温度
- `PEC … yielded values of 1.58-1.75 **for the converging–diverging microchannels**` ⇒ 只属会聚-发散构型
- `deviations below 12% **at higher flow rates**` ⇒ 🔴 原文确实限定「高流量下」，成稿必须带
- 口径提醒：题名为 Numerical Study，摘要自述 `a combined numerical and experimental investigation`，
  实验仅用于压降与温升验证 → 建议写「数值为主、附压降与温升实验验证」
日期/状态：`type: proceedings-article`，container-title = `Volume 3: Advances in Thermal Technology;
Cyber Physical Systems + AI/ML; India Oil & Gas Pipeline Conference 2026`，
event.name = ASME 2026 IMECE - India（IMECE-INDIA2026，Chennai，会期 2026-09-03~09-05），文章号 **V003T04A019**。
**created 2026-12-08T18:03:12Z（判窗依据，窗内）**，published-online 2026-12-08，issued = 2026-09-03（会议首日）。
🔴 **评审状态：元数据只交存 `proceedings-article`、未交存任何评审信息**，ASME 官方站全域不可达。
**建议写法「ASME IMECE India 2026 会议论文集正式出版（会议论文，2026-12-08 上线）」，
不要写「已通过同行评审」，也不要写「预印本」。**
待确认：① 通讯作者（Crossref 三位 sequence 全 additional、OpenAlex is_corresponding 全 false ⇒ 未交存）；
② 会议评审方式（按上述写法规避，不入技术局限）。

### 候选 3 · 冷喷涂铜-石墨烯微翅片 —— **建议否决（覆盖面闸门不过 + 零热性能数据）**
摘要**无 chip、无 cold plate、无 electronics（名词）、无 electronic cooling**；唯一相关字面是开篇动机句里的
形容词 electronic：`Efficient thermal management is critical for high-power electronic and energy systems,
requiring engineered surfaces with enhanced heat dissipation capability.` 及
`…demonstrating the potential of mask-assisted CSAM for advanced thermal management applications.`
载体为 **Al6061 heat spreaders**，全文无冷板、无芯片、无器件级对象 ⇒ 关联仅止于一句通用动机语。
**零热性能数据确认**：无温度、热流密度、换热系数、热阻、热导率、任何热实验/仿真结果；全部数字为几何与成分。
作者/单位（补全）：S. Akhil Teja；Saiful Wali Khan；Varun Kumar；Vinay Gidla（**University of Turku**）；
Navaneeth K. M.；Harpreet Singh —— 除 Gidla 外五位均 **Indian Institute of Technology Ropar**。通讯作者未交存。
数字全部核到：底径约 1160 μm、间距约 840 μm、高约 721 μm、Cu + 1 wt.% GNP、Raman 证实石墨烯保留；
16*16 阵列使 32*32 mm 基板有效表面积 increased by approximately 40-42% compared to a flat surface
—— ⚠️ 原文前置 `Based on the measured fin geometry and array distribution`，即**由实测翅片几何推算的面积增益，
不是实测散热增益**。created 2026-12-08T18:06:32Z，文章号 V001T01A006。

### 候选 4 · GB200 流道优化 —— **确认同一工作**
题名与 arXiv:2605.20657 **逐字一致**；作者 Michael Acquah、Zheng Liu（均 `University of Michigan-Dearborn`）
**逐位一致无增减**；摘要逐句一致（唯一差异 interdigitated → inter-digitated）；同一框架、同一 GB200
两 GPU + 一 CPU 算例。⇒ **命中已报**（reported-index:139、:265），仅可按 rules 第 11 条以一句话「进展更新」提及。
出版信息（可直接写）：出版者 ASME，`type: proceedings-article`，会议 **ASME 2026 IDETC-CIE**（Houston，
会期 2026-08-23~08-26），卷 **Volume 3A: 52nd Design Automation Conference (DAC)**，**文章号 V03AT03A043**，
无卷号/期号，**created 2026-12-08T19:50:30Z（窗内）**，published-online 2026-12-08，issued 2026-08-23。
arXiv 前身 v1 2026-05-20、v2 2026-06-03，arXiv 侧尚未回链 DOI。
🆕 **通讯作者 Zheng Liu**（OpenAlex is_corresponding true）—— 第 2 期未有的新增可核事实。
🔴 **措辞**：元数据只证明「已作为 ASME IDETC-CIE 2026 论文集正式出版」，**未交存评审信息**
→ **不得写「已通过同行评审」/「已进入同行评审会议」**，只写「论文集正式出版 + 文章号 + 上线日期」。

### 7 条 Elsevier「取不到即结案」
共性：Crossref `abstract` **全部缺失**（无该键）；`author[].affiliation` **全部为空数组**（Elsevier 未交存机构）；
`published-online` 全部 null；`published-print`/`issued` 均 2027 年期号。
⚠️ **已分配卷号与文章号，不是无卷期的纯 in-press。** 作者姓名可写，单位一律待确认，摘要无法取得
⇒ **只能挂账，不得入正文论文卡**。
| DOI | created（实测） | 卷/文章号 | issued |
|---|---|---|---|
| 10.1016/j.enconman.2026.122525 | 2026-12-10T21:26:30Z | ECM 374, 122525 | 2027-02 |
| 10.1016/j.ijheatmasstransfer.2026.130010 | 2026-12-08T23:48:09Z | IJHMT 275, 130010 | 2027-04 |
| 10.1016/j.ijthermalsci.2026.111596 | 2026-12-09T17:23:25Z | IJTS 234, 111596 | 2027-04 |
| 10.1016/j.ijheatmasstransfer.2026.130004 | 2026-12-07T12:07:49Z | IJHMT 275, 130004 | 2027-04 |
| 10.1016/j.applthermaleng.2026.134349 | 2026-12-10T09:54:21Z | ATE 314, 134349 | 2027-01 |
| 10.1016/j.icheatmasstransfer.2026.113360 | 2026-12-07T17:33:20Z | ICHMT 183, 113360 | 2027-01 |
| 10.1016/j.applthermaleng.2026.134402 | 2026-12-12T10:39:12Z | ATE 314, 134402 | 2027-01 |
作者原串见 scout-A / scout-D 存档。最后一条交存姓名为「姓 名」倒序（given: Wang / family: Chenjie 等），
Elsevier 交存原样，**要写中文名需另有一手依据，本次无法确认**。

### 给成稿的三条硬性修正（已全部应用）
1. 候选 1 的 5% 写成**「估计高出至多 5%」**，不能写「测得」。
2. 候选 1 的 14.5 → 30.1 °C 须带**「最极端情况下」**与**「全部芯片范围」**；12.8 vs 2.8 °C 须标
   **「单个开关位、同一热沉朝向」**。
3. 三条 ASME 会议论文**一律不写「已通过同行评审」**；候选 2 的「低于 12%」须带**「高流量下」**，
   PEC 1.58–1.75 限定**仅会聚-发散构型**，18% 须写明**基准为均匀构型**。

**本次核验未发现前期已归档周报内容与原文不符之处，无需「更正」节条目。**

## 产业侧

网络：✅ `www.prnewswire.com`（含 /apac/、/in/）、`www.delloro.com`；
❌ 403/不解析：`www.coolermaster.com`、`aleria.ai`、`www.aleria.com`、`tbreak.com`、
`businessnewsthisweek.com`、`www.carrier.com`、`www.globenewswire.com`。

- **候选 1 Cooler Master × Aleria —— 否决**。核到的事实为零；一手与二手全部读到 0 字符；
  PRN 按 `Cooler Master` 与 `Aleria` 全库检索各只返回 5 条模糊匹配、无一相关 ⇒ 该稿不在 PRN 上。
  2.5 MW / 990 GPM / approach 4–5 °C / 双系统 / 32 台联动 **一个都追不到 URL**（rules 第 3 条）；
  dateline 不可知、是否窗内未知。**一个字都不能写，也不得写成「据报道」或「厂商宣称」**。
- **候选 2 Carrier 获奖稿 —— 否决**（稿本身已核实、一手、在窗内：dateline `SINGAPORE, Dec. 10, 2026`、
  `datePublished 2026-12-09T21:00:00Z`、全文 3,431 字符读完）。无任何产品/规格/产能/订单/交付事实；
  四个规模数字为无口径无时点无第三方佐证的企业自述（rules 第 28 条）。详见 excluded-numbers。
- **候选 3 Dell'Oro —— 通过**（仅进「前瞻分析」）。两源直读：PRN 6,771 字符全文 + 官网 9,678 字符读 8,000，
  正文逐句一致。与第 1 期整组排除的那组**已确认隔离**（排除组 URL 为 `/news/…7-billion-by-2029…`，
  本条为 `/newsroom/…forecast-2030/`，不同报告不同发布不同口径）。
  原文措辞：`expected to **approach** $30 billion in manufacturer revenue by 2030`；
  `a **more than 30 percent** CAGR from 2025 to 2030`；`Revenue is **set to exceed** $12 billion in 2026`。
  口径整句：`The forecast reflects a **comprehensive resizing of the market**, with broader coverage of
  vendors and of the value chain, from coolant distribution units (CDUs) and cold plates to piping and valves.`
  报告 About 段另覆盖 two-phase and hybrid DLC、immersion，及 CDU 与冷板的出货量与平均售价。
  署名 **Alex Cordovil，研究总监**。日期三处一致 **2026-12-08**（PRN dateline / datePublished 12:30Z / 官网）。
  ⚠️ 原文为单相 DLC 占 2030 年新增液冷容量的 **vast majority（绝大多数）**，候选写的「多数」弱于原文，已改。
  ❌ **稿内对第三方的二手转述一律不引**（rules 第 4 条）：Eaton 收购 Boyd Thermal（本刊未报过，
  **不得凭本稿新报**）、Ecolab/CoolIT 与 Trane/LiquidStack（须引既有一手源）、JCI 领投 Accelsius B 轮、
  Carrier 加入 ZutaCore C 轮、Google OCP Deschutes 规范、NVIDIA Vera Rubin 45 °C、
  Microsoft Maia sidekick 与 Meta Catalina 的定制 L2A。
- **候选 4 Research and Markets —— 否决**。GlobeNewswire 403、读到 0 字符，两个数字追不到任何可读 URL。
- 🔴 **PRN 窗内全库扫描新增两条（已实读一手稿，均已收入本期）**：
  **① Koç Holding 协议收购 Güntner Group 75%**（`ISTANBUL and FÜRSTENFELDBRUCK, Germany, Dec. 7, 2026`，
  `Dec 07, 2026, 04:45 ET`，全文 9,606 字符读完，`SOURCE Koç Holding`）：16.85 亿欧元总股权价值、
  A-HEAT 留 25%、待股东与监管批准、预计 2027 上半年完成；五国制造枢纽、26 个销售办事处、近 7,000 员工；
  ⚠️ 2026 财年收入约 9.2 亿欧元 / 同比 +30% 为**管理层基于未审计数据的 projections**，须标明。
  reported-index 无 Güntner / Koç / A-HEAT 命中，**新**。
  **② STULZ USA CyberAir 3 Pro DX**（`FREDERICK, Md., Dec. 11, 2026`，`Dec 11, 2026, 15:04 ET`，
  全文 4,019 字符读完，`SOURCE STULZ Air Technology Systems, Inc.`）：R-454B；10 个型号 17–115 kW；
  三种配置；取代 CyberOne COS-DX 与 CyberAir CFS DX；现已上市；EPA 自 2027-01-01 要求 GWP<700、R-454B 为 466；
  ⚠️ 占地 −26%~58% / 重量 −27%~56% 的**基准是 STULZ 自家上一代、非行业平均**，须写明。无 STULZ/CyberAir 命中，**新**。
  ⚪ 弱命中 ALT Group CDC-20 集装箱（风冷、液冷相关度低）与 Supermicro DCBBS（无冷却内容）**未收**，详见 excluded-numbers。

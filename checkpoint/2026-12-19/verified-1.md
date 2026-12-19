# 核验组 1（5 条最强论文卡候选）

环境：`api.crossref.org` / `api.openalex.org` 可达；`sciencedirect.com`、`ieeexplore.ieee.org`、`iopscience.iop.org`、`www.nature.com` 均 403；**`www.ebi.ac.uk`（Europe PMC）与 `api.semanticscholar.org` 同样 403，故无第三方二次源可交叉验证**。4 条摘要取自 OpenAlex，1 条（#2）Crossref 无摘要。

## 1 · Localized metal foam integrated pin fin heat sinks for hotspot thermal management —— **通过**
- **Crossref created 2026-12-17T01:59:18Z**（deposited 12-17T06:46:18Z）。❗scout 说 12-18 错了（那是 OpenAlex created_date）。published-online 无；published-print / issued 2027-05。OpenAlex publication_date 2026-12-17。→ **在窗内**。
- 作者（Crossref author 无 affiliation / 无 is-corresponding；以下取 OpenAlex raw_affiliation_strings / is_corresponding）：
  1. Tahsin Ul Haque（first）— `Department of Mechanical Engineering, University of Mississippi, Oxford, MS, USA`
  2. Suresh Barua Pritam — 同上
  3. Amitav Tikadar（**通讯**，is_corresponding=True，仅此一位）— 同上
  → 裁剪后写：**University of Mississippi, Department of Mechanical Engineering**。scout 的作者顺序/通讯/原串全部无误。
- 数字（全部在摘要原文，无出入）：
  - `a 50 × 50 mm heated region with a centrally located 15 × 15 mm hotspot` ✓
  - `an approximately 9.2 K reduction in the T max , base` ✓（基准 `compared with the PF baseline` = 均匀常规针肋基线）
  - `a 3.6 K reduction in temperature non-uniformity` ✓（同基准）
  - `reduces thermal resistance by approximately 18% compared with the PF configuration at the same pumping power PP` ✓
  - `a maximum figure of merit ( FOM ) of ∼1.15` ✓
  - `three substrates containing four randomly distributed hotspots` + `maintains FOM values above 1` ✓
- 口径：`High-fidelity 3D computational fluid dynamics/heat transfer (CFD/HT) simulations were performed`、`The numerical results demonstrate that…` → **全部作者仿真值，非实测**。
  ⚠️ **措辞**：摘要未出现实验/验证字样，但「全文无实验」无法从摘要证实（Elsevier 正文不可读）→ 写**「摘要仅报 CFD/HT 数值结果」**，**不要写「无实验」**。
- 发表状态：同行评审期刊，International Journal of Heat and Mass Transfer，**vol 276, article 130038**，纸本期 2027-05。OpenAlex oa_status hybrid（无 pdf_url，不建议声称可免费读）。

## 2 · GeoLGC-Net —— **待确认（部分）**
- **标题全称**：`GeoLGC-Net: A Multi-Task Surrogate Model for Non-Parametric Microchannel Cold-Plate Topology Evaluation`（scout 只给简称）
- 日期口径（关键）：**Crossref created 2026-12-17T20:33:43Z**（scout 说 12-18）→ **在窗内**。issued / published-print = **2026-10**（OpenAlex pub_date 2026-10-01 来源）。
  **Crossref `event` 明确**：`2026 IEEE International Conference on High Performance Computing and Communications (HPCC)`，地点 **Luoyang, China**，会期 **2026-10-29 至 2026-11-02**。
  ❗**绝不可写成「12 月会议」**：会议 10 月底至 11 月初召开，12-17 只是 IEEE 交存入库。
- 作者与单位（**源冲突**）：
  - Crossref 出版商交存串（IEEE）：Junlun Shi（first）`Guangxi Normal University`；Zeyu Jiang `Ocean University of China`；Jiayang Zeng `Guangxi Normal University`；Bing He `Guangxi Normal University`；Binghai Wen `Guangxi Normal University`。
  - OpenAlex raw_affiliation_strings 对 Shi 与 Wen **多出一条** `Guangxi Academy of Artificial Intelligence, Nanning, China`（来源不明，疑为全文抽取）。
  → **只写 Crossref 原串：Shi / Zeng / He / Wen = Guangxi Normal University；Jiang = Ocean University of China**；**Guangxi Academy of Artificial Intelligence 标待确认**（IEEE Xplore 403）。scout 把该机构当已核单位**不成立**。
- 通讯作者：Crossref 完全没有 is-corresponding 字段；OpenAlex 全部 False → **研究团队段不标通讯作者**。
- 数字（均在 OpenAlex 摘要原文）：
  - `replacing the convolutional bottleneck with the FNO reduces the pressure-drop mean absolute percentage error (MAPE) from 9.81% to 8.99%` ✓
  - `adding the SDF reduces the relative ℓ2 velocity-field error from 0.1501 to 0.1417` ✓
  - 前置限定语是 **`In controlled comparisons,`** → **确为受控消融对比，不是整体绝对精度**（写稿务必保留「消融」口径）
  - `Supervisory data are generated offline with a lattice Boltzmann method (LBM) solver accelerated on a graphics processing unit (GPU)` ✓
- 覆盖面：摘要明确 `microchannel cold plates`、`liquid cooling`、`AI chips` → 满足。摘要只提 velocity field、low-velocity regions、pressure drop，`jointly predicts local and global flow responses` → **流动代理，摘要未涉及传热/温度预测**（如此措辞，不断言「不含传热」）。
- 发表状态：**IEEE 会议论文**（type proceedings-article），**pp. 1417–1424**，closed access。
- 待确认：① Shi、Wen 的第二单位；② 摘要与两组数字**仅 OpenAlex 单源**，无第二索引可交叉验证 → 证据强度低于其余四条；③ 卷册信息（Crossref 无 volume）。

## 3 · Research on the forming process of a die-casting cold plate —— **通过**
- **Crossref created 2026-12-14T12:13:25Z** ✓ → **在窗内**。published-print / issued 2026-12-01，published-online 无。
- 关键字面逐字核到（覆盖面命中成立）：
  > `this paper proposes a forming process route combining a **die-cast housing** with a **friction stir welded cover plate**.`
  → **「FSW 用于冷板」缺口为真实直接命中**。另可引：`The castability is improved through structural optimization and mold flow simulation. Internal quality of the casting is controlled by melt degassing, vacuum die casting, and aging treatment.`、`welding deformation is controlled by using a zoned contour-following support and a hydraulic servo counter-deformation fixture.`
- 数字（全部逐字命中，原句）：
  > `Experimental results show that the flatness of the die-cast blank is ≤ 0.4 mm, with a density ratio exceeding 97%; the flatness after welding is controlled to ≤ 0.4 mm; the weld seam is free of cracks, and void defects are ≤ 0.2 mm in size. The finished product shows no leakage or deformation after being held at a hydraulic pressure of 2.5 MPa for 15 minutes, and has passed vibration, shock, and high/low temperature storage tests.`
  - 口径细节：`density ratio exceeding 97%`；`void defects are ≤ 0.2 mm **in size**`（缺陷**尺寸**上限，非缺陷率）；2.5 MPa **hydraulic pressure** 保压 15 min；振动/冲击/高低温储存试验。**全部为作者实测结果。**
- 单位原串（四位完全一致，Crossref 与 OpenAlex 一致、**无城市无邮编**）：`Nanjing Research Institute of Electronics Technology`。
- 作者顺序 + 通讯：Hongtao Xu（first，OpenAlex is_corresponding=True，仅此一位）、Lili Li、Wei Chen、Tao Wang。Crossref 无 is-corresponding（通讯标注来源 = OpenAlex）。
- 发表状态：**会议论文**（OpenAlex type conference-paper；载体为 J. Phys.: Conf. Ser. 会议系列），**J. Phys.: Conf. Ser. vol 3364, issue 1, 012025**，diamond OA。
  **同卷同行评审佐证**（额外核到，可引）：同卷 `10.1088/1742-6596/3364/1/011002` Peer Review Statement 载明 `Type of peer review: Single Anonymous`、投稿 56 / 送审 42 / 录用 29 / 录用率 51.8 / 平均每篇 2 次评审 → 可写「经单盲同行评审的会议论文」。
- ⚠️ 摘要**确实没有任何冷板热性能数据，也没有热性能对比基线**——全部指标为成形/焊接质量与密封可靠性。成稿不得暗示有散热数据。
- 待确认：**JPCS vol 3364 对应的会议名称**（Crossref event 为 None，IOP 403）→ 只写「J. Phys.: Conf. Ser. 第 3364 卷会议论文」，**不要编会议名**。

## 4 · Design of embedded heat pipe cold plate brazing process and post-welding thermal performance test system —— **通过**
- **Crossref created 2026-12-14T12:13:32Z** ✓（OpenAlex 12-15）→ **在窗内**。published-print / issued 2026-12-01。
- 关键字面逐字核到（「钎焊用于冷板」缺口命中成立）：
  > `this paper designs an **embedded heat pipe cold plate** structure and develops a **low-temperature reflow brazing** technology based on **screen-printing pre-deposited solder paste**.`
  > `An integrated thermal test platform equipped with clamping fixtures, simulated heat sources, multi-channel temperature measurement, and circulating cooling units is constructed for quantitative evaluation of post-brazing heat dissipation performance.`
  > `**Comparative experiments on 16 cold plate samples** are conducted, and experimental data are compared with finite element simulation results. The results reveal great consistency between measurement and simulation as well as excellent repeatability of sample tests.`
  应用场景原文为 `high-power radar electronic devices` ✓
- 单位原串（三位一致）：`Nanjing Research Institute of Electronics Technology`。作者：Lianlong Li（first，OpenAlex is_corresponding=True）、Jie Zhou、Huamin Yu。
- ⚠️ **已确认：摘要中除「16 个冷板样品」外，没有任何热阻、温度、热流、功率数值**；吻合度仅定性（`great consistency`、`excellent repeatability`、`stable and accurate measurement`）。**成稿不得给出任何量化吻合度。**
- 发表状态：**会议论文**，J. Phys.: Conf. Ser. **vol 3364, issue 1, 012019**，diamond OA，同卷单盲同行评审。
- 待确认：会议名称（同 #3）。

## 5 · Silicon vapor chamber with graded hierarchical wicks for thermal management of high-power electronics —— **通过**
- **Crossref created 2026-12-13T12:55:22Z**；**published-online 2026-12-13**；issued 2026-12-13。❗scout 用的 OpenAlex 12-14；**Crossref created 为 12-13，正落在本期窗首日**。
  Crossref `assertion` 给出审稿时间线：**Received 1 July 2026 / Accepted 10 November 2026 / First Online 13 December 2026**（同行评审实锤）。
- 作者（Crossref affiliation 全空；取 OpenAlex raw_affiliation_strings）：
  1. Shangyang Shi（first）— `School of Integrated Circuits, Peking University, Beijing, China`
  2. Jianyu Du — 同上
  3. Wei Wang — 三条原串：`Beijing Advanced Innovation Center for Integrated Circuits, Beijing, China`；`National Key Laboratory of Advanced Micro and Nano Manufacture Technology, Beijing, China`；`School of Integrated Circuits, Peking University, Beijing, China`
  4. Chi Zhang（**通讯**，is_corresponding=True，仅此一位）— 与 Wei Wang 相同三条原串
  → 按「只写到大学/学院一级、不写下属中心与实验室、不写城市」裁剪，**四位统一写：Peking University, School of Integrated Circuits**。
  ⚠️ scout 把 `Beijing Advanced Innovation Center…` / `National Key Laboratory…` 排版成并列单位条目易误读为独立机构；实为同一作者多条原串，且两者均为中心/重点实验室，**按规则不写**。
- 数字（全部在摘要原文）：
  - `an overall thickness of 1 mm` ✓
  - `With a 4 mm2 heater area` ✓
  - `the VC with a 20 μL filling volume and a 3 μm-thick CIO wick achieves the best measured performance` ✓
  - `a critical heat flux (CHF) of 672 W/cm2` ✓、`a thermal resistance of 1.57 K/W` ✓
  - **scout 漏掉、建议补入**：吸液芯为 `1 μm-pore-size copper inverse opal (CIO)` **共形涂覆在径向梯度硅微柱上**；工质为 **乙醇**（`ethanol filling volumes`），**不是水**。
  - 口径：`achieves the best **measured** performance` → **作者实测**，非仿真、非厂商值。
- **「超过 2 倍」确切原句**（必须保留限定）：
  > `This CHF is more than twice the highest heat flux reported among the prior silicon vapor chamber studies **benchmarked in this work**.`
  → 比较对象 = **本文所对标的既往硅基均热板研究中的最高报道热流**，**不是**「全领域最高」。
- 发表状态：Communications Engineering（ISSN 2731-3395，Nature Portfolio），**同行评审期刊论文**，gold OA。**Crossref 无 volume / issue / page / article-number**（alternative-id 仅 `['845']`），OpenAlex biblio 亦全空 → **卷期与文章号待确认**（nature.com 403）。

## 汇总硬要求
| # | 判定 | 必改点 |
|---|---|---|
| 1 | 通过 | created 改 **12-17**；「无实验」改「摘要仅报 CFD/HT 数值结果」；单位 University of Mississippi, Department of Mechanical Engineering |
| 2 | **待确认（部分）** | 单位只写 Guangxi Normal University / Ocean University of China，**Guangxi Academy of AI 标待确认**；**必须写明会议 2026-10-29~11-02 洛阳召开、DOI 12-17 入库**，不得写「12 月会议」；两组数字标「受控消融对比」；不标通讯作者 |
| 3 | 通过 | 会议名称待确认（只写 JPCS vol 3364）；明确「摘要无任何热性能数据」 |
| 4 | 通过 | 同上；唯一数字是「16 个样品」，吻合度只能定性 |
| 5 | 通过 | created **12-13**（窗首日）；「超过 2 倍」须保留「本文所对标的既往硅基均热板研究中」限定；补「乙醇工质」「1 μm 孔径 CIO」；卷期/文章号待确认 |

**去重**：reported-index.md 与 docs/briefings/ 中未见这 5 个 DOI；#3 与 #4 对应 open-items.md 的「FSW / 钎焊用于冷板」长期缺口，**为首次实质命中**。
**前期更正**：本轮未发现已归档周报中与原文不符的内容（仅就这 5 条范围）。
**scout 报错汇总**：#1 created（12-18→12-17）；#2 created（12-18→12-17）、单位多报一个机构、标题只给简称；#5 created 口径（12-14→12-13）、单位抄录易误读、漏乙醇工质与 1 μm 孔径。#3、#4 字面与数字逐字复核全部属实。

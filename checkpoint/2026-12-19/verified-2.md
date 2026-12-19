# 核验组 2（次级候选 + 窗口日期裁决）

证据来源：Crossref 单篇端点（权威 created）、OpenAlex 单篇端点（abstract_inverted_index 还原 + raw_affiliation_strings）、export.arxiv.org（经 scripts/fetch_source.py）。ScienceDirect / IEEE / MDPI 全部 403，未取到任何 PDF 原文；数字核验均基于出版商 deposit 的摘要原文。

## 甲、窗口日期裁决（权威读数 = Crossref created.date-time）

| # | DOI | **Crossref created（权威）** | 判定 | 摘要可取？ |
|---|---|---|---|---|
| A1 | 10.1016/j.applthermaleng.2026.134264 | **2026-12-17T20:49:49Z** | **在窗内** | ❌ 否（重试仍 None） |
| A2 | 10.1016/j.applthermaleng.2026.134462 | **2026-12-14T20:58:20Z** | **在窗内** | ❌ 否（重试仍 None） |
| A3 | 10.1016/j.energy.2026.143545 | **2026-12-18T12:26:07Z** | **在窗内** | ❌ 否（重试仍 None） |
| A4 | 10.1016/j.matdes.2026.117827 | **2026-12-15T17:34:44Z** | **在窗内** | ✅ **可取** |
| A5 | 10.1016/j.mtcomm.2026.116937 | **2026-12-17T20:41:56Z** | **在窗内** | ✅ **可取** |
| A6 | 10.21872/annual2026_17161 | **2026-12-15T15:50:47Z** | **在窗内** | ✅ **可取** |

**裁决：六条全部在窗。scout 甲的 Crossref created 六条全对；scout 乙全部用了 OpenAlex `created_date`，按 rules 第 4 条一律不作依据。**

### A1–A3 的重大缺口
三条 `oa_status: green`，但 best_oa_location 只是 **SSRN 预印本 DOI**（10.2139/ssrn.7112195 / 7355125 / 7230307），`pdf_url` 均 None，SSRN 记录本身也无摘要。**即：这三条拿不到任何可引摘要原文，任何数字都无法追到 URL。** → **只能写标题 + 作者 + 单位 + 期刊卷期，一个性能数字都不能写。**

- **A1**：Applied Thermal Engineering 315, 134264；published-print 2027-02。作者序：Yuelei Yin (1st) · Peng Qin（**通讯**）· Xianlong He · **Xiaojuan Yang** · Xinhai Yu · Lijian Ding。
  单位原串：Yin = `School of Mechatronics Engineering, Anhui University of Science and Technology, Huainan, Anhui, 232001, China`；其余 5 人 = `Institute of Energy, Hefei Comprehensive National Science Center (Anhui Energy Laboratory), Hefei, Anhui, 230031, China`（**研究院/实验室级，非大学/学院级，按 rules 第 2 条恐不可写，请主代理裁定**）。
  ⚠️ OpenAlex 把第 4 作者归一成「X Y Yang」，Crossref deposit 是 **Xiaojuan Yang**，以 Crossref 为准。
- **A2**：Applied Thermal Engineering 315, 134462；published-print 2027-02。作者序：Linzheng Fu · Chuangwei Ma · Linwei Cao · Kun Liu · Yiou Qiu · Junze Li（**通讯**）· Wenhui Zhu（**通讯**）。单位涉及 `School of Mechanical and Electrical Engineering, Central South University` / `State Key Laboratory of High-Performance Complex Manufacturing, Central South University` 与 `Institute of Electronic Engineering, China Academy of Engineering Physics` / `Microsystem & Terahertz Research Center, China Academy of Engineering Physics`。
- **A3**：Energy 370, 143545；published-print 2027-01。作者序：Zeng Deng · Yanqiang Sun · Kefan Ma · Shunlu Zhang · Qian Ning · Yumei Ma · Baofeng Li（**通讯**）。单位原串全部 = `College of Computer Sciences and Technology, National University of Defense and Technology, China`。⚠️ OpenAlex 第一作者显示中文「邓增」，Crossref deposit 为 **Zeng Deng**。
- **A4**：Materials & Design, 117827；published-print 2026-12；gold OA。作者序：Andrea Mistrini · Amin Hodaei · Stefano Mangiarotti · Harish Kumar Lattupalli · Martina Meisnar · Jussi Hokka · Davoud Jafari · Riccardo Casati（**通讯**）。单位原串：Politecnico di Milano（Mistrini/Mangiarotti/Casati）、University of Twente（Hodaei/Jafari）、State University of New York, Binghamton（Lattupalli）、European Space Agency ESA-RAL（Meisnar）、European Space Agency ESTEC（Hokka）。
  **摘要全文**："Increasing power density in microelectronics demands more efficient heat extraction than conventional polymer-based Thermal Interface Materials (TIMs) can provide. This study presents a manufacturing route for producing a fully metallic cooling architecture directly integrated onto silicon substrates using Laser Powder Bed Fusion (PBF-LB/M). The design combines a 400 µm thick SnAg3 TIM with an AlSi10Mg micro-pin fin heat sink. This paper investigates the processing parameters required to achieve crack-free pillars (0.4–1 mm diameter, 3–5 mm height) and relative densities exceeding 99% for the 0.5 mm pillars under optimised processing conditions. In shear and axial pull tests, the failure stress of the pillar assemblies increased with laser power, possibly owing to a deeper melt-pool penetration into the Si substrate and enhanced mechanical interlocking. Fracture-surface analysis of pull-tested pillars showed failure by cleavage within the Si substrate. Ultimately, this research demonstrates a viable pathway for the direct additive integration of metallic cooling systems onto semiconductor devices. This approach is a promising route towards compact and thermally efficient cooling solutions for next-generation electronic and aerospace applications."
  → 覆盖面「制造工艺」成立。⚠️ 合金是 **SnAg3 + AlSi10Mg**，不是泛称「Sn-Al」（Sn-Al 只是标题的 multimaterial 提法）。
- **A5**：Materials Today Communications, 116937；published-print 2026-12；hybrid OA。作者序：Yanfang Dong · Caihang Liang（**通讯**）· Yukui Men · Zhenxing Li · Yunshen Zhao · Rongrong Cai。单位原串涉及 `College of Energy Engineering and Building Environment, Guilin University of Aerospace Technology`、`School of Mechanical and Electrical Engineering, Guilin University of Electronic Technology`、`School of Chemistry and Chemical Engineering, South China University of Technology`。**综述型，无具体数值。**
- **A6**：IISE Annual Conference & Expo 2026，proceedings-article，无卷期/页码。**作者栏异常**：Crossref deposit 的 author 数组含两条，第一条是**机构名**条目 `{"name": "University of Michigan-Dearborn", "sequence": "first"}`（出版商把单位错填进作者数组），第二条才是人名 `Zheng Liu`。OpenAlex 只认 Zheng Liu（is_corresponding true），`raw_affiliation_strings` **为空**。
  → **单位判「待确认」**：该机构名出现在 author 数组而非 affiliation 字段，不是合规的 raw_affiliation_strings。
  **摘要全文**（Crossref 带 abstract，与 OpenAlex 一致）："With the rapid growth of artificial intelligence (AI), data center power density has increased, intensifying the need for advanced cooling solutions. Direct-to-chip liquid cooling offers a promising approach to efficiently manage heat, but current microchannel designs are either under-optimized or use conventional methods. Recent advances in generative AI enable new strategies for optimizing these microchannels. This research introduces a generative AI framework to design microchannels with improved cooling performance, reducing both flow resistance and maximum chip temperature. A physics-based finite element model simulates the cold plate and chip… a parametric denoising diffusion probabilistic model is trained to generate novel microchannel geometries… This cooling-guided generative approach leads to microchannel designs that achieve over a 10% reduction in temperature and 25% reduction in flow resistance compared to traditional designs."
  ⚠️ **口径警告**：">10% 降温、25% 降流阻" 基准只写 "compared to traditional designs"，**摘要未定义 traditional designs 是什么几何**。会议论文，非期刊同行评审。

## 乙、次级候选逐条判定

### 1 · arXiv:2612.24533 SPoTT —— **待确认（仅单位）**
- 作者序完全一致（8 人，逐位核对无误）：Yao Lu; Qijun Zhang; Ziyan Guo; Mengming Li; Yugao Zhu; Bing Li; Darong Huang; Zhiyao Xie。**单位：待确认** —— arXiv 元数据无 affiliation 字段，该 ID 无 Crossref / OpenAlex 记录，未读 PDF，**不作任何推定**。
- 数字原文坐实："Experiments on our dataset show that SPoTT achieves a chip-domain MAE of only 1.16 K while providing about 400x speedup over commercial FEM solvers."
  ⚠️ 基准是 **"commercial FEM solvers" 复数泛指**，摘要未指明哪款求解器、何种硬件/规模；前缀 "Experiments on **our dataset**" —— **自建数据集，非公开 benchmark**。
- **v1 投稿 2026-12-15T14:14:50Z**，仅 v1 无 v2。**预印本，未经同行评审。** 在窗内。
- 覆盖面：`cold plate` / `liquid cool` / `coolant` / `microchannel` / `heat sink` / `immersion` **零命中**；但明确涉及**芯片**（3D/3.5D ICs、chip-domain MAE），按 rules 第 5 条**覆盖面可过关**。
- ⚠️ 与第 2 条 JigsawTherm **高度同质**（同为芯片级学习型热场代理 + 相对商用求解器加速比，同窗期），建议择一或并列。

### 2 · 10.1109/TCPMT.2026.3762702 JigsawTherm —— **待确认（通讯作者）**
- **created 权威 2026-12-10T20:07:47Z**（scout 说 12-11 错，那是 OpenAlex created_date）。落在 **12-10~12-12 补收区间**；已核 docs/briefings/2026/2026-12-12.md 及全部 docs/drafts：`JigsawTherm`、`3762702`、`tcpmt`、`chiplet` **均零命中，上期确未收** → **可收**。
- 数字（摘要原句："On four industrial-scale benchmarks held out from training, JigsawTherm achieves 18×–56× speedup over COMSOL while attaining an average RMSE of 0.354 K and MAE of 0.118 K. JigsawTherm is trained from only ten full-chip FEM simulations (yielding 86,690 derived patches), requires 6.8 GB GPU memory, and completes training in 1.65 hours."）：
  - 18×–56× vs **COMSOL** ✅（限定在 **four industrial-scale benchmarks held out from training**）
  - 平均 RMSE 0.354 K ✅ / MAE 0.118 K ✅ / 仅 10 个全芯片 FEM 仿真 ✅ / 衍生 86,690 patch ✅ / 训练 1.65 小时 ✅
  - **scout 漏报**：`6.8 GB GPU memory`
- 作者序（两源一致，5 人）：**Pengju Chen · Dan Niu · Zhaocheng Zhang · Wei W. Xing · Lei He**。**通讯作者：待确认**（OpenAlex 全 False，Crossref 无标记，IEEE Xplore 403）。
- 单位（两源不一致）：Crossref deposit：Chen/Niu/Zhang=`Southeast University`；Xing=`University of Sheffield`；He=`Eastern Institute of Technology, Ningbo`。OpenAlex 更全（Chen 另挂 Eastern Institute of Technology 与部级重点实验室；He 另挂 University of California, Los Angeles）。
  → 建议写：Southeast University（Chen/Niu/Zhang）、University of Sheffield（Xing）、Eastern Institute of Technology（He）；实验室级剔除。**Chen 与 He 的多单位归属两源有出入，标「待确认」。**
- 覆盖面：`cold plate` / `liquid cool` / `coolant` / `microchannel` / `heat sink` / `convect` / `boundary condition` **零命中**。**纯芯片/封装级热场**（chiplet 2.5D/3D 的 TSV 阵列与 μbump 各向异性等效模型），摘要**完全未交代散热边界条件**。明确涉及芯片 → 可过 rules 第 5 条，但对「冷板设计仿真」零贡献。
- 期刊：IEEE TCPMT，**Early Access**（Crossref page 1-1，无 volume/issue/文章号）→ **写「早期访问（Early Access），卷期未定」，不要编卷期**。已同行评审。

### 3 · 10.3390/en19246227 石蜡 PCM + 间歇微通道 —— **通过**
- **created 权威 2026-12-18T13:44:52Z**（scout 说 12-19 错）。published-online 2026-12-18。**在窗内。**
- 数字全部坐实，**scout 列的每一个都对**：
  - "Under scheduled cooling at a cycle-mean heat flux of 80 kW/m2, a 5 s period, and a Reynolds number of 497" ✓
  - "the paraffin returns strictly below its 319 K solidus up to a peak-load duty fraction of 0.55–0.56 in the grid-converged two-dimensional cross-section" ✓
  - "whereas the 340 K interface ceiling is reached only at 0.84–0.85" ✓
  - 三维共轭包络上界（零剪切柱塞流）0.575–0.600 与 0.850–0.875、下界（充分发展 Poiseuille 剪切）0.350–0.375 与 0.750–0.775 ✓（上/下界归属正确）
  - "Under 340/320 K thermostat control over 20 cycles, premature pump shutoff traps up to 73.7% liquid paraffin while reducing unit-cell hydraulic pumping work over Cycles 16–20 (at a 200 kW/m2 peak flux and Reynolds number 497) by 35–52% across peak-to-baseline duration ratios of 1.5–0.6 relative to continuous active flow." ✓
    → **基准明确：relative to continuous active flow**
  - **scout 漏报**：三维细网格 "up to 125,280 cells"；通道长 "20 mm … laminar entrance region"；**"at periods of 40 s or longer single-pulse storage exhaustion drives peak temperatures above 340 K at every duty fraction"**（重要负面结论，建议补入）
- 单位原串（Crossref 与 OpenAlex 完全一致）：`Department of Chemical Engineering, Graduate School of Engineering, Tohoku University, 6-6-07 Aoba, Aramaki, Aoba-ku, Sendai 980-8579, Japan` → 裁剪后 **Tohoku University, Graduate School of Engineering**。唯一作者 **Yoshiya Matsukawa**，is_corresponding true。
- 覆盖面首句（唯一依据）："Thermal management of **pulsed power electronics**, **traction inverters**, **laser diodes**, and **high-performance processors** increasingly relies on hybrid sinks that pair solid–liquid phase-change materials with **liquid-cooled microchannels**." → **成立**。⚠️ scout 漏了 **traction inverters**。
- 仅数值无实验：**确认**。"Conjugate enthalpy models in one, two, and three dimensions were verified against analytical melting and solidification Stefan solutions and benchmarked against published three-dimensional computational fluid dynamics transients; **no experimental data exist yet for this geometry**."
- 期刊：Energies（MDPI）**19 卷 24 期 文章号 6227**，已刊出、已同行评审。

### 4 · 10.3390/electronics15245892 汽车智能功率开关 —— **否决（覆盖面不符）**
- **否决理由**：摘要中 `liquid` / `cold plate` / `coolant` / `air` / `convect` / `fan` / `immersion` **全部零命中** —— 摘要**连散热介质都没交代**，只谈 heat-sink fin geometry、heat-sink material、TIM conductivity。是**翅片式散热器 + TIM 的电热参数优化**（汽车 busbar MOSFET 模块），三条覆盖面一条都不沾。
- created 权威 **2026-12-15T10:38:12Z**（scout 说 12-16 错）。数字全部坐实（3.56 / 0.19 / 0.38% / 1183→1360 s / +14.9% / +21.1% / 3.61 / 7.25% / 0.30 / 6.57 全对），但纯覆盖面否决。
- ⚠️ 姓名以 Crossref deposit 为准：第 6 作者应为 **Francesco Garcia-Luna**（OpenAlex 缩成 "Francesco Luna"）。

### 5 · 10.1016/j.rineng.2026.114798 EHD 强化液冷 —— **待确认（462% 基准与被强化量）**
- **created 权威 2026-12-16T03:19:00Z**（scout 说 12-17 错）。**在窗内。**
- **462% 确切原句**："A maximum of 462% heat transfer enhancement is obtained for the optimum electrode arrangement at V 0 = 20 kV and Re = 800."
  → **比 scout 的质疑更严重**：摘要**既未给基准，也未给被强化的物理量**（未写是 Nu / h / 总换热量）。上下文仅有 "With the imposed electric field, the velocity field is comparatively intensified..." 可暗示基准是无电场工况，但**摘要没有一句话把 462% 与无电场基线绑定**。
  → **成稿只能原句照引 + 明确标注「摘要未交代基准与被强化量」，或干脆不引。不得写成「相对无电场提升 462%」。**
- 其余数字坐实：COMSOL Multiphysics ✓；Re 200/400/600/800 ✓；电极电压 14/16/18/20 kV ✓。
  **scout 漏报的可用定性结论**："the most pronounced enhancement occurs when the electrode is positioned in proximity of the first rib"；工质对比 "shows a higher cooling potential for dielectric oil than air and ethanol"。
  **纯 COMSOL 仿真，摘要无任何实验。**
- 作者与单位（scout 全对）：1 Amir Saadatmand — `Faculty of Mechanical Engineering, Sahand University of Technology, Tabriz, Iran`；2 Mohammad Goharkhah（**通讯**）— 同上；3 Chi-Chuan Wang（**通讯**）— `Department of Mechanical Engineering, National Yang Ming Chiao Tung University, Hsinchu, 300, Taiwan`。裁剪后：**Sahand University of Technology, Faculty of Mechanical Engineering** / **National Yang Ming Chiao Tung University**。
- 覆盖面（明确）：标题即 "Enhancement of **liquid cooling** performance for **electronic thermal management** using electrohydrodynamic effects"；摘要 "to keep the modern-day **electronic components** below their threshold temperatures"、"applicable for **liquid cooling** upon high heat-dissipating **electronic components**"；"**Dielectric oil is employed as a coolant flowing through a server channel that contains heated ribs representing electronic components.**"
  → 成立。注意是 **server channel + 介电油**，接近浸没/直冷流道而非冷板微通道。
- 期刊：Results in Engineering **第 33 卷，文章号 114798**，published-print 2027-03，已同行评审、gold OA。

### 6 · 10.1016/j.ijheatmasstransfer.2026.130041 热驱动自适应结构综述 —— **通过**
- **created 权威 2026-12-18T19:51:47Z**（scout 说 12-19 错）。**在窗内。**
- 作者顺序 + 通讯 + 单位原串（顺序与 scout 一致）：
  1 **Jaume Camarasa**（**通讯**，唯一）— `… (SEMBAC) Research Group, Universitat de Lleida, Pere de Cabrera s/n, Lleida 25001, Spain`
  2 **David Beberide** — Universitat de Lleida (SEMBAC) ＋ `Universal Smart Cooling S.L., Parc de Gardeny s/n, CeDiCo Building, Lleida 25003, Spain`
  3 **Manel Ibáñez** — Universitat de Lleida (SEMBAC) **仅此一个**（⚠️ 无企业归属）
  4 **Luc G. Fréchette** — `UMI-LN2, Institut Interdisciplinaire d'Innovation Technologique (3IT), Université de Sherbrooke, Sherbrooke, Canada` ＋ `Universal Smart Cooling S.L.`
  5 **Jérôme Barrau** — Universitat de Lleida (SEMBAC) ＋ `Universal Smart Cooling S.L.`
  6 **Montse Vilarrubí** — Universitat de Lleida (SEMBAC) ＋ `Universal Smart Cooling S.L.`
  → 裁剪后：**Universitat de Lleida**（1,2,3,5,6）、**Université de Sherbrooke**（4）、**Universal Smart Cooling S.L.**（2,4,5,6）。
  ⚠️ **利益相关**：6 人中 **4 人同时挂企业 Universal Smart Cooling S.L.**，而该综述的核心结论正是评判自适应冷却技术族的产业化成熟度 → **成稿强烈建议标注企业共同归属**。
  Crossref deposit 的 author 数组无 affiliation，单位仅来自 OpenAlex raw_affiliation_strings（单一来源，但即出版商原串）。
- **确认摘要零数值**：对还原摘要全文做 `[0-9]+` 正则扫描，**命中数为 0**。
- 覆盖面原句："This review examines thermoactuated structures for liquid cooling applications, **with emphasis on cold plates where hotspots and transient heat fluxes coexist with pumping power limits.**" → **本组里唯一正面命中「冷板」的论文**。
- 产业化结论原句："Finally, it proposes an application-specific decision map, **shows that no family is yet industrially qualified across a broad operating envelope**, and prioritizes hybrid actuation, pump-coupled transient testing, long-term cycling in representative coolants, experimentally validated models and scalable fabrication with controlled tolerances."
  ⚠️ "industrially qualified" 是**综述作者的定性评判**（且作者含企业方），**不是某认证机构的裁定** → 不要写成「未通过某认证」。
- 其他可引：技术族清单 "shape memory alloys and polymers, thermoresponsive hydrogels, thermal-expansion-driven material systems and microstructures, and emerging concepts such as liquid crystal elastomers, shape memory ceramics, metamaterials and hybrid structures"；评价指标清单 "hotspot suppression, temperature uniformity, thermal resistance, pressure drop, pumping power, response time, hysteresis, durability and scalability"。
- 确为综述（标题 "A review of…"、摘要 "This review examines…"）。Crossref type 是 journal-article（IJHMT 不单设 review 类型），类型字段不作反证。
- 期刊：IJHMT **第 276 卷，文章号 130041**，published-print 2027-05，hybrid OA，已同行评审。

## 判定汇总
| # | 候选 | 判定 |
|---|---|---|
| 1 | arXiv:2612.24533 SPoTT | **待确认**（8 人单位全未知；无冷板字面但涉芯片，覆盖面可过；与 #2 同质） |
| 2 | JigsawTherm (TCPMT) | **待确认**（created 实为 12-10，补收区间，上期确未收；通讯未知；Early Access 无卷期；纯芯片级零冷板） |
| 3 | Energies 19(24) 6227 石蜡 PCM | **通过** |
| 4 | Electronics 15(24) 5892 汽车功率开关 | **否决**（三条覆盖面一条不沾） |
| 5 | Results in Eng. 33, 114798 EHD | **待确认**（462% 既无基准也无被强化量，只能原句照引） |
| 6 | IJHMT 276, 130041 自适应结构综述 | **通过**（唯一正面命中「cold plates」；须披露企业共同归属） |

## 给主代理的提醒
1. **scout 的 created 日期在乙部分 5 条全错**（2/3/4/5/6 全把 OpenAlex created_date 当成 Crossref created）。后续只认 Crossref 单篇端点。
2. **甲 A1–A3 三条没有任何可引摘要**，成稿只能写元数据，**不得写任何性能数字**。
3. **第 1 与第 2 条同质**，建议合并或择一。
4. 未发现既往已归档周报与本组任一条目重复或与原文不符，**无需开「更正」节**。

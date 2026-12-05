# 核验员 1 · THERMINIC 2026 遗留批次 15 条（回传原样）

## 全批次共性结论（15/15 已逐条验）
- **Crossref `created` 全部 = 2026-11-19**（UTC 20:14~20:29）；`published-online` 全部为空 → 按 rules 第 5 条如实写 2026-11-19，**不加「补记」标注**。
- **Crossref `event` 逐条一致**：name = `2026 32nd International Workshop on Thermal Investigations of ICs and Systems (THERMINIC)`，
  location = `Berlin, Germany`，start 2026-09-16，end 2026-09-18 → **与既有记载完全一致，无需更正**。
- type = proceedings-article，publisher = IEEE。**ISBN / volume 两源均空** → 论文卡「来源」段无卷期可写，只能写会议名 + DOI。
- **Crossref `abstract` 15 条全部为 NONE**，摘要均由 OpenAlex `abstract_inverted_index` 还原
  → 论文卡需加「备注：摘要经出版商交存元数据取得」，且**不进技术局限**。
- **OpenAlex `is_corresponding`：仅 11779746（单作者 Wendy Luiten）为 true，其余 14 条全为 false**
  （IEEE 交存普遍不含通讯标注，false 应读作「未标注」）→ **其余 14 条通讯作者一律写「未取到」，不得按末位推定**。
- **OpenAlex `publication_date` 均为 2026-09-01**（会期月份月初占位）→ **不得当作发表日**。
- 去重复核：15 条均不在 reported-index（已报的八条为 11779750/752/768/771/775/791/794/811）；
  excluded-numbers 第（五）节明确记为「不是数字有误、也不是被否决过」→ **无 rules 第 25 条排除禁令**。

## 逐条判定

### 1 · 11779788 —— **通过**
- 完整标题：`Experimental Investigation of Warpage-Induced Thermal Performance Degradation in HPC Packages Using Thermal Test Vehicles`
- 作者（Crossref 交存）：`David L. Saums`(first)、`Dan R. Wargulski`、`Maik Sternberg`、`Mohamad Abo Ras`(末位)。
  ⚠️ OpenAlex 归一第 2 位为 `Dan Ralf Wargulski` → 采 Crossref。通讯：未取到。
- 单位（affiliation[].name 原串）：Saums = `DS&A LLC`；其余三位 = `Berliner Nanotest und Design GmbH`。
  place 备查（不进正文）：Amesbury, MA, USA / Berlin, Germany。无 department 字段。
- **口径陷阱确认：摘要没有直接测 BLT。** 原句为模态表述：`In particular, temperature-dependent package warpage can alter local
  bondline thickness and contact pressure and may therefore affect TIM performance during operation.` 实测量是 16 个 RTD 的温度。
  **严禁写成「BLT 实测」或「原位测得 BLT 变化」。**
- 数字逐个核（与 scout 一致，无出入）：
  - `Both configurations were assembled against liquid-cooled cold plates and subjected to 1200 W power cycling with 10s on and 10s off
    periods at nominal contact pressures of 40 and 80 psi.`
  - `At 40 psi, the average cycle-maximum temperature across the 16 integrated RTDs increased by approximately 7.5°C for the TTV10
    between 2,000 and 24,000 cycles, compared with only 2.3°C for the TTV10Pro.`
  - `the corner RTDs of the TTV10 increased by approximately 11.4°C on average, whereas the central RTDs increased by approximately
    5.0°C. The corresponding changes for the TTV10Pro were approximately 3.7°C and 0.9°C, respectively.`
  - 对照组定义：`The standard TTV10 employs a higher-CTE FR4 substrate and exhibits substantially greater package warpage than the
    low-CTE TTV10Pro.`
  - ⚠️ 四个温升值原文均带 `approximately` → 引用须带「约」；基准是**同一载体自身 2,000 → 24,000 次循环之间的变化**，
    不是 TTV10 对 TTV10Pro 的绝对温差。
- 覆盖面：`liquid-cooled cold plates`、HPC / artificial-intelligence processors、TIMs、phase change material (PCM) interface。充分。
- 待确认：通讯作者。

### 2 · 11779785 —— **待确认**（单位 + 零数字）
- 完整标题：`Coupled Thermo-Mechanical Characterization of a Thermal Interface Material Gap Pad for Top-Side-Cooled Power Devices`
- 作者：`Ismail Recepi`(first)、`Faruk Kapidzic`、`Philip Matzick`、`Stefan Mollov`(末位)。
  ⚠️ OpenAlex 归一第 4 位为 `Stefan V. Mollov` → 采 Crossref。通讯：未取到。
- 单位：两源均只有 `Division Power Electronics`（place Graz, Austria）——**部门名而非机构实体名**
  → 按 rules 第 2 条**单位记「待确认」，不扩写、不按地域推定公司**。
- 摘要**确认零定量数字**。可引原句：
  - `Displacement-controlled compression establishes the relationship between applied load and BLT, while transient thermal measurements
    at prescribed quasi-static compression states are used to extract the steady-state thermal resistance, R_th, and derive the apparent
    effective thermal conductivity, k_eff.`
  - 作者自设解释边界（**引用必须带**）：`The measured thermal response reflects the combined effects of BLT reduction, evolving
    interfacial contact, and changes in the effective conduction path and cannot be interpreted as a change in intrinsic TIM
    conductivity alone.`
  - `Post-test optical inspection indicates increasing retained-material coverage with compression and more extensive crack-like
    features at the highest investigated load.`
- **本条是本批唯一真正直接测 BLT 的工作**（位移控制压缩建立 load–BLT 关系），与 11779788 的「翘曲改变 BLT」性质不同，**两条不可混写**。
- 覆盖面：power-electronics assemblies、top-side-cooled (TSC) power-electronics interfaces。通过。
- 建议：按第 15 期对 11779771 / 11779750 的既有处理 → **只作线索条目，不做论文卡**。

### 3 · 11779765 —— **待确认**（零数字）
- 标题（未截断）：`A Method for Measuring Junction-to-Case Thermal Resistance in Bottom-Side-Cooling Packages`
- 作者：`Julio Brandelero`(first)、`Robin Jung`、`Alfio Pappalardo`、`Christale Crouard`(末位)。两源一致。通讯：未取到。
- 单位：四位均为 `STMicroelectronics SA`。place 备查：Toulouse, France / Pappalardo = Catania, Italy。无 department。
- 摘要**零定量结果**。规范 `JEDEC JESD51-14`；封装 `PF 8x8, TOLL, and DPAK packages`；温敏参数为 `the static onstate resistance`；
  `Realistic multiinterface cooling conditions were used like SMI substrate and a graphite-based thermal interface material`；
  `The results show good agreement with thermal simulations`（**无误差数值，不得量化**）。
- 覆盖面字面通过，但**器件级电学测量法，与冷板无直接关系**，相关性中。

### 4 · 11779739 —— **通过**
- 标题（未截断）：`Enhancement of Vertical Flow Boiling Performance Through Port and Channel Design`
- 作者：`Hanyang Ye`(first)、`Sreeram Barathula`、`Teck Neng Wong`、`Jin Yao Ho`(末位)。两源一致。通讯：未取到。
- 单位：四位均为 `School of Mechanical and Aerospace Engineering, Nanyang Technological University`
  → **院系在 name 原串内，可写「南洋理工大学 机械与航空航天工程学院」**。无 place、无 department。
- **口径陷阱确认：`up to 12 °C` 是原设计的问题，不是改进后的收益。** 原句：`For the discrete-source-heating cold plate,
  buoyancy-induced flow asymmetry caused severe vapour accumulation in the upper region, resulting in temperature non-uniformity of up
  to 12° C.` 改进句**完全无定量**：`Relocating the outlet port upward and introducing curved channels enhanced vapour discharge and
  significantly improved the flow distribution.` → **严禁写成「温度不均匀性降低 12 °C」。**
- 其余：工质 R134a；`Two aluminum cold plates were tested under discrete-source-heating and uniform-heating conditions.`；
  均匀加热侧为定性描述。**摘要只有 12 °C 这一个数字。**
- 覆盖面：`vertically mounted minichannel cold plates`、`two-phase cold plates`。充分。

### 5 · 11779756 —— **通过**
- 标题（未截断）：`Experimental Comparison of Flow Boiling Instabilities in Two Increasing Density Heatsink Designs`
- 作者：`Jaume Camarasa`(first)、`Montse Vilarrubí`、`David Beberide`、`Pol Rosell`、`Manel Ibáñez`、`Jérôme Barrau`(末位)。
  两源一致，重音符照抄。通讯：未取到。
- 单位：六位均为 `Sustainable Energy, Machinery and Buildings (SEMB), Research Group University of Lleida`（place Lleida, Spain）
  → 按 rules 第 2 条不写研究组，**正文写 University of Lleida（莱里达大学）**；SEMB 字面记入跨期清单。
- **口径陷阱确认：CHF 提升基准就是 S-SVW-Mchs。** `Compared with S-SVW-Mchs, PF increased critical heat flux by 23% and 16% at 100 and
  200 ml/min, respectively.` 对照件定义：`two increasing density silicon heatsinks, a pin-finned surface (PF) and a short stepwise
  varying width microchannel configuration (S-SVW-Mchs), using deionized water at 75°C and flow rates of 100 and 200 ml/min.`
  `At the common 28 W/cm² scenario, PF also achieved up to 32% lower mean pressure drop and attenuated pressure drop oscillations by up
  to 38%.` ⚠️ 32% 与 38% 原文带 `up to` → 须写「最多」，且同为相对 S-SVW-Mchs、同在 28 W/cm² 共同工况。
- 覆盖面：`Flow boiling is a promising solution for high heat flux electronics`、silicon heatsinks。充分。

### 6 · 11779742 —— **通过**（作者与单位本期已取到）
- 完整标题：`Localized Upper-Zone Heat Extraction for Thermal Stratification Control in Hybrid Immersion-Cooled Servers`
- 作者与单位（Crossref 本期已交存，共 8 位，两源姓名完全一致，无 department，通讯未取到）：
  1. `Ayoub Ruichek`(first) — `ITHEMM, OVHcloud, University of Reims Champagne-Ardenne`（place Croix, France）
  2. `Michael Maalouly` — `OVHcloud`  3. `Mohamad Hnayno` — `OVHcloud`  4. `Ali Chehade` — `OVHcloud`（均 Croix, France）
  5. `Farouk Fardoun` — `Doctoral School of Science and Technology, Lebanese University`（Hadath, Lebanon）
  6. `Tala Moussa`、7. `Guillaume Polidori`、8. `Chadi Maalouf`(末位) — 均 `ITHEMM, University of Reims Champagne-Ardenne`（Reims, France）
- 单位写法：**ITHEMM 是实验室 → 不写**；正文写 OVHcloud / University of Reims Champagne-Ardenne（兰斯香槟-阿登大学）/ Lebanese University（黎巴嫩大学）。
- 数字逐个核：
  - `Preliminary tests reduced the top-to-bottom fluid-temperature difference from 7.2° C to 0.5° C.`
    ⚠️ 限定词 **`Preliminary tests`（初步试验）引用必须带**。
  - `At 30° C water inlet temperature and 1.3 L/min, the measured mean dielectric fluid temperature decreased from 43.4 °C to 41.2 °C;
    CFD predictions were 43.8 °C and 41.3 °C, respectively.` → 实测与 CFD 口径须分列，不得合并。
  - 架构：`the processors remain direct-to-chip water cooled while the other components reject heat to a dielectric bath by natural convection`
  - 口径边界（**必须带**）：`A conventional serpentine and an upper-zone parallel heat exchanger are characterized experimentally,
    whereas an intermediate full-height series arrangement is used only for numerical evaluation.` → **全高串联方案只有仿真、无实测。**
- 覆盖面充分。待确认：通讯作者；7.2 → 0.5 °C 对应的具体构型与工况（摘要未绑定）。

### 7 · 11779745 —— **通过**（口径：厂商自家工具链的**仿真**案例）
- 标题（未截断）：`AI-Driven, Non-Parametric Geometry Optimization for Heat Sink Design`
- 作者：`Achref Rabhi`(first)、`Daniel Haase`、`Sivasubramani Krishnaswamy`、`Julio Benavides Rodriguez`、`Tobias Berg`(末位)。
  ⚠️ OpenAlex 把第 4 位归一为 `Julio Benavides`（丢 Rodriguez）→ 采 Crossref。通讯：未取到。
- 单位：五位均为 `Synopsys Inc.`。place 备查（不进正文）：Stockholm / Weimar / Stuttgart / Madrid / Gothenburg。无 department。
- **口径陷阱确认：基准就是铝直翅片。** `The workflow is demonstrated for a representative system-on-chip cooling case with a
  non-uniform surface heat load and an aluminum straight-fin baseline. Relative to the baseline, the AI-generated design reduces the
  maximum operating temperature by 4°C and the heat-sink mass by 13%.` 注意 `a representative ... case`（代表性算例，非产品）。
- `The complete training and optimization cycle was executed in less than one day on a workstation equipped with a single GPU.`
- **口径归属（本条最大风险）**：数字来自 Synopsys 自家四件工具闭环（`integrates four Ansys, part of Synopsys technologies into a
  unified closed loop: Generative Design ... Ansys GeomAI ... Ansys Discovery for GPU-accelerated conjugate-heat-transfer evaluation,
  and Ansys optiSLang`），评估手段是**共轭传热 CFD 仿真，摘要无任何实测** → 4 °C / 13% **必须写成仿真结果，不得写成实测**。
- 待确认：通讯作者；实验验证（摘要无）；基线热沉的绝对温度与绝对质量。

### 8 · 11779760 —— **通过**
- 完整标题（破折号为 U+2014 em dash，已逐字符核）：`Thermal Performance Evaluation of Aluminum—Ammonia Heat Pipes for High-Power Electronics Cooling`
- 作者：`Reyhan Athalla`(first)、`Van-Hoan Vu`、`Ho-Chuan Lin`(末位)。⚠️ OpenAlex 归一第 3 位为 `H. I. Lin` → 采 Crossref。通讯：未取到。
- 单位：三位均为 `EW JET PRODUCTS Co., Ltd.`（place New Taipei City, Taiwan，不进正文）。无 department。
- **两处口径纠正**：
  - **「2000 倍」基准有两层**：`on the selected equivalent-solid geometry basis, the assembly-level effective thermal conductivity
    approached 2000 times that of solid copper.` → 正确写法「按所选等效实心几何口径，组件级有效导热系数**接近实心铜的** 2000 倍」；
    scout 漏了「实心铜」这一层；动词是 `approached`（接近），不是「达到」。
  - **−10 °C / +30 °C 是冷却液设定点，不是环温**（scout 口径错）：`Tests covered −10°C to +30°C coolant setpoints in horizontal and
    +3° gravity-assisted orientations (TTV lower under tilt).`
  - **1900 W / 1200 W 是下限不是极限**（引用必须带）：`No tilted test reached a transport limit; the demonstrated loads are lower bounds.`
- 其余数字：`Two aluminum-ammonia axial-grooved heat pipes, each 663 mm long, were tested as an assembly between an electrically heated
  thermal-test-vehicle (TTV) and a liquid-cooled cold-plate stack.`；`Heat-pipe thermal resistance decreased with heat input and
  approached 0.002 °C/W at higher loads`；`Horizontal operation reduced the maximum demonstrated steady-state load by 47% at 0°C and 25%
  at 30°C.`（基准为同一组件的 +3° 倾斜工况）；`At 0°C in horizontal orientation, the assembly satisfied the operational steady-state
  criterion through 900 W and entered incipient dry-out at 1000 W, whereas the 30°C test was cutoff-limited before dry-out could be
  confirmed.`；`The heat pipe contributed 4%-5% of the source-to-coolant thermal resistance under tilt and 8% horizontally`。
- 覆盖面充分（标题 High-Power Electronics Cooling + liquid-cooled cold-plate stack）。

### 9 · 11779804 —— **通过**（scout「摘要无数字」判断有误）
- 完整标题：`Modelling of Spatially Varying Thermal Contact Conductance in Bolted Electronic Package Heat Sink Joints`
- 作者与单位（Crossref 本期已交存）：`Ajul E`(given Ajul / family E，first) — `Indian Institute of Technology Kanpur`；
  `Muhammed Naseef V` — `Indian Institute of Technology Palakkad`；`Samarjeet Chanda`(末位) — `Indian Institute of Technology Palakkad`。
  ⚠️ OpenAlex 把第 1 位归一为 `E. Ajul`（姓名倒置）→ 采 Crossref。通讯：未取到。
  ⚠️ 三位的 `department` 字段均为 `Department of Mechanical Engineering`，**按 2026-11-02 裁定不采用，且不在 name 原串内 → 不补写机械工程系**。
- 摘要本期为完整长摘要，**含多个数字**：
  - `an AA6061 Aluminum bolted joint arranged in a standard four bolt configuration was investigated through combined experimental and
    numerical analysis.`；`To replicate outer space conditions and isolate conduction, experiments were conducted in a high vacuum
    chamber using a controlled electrical heater.`
  - `The experimental matrix evaluated four bolt torques (1.5, 3.0, 4.5, and 6.0 Nm) and two heat inputs (20 W and 25 W).`
  - `Temperature measurements recorded at a heat sink temperature of 283.15 K were utilized for inverse parameter estimation, while a
    separate dataset at 293.15 K provided independent model validation.`
  - `The optimised model demonstrated excellent predictive capability, generating temperature profiles within ±1.5 K of the experimental
    validation data.`
  - 方法：`TCC was defined as a non-linear power law function of the local contact pressure. The empirical coefficients ... least
    squares minimisation procedure paired with a derivative free Nelder-Mead optimisation algorithm`
  - ⚠️ `±1.5 K` 是**对 293.15 K 独立验证集的温度剖面预测偏差**，不是热阻误差、不是对标定集的拟合残差。
- 覆盖面字面充分（bolted interfaces between the electronic package and heat sink、heat sink），**但语境是真空舱、纯导热、面向航空航天
  （`demanding aerospace environments`），不是液冷冷板**，相关性中。

### 10 · 11779806 —— **否决（覆盖面）**
- 完整标题：`Evaluation of the Cooling Behavior of Different Cooling Concepts for Two-Phase Approaches Under the Influence of Mechanical Vibrations`
- 作者：`Plamen Ernst`(first)、`Fabian Rohmann`(末位)；单位均 `HENSOLDT Sensors GmbH`（Ulm, Germany）。
- 数字（scout 漏记）：`For the pulsating heat pipe an average thermal resistance Rth of 0,15 K/W was evaluated.`（欧式逗号小数 = 0.15 K/W）；
  振动谱 `a random vibration according to MIL STD 810H, representing a Jet Aircraft`；`no influence of the random vibration on the
  thermal resistances can be detected for the two-phase cooling units`。
- **否决理由**：标题与摘要**通篇无 cold plate / chip / electronics / heat sink 任一字面**，被冷却对象未指明；
  **不得以 HENSOLDT 是雷达/航电厂商补缺口**，也不得用 THERMINIC 会议主题反推单篇覆盖面。

### 11 · 11779807 —— **否决（覆盖面）**
- 标题：`Lumped-Parameter Modelling of PCM-Integrated Heat Sinks with Experimental Validation`
- 作者（5 位）：`Michiel De Paepe`(first)、`Maité Goderis`、`Jana Rogiers`、`Wito Plas`、`Michel De Paepe`(末位)。
  ⚠️ **第 1 位 `Michiel De Paepe` 与第 5 位 `Michel De Paepe` 两源均独立列为两位作者** —— 歧义未解决，
  **若后续期次要引用本条，必须先解决，不得自行合并或改写。**（与第 15 期 open-items 的同类挂账一致）
  单位：五位均 `Ghent University`；department 字段 `Department of Electromechanical, Systems and Metal Engineering`（按裁定不采用）。
- 数字：`reducing the mean absolute error from 0.2470 °C to 0.1524 °C and the root mean square error from 0.3270 °C to 0.2163 °C`
  （基准是 `the original implementation`，作者自家旧版求解器）；`three PCM layers provide a suitable balance`；
  验证装置 `a modified aluminium PCM heat sink equipped with additional thermocouples and a water-glycol cooling system`。
- **否决理由**：属建模/仿真方法类，但**通篇无 chip / electronics / cold plate 字面，无电子散热应用语境句**（只写 thermal management
  systems、peak heat loads），被冷却对象未指明 → 按覆盖面硬规则不收。

### 12 · 11779754 —— **待确认**（零数字）
- 标题：`Validated Parametric MOR Approach for Thermal Modeling of Semiconductor Switches`
- 作者（7 位）：`Lorenzo Codecasa`(first)、`Samuele Foresti`、`Luca Raciti`、`Thomas Masper`、`Enrico Ragaini`、`Paolo Maffezzoni`、
  `Dario D'Amore`(末位)。⚠️ 末位 Crossref 为 ASCII 撇号 `D'Amore`，OpenAlex 为 `Dario D’Amore`（U+2019）→ 采 Crossref。通讯：未取到。
- 单位：`Politecnico di Milano, DEIB`（Codecasa、Maffezzoni、D'Amore）；`ABB S.p.A.`（Foresti、Raciti、Masper、Ragaini）。
  DEIB 在 name 原串内但系院系缩写 → 按 rules 第 2 条「拿不准只写到学校」**正文只写 Politecnico di Milano**，DEIB 记入跨期清单。
- 摘要**零定量数字**，全文仅 5 句。`A validation both by computational fluid dynamic simulation and by experimental measurement shows
  high accuracy and efficiency of the proposed approach.`（**无数值，严禁量化**）。
- 覆盖面字面勉强通过（半导体器件级），**但摘要无 cold plate / 液冷字面，`different cooling` 具体含哪些方式未写
  → 不得写成「可迁移到冷板代理模型」**（scout 的这句是推测，无原文依据）。
- 建议：最多作线索；本期条目充足则不收。

### 13 · 11779729 —— **待确认**（零定量精度数字）
- 完整标题：`A Comparative Study of Heat Conduction-Based Numerical Models for Vapor Chamber Thermal Analyses`
- 作者（6 位）：`Ahmet ÇÖMEZ`(first)、`Sertaç ÇADIRCI`、`Ozan Atalay`、`Ali Eray Torun`、`Caner Demır`、`Hakan Uysal`(末位)。
  ⚠️ **Crossref 交存大小写与土耳其字符须照抄**（ÇÖMEZ / ÇADIRCI 全大写、Demır 用无点 ı）；OpenAlex 归一成 Ahmet Çömez / Sertaç Çadırcı /
  Ali Eray TORUN / Caner Demir / Hakan UYSAL → **一律采 Crossref**。通讯：未取到。
- 单位：Crossref 只给第 2 位交存（`Istanbul Technical University`，department 字段按裁定不采用）；其余 5 位 Crossref 无 affiliation。
  OpenAlex raw 补齐：ÇÖMEZ / Atalay / Torun / Demır / Uysal 均 `ASELSAN Inc. - UGES Sector, Directorate, Ankara, Türkiye`；
  ÇADIRCI 为 `Istanbul Technical University`。→ 正文写 **ASELSAN Inc.**（UGES Sector, Directorate 属内部部门，不写）与
  **Istanbul Technical University（伊斯坦布尔技术大学）**。
- 摘要方法完整但**无任何定量精度数字**：`A comprehensive experimental database was first established by varying five operating
  parameters-heat flux, heat source size, cooling surface temperature, roll angle, and pitch angle-using a Latin Hypercube Sampling
  (LHS) strategy.`；`Model A represents the entire vapor chamber as a single equivalent solid. Model B explicitly models the copper
  casing while representing the internal region using equivalent thermal conductivity. Model C further separates the copper casing,
  wick structure, and vapor core`；`Model C consistently provides the closest agreement with the experimental data`
  （**significantly / closest agreement 无数值，严禁量化**）。
- 覆盖面通过：`Vapor chambers are widely used for thermal management of high-power electronic devices`（electronic 字面在首句）。
- 建议：可作线索；若做论文卡，性能段**不得出现任何数字**。

### 14 · 11779787 —— **否决（覆盖面）**
- 标题：`Thermal-Hydraulic Analysis of Miniaturized Loop Heat Pipe`
- 作者（4 位）：`Kelvin Guessi Domiciano`(first)、`Larissa Krambeck`、`Marco Bernagozzi`、`Marcia Barbosa Henriques Mantelli`(末位)。
  ⚠️ OpenAlex 归一末位为 `Marcia Mantelli` → 采 Crossref 全串。单位：`Federal University of Santa Catarina`（三位）；
  `Advanced Engineering Centre, University of Brighton`（Bernagozzi）→ 不写研究中心，正文写 University of Brighton。
- 数字（已核，另补两个 scout 漏记项）：`a miniature flat LHP (76 × 60 × 0.9 mm³) with a 0.3 mm internal channel height`；
  `The optimum filling ratio was found to be 59%, resulting in a minimum thermal resistance of 1.00 ± 0.08 °C/W and stable operation up
  to a heat flux of 8 W cm⁻².`；`The measured condenser pressure drop remained nearly constant at approximately 1035 ± 450 Pa`；
  `a modified correlation was proposed, reducing the root-mean-square error by approximately 86%.`（基准为既有文献关联式）
- **否决理由**：标题与摘要**通篇无 cold plate / chip / electronics / heat sink 字面**，被冷却对象与应用场景均未提及 → 不在覆盖面内。

### 15 · 11779746 —— **待确认**（零数字）
- 标题：`Heatspreading from a Small Source on a Thick Plate`
- 作者：`Wendy Luiten`（**单作者**）。**本批 15 条中唯一取到通讯标注者：OpenAlex is_corresponding = true。**
- 单位：Crossref name = `WLC`（place Breda, the Netherlands）。⚠️ **`WLC` 是出版商交存原串，不得扩写**（按 11779750 的 `Icam` 既有裁定）。
- 摘要**零定量数字**：`Ongoing digitization and electrification makes cooling of small semiconductor heat sources increasingly
  important.`；`The model combines a thick plate spherical model and a thin plate disk-shaped model for the heated zone.`；
  `The thick plate, thin plate and combined model are implemented in a commercial spreadsheet and validated against computer
  simulations with inputs typical for the electronics cooling domain and show good agreement.`
  ⚠️ **验证对象是仿真，不是实测**；`good agreement` 无数值，严禁量化。
- 覆盖面通过（cooling of small semiconductor heat sources、electronics cooling domain）。建议：最多作线索。

## 汇总：通过 7（11779788、11779739、11779756、11779742、11779745、11779760、11779804）
## 待确认 5（11779785、11779765、11779754、11779729、11779746）／否决 3（11779806、11779807、11779787）

## 给成稿的四条硬提醒
1. **11779760 的「环温」必须改**：−10 / +30 °C 是冷却液设定点；「2000 倍」须同时带「等效实心几何口径」与「相对实心铜」两层限定，动词「接近」。
2. **11779804 不能沿用 scout 的「摘要无数字」**；其 department 字段不得写进单位。
3. **四条零数字条目（785、765、754、746）与一条零精度条目（729）**：只能作线索、不做性能陈述；
   `high accuracy` / `good agreement` / `significantly` 一律不得量化。
4. **11779745 的 4 °C / 13% 是 Synopsys 自家工具链的共轭传热 CFD 仿真结果，摘要无实测** —— 不得写成实测。

## 前期归档核对
无需更正的前期已发布内容。`excluded-numbers.md` 第（五）节对这 15 条的记述与本期实测一致；
该节「THERMINIC 批约 9 天后出摘要」的经验与本期（created 11-19 → 12-05 全部出摘要）相符。
另：该文件把这批记为「12 条」但随后列出 15 个尾号，属**本地文件内部计数笔误**——不是已发布周报正文的错误，
**不进「更正」节**，随本期 PR 顺手改正。

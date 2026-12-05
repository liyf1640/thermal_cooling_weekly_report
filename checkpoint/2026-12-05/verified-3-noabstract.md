# 核验员 3 · 「仅标题、摘要零获取」条目专项（44 条，回传原样要点）

**结论**：44 条逐条各打 1 次 Crossref works + 1 次 OpenAlex，**42 条确认 Crossref abstract 与 OpenAlex `abstract_inverted_index` 双双为空**；
仅 2 条有摘要（`10.1002/joep.70001`、`10.4313/jeem.2026.39.6.5`），而这 2 条**正是 scout D 已报过的候选 11、12，不是新发现**，
且**两条摘要全文零数字**。→ **本期没有因「漏查 OpenAlex」被漏看的高价值条目；44 条中 0 条建议收录。**

**对 scout D 的实质更正**：scout D 写「摘要与单位均无」——**单位有**。OpenAlex `raw_affiliation_strings` 对这批 Elsevier 条目
**几乎全部可取**（仅 `ijheatmasstransfer.2026.129995` 与 2 条 Begell 条目为空）。缺的只是摘要。

**Elsevier 机制性结论再次确认**：本期 38 条 Elsevier 条目，Crossref `abstract` 与 OpenAlex 还原**全部**为空（出版商未交存），
且 Crossref `author[].affiliation` **全部**为空数组。

## 一、摘要有无总表（全部为「摘要零获取，不上站」，除标注者）
窗口内：`113336`(12-02)、`enconman.122490`(12-03)、`113309`(12-02)、`applthermaleng.134156`(12-01)、`ijheatmasstransfer.129995`(12-04)、
`applthermaleng.134192`(12-01)、`113299`(12-02)、`10.1007/s11630-026-2392-6`(12-03)、`10.1007/s12206-026-1127-7`(12-03)、
`113308`(12-01)、`113301`(12-03)、`113304`(12-01)、`ijthermalsci.111538`(12-02)、`ijheatfluidflow.110823`(12-01)、
`ijheatfluidflow.110814`(12-01)、`applthermaleng.134297`(12-04)、`applthermaleng.134173`(11-30)、`applthermaleng.134134`(12-01)、
`10.1615/heattransres.2026065759`(12-04)、`10.1615/jenhheattransf.2026063257`(12-01)、`microrel.116368`(12-05，**OpenAlex 404 未收录**)、
`10.1109/tsusc.2026.3760403`(12-04)、`10.1007/s10404-026-02962-4`(12-02)、`113328`(12-03，**否决：覆盖面 + 零摘要双重**)。
**有摘要 2 条**：`10.1002/joep.70001`(12-01)、`10.4313/jeem.2026.39.6.5`(11-30) —— 见第二节。
上期遗留 18 条（全部仍无摘要）：`113229`(11-28)、`113215`(11-22)、`113259`(11-27)、`113218`(11-26)、`ijheatmasstransfer.129960`(11-26)、
`energy.143227`(11-24)、`applthermaleng.134111`(11-26)、`134152`(11-27)、`134169`(11-27)、`134127`(11-24)、`134045`(11-19)、
`energy.143202`(11-20)、`ijheatmasstransfer.129918`(11-19)、`129866`(11-16)、`129924`(11-17)、`ijthermalsci.111493`(11-17)、
`111490`(11-18)、`10.1109/indin68935.2026.11802527`(**created 2026-11-26**)。

## 二、两条有摘要的条目
### `10.1002/joep.70001` —— 覆盖面通过，但**零数字，建议不收**
- created 2026-12-01，published-online 2026-12-01，*Journal of Electronic Packaging*（ASME，Wiley 交存），**已刊 online-first、已同行评审**，无卷期页码。
- 标题（含 Crossref 交存的软连字符）：`A Cauer Model Considering Heat Diffusion Boundary Offset and Thermal Coupling of Multichip Insulated‐Gate Bipolar Transistor Modules`
- 作者（仅 2 人）：`Qi Li`(first)、`Mingxing Du`(末位，OpenAlex is_corresponding = **true**)
- 单位（两源完全一致）：`Tianjin Key Laboratory of New Energy Power Conversion, Transmission and Intelligent Control Tianjin University of
  Technology  Tianjin China` → 按 rules 第 2 条落稿为「天津理工大学」，原串无院系名，**不补写学院**。
- 摘要全文已取（Crossref 与 OpenAlex 逐字一致），**通篇零数字**：无精度提升幅度、无误差值、无工况、无器件规格，`verified through experiments` 未给任何实测量。
- **建议不收**：按 rules 第 3 条一个数字都追不到；按第 15 条「技术介绍（含性能）」无内容可写；写出来只能凑数（第 14 条）。

### `10.4313/jeem.2026.39.6.5` —— **否决（综述 + 零数字）**
- created 2026-11-30，*Journal of Electrical and Electronic Materials* 39(6) pp.618-629，**已正式刊出、已同行评审**。
- 标题：`Recent Advances in Materials for Thermal Management and Thermomechanical Reliability in Advanced Semiconductor Packaging`
- 作者（7 人）：`Gohyeon Lee`(first)…`Gi-hwan Kim`(末位，is_corresponding = true)
- 单位：同校**两个近名学院并存**（`Department of Materials Engineering and Convergence Technology` 与
  `Department of Materials Science & Engineering (Polymer Science and Engineering)`，Gyeongsang National University）
  → 按 rules 第 2 条「同校院系名拿不准就只写到学校」**只写「庆尚国立大学」**，原串字面记入跨期清单。
- 否决理由：① 自述 `this review`，无原创结果；② 摘要**零数字**（无导热系数、无 TBR、无 BLT、无 CTE 数值）；③ 综述不构成本期实质新增。

## 三、第一优先 9 条的单位与关键结论（全部摘要零获取）
1. `113336`（12-02）蒸汽腔耦合微通道相变**冷板**。作者 `Zongyu Jie`(first)、`Qingliang Meng`(corr)、`Chao Dang`(corr)、`Yong Ding`(末位)，**仅 4 人**。
   单位原串：Jie/Dang = `Beijing Key Laboratory of Flow and Heat Transfer of Phase Changing in Micro and Small Scale, Institute of Thermal
   Engineering, School of Mechanical, Electronic and Control Engineering, Beijing Jiaotong University`；Meng = `Center for Space
   Application Engineering and Technology, Chinese Academy of Sciences`；Ding = `School of Aerospace Engineering, Guizhou Institute of Technology`。
   → 标题含 cold plate，覆盖面最贴，**强烈建议挂 open-items 下期重试**。
2. `enconman.122490`（12-03）`Air cooling kilowatt class AI chips through a parallel loop heat pipe with capillarity relay`。
   作者 `Jiawei Yu`(first)、`Ji Li`(末位，corr)，仅 2 人；单位均 `School of Engineering Science, University of Chinese Academy of Sciences`
   （Li 另挂 `Laboratory of Advanced Thermal Management Technologies`）。→ 覆盖面极贴，**建议挂 open-items**。
3. `113309`（12-02）石墨烯增强 PCM/泡沫铜热沉 for electronic cooling。7 位作者分属 6 国 9 个机构挂名，
   其中合著者交存单位分别为「营养学系」（Cihan University-Erbil）、「工商管理系」（Istanbul Gelisim University）、
   「计算机工程系」（Biruni University）；另一位四处并挂。**纯事实记录，不作推定** → 若下期取到摘要，**建议不作重点条目**。
4. `applthermaleng.134156`（12-01）糖醇相变复合材料。作者 `Xibing Gao`(first)…`Xingyue Yong`(末位，corr)；
   单位全体 `State Key Laboratory of Organic Inorganic Composites, Beijing University of Chemical Technology`。
5. `ijheatmasstransfer.129995`（12-04）双层蛇形微通道 stacked electronic device。作者 `Tingfang Ming`(first)…`Shaojun Xia`(末位)；
   **Crossref 与 OpenAlex 单位均空 → 单位「未取到」**，即使下期有摘要也须标「单位待确认」。
6. `applthermaleng.134192`（12-01）全逆流歧管微通道热沉。作者 `Yucheng Li`(first)、`Shuo Wang`(corr)、`Jian Luo`、`Yongjia Wu`(corr)、
   `Hao Ma`(末位，corr)；单位 USTC（Department of Thermal Science and Energy Engineering + Institute of Micro-nano Thermal Energy
   Transport and Conversion）与 Wuhan University of Technology（Wu）。
   注：标题承诺「显著提升温度均匀性 + 降低压降」但**无一个数字可取**，正是 rules 第 3 条要拦的类型。
7. `113299`（12-02）β-Ga2O3 肖特基整流电路热电辅助液冷。作者 `Longbing Yi`(first)、`Xuefeng Zheng`(corr)…`Yue Hao`(末位)；
   单位多为 `National Engineering Research Center of Wide Bandgap Semiconductor, School of Microelectronics, Xidian University`，
   Hong = `Xi'an Microelectronics Technology Institute`。
8. `10.1007/s11630-026-2392-6`（12-03）混合翅片-柱歧管微通道热沉 under Non-Uniform Laser Heating。作者 `Yuxuan Wei`(first)…
   `Zhifu Zhou`(末位，corr)；单位全体 `State Key Laboratory of Multiphase Flow in Power Engineering, Xi'an Jiaotong University`。
   **关于「是否为激光器件冷却」：无法判定 → 否决其收录而非待确认**——标题 `under Non-Uniform Laser Heating` 字面只说明**加热手段是激光**
   （很可能是激光加热试件以模拟非均匀热流），**不等于被冷却对象是激光器件**；摘要不可得，**不得按标题推断覆盖面**。
9. `10.1007/s12206-026-1127-7`（12-03）拓扑优化 SLM 风冷热沉 for electronic cooling。作者 `Linjie Kan`(first)、`Yuxuan He`、
   `Jian Mao`(corr)、`Han Sun`、`Dazhi Wang`(末位)；单位含 Shanghai University of Engineering Science、
   Sichuan Research Institute of Shanghai Jiao Tong University、University of Chinese Academy of Sciences。
   **标题同时含 electronic cooling + SLM-fabricated + Numerical and experimental，是本期「制造工艺角度」最贴的一条，但一个数字都取不到**
   → 本期不收，**最高优先挂 open-items 下期重试**。

## 四、第二优先 11 条（摘要全无）的覆盖面结论
- `113308`：单位含 `School of Integrated Circuits, Hubei University` —— **不得据此判定在覆盖面内**；标题无 chip/electronics，摘要不可得 → 覆盖面不成立。
- `113301`、`113304`、`ijthermalsci.111538`、`ijheatfluidflow.110823`、`110814`：标题均无 chip/电子字面 → 覆盖面不成立。
- `applthermaleng.134297` 完整题名：`Numerical investigation of heat transfer and flow characteristics in bioinspired and
  object-inspired pin-fin heat sinks with variable profiles and perforations`；作者 `Tanjid Khan Saad`(first)…`Abu Hamja`(末位)。
- `applthermaleng.134173` 完整题名：`Variable-lattice-density optimization of pin-fin heat sinks under high-Reynolds-number flow conditions`；
  `Yoshikatsu Furusawa`(first, corr)…`Kentaro Yaji`(末位)；单位 `The University of Osaka` / `Nature Architects, Inc.`。
- `applthermaleng.134134`：**scout D 写「作者未取到」，实际 Crossref 有**：`Wee Jian Ng`(first, corr)、`Jeff Punch`、`Vanessa Egan`(末位)；
  单位 `CONNECT, Stokes Laboratories, Bernal Institute, University of Limerick` / `School of Engineering, University of Limerick`。
- `10.1615/heattransres.2026065759`：作者名 Crossref 交存**首字母全小写**（`lunye Sun` 等），照抄即此；**单位两源均空 → 未取到**。
- `10.1615/jenhheattransf.2026063257`：created **2026-12-01 确认无误**（首轮 HTTP 429 重试后取到）；
  作者 `MAHRUKH MAHRUKH`(first)…`Ahmad Hussain`(末位)，given/family 疑有互换；**单位未取到**。
- `microrel.116368`（created **2026-12-05**，窗口末端）：作者 `Hongyu Sun`(first)…`Yongzhang Huang`(末位)；**OpenAlex 404 → 单位未取到**。
- `tsusc.2026.3760403`：单位原串 `Hefei University of Technology`（无院系）→ 只写「合肥工业大学」；is_corresponding 未交存。
- `10.1007/s10404-026-02962-4`：单位含 `School of Integrated Circuits, Shanghai Polytechnic University` → **不得据此推定覆盖面**；覆盖面不成立。

## 五、`113328` —— **确认否决（双重）**
完整题名：`Geometric Jacobian transformation based parameterized physics-informed neural networks for efficient solution of flow and heat
transfer problems with variable boundaries`；作者 `Jingzheng Wang`(first)、`Guang Xi`、`Tongsheng Wang`(末位, corr)；
单位全体 `School of Energy and Power Engineering, Xi'an Jiaotong University`。
否决理由：① 覆盖面——仿真方法类但标题通篇只讲「变边界流动传热问题」，**无 cold plate / chip / electronics 任何字面**，摘要两源均无
→ 无法取得覆盖面字面证据；② 摘要零获取，无任何数字可追。

## 六、上期遗留 18 条的完整题名与作者（摘要仍全无）
- `113229`（11-28）Electrothermal co-characterization of high-power GaN HEMT with embedded near-junction microchannel cooling；
  `Yu He`(first)、`Mengkai Jia`、`Shuhui Liang`、`Xiaoji Ding`、`Weiqiang Niu`、`Qiang Li`(corr)、`Jiaqi Li`(末位, corr)；
  单位全体 `MIIT Key Laboratory of Thermal Control of Electronic Equipment, School of Energy and Power Engineering, Nanjing University of
  Science and Technology`。**本期最贴「原位测量」要点但仍零摘要 → 不收，继续挂 open-items。**
- `113215`（11-22）Comparative study on heat dissipation performance of diamond manifold microchannels under different channel
  configurations；`Xuan Diao`(first)、`Zheyu Fang`、`Xiaohu Wu`(末位, corr)
- `113259`（11-27）Sequential partitioned design of heat sink headers and TPMS cores via two-stage topology optimization for enhanced
  thermo-fluid performance；`Zhichao Men`(first)、`Wenjiong Chen`(corr)、`Jilang Xiong`、`Yang Li`(末位)
- `113218`（11-26）A review of research methods for junction temperature estimation of IGBT power modules；`Li Zhuangzhuang`(first)、
  `Zheng Zhaolei`(末位, corr)（姓在前）。**此条是综述**，即便取到摘要也不宜作重点条目。
- `ijheatmasstransfer.129960`（11-26）Transient thermal management of the high-heat-flux AI server: Data-driven optimization and
  hardware-in-the-loop validation；`Xingyang Niu`(first)、`Wei Zhang`(corr)、`Fang Ye`、`Qingfei Shen`、`Hang Guo`(末位)
- `energy.143227`（11-24）Investigation on an All-Diamond Staggered Hexagonal Pin-Fin Microchannel Heat Sink for High-Heat-Flux Cooling；
  `Mingxue Li`(first)、`Zhihao Zhang`、`Yufeng Zhang`(corr)、`Jiahui Luo`(末位)
- `applthermaleng.134111`（11-26）Numerical thermal-hydraulic study of microchannels with interrupted fins and cavities；
  `Kaihua Zhang`(first, corr)、`Kunyan Wang`、`Bilin Dong`、`Yi Wang`、`Xiaohu Wu`(末位, corr)
- `134152`（11-27）Deep reinforcement learning-based multi-objective thermal management for single-phase liquid immersion cooling of
  high-power charging modules；`Haoran Wu`(first)…`Lei Dong`(末位, corr)
- `134169`（11-27）Data-driven operating strategy design of Bi2Te3-based thermoelectric cooler arrays for efficient multi-hotspot chip
  thermal management；`Hangyu Zhang`(first)、`Xianhua Nie`(corr)…`Li Zhao`(末位)
- `134127`（11-24）Rapid prediction and performance evaluation of server thermal environment across multiple operating conditions based on
  proper orthogonal decomposition and deep neural networks；`Qingqing Liu`(first)、`Li Wu`、`Shuangquan Shao`(末位, corr)
- `134045`（11-19）Experimental investigation of flow uniformity and two-phase flow stability in a topology-optimized minichannel cold
  plate with integrated throttling structures；`Zeran Han`(first)…`Ting Ma`(末位, corr)
- `energy.143202`（11-20）Thermal–Hydraulic Characterization and Multi-Objective Optimization of an Open Microchannel Cold Plate for
  Single-Phase Immersion Cooling of AI Servers；`Bo Liu`(first)…`Gongming Xin`(末位, corr)；
  单位原串含 `Inspur Electronic Information Industry Co., Ltd., Jinan`（**产业参与，若下期出摘要价值高**）
- `ijheatmasstransfer.129918`（11-19）Hierarchical thermo-fluid modeling framework of CuIO-coated manifold microchannels for
  high-heat-flux electronics cooling；`Seungjae Lee`(first)…`Jungwan Cho`(corr)、`Hyoungsoon Lee`(末位, corr)
- `129866`（11-16）Structural design for enhanced flow boiling and reduced pump power in phase change cooling of high power chips；
  `Shengxian Huang`(first)…`Pei Zhang`(corr)、`Shifeng Lin`(末位, corr)
- `129924`（11-17）Ultra-low pressure drop microchannel heat sink with novel geometry for uniform temperature in chip level cooling；
  `Anish Ojha`(first)…`Pyarimohan Dehury`(末位, corr)
- `ijthermalsci.111493`（11-17）Fast multi-layer thermal prediction for microchannel-cooled 3D ICs: MicroChanNet；
  `Jinfeng Zhao`(first)…`Zhiqiang Li`(corr)、`Qinzhi Xu`(末位, corr)
- `111490`（11-18）Synergistic thermal management of radio frequency chips under pulsed heat loads using phase change materials and
  variable aspect ratio microchannel heat sink；`Bo Xu`(first)、`Ci Ao`、`Xin Wang`(corr)、`Zhenqian Chen`(末位)
- `10.1109/indin68935.2026.11802527`（created **2026-11-26T20:11:50Z**）Experimental and Numerical Investigation of Two-Phase Immersion
  Cooling for High-Density Power Electronics；`Jeyaganesh Devaraj`(first)、`J.C. Ji`、`Yam P. Siwakoti`(末位)；
  单位原串 `University of Technology Sydney`（两源同，无院系）。**摘要仍无（IEEE 隔期重试本期无效，已满 9 天仍未出）。**

## 七、两处编辑部口径更正（非周报「更正」节）
1. scout-context-16 第六节写 `indin68935.2026.11802527` created 11-27，**实为 2026-11-26**（scout D 的 11-26 正确）。此条从未上站。
2. scout D 的 B 节小标题「摘要与单位均无」不准确：**单位可从 OpenAlex `raw_affiliation_strings` 取到**，缺的只是摘要。

## 八、核验员 3 的收录建议
- 44 条中 **0 条建议本期收录**。42 条进 `excluded-numbers.md` 第（五）类（摘要零获取、不上站）。
- `open-items.md` 建议只挂 4 条下期重试（按价值排序）：`10.1007/s12206-026-1127-7`（制造工艺 + 数值与实验并行）、
  `10.1016/j.enconman.2026.122490`（千瓦级 AI 芯片风冷环路热管）、`10.1016/j.icheatmasstransfer.2026.113336`（蒸汽腔耦合微通道相变冷板）、
  `10.1016/j.icheatmasstransfer.2026.113229`（GaN HEMT 近结微通道原位电热表征）。
- **本期「制造工艺角度」仍无可上站条目** —— 按 rules 第 12、14 条**本期不写、不提、不解释该空窗**。

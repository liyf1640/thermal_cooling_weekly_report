# Scout D（英文期刊 in-press / online-first）· 窗口 2026-12-20 ~ 12-26

完整严格格式版（全部作者、单位原串、逐条字段、未收清单）见 `checkpoint/2026-12-26/scout-D-full.txt`。

通用口径：
- 日期为 Crossref 单篇端点的 created。po 为 published-online，"-" 表示 Crossref 未提供。pp 为 published-print。
- 数字全部来自 OpenAlex 单篇端点的摘要，出版商页未读。类型均按期刊论文（同行评审）记。
- URL 为 https://doi.org/<DOI>。候选 DOI 与 reported-index.md 比对无命中，全部记新增。

## A. 有摘要（候选 1–12）

**1 · 分段 TSV 嵌入微针肋的 3D 芯片层间冷却** | 强
- Toward Ultra-High-Density Interconnects in 3D Interlayer Chip Cooling Using Segmented TSV-Embedded Micropin-Fins
- Geyu Yan; Muhannad S. Bakir | Georgia Institute of Technology, Atlanta, GA, USA
- 10.1109/tcpmt.2026.3765930 | 12-21 | po - | IEEE TCPMT，无卷期，pp 2026
- TSV 密度潜在提升至多 100×，氧化层电容降低 12.5×（相对 conventional approaches，是潜力值）。两层原型确认结构与流道连续性。摘要无热性能数字。

**2 · 翼型针肋液冷热沉多目标优化** | 强
- Multi-objective optimisation of airfoil pin-fin heat sinks for compact electronics cooling
- Karan Kumar; Mahmoud Eltaweel; Hamza Babar | University of Hertfordshire, UK
- 10.1016/j.icheatmasstransfer.2026.113458 | 12-23 | po - | ICHMT 卷184，pp 2027-02
- CFD+RSM，经自制直通道热沉实验验证。相对直肋基线：热最优 Nu +17.06%、压降 +51.58%；水力最优压降 -18.73%、Nu -12.52%；期望度修正设计 Nu +4.17%、压降 -7.18%、PEC 1.068。

**3 · 锥形凸起阵列+TIM 的芯片-热沉界面** | 强（纯仿真）
- Synergistic enhancement of chip–heat sink contact heat transfer by conical protrusion microstructure arrays and thermal interface materials: Thermal bottleneck migration
- Qingsong Song; Yinuo Di; Yifei Shi; Hongtao Li; Yunguang Ji | School of Mechanical Engineering, Hebei University of Science and Technology
- 10.1016/j.csite.2026.108835 | 12-21 | po - | Case Studies in Thermal Eng. 卷89，pp 2027-01
- 21×21 阵列、20 W，TIM 0.5→3.0 W/(m·K)：芯片最高温降 34.72 K，接触区热阻占比 45.6%→11.3%。铜热沉薄 TIM 对比：峰值温度降 1.487 K，等效热阻降 2.134%。与已发表功率模块实测最大相对温升误差 3.25%。

**4 · 5.5D 先进封装热管理（含冷板）** | 中至强（Icepak 仿真）
- Numerical Investigation on Thermal Management of Modern 5.5D Architecture in Electronic Packaging
- Siddharth Nagarajan; Kondapalli Venkatasubbaiah | Becton Dickinson Technology Campus India, Bengaluru；IIT Hyderabad
- 10.1002/jtse.70042 | 12-24 | po 12-23 | Crossref 刊名 Journal of Thermal Science and Engineering Applications（DOI 前缀是 Wiley），无卷期
- 8 W、5 CFM 风冷结温超 250 °C（限值约 120 °C，数值异常偏高，引用需谨慎）。10 W/chiplet 需至少 15 CFM。冷板使最高温度最多降 38%，板侧导热约 2.4 倍。

**5 · 单相浸没服务器响应面优化** | 中至强（纯仿真）
- Thermal management and response surface optimization of a single-phase immersion-cooled server
- Yu-Qing Tang; Tong-Tong Zhou; Hong-Liang Du; Wen-Zhen Fang; Wen-Quan Tao | Xi'an International University；Xi'an Jiaotong University
- 10.1080/15435075.2026.2780876 | 12-24 | po 12-24 | Int. J. Green Energy 卷24期1（名义 pp 2027-12-31）
- FC-40、CPU 130 W、进液 20 °C：结温 55.72/55.48 °C，比风冷基线低约 27 °C。h 为 1277–1287 W/(m²·K)。优化后 CPU2 平均温 55.57→50.12 °C，热阻 0.3031→0.2563 K/W。

**6 · 制造不确定性下微通道热沉鲁棒拓扑优化** | 中至强
- Robust Topology Optimization of Fluid Channels in Microchannel Heat Sinks Under Geometric Uncertainty
- Liangbing Guo; Zhan Kang | Dalian University of Technology
- 10.1002/nme.70520 | 12-26 | po 12-25 | IJNME 卷127期24，pp 2026-12-30
- 注意：已有印本卷期，不属于"尚无印本刊期"。摘要无量化结果，未出现 chip/electronics 字面。

**7 · 相变微胶囊用于芯片热缓冲** | 中（非冷板）
- Ultralow Supercooling Hydrated Salt Phase-Change Microcapsules for Chip Thermal Management
- Ke Xu 等 13 人 | Northwestern Polytechnical University 及其宁波研究院
- 10.1021/acs.iecr.6c02671 | 12-23 | po 12-23 | I&EC Research，无卷期
- 储能 220.7 J/g，过冷 1.7 °C，200 次循环焓保持 >95.6%。芯片 25→70 °C 升温时间较空白对照延长 462.6%。

**8 · 温敏漆热成像观测 Novec 649 相变** | 中
- High-speed temperature-sensitive paint thermography for phase change studies: Droplet impact and pool boiling of a dielectric fluid
- Zhongqi Liu; Yan Yan; Wenxuan Pu; Xiaolong Ma; Dongsheng Wen | Technical University of Munich
- 10.1016/j.ijheatmasstransfer.2026.129942 | 12-23 | po - | IJHMT 卷277，pp 2027-05
- 4000 Hz，15.5 µm/像素，有效分辨率约 45 µm。气泡合并时局部热流升 87%。

**9 · 波浪微小通道热沉流动沸腾实验** | 中偏弱
- Flow boiling heat transfer and pressure drop in a wavy minichannel heat sink: An experimental study
- Fadi Alnaimat; Abdul Hanan; Bobby Mathew | United Arab Emirates University
- 10.1016/j.tsep.2026.105071 | 12-20 | po - | TSEP 卷81，pp 2027-01
- 去离子水，54–135 kg/(m²·s)，11.61–29.67 kW/m²，h 最高 >7.45 kW/(m²·K)。摘要未提电子。

**10 · 贝叶斯优化双亲疏表面池沸腾实验** | 弱至中
- Bayesian optimization-guided experimental design of biphilic surfaces for enhanced pool boiling heat transfer
- Shengwei Zhao; Akiko Kaneko; Yasuyuki Takata; Biao Shen | University of Tsukuba；Kyushu University
- 10.1016/j.ijheatmasstransfer.2026.130043 | 12-23 | po - | IJHMT 卷277，pp 2027-05
- 平均 HTC 最高 27.37 kW/(m²·K)，较光铜 +50.8%，较最佳初始构型 +10.5%。摘要未提电子。

**11 · 数据中心余热 CO2 制冷-发电复合循环** | 弱
- Carbon dioxide-based hybrid refrigeration–power cycle for low-temperature waste heat utilization in data centers
- Shin'ya Obara | Kitami Institute of Technology
- 10.1016/j.applthermaleng.2026.134512 | 12-22 | po - | ATE 卷316，pp 2027-02
- 50 MW 液冷数据中心，70 °C 余热下实际㶲效率 26–30%（ORC 4–5%），回收期约 5–6 年。热力学仿真。

**12 · 冷板间接加热动力电池** | 弱（电池低温加热）
- Design and Performance Study of Hybrid Self-Heating Structure Based on Cold Plate Indirect Heating for Electric Vehicle Power Lithium Batteries
- Jiake Hu; Xuanyao Wang | Anhui University of Science and Technology
- 10.1002/jtse.70028 | 12-23 | po 12-23 | 刊名同候选 4，无卷期
- 温升 9.8 °C/min，较 PI 控制高约 6.6%（仿真）。

## B. 摘要零获取，仅凭题名字面收录（无数字可引）

**13 · 芯片模组热设计：单芯片热阻到多芯片布局** | 强（题名判断）
- Thermal design of chip modules: From single-chip thermal resistance control to multi-chip layout optimization
- Rui-Qi Zhang; Ben-Hao Yin; Da Shi; Jia-Hao Zhu; Shen Du | Xi'an Jiaotong University
- 10.1016/j.applthermaleng.2026.134523 | 12-21 | ATE 卷316，pp 2027-02

**14 · 分级穿孔丝网铝-水均热板** | 强（题名判断）
- Thermal performance of aluminum–water vapor chambers with a hierarchical perforated mesh wick for high heat flux electronics
- Zhiwen Zhou; Yong Tang; Runxing Cai; Shiwei Zhang; Jianguo Lei; Heng Tang | 单位待确认
- 10.1016/j.ijthermalsci.2026.111637 | 12-26 | IJTS 卷235，pp 2027-05

**15 · Venturi 微通道肋优化** | 中；刊物不在指定清单
- Multi-Objective Optimization of Rib Geometry in Venturi Microchannels for Al₂O₃ Nanofluid Cooling of High-Heat-Flux Electronics
- Yi Jin; ping liu; Yusheng Qiu | 单位待确认
- 10.1016/j.tca.2026.180595 | 12-25 | Thermochimica Acta，pp 2026-12

**16 · SiC/GaN 功率电子热界面材料** | 中；刊物不在指定清单，可能为综述（待确认）
- Materials Engineering of Reliable Thermal Interfaces for SiC and GaN Power Electronics
- Uday M. Basheer Al-Naib | Universiti Teknologi Malaysia
- 10.1016/j.micrna.2026.209095 | 12-23 | Micro and Nanostructures，pp 2026-12

## C. 边界：created = 12-19（= 上期期号日期当天，不在"上期之后"窗口内）
- **B1** A sinusoidal wave rectangular honeycomb-like composite microchannel heat sink for thermal management of electronic components。东南大学等，10.1016/j.applthermaleng.2026.134479，ATE 卷316。摘要零获取，强（题名判断）。
- **B2** A CNN–LSTM–Transformer Model for Heat Transfer Prediction in 3D-IC Microchannel Heat Sinks with Cascade Phase Change Materials。Ci Ao; Bo Xu; Zhenqian Chen，东南大学，10.1016/j.energy.2026.143564，Energy 卷370。摘要零获取。
- **B3** TPMS 水冷通道，Edith Cowan University，10.1016/j.applthermaleng.2026.134482。摘要未提电子/冷板，建议不收。

## D. 未收但值得人工开页复核（摘要零获取且题名无 chip/electronics/cold plate 字面）
- 10.1016/j.icheatmasstransfer.2026.113476（超薄歧管微针肋流动沸腾，12-24）
- 10.1016/j.ijthermalsci.2026.111622（并联微通道热沉，实验+CFD+代理，12-24）
- 10.1016/j.microrel.2026.116387（IGBT 结温估计，12-19）
- 10.1016/j.icheatmasstransfer.2026.113491（GaN HEMT 热设计，12-22）

## 扫描说明与盲区
- 按 ISSN 扫了 IJHMT、ATE、ECM、IJTS、ICHMT、CSTE、TSEP、IJHFF、TCPMT 等，另用题名检索补其他刊（每个 query 只取前 80 条）。
- ASME：prefix 10.1115 在 12-19 至 12-26 返回 0 条，本期未检出 ASME JEP / J. Heat Mass Transfer 新增。
- 10.1016 全前缀拉取被 Crossref 429 限流中断，清单外 Elsevier 刊物覆盖不完整。
- sciencedirect 不可达，多数 Elsevier 条目没有摘要。

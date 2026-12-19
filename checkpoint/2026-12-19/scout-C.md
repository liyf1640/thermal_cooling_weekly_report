# Scout C 回传（仿真方法，第 18 期，窗 2026-12-13~12-19，含 12-10~12-12 补扫）

扫描范围：arXiv Atom API 约 24 组查询（cold plate、heat sink、CHT、electronics cooling、microchannel+ML、neural operator、PINN、differentiable、ROM、3D-IC、power module）；Crossref created 2026-12-10~12-19 约 18 组查询。
注意：arXiv API 必须用 https，http 返回 301 空体。
**结论：严格满足「摘要含电子散热字面 + 仿真方法」的新增只有 1 条（候选 1）。** 其余为线索或需裁定。
（该 scout 自述：excluded-numbers.md 只读了前 857/1056 行，后 199 行未读。）

## 候选 1 · SPoTT：3D/3.5D IC 瞬态热分析的点云自回归代理模型
- SPoTT: Spatio-Temporal Point Cloud Modeling for Transient Thermal Analysis in 3D/3.5D ICs with Physics-Guided Learning
- arXiv:2612.24533，v1 投稿 2026-12-15（updated 同日）
- 作者：Yao Lu; Qijun Zhang; Ziyan Guo; Mengming Li; Yugao Zhu; Bing Li; Darong Huang; Zhiyao Xie
- 单位：**待确认**（arXiv 元数据无单位，未读 PDF）
- 摘要要点：把温度预测表述为不规则点云上的动力学过程；图表示捕捉空间相互作用，引入相邻点局部温差建模热扩散；功率输入驱动自回归更新，多步推演稳定。
- 电子散热字面：有，但**只到芯片/封装级，无冷板字面**。原文 "transient thermal analysis in 3D/3.5D ICs"、"chip-domain MAE"、"design-stage thermal analysis"。
- 数字（摘要原文）：芯片域 MAE 1.16 K；相对商用 FEM 求解器约 400 倍加速（"about 400x speedup"）；称对不同 3D/3.5D IC 设计泛化良好（无定量）。摘要未写基准 FEM 软件名、网格规模、绝对机时。
- 与冷板相关性：弱到中。芯片热代理方法，可作冷板边界之上的芯片侧热源模型，摘要未涉液冷边界。
- 去重：新增。类型：arXiv 预印本（2026-12）、未同行评审。已用 fetch_source.py 核。

## 线索（摘要取不到，覆盖面无法核；**不得据题名推定电子散热字面**）
- **线索 A**：Data-Driven Machine Learning for Thermal-Fluidic Performance Prediction of Modified Manifold Microchannel Heat Sink；DOI 10.1016/j.mejo.2026.107669（Microelectronics Journal），created 2026-12-18。
  作者与单位（OpenAlex 原串）：Hang Zhang — School of Mechanical and Power Engineering, Zhengzhou University, Zhengzhou, 450001, PR China；Luqiang Li — Department of Mechanical Design Engineering, BK21 FOUR ERICA-ACE Center, Hanyang University, Ansan 15588, Republic of Korea；Ming Guo（通讯）— Zhengzhou University（同上）。摘要：无。新增。
- **线索 B**：An interpretable ensemble model for … modified manifold microchannel heat sink；DOI 10.1016/j.ijthermalsci.2026.111618，created 2026-12-19。作者（Crossref，无单位）：Ming Guo, Luqiang Li, Jian Pang, Penghui Guo, Fang Wang, Xinxin Liu, Songzhen Tang。OpenAlex 404，摘要无。**与线索 A 疑为同一团队（Ming Guo、Luqiang Li 重合）**。新增。
- **线索 C**：A CNN–LSTM–Transformer model for heat transfer prediction in 3D-IC microchannel heat sinks with cascade phase change materials；DOI 10.1016/j.energy.2026.143564（Energy），created 2026-12-19。作者 Ci Ao, Bo Xu, Zhenqian Chen；单位两源均空，**待确认**；摘要无。新增。
- **线索 D**：Multi-hotspot thermal coupling mechanisms in embedded pin-fin microchannel cooling: experimental, numerical, and machine learning analysis；DOI 10.1016/j.applthermaleng.2026.134462，created 2026-12-14（⚠️ 与 scout D 的读数 created 2026-08-27 冲突，须核）。
  单位（OpenAlex 原串）：Linzheng Fu、Yiou Qiu、Wenhui Zhu（通讯）— School of Mechanical and Electrical Engineering, Central South University, Changsha, 410083, China；Chuangwei Ma、Linwei Cao、Kun Liu、Junze Li（通讯）— Institute of Electronic Engineering, China Academy of Engineering Physics, Mianyang, 621999, Sichuan, China。摘要无。新增。
- **线索 E**：3D Electro-Thermal Modeling for SiC MOSFET Short-Circuit Dynamics Using Hierarchical Physics-Informed Neural Networks；DOI 10.1109/jestpe.2026.3765132（IEEE JESTPE），created 2026-12-18。
  作者与单位（Crossref 原串）：Cheng Zhang、Xuetong Zhou、Chengpeng Wang、Tao Yu、Yunheng Hu（OpenAlex 写作 Yalei Hu，**两源姓名冲突**）、Xinhong Cheng、Li Zheng — Chinese Academy of Sciences；Wai Tung Ng — University of Toronto。摘要无。器件级电热 PINN，非冷板对流，**建议不收**。

## 非方法类，分流到其他角度（本角度不收）
- **arXiv:2612.24937** Topology Optimization of Air-Cooled Heat Sinks: Design Strategies, Numerical Simulation, and Experimental Validation；作者 Serouj Djabraian; Fabian Teichmann; Sebastian Müller，单位待确认；2026-12-15 预印本。**风冷热沉，无电子散热字面**。摘要数字：CHT 仿真与风洞实测热阻平均偏差 6.8%；3D 设计相对无长度尺度约束设计压降降 39%、热阻几乎不变、用材少 26%。**建议不收（风冷）**。
- **10.3390/electronics15245892**（MDPI Electronics，created 2026-12-16）车用智能功率开关的热沉几何与 TIM 电热优化。
  单位：Instituto de Ingeniería y Tecnología, Universidad Autónoma de Ciudad Juárez, Ciudad Juárez 32310, Chihuahua, Mexico。
  摘要有 "heat sink"、"junction temperature"、"power electronics"。数字：翅片 2→5 片结温降 3.56 °C；TIM 3→8 W/(m·K) 降 6.57 °C。
  **作者自述仅验证封装表面温度、未验证结温。** 属设计参数研究而非方法创新，交角度 A。
- **10.1016/j.ijheatmasstransfer.2026.129999** 双面多层微通道冷板（商用 CPU）数值模拟；created 2026-12-18（scout D 读为 12-19）；XJTU + 中国移动系，通讯 Jun Hao、Wen-Quan Tao；摘要无。交角度 A。
- **10.1088/1742-6596/3364/1/012018** 井下高温多芯片模块的全局-局部 FEM 热优化；created 2026-12-14；HUST 与 China Oilfield Services。摘要已核：热阻 4.74→3.67 K/W（−22.57%），总芯片功率 4.85 W。**属电子封装、无冷板/液冷，不收。**

## 已排除
- arXiv:2612.13368（CPO 的 DVFS 热管理，非冷板仿真方法）
- 10.1016/j.icheatmasstransfer.2026.113388（平行螺旋管密度波振荡 PINN，非电子）
- 10.1016/j.ijthermalsci.2026.111613（湿摩擦界面 PINN）
- 10.1016/j.ijheatmasstransfer.2026.130031（声子 BTE 的 MC-PINN，通用）
- 10.1016/j.ijheatmasstransfer.2026.130001（湍流 CHT 叠加框架，航发背景）
- 本窗口 arXiv 未检出「神经算子 / 可微分求解器 / 湍流闭合 / ROM 且摘要含电子散热字面」的新论文。
- 已报团队（NeuralFVM、Cova-PINN、VTLM、cGAN+Ridge）本窗口均未见新作。

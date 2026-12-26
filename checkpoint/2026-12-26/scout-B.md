# Scout B（冷板制造工艺）· 窗口 2026-12-20 ~ 12-26

**结论**
- 本期未检出窗口内新增的钎焊冷板、skived 翅片冷板或 FSW 冷板论文、厂商稿或会议论文，三项跨期缺口仍然空缺。
- 直接相关的工艺类新文只有候选 1。候选 2–4 是边缘项，可以全部不用，让本角度缺席。
- InterPACK 2026（`10.1115/ipack2026-*`）查了一次：OpenAlex 零命中，10.1115 前缀在 12-19~26 内 created 记录为 0。
- ITherm / ECTC / SEMI-THERM：窗口内 10.1109 记录中按会议名过滤，未见会议论文。

日期均为 Crossref `created`。下列条目均未在 reported-index 中命中。均只核了摘要或元数据，未读全文。

### 1. 分段 TSV 嵌入微针肋的 3D 层间芯片冷却（相关性：中偏强）
- 标题：Toward Ultra-High-Density Interconnects in 3D Interlayer Chip Cooling Using Segmented TSV-Embedded Micropin-Fins
- 作者：Geyu Yan; Muhannad S. Bakir
- 单位：Georgia Institute of Technology, Atlanta, GA, USA
- DOI / created：10.1109/tcpmt.2026.3765930 / 2026-12-21
- 期刊：IEEE Trans. CPMT（letter）
- 要点：多层硅片先混合键合，再刻蚀，在 TSV 周围形成微针肋热沉。作者称相对常规做法，TSV 密度"潜在"提升至多 100×，氧化层电容降低 12.5×。双层原型实验只确认了结构与流道连续性。摘要没有热阻或热流数据。
- URL：https://doi.org/10.1109/tcpmt.2026.3765930
- 说明：属嵌入式冷却制造，不是独立冷板。

### 2. 铝-水均热板：分级穿孔丝网吸液芯（相关性：中偏弱，摘要未获取）
- 标题：Thermal performance of aluminum–water vapor chambers with a hierarchical perforated mesh wick for high heat flux electronics
- 作者：Zhiwen Zhou; Yong Tang; Runxing Cai; Shiwei Zhang; Jianguo Lei; Heng Tang
- 单位：待确认
- DOI / created：10.1016/j.ijthermalsci.2026.111637 / 2026-12-26
- 期刊：Int. J. Thermal Sciences
- 要点：仅有标题，无任何可引数字。制造工艺内容未知。
- URL：https://doi.org/10.1016/j.ijthermalsci.2026.111637

### 3. 搅拌摩擦增材沉积的 6061 Al / T2 Cu 接头（相关性：弱到中；FSW 近亲，但不是 FSW 冷板）
- 标题：Process Optimization and Shear Properties of 6061 Al/Cu Joints Fabricated by Additive Friction Stir Deposition Based on Thermal–Mechanical Monitoring
- 作者：Guibin Cen; Xiumei Gong; Faquan Zhou; Dong Zhang; Chenglong Zhao; Shuwen Huang; Dong Han; Haixia Shi; Fang Liu; Zhixiong Zhu; Yongyong Lin
- 单位原串：Aerospace Engineering Equipment (Suzhou) Co., Ltd.；Northeastern University（Key Laboratory for Anisotropy and Texture of Materials；School of Materials Science & Engineering）
- DOI / created：10.3390/ma0004737595 / 2026-12-24
- 期刊：Materials
- 要点：应用背景写的是功率电子 Al/Cu 接头。600 rpm（红外测表面峰温约 580 °C）时剪切强度 73.17 MPa，扩散区 1.77 μm；700 rpm（约 620 °C）时降至 54.37 MPa，扩散区 2.40 μm。没有热阻或密封性测试。
- URL：https://doi.org/10.3390/ma0004737595

### 4. 增材制造 gyroid 换热器的制造公差（相关性：弱，纯数值，非冷板）
- 标题：Wall Thickness and Mid-Surface Deviations in Gyroid Heat Exchangers: A Numerical Study of Manufacturing Tolerances
- 作者：Yoshiya Matsukawa
- 单位原串：Department of Chemical Engineering, Graduate School of Engineering, Tohoku University, Sendai, Japan
- DOI / created：10.3390/jmmp0004751855 / 2026-12-24
- 期刊：J. Manuf. Mater. Process.
- 要点：527 个三维层流 CHT 算例。中面整体偏移 +80 μm 使两股流压降变化 −16.7% 和 +28.4%（孔隙率不变）。ℓc = 1.5 mm、σn = 100 μm 时，可能穿壁比例在 (2,5,1) 芯体为 35.4%，(1,1,1) 为 24.6%。
- URL：https://doi.org/10.3390/jmmp0004751855
- 可迁移点：增材冷板的壁厚与翘曲检验（CT）。

### 查过但不建议收
- T2 铜 / 304 不锈钢扩散焊预印本（10.21203/rs.3.rs-11818702/v1，12-21）：880 °C 时平均剪切强度 44.61 MPa，摘要未提任何散热应用。
- 铜、3D 打印与烧结多孔介质强化换热综述（10.1016/j.icheatmasstransfer.2026.113417，12-21）：摘要未获取。
- 超薄歧管微针肋流动沸腾（10.1016/j.icheatmasstransfer.2026.113476，12-24，四川大学等）：标题看是传热实验而非工艺，摘要未获取。可交给相应角度。
- 微通道冷板 ML 关联式预印本（10.21203/rs.3.rs-11985174/v1，12-23）：非工艺类，可交给建模角度。
- Eplus3D / Toptra 的 AI 服务器液冷件 5 万件订单：搜索摘要显示报道日期为 12-01，在窗口外，原文未核。

### 覆盖局限
- Crossref 按 created 批量拉取了 10.1016 / 1109 / 1115 / 1007 / 3390 / 1002 等主要前缀后本地过滤。
- Elsevier 多数记录在 Crossref 和 OpenAlex 都没有摘要，实际只按标题筛过，工艺细节藏在摘要或正文里的文章可能漏检。
- `www.3dincites.com` 和 `3dprintingindustry.com` 被本会话网络设置拦截，未能读原文。3dincites 那篇冷板制造综述在搜索摘要中标为 12-02，看起来也在窗口外。
- 厂商稿方面，WebSearch 与 PRNewswire 站内搜 "cold plate" 未见窗口内的钎焊、skived 或 FSW 新稿。

# Scout B 回传（冷板制造工艺，第 18 期，窗 2026-12-13~12-19）

总述：检出 2 篇强相关制造工艺论文，均为 J. Phys.: Conf. Ser. vol. 3364 会议论文（一篇 FSW 封盖压铸冷板、一篇内嵌热管冷板钎焊）。**同行评审的钎焊 / skived / FSW 期刊论文本期没检到。**
去重：已读 reported-index.md 全文并 grep excluded-numbers.md，下列 DOI 均未命中。
环境：Crossref 全量拉取多次 429，改低速 curl。10.1115 前缀已全量拉完。10.1109/10.1016/10.1007/10.3390 用 query.bibliographic + created 窗做关键词扫描（17 条查询），**漏检可能存在**。

## 候选 1 · 压铸壳体 + 搅拌摩擦焊盖板的复杂流道液冷冷板成形工艺
- Research on the forming process of a die-casting cold plate
- DOI 10.1088/1742-6596/3364/1/012025
- created 2026-12-15（OpenAlex）；Crossref 窗口检索返回 2026-12-14，相差一天，均在窗内。
- 类型：J. Phys.: Conf. Ser. 会议论文，diamond OA。
- 作者 + raw_affiliation_strings：Hongtao Xu（通讯）、Lili Li、Wei Chen、Tao Wang —— 四人单位原串均为 `Nanjing Research Institute of Electronics Technology`。
- 摘要（OpenAlex 原文要点）：电子设备日趋复杂、液冷冷板结构亦然，传统机加工在效率与成本上难以满足；针对一种复杂流道液冷冷板提出**压铸壳体 + 搅拌摩擦焊盖板**的成形路线；压铸环节通过结构优化与模流仿真改善可铸性，并用熔体除气、真空压铸、时效处理控制铸件内部质量；焊接环节先做焊接试验、再结合热输入理论验证定工艺参数；变形控制用分区随形支撑加液压伺服反变形夹具。
- 覆盖面依据（摘要字面）："the structure of liquid cooling cold plates has become more and more complicated"；"a forming process route combining a die-cast housing with a friction stir welded cover plate"。
- 关键量化数字（摘要）：压铸毛坯平面度 ≤ 0.4 mm、致密度 > 97%；焊后平面度 ≤ 0.4 mm；焊缝无裂纹、孔洞缺陷 ≤ 0.2 mm；成品在 2.5 MPa 水压下保压 15 min 无泄漏无变形；通过振动、冲击、高低温储存试验。
- 去重：新增。**FSW 是长期缺口**，这是 FSW 用于冷板的直接论文，但属会议论文而非期刊。
- 提示：IOP 域不可达，全文未核，只核了 OpenAlex 摘要。**摘要没写冷板的热性能数据，也没有对比基线。**

## 候选 2 · 内嵌热管冷板的低温回流钎焊工艺与焊后热性能测试系统
- Design of embedded heat pipe cold plate brazing process and post-welding thermal performance test system
- DOI 10.1088/1742-6596/3364/1/012019
- created 2026-12-15（OpenAlex）；Crossref 返回 2026-12-14。
- 类型：J. Phys.: Conf. Ser. 会议论文，diamond OA。
- 作者 + raw_affiliation_strings：Lianlong Li（通讯）、Jie Zhou、Huamin Yu —— 三人单位原串均为 `Nanjing Research Institute of Electronics Technology`。
- 摘要（OpenAlex 原文要点）：面向大功率雷达电子器件热管理需求；设计内嵌热管冷板结构，开发基于**丝网印刷预置焊膏的低温回流钎焊**工艺；搭建集成热测试平台（夹具、模拟热源、多通道测温、循环冷却单元）定量评价焊后散热性能；对 16 个冷板样品做对比实验并与有限元仿真对照，测量与仿真吻合良好、重复性好。
- 覆盖面依据（摘要字面）："an embedded heat pipe cold plate structure"；"low-temperature reflow brazing technology based on screen-printing pre-deposited solder paste"；"Comparative experiments on 16 cold plate samples"。
- 关键量化数字：**摘要只有 16 个样品，没有热阻或温度数值。**
- 去重：新增。**钎焊是长期缺口**，这是钎焊冷板的直接论文，但属会议论文。
- 提示：全文未核（IOP 不可达）。两篇同卷同单位，可合并成一条「南京电子技术研究所冷板工艺」来写。

## 边缘候选
**3. 硅基均热板，渐变分级吸液芯**
- Silicon vapor chamber with graded hierarchical wicks for thermal management of high-power electronics
- DOI 10.1038/s44172-026-00845-8，Communications Engineering，created 2026-12-14（OpenAlex），gold OA。
- 作者 + 单位原串：Shangyang Shi — `School of Integrated Circuits, Peking University, Beijing, China`；Jianyu Du — 同上；Wei Wang — `Beijing Advanced Innovation Center for Integrated Circuits, Beijing, China`；`National Key Laboratory of Advanced Micro and Nano Manufacture Technology, Beijing, China`；`School of Integrated Circuits, Peking University, Beijing, China`；Chi Zhang（通讯）— 单位串与 Wei Wang 相同。
- 覆盖面依据（摘要字面）："chip-level silicon VC"；"thermal management of high-power electronics"。
- 关键数字（摘要）：总厚 1 mm；加热面积 4 mm²；最佳配置为 20 μL 充液 + 3 μm 厚 CIO 吸液芯；该配置下 **CHF 672 W/cm²、热阻 1.57 K/W**；摘要称该 CHF 超过所对比的已报硅均热板最高热流的 2 倍。
- 性质：前沿散热 / 微加工，**不是冷板工艺**，工艺角度弱。去重：新增。

**4. 生成式设计的直触芯片冷板微通道**
- Generative Design for Direct-to-Chip Liquid Cooling for Data Centers；DOI 10.21872/annual2026_17161，IISE Annual Conference & Expo。
- OpenAlex created **2026-04-15**、pub_date 2026-12-15 → **按 created 规则不在窗内，建议不收。**
- 作者 Zheng Liu（通讯），raw_affil 为空。数字：相比传统设计温度降低 >10%、流阻降低 25%。

## 已检但不收
- **10.1016/j.matdes.2026.117827** LPBF 制 Sn-Al 针肋热沉并集成在硅片上（AlSi10Mg 微针肋 + 400 μm 厚 SnAg3 TIM）：OpenAlex created **2026-04-25**，pub_date 2026-12-01 → **不在窗内**。作者来自 Politecnico di Milano（通讯 Riccardo Casati）、Twente、SUNY Binghamton、ESA。
- 10.1080/10426914.2026.2777819 WC-Co 与钢的真空钎焊：通用钎焊，不涉冷板或电子散热，不收。
- 10.1109/iemt71060.2026.11822379 NXP 老化测试的 TCS 热沉压缩机构（IEMT）：机械结构/良率问题，不是冷板工艺，不收。
- 其余命中：10.1016/j.ceramint.2026.156062 等陶瓷钎焊、各类汽车/通用 FSW、通用 LPBF 与 AM 书籍章节、通用扩散焊，摘要均不涉冷板或电子散热，不收。
- 10.1109/hpcc71871.2026.00208（GeoLGC-Net 微通道冷板 TO 代理模型）与 10.1016/j.ijheatmasstransfer.2026.129999 属仿真/设计，归其他角度。

## InterPACK 2026 专项复查
- 按 created 2026-12-13~12-19 拉取 `10.1115` 前缀共 **379 条**，全部为 `ipc2026-*`（International Pipeline Conference）。
- **DOI 含 `ipack2026` 的：0 条**，已连续第 7 期零命中。未发现任何 `10.1115/ipack*` 条目。

## 其他未检出项
- skived 翅片：专项 query 无窗内命中（库中只有第 15 期已报的 MegaCool 与 SmartFins）。
- ECAM、微铣削、扩散焊（冷板相关）：无窗内新增。
- ITherm / ECTC / SEMI-THERM 本窗内无入库条目。
- IEMT 2026（10.1109/iemt71060.2026.*）窗内有入库，目前所见均不是冷板工艺。

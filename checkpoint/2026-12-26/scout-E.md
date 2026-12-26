# Scout E（产业动态）· 窗口 2026-12-20 ~ 12-26

结论：本窗口（圣诞周）**未检出任何经原文核实的冷板 / 液冷产业新闻**。仅有一条重要并购（Trane × BAC），但只拿到检索页信息，须复核后才能用。

已扫：PRN 关键词检索及 12-19~12-25 按日发布列表（命中标题中无液冷 / 冷板实质新闻）、CoolIT 官网新闻列表与 wp-json（12-18 之后无新帖）、NVIDIA 博客 RSS（窗口内无条目）、WebSearch 多组。
未能扫到：Vertiv 官网返回 403；Trane、Supermicro、LG、Delta、Boyd、ZutaCore、LiquidStack、JetCool、Accelsius 等官网或 IR，以及 SEC、Morningstar、ACHR News、Yahoo 等被本会话代理拒绝（网络设置不允许该主机）。若要一手核实 Trane 稿，需在会话网络设置中放行 `www.sec.gov`。

## A 组（事实条）

### A1 · Trane Technologies 拟收购 Baltimore Aircoil（BAC）——【仅检索页，未核原文】
- **日期**：Business Wire 稿编号指向 2026-12-20；媒体报道与电话会为 12-21。需复核定稿日期。
- **来源媒体**：Business Wire（公司稿），另有 SEC 8-K。
- **一手 URL**（两个本环境都没打开，businesswire 按任务说明与上期实测为 403）：
  - https://www.sec.gov/Archives/edgar/data/0001466258/000162828026080525/tttoacquirebacpressrelease.htm
  - https://www.businesswire.com/news/home/20261220830146/en/Trane-Technologies-to-Acquire-Baltimore-Aircoil-Company-Expanding-Leadership-in-Comprehensive-Thermal-Management-Solutions-for-Commercial-Industrial-and-Data-Center-Markets
- **检索页所述事实**：签署最终协议，卖方 Amsted Industries；预计 2027 年 Q2 末交割，须监管批准。
- **检索页所述公司口径数字**：交易价 67.5 亿美元，扣税收利益后净价 62.3 亿美元；为 FY2027 预计调整后 EBITDA 的 16.3 倍；BAC FY2026 收入中数据中心占 61%；FY2027 预计收入约 18 亿美元（数据中心约 60%）；公司估计相关数据中心可及市场到 2031 年约 70 亿美元。
- **对行业的信号**：暖通厂商向数据中心散热的**排热端**（冷却塔、干式 / 绝热 / 混合冷却器）整合。与冷板相关性弱到中。不要写成液冷或冷板并购。
- **去重**：新增（已报索引里没有 BAC；Trane 仅有 LiquidStack 相关旧链接）。
- 转述页：https://marketbeat.com/instant-alerts/event-trane-technologies-bets-675-billion-on-data-center-cooling-with-baltimore-aircoil-deal-2026-12-21/?amp=

### 边缘项（不建议入正文）
- **Delta 在孟买 DC SPACE 2026 展示 / 发布 GoCool 3MW 液-液 CDU**。仅检索页，日期约 12-22/23，未核。检索页显示该产品 2026-03 已宣布出货，不是新品。https://digitalterminal.in/tech-companies/delta-unveils-ai-data-center-power-and-cooling-solutions-at-dc-space-2026-summit
- **Micron 9650 冷板版 SSD**（Electronic Design 报道）。检索页日期不一致、未核，且产品 2025 年起已发布，不算窗口内新增。https://www.electronicdesign.com/technologies/embedded/video/55427012/electronic-design-micron-brings-data-center-liquid-cooling-to-cold-plate-ssd

窗口外、未收：ZutaCore C 轮扩至 1.25 亿美元（12-09）、Daikin CDU（12-16）、Colovore 至多 6 亿美元投资（12-17）、Anax × GRC 浸没合作（12-16）。

## B 组（分析师数字）
本窗口未检出新发布。检索中出现的 TrendForce（08-17）、Dell'Oro（12-08）等均在窗口外。

## 挂账状态
1. **CoolIT 新一代 CDU 规格**：未见新的揭晓稿。官网新闻列表第 1 页最新仍是 12-17 扩招稿。
   - **12-02 博文本期已用 curl 取到正文**（窗口外，可用于销账）：https://www.coolitsystems.com/resources/news/end-to-end-cooling-solutions-for-ai-data-centers/
   - 原文写明：CHx 3000 为 3 MW、3°C approach temperature difference；3D TRASAR 监测指标点名了 pH、电导率、浊度、乙二醇浓度（及系统运行工况）；Alfa Laval 为下一代 CHx 3000 提供换热器与流量部件专长（原话 "brings its heat exchanger and flow components expertise"）。
   - 影响：`drafts/excluded-numbers.md` 第 527 行附近原记"仅 DCD 转述"的三项中，Alfa Laval 合作已有一手支撑；七项参数只坐实上述四项指标，未见"七项"这一说法；"Q1 2027 发货"我未在该页确认到。
2. **LITEON × DCX 交割**：本期未检出新公告。PRN 仍只见 09-03 与 10-14 两稿。
3. **Koç Holding × Güntner 交割**：本期未检出后续。检索结果均为 12 月初签约消息（预计 2027 上半年完成，须反垄断等批准）。

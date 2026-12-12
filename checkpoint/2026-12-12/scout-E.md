# scout-E 回传（产业动态）第 17 期 · 窗 2026-12-06~12-12

总体：**窗内一手事实条很薄**，只有 2 条弱事实条，加 1 条已核实的分析师条。
已对照 reported-index 第四节逐条比对，下列条目均不在已报 URL 内。
已剔除：Schneider-Veolia（12-01）、ZutaCore-Munters（SC26，约 11 月中旬）、nVent SC26（11-16）、
Vertiv-Solenis/Dow 生态（10-27）—— 窗外或 SC26 旧闻。
**抓取限制**：本会话代理拦截了 prnewswire.com、globenewswire.com、finance.yahoo.com、
datacenterfrontier.com、refindustry.com，故下列 PR 稿只有检索摘要、无原文。
Dell'Oro 经 delloro.com 与 prnewswire 的 fetch_source 取到原文。

## 一、事实条
**F1 · Cooler Master 与 Aleria 达成 CDU 战略合作（GITEX GLOBAL，迪拜）**
- Cooler Master（散热厂商）与 Aleria（自称全栈主权 AI 基础设施提供商）宣布围绕数据中心关键冷却
  基础设施的战略合作。Cooler Master 的 2.5 MW 液-液 in-row CDU 将用于 Aleria 的 AI/HPC 设施，
  并在 Aleria 的 Sovereign AI Experience Zone 展出（展期 12-08~12-11）。
- 日期：2026-12-10（据检索摘要，PR 稿原 dateline 待核）。来源媒体：tbreak.com 转述；
  Cooler Master 官网 newsroom 有对应稿。
- URL：https://tbreak.com/cooler-master-aleria-ai-cooling-deal/ ；
  https://www.coolermaster.com/en-global/newsroom/cooler-master-advances-global-ai-cooling-infrastructure.html
  （该官网稿标题为 Advances Global AI Cooling Infrastructure，是否即本合作稿未核）；
  https://businessnewsthisweek.com/business/cooler-master-aleria-partner-on-data-center-cooling/
- 厂商宣称：2.5 MW、990 GPM、approach 4–5 °C、双系统设计、最多 32 台联动集中管理
  （均为 tbreak 转述的厂商规格）。
- 已证实事实：合作已宣布，设备在展会展出。未披露合同金额、部署站点、交付时间表。
- 信号：CDU 厂商借「主权 AI」项目拿战略合作，规格对标 MW 级 in-row CDU。
- 核验状态：**仅检索页（未核，需 verifier 复核）**。

**F2 · Carrier 获 Frost & Sullivan「2026 亚太数据中心冷却年度企业」**（弱，奖项稿）
- Carrier 宣布获 Frost & Sullivan 评选的 2026 Asia Pacific Data Centre Cooling Company of the Year，
  颁奖典礼 11-18（据日文版稿）。稿中点名 QuantumLeap 套件，称其整合风冷与液冷、智能控制、
  数字化管理、预测分析与全生命周期服务（chip to chiller）。
- 日期：2026-12-10（PR Newswire APAC / Carrier 官网；中文版 12-11）。
- URL：https://www.carrier.com/us/en/news/corporate/2026/carrier-named-asia-pacific-data-cooling-centre-of-year-frost-sullivan/ ；
  https://prnewswire.com/apac/news-releases/carrier-named-2026-asia-pacific-data-centre-cooling-company-of-the-year-by-frost--sullivan-302962438.html
- 厂商宣称：全部内容为 Carrier 自述的奖项与产品定位，无独立第三方页面。
- 已证实事实：仅「Carrier 发布了获奖稿」。建议最多一句话提及，或不收。
- 核验状态：**仅检索页（未核）**。

## 二、分析师条（只进「前瞻分析」节）
**A1 · Dell'Oro Group · 数据中心液冷市场预测**
- 机构：Dell'Oro Group（Alex Cordovil，Research Director）。日期：2026-12-08
  （PR Newswire 稿与 delloro.com 双源核）。
- 数字（均为 Dell'Oro 预测）：2030 年制造商收入接近 300 亿美元，2025–2030 CAGR 超过 30%；
  2026 年收入将超过 120 亿美元。口径：**manufacturer revenue**，覆盖 CDU、冷板、管路阀门等
  fluid conveyance。稿称这是对市场的 comprehensive resizing，覆盖更多厂商与价值链环节，
  因此与旧口径不可直接比。
- 稿中其他判断（需分清预测与现状陈述）：单相 DLC 到 2030 年仍占液冷新增容量绝大多数；
  稿称冷板是限制部件，多向微通道、新制造工艺、硅冷板、微流控在拓展余量，冷板将分高产量档与
  高端性能档；旗舰 CDU 自 2024 年约 1 MW 增至单台 8 MW 及以上，approach 温度标准 4 °C、
  正向 2–3 °C 发展（对标 Google OCP Deschutes）；两相在 GPU 突破 5,000–6,000 W 之前
  （不早于 2029–2030）将线性增长，目前无超过数十 MW 的两相项目交付；
  稿称 Eaton、Ecolab、Trane 分别收购了 Boyd Thermal、CoolIT、LiquidStack，约 100 家厂商竞争 CDU；
  稿称液冷成为「默认规格」，通用云负载自 2027 年起开始采用。
- 去重：新增。已报的是另一篇 Dell'Oro「approach $7 billion by 2029」，URL 不同、口径与数字不同，
  写作时需注明是更新后的口径。
- URL：https://www.prnewswire.com/news-releases/data-center-liquid-cooling-market-to-approach-30-billion-by-2030-as-ai-infrastructure-scales-according-to-delloro-group-302958341.html ；
  https://www.delloro.com/newsroom/data-center-liquid-cooling-market-forecast-2030/
- 核验状态：已用 fetch_source 取原文核。

**A2 · Research and Markets · 数据中心冷却市场**（弱，报告推广稿）
- 经 GlobeNewswire 发布，2026-12-09（据 URL 日期与检索摘要）。数字：2026 年 197.8 亿美元、
  2032 年 388.3 亿美元（标题所述）。口径：整体数据中心冷却（不限液冷）。
- URL：https://globenewswire.com/news-release/2026/12/09/3418639/28124/en/data-center-cooling-market-forecast-to-grow-from-19-78-billion-2026-to-38-83-billion-by-2032-profiling-schneider-electric-vertiv-johnson-controls-stulz-rittal-38-other-key-players.html
- 核验状态：**仅检索页（未核；GlobeNewswire 被代理拦截）**。建议不收。

## 三、本期未检出
- 已用 WebSearch 扫过 NVIDIA、CoolIT-Ecolab、Vertiv、nVent、Boyd/Eaton、Motivair、Accelsius/JCI、
  ZutaCore/Carrier、LiquidStack/Trane、Chilldyne/Daikin、Supermicro、Delta、Modine、Munters 等，
  **窗内未检出可确认的新闻稿**；检索返回均为 12-06 前或 SC26/OCP 旧稿，已剔除。
- TrendForce 的 53%/60% 渗透率数字出自 2026-08，属旧闻，不收。
- Fabric8Labs-TDK、LG、Midea、JetCool 无窗内新稿。
- 覆盖缺口：搜索引擎对「本周」时间过滤弱，DCD 标签页索引滞后（最新约 11 月初）；
  datacenterfrontier.com 与 prnewswire/globenewswire 的直接抓取被拦。

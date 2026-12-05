# 角度 E · 产业动态（scout 回传原样）

扫描方法：直接解析 PRN 搜索页（pagesize=100），15 个指定关键词 + 约 30 个公司名与补充词，部分翻 p2/p3；
按稿件 ID > 302945426 筛新，窗口内约 60 条 ID 更大的稿，其中与液冷/散热沾边仅 6 条，其余为市场报告、电力、储能或无关稿。
公司名搜索（CoolIT、nVent、LiquidStack、Accelsius、JetCool、Motivair、Boyd、ZutaCore、Asetek、Delta、LITEON、Modine、Trane、Daikin、
Cooler Master、Wiwynn、Quanta、Foxconn、Fabric8Labs、Chilldyne、Schneider、JCI、Carrier、Eaton）在 ID > 302945426 范围内**零命中**。
→ 这只代表 PRN 上没有；BusinessWire / GlobeNewswire 代理不可达，无法覆盖。
WebSearch 补充 2 条 query 只回 9~11 月旧内容，无 12 月新稿，**不作「窗口内无」依据**。所有候选已 curl 直读 PRN 全文。
已按禁令处理：未引用 Midea/LG/DCX 的 CDU 2.6 MW（Midea Big 5 稿 11-26 含该数字，已弃用）。

### 候选 1 · Midea 受邀 NVIDIA GTC 华盛顿：一体化集装箱式干冷器 + CDU
- 日期 2026-12-02（dateline WASHINGTON, Dec. 2, 2026）；PRN 一手稿
- 标题：Midea Invited to NVIDIA GTC 2026, Empowering AI Factories with Innovative Containerized Architecture
- 厂商宣称：NVIDIA MGX 生态参与企业，受邀参加 11-30 开幕的 GTC 华盛顿；展示一体式「干冷器+CDU」集装箱方案（工厂预装预调试，现场吊装接水电通信）；
  称在顺德投资超 RMB 10 亿建液冷基地、计划 12 条专用产线；称方案已在东南亚与美国批量交付；称持 AHRI、CE、UL 认证，16 个全球制造基地。
- 稿中转述（二手，非 NVIDIA 一手稿）：NVIDIA DSX POD 于 10 月 GTC Berlin 发布，会上称仍在方案开发中，预计 2027 年 1 月落地，可能纳入 DSX SimReady。
- 与冷板相关性：弱（设施侧 CDU/干冷器，不涉冷板本体）
- 来源：https://www.prnewswire.com/news-releases/midea-invited-to-nvidia-gtc-2026-empowering-ai-factories-with-innovative-containerized-architecture-302955419.html

### 候选 2 · Midea SC26 北美首秀：磁悬浮 CDU + 干冷器模块化预制方案
- 日期 2026-11-20（**窗外**，上期是否漏报请调用方核）；PRN 一手稿
- 标题：Certainty for Every Token: Midea Debuts at SC26 with Modular Prefabricated Cooling Solutions to Accelerate AI Compute Deployment
- 厂商宣称：SC26 为 11-17~19 芝加哥；称缩短交付时间 20%、较传统水冷机组减少占地约 70%；称供液温度 20~45 °C、全年 8,760 小时稳定；
  称已在东南亚某大型云厂商项目批量部署；称与一家美国头部客户共同开发干冷器集装箱方案。
- 与冷板相关性：弱
- 来源：https://www.prnewswire.com/news-releases/certainty-for-every-token-midea-debuts-at-sc26-with-modular-prefabricated-cooling-solutions-to-accelerate-ai-compute-deployment-302946893.html

### 候选 3 · Supermicro DCBBS 高产量交付
- 日期 2026-11-30；Super Micro Computer, Inc.（San Jose；Charles Liang 引语）
- 标题：Supermicro's DCBBS Architecture Unifies Data Center Infrastructure and Operations with AI-Driven Software and Service Solutions
- 内容：宣布扩展版 DCBBS 组合「高产量生产与交付」，整合计算、存储、网络、电源与液冷的预验证模块；稿称「已与数十家客户部署两年」（厂商宣称）。
  scout 只读稿件前部，液冷具体规格（如 DLC-2 容量）未取到。
- 与冷板相关性：弱
- 来源：https://www.prnewswire.com/news-releases/supermicros-dcbbs-architecture-unifies-data-center-infrastructure-and-operations-with-ai-driven-software-and-service-solutions-302953388.html

### 候选 4 · MES 面向数据中心电力/冷却 OEM 的一站式采购
- 日期 2026-12-03；MES, Inc.（Columbus, Ohio；CEO Hiten Shah 引语）
- 标题：MES Offers Single-Contract Global Sourcing With U.S. Inventory Management for Data Center Power and Cooling OEMs
- 内容：覆盖 8 个国家的生产；称供应「冷板、歧管、机架硬件、CDU 相关件」等铸/锻/挤/机加零件，在 Columbus, Ohio 设缓冲库存。无冷板规格或产能数字。
- 稿中引用分析师数字（不入事实条）：TrendForce「九大云厂商 2026 年合计资本开支约 8300 亿美元」、JLL「全球数据中心容量 103 GW → 2030 年约 200 GW」。
- 与冷板相关性：中（明确提到冷板、歧管等部件供应链）
- 来源：https://www.prnewswire.com/news-releases/mes-offers-single-contract-global-sourcing-with-us-inventory-management-for-data-center-power-and-cooling-oems-302955440.html

### 候选 5 · Vertiv 十周年：展望 800 VDC 与 350~400 kW 机架
- 日期 2026-12-01；Vertiv Holdings Co（Columbus, Ohio；CEO Giordano Albertazzi 引语）
- 标题：Vertiv Marks 10 Years, Builds for the Next Era of AI Infrastructure
- 内容：2026 全年净销售额中值指引约 146.5 亿美元（引自已发布财报指引，非新数）；员工约 40,000、服务 130+ 国家；
  正在开发覆盖「电网接入到计算托盘」的 800 VDC 架构，面向约 350~400 kW 及以上 AI 机架密度（**前瞻**，无产品名、无日期）。
- 与冷板相关性：弱（纪念稿，液冷一笔带过，无新品）
- 来源：https://www.prnewswire.com/news-releases/vertiv-marks-10-years-builds-for-the-next-era-of-ai-infrastructure-302954003.html

### 候选 6 · Phaidra 扩展 NVIDIA DSX 支持
- 日期 2026-12-01；Phaidra（WASHINGTON；CEO Jim Gao 引语）
- 标题：Phaidra Expands Support Across the NVIDIA DSX AI Factory Platform to Enable End-to-End AI Factory Optimization
- 内容：无硬数字；称其 AI 代理围绕 GPU 实时负载协调电力与冷却，称已部署于「领先托管与 neocloud 运营商」，均为宣称。
- 与冷板相关性：弱（控制软件层）
- 来源：https://www.prnewswire.com/news-releases/phaidra-expands-support-across-the-nvidia-dsx-ai-factory-platform-to-enable-end-to-end-ai-factory-optimization-302952961.html

### 次要（scout 建议不收）
- IT Availability LLC「仅浸没式」数据中心概念（2026-11-23）：概念渲染，稿中明确「不是运营设施」，规格未定，无数字 →（上期已记档排除）
- Compal SGX30-2（11-30）：**风冷** 10U HGX B300，与液冷无关。
- 5C（11-20）NVIDIA 数据中心合作伙伴博客：只泛谈液冷规划，无数字。
- Fluidstack Blackbird 400 MW（11-24）：冷却只是「承载电力、冷却与布线的顶置结构」，无液冷规格（上期已记档）。

## 分析师 / 市场数字（只入「前瞻分析」节）
1. **Fortune Business Insights（PRN，2026-12-02）**：全球数据中心冷却市场 2025 年 188 亿美元、2026 年 210 亿美元、
   2034 年 544 亿美元，CAGR 12.6%；2025 年北美份额 38.72%。已 curl 核。
   口径注意：**涵盖全部数据中心冷却，不限液冷**。
   来源：https://www.prnewswire.com/news-releases/data-center-cooling-market-size-to-reach-usd-54-4-billion-by-2034--growing-at-12-6-cagr-driven-by-ai-infrastructure-expansion-and-rising-demand-for-energy-efficient-cooling--fortune-business-insights-302955255.html
2. TrendForce 8300 亿美元资本开支、JLL 103→200 GW：**均经 MES 稿转述，非一手** → 按 rules 第 4 条不引用。
3. Frost & Sullivan（约 11-23，ID 302946840）全球 HVAC 设备市场 2031 年 3836 亿美元：属建筑 HVAC，**不在覆盖面内**。
4. 另有 Wissen Research、Maximize Market Research、MarketsandMarkets 的无关品类市场稿，与散热无关。

## scout 结论
本期 PRN 上**无**窗口内的实质性硬件新品、并购、产能扩张或认证稿；CoolIT、nVent、Vertiv 新品、LiquidStack、Accelsius、Schneider 等均未检出。
最有信息量的是 Midea 两条稿，但均为厂商宣称。BusinessWire / GlobeNewswire 因代理不可达无法覆盖。

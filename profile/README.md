<div align="center">

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/logo-horizontal-white.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/logo-horizontal-black.png">
  <img alt="开盘见 · KaiPanJian" src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/logo-horizontal-black.png" width="280">
</picture>

<br/>
<br/>

**A 股订单流足迹引擎 · 量化策略回测 · 威科夫与筹码可视化开源社区**

*Open-source China A-share quant tools: Order Flow Footprint & Split Volume Profile Web engine, TradingView Pine Script v6 browser backtesting engine, and zero-lookahead Wyckoff & CYQ Chip Distribution engine by KaiPanJian (开盘见).*

<br/>

[![官网](https://img.shields.io/badge/%E5%AE%98%E7%BD%91-kaipanjian.cn-111827?style=for-the-badge&logo=googlechrome&logoColor=white)](https://kaipanjian.cn)
[![功能总览](https://img.shields.io/badge/%E5%8A%9F%E8%83%BD%E6%80%BB%E8%A7%88-Features-2563EB?style=for-the-badge)](https://kaipanjian.cn/features)
[![客户端下载](https://img.shields.io/badge/%E5%AE%A2%E6%88%B7%E7%AB%AF%E4%B8%8B%E8%BD%BD-Download-059669?style=for-the-badge)](https://kaipanjian.cn/download)
[![微信交流群](https://img.shields.io/badge/%E5%BE%AE%E4%BF%A1%E4%BA%A4%E6%B5%81%E7%BE%A4-%E5%BC%80%E7%9B%98%E8%A7%81%E9%87%8F%E5%8C%96-07C160?style=for-the-badge&logo=wechat&logoColor=white)](#交流群与赞助支持)
[![赞赏支持](https://img.shields.io/badge/%E8%B5%9E%E8%B5%8F%E6%94%AF%E6%8C%81-Sponsor-F59E0B?style=for-the-badge)](#交流群与赞助支持)

</div>

---

## 关于开盘见 · About KaiPanJian

**开盘见（KaiPanJian）** 是一个面向 A 股实战与量化研究的**多端协同看盘工作台**，把指数、主线热力、市场情绪、连板梯队、席位雷达、订单流足迹、策略实验室、AI 模拟账本、分时回放舱与 K 线实战营收敛到同一条「盘前 — 盘中 — 盘后」工作流中。

在这里，我们把工程实践中沉淀下来的**纯前端量化引擎、零未来函数结构分析与微观可视化工具**以真开源方式回馈社区——零黑盒、零依赖、开箱即用。

---

## 开源矩阵 · Open-Source Projects

| 项目 | 定位 | 核心亮点 | 状态 |
| --- | --- | --- | --- |
| **[`a-share-intraday-t0-m2`](https://github.com/kaipanjian/a-share-intraday-t0-m2)** | A 股 1 分钟双引擎日内做 T（T+0）模型 | M2 v7 三层 GBDT 主信号 + Classic Rule V2 纯规则融合、严格因果零未来函数、TS & Python 28/28 黄金对齐 · **[在线回放终端 ↗](https://kaipanjian.github.io/a-share-intraday-t0-m2/)** | ✅ 已开源 |
| **[`orderflow-a-share-js`](https://github.com/kaipanjian/orderflow-a-share-js)** | A 股订单流足迹图 & 筹码可视化引擎 | 纯 JS 零依赖 HTML5 Canvas 三档缩放足迹图、分时 3 秒大单球、20 日除权前复权筹码聚合与收盘五档复盘 · **[在线演练场 ↗](https://kaipanjian.github.io/orderflow-a-share-js/)** | ✅ 已开源 |
| **[`wyckoff-chip-js`](https://github.com/kaipanjian/wyckoff-chip-js)** | 无未来函数威科夫 + 筹码分布引擎 | 严格确认当根追加事件（零未来函数）、4 只真实 A 股前复权演示、150 档 CYQ 筹码峰 · **[在线演练场 ↗](https://kaipanjian.github.io/wyckoff-chip-js/)** | ✅ 已开源 |
| **[`pine-script-js`](https://github.com/kaipanjian/pine-script-js)** | 免费开源 Pine Script v6 回测引擎 | 纯 JS 零依赖浏览器免登录运行、K 线买卖点渲染与 AI 写策略提示词 · **[在线演练场 ↗](https://kaipanjian.github.io/pine-script-js/)** | ✅ 已开源 |
| **`kline-blind-trainer`** | A 股 K 线双盲实战训练器 | 真实 A 股 T+1 / 涨跌停 / 分精度手续费撮合、分仓推演与净值复盘 | 规划中 |

---

## 实景功能演示 · Live Showcase

<div align="center">

| 🔥 [`orderflow-a-share-js` A 股订单流 Web 演练场（真实 5 日 3 秒逐笔 ↗）](https://kaipanjian.github.io/orderflow-a-share-js/) |
| :---: |
| <a href="https://kaipanjian.github.io/orderflow-a-share-js/"><img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/orderflow-playground-demo.png" alt="orderflow-a-share-js A股订单流足迹演练场" width="800" /></a> |
| 纯浏览器 HTML5 Canvas 三档无级缩放（宏观气泡 → 中观剖面 → 微观 Bid\|Ask 足迹）· 20 日除权前复权筹码聚合 · 收盘五档复盘 |

<br/>

| 🌐 [开盘见 · 看盘工作台（点击体验 ↗）](https://kaipanjian.cn) | 🔥 [开盘见 · 主线雷达热力（点击体验 ↗）](https://kaipanjian.cn) |
| :---: | :---: |
| <a href="https://kaipanjian.cn"><img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/kaipanjian-dashboard.png" alt="开盘见看盘工作台实景" width="460" /></a> | <a href="https://kaipanjian.cn"><img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/kaipanjian-heatmap.png" alt="开盘见主线雷达实景" width="460" /></a> |
| 情绪温度、AI 每日盘评、核心指数与资金生态一屏总览 | 465 条主线强弱排序、5 日走势与核心共振龙头股下钻 |

<br/>

| ⚡ [`pine-script-js` 浏览器在线回测演练场（免登录直接试玩 ↗）](https://kaipanjian.github.io/pine-script-js/) | 📊 [`wyckoff-chip-js` 无未来函数威科夫 + 150 档筹码演练场（点击试玩 ↗）](https://kaipanjian.github.io/wyckoff-chip-js/) |
| :---: | :---: |
| <a href="https://kaipanjian.github.io/pine-script-js/"><img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/pine-playground-demo.png" alt="pine-script-js 在线回测演练场" width="460" /></a> | <a href="https://kaipanjian.github.io/wyckoff-chip-js/"><img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/wyckoff-playground-demo.png" alt="wyckoff-chip-js 威科夫与筹码分布演练场" width="460" /></a> |
| 3ms 级纯浏览器 Pine v6 编译回测 · K 线买卖点与净值对比 | 4 只真实 A 股前复权走势 · 严格因果无未来函数 + 150 档筹码峰 |

</div>

---

## 交流群与赞助支持

欢迎加入 **开盘见量化交流群** 一起交流 A 股订单流微观结构、威科夫与筹码分析、Pine 策略回测与产品建议；如果我们的开源项目帮你省下了开发时间，也欢迎请作者喝杯咖啡 ☕，你的支持会直接加速更多底层引擎的开源发布！

<div align="center">

| 💬 微信交流群 · 开盘见量化交流群 | 💚 微信赞赏支持 | 💙 支付宝赞赏支持 |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/wechat-group.png" alt="开盘见量化交流群二维码" width="210" /> | <img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/sponsor-wechat.jpg" alt="微信赞赏支持" width="210" /> | <img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/sponsor-alipay.jpg" alt="支付宝赞赏支持" width="210" /> |
| 扫码进群交流技术与策略<br/><sub>若群码过期，请提 Issue 或访问 [kaipanjian.cn](https://kaipanjian.cn)</sub> | 微信扫码请作者喝杯咖啡 ☕<br/><sub>感谢支持开源社区持续维护</sub> | 支付宝扫码请作者喝杯咖啡 ☕<br/><sub>感谢支持开源社区持续维护</sub> |

</div>

---

## 如果你想直接使用完整版产品

开源仓库聚焦于**可独立复用的纯前端量化算法与可视化组件**（不包含实时全市场行情服务与盘中主线扫描）。  
如果你希望开箱即用完整的 A 股看盘、全市场 5,000+ 只实时/20 日订单流云端数据与复盘体验，欢迎直接访问 **[开盘见官网 (kaipanjian.cn)](https://kaipanjian.cn)**：

- **看盘工作台 & 主线热力**：大盘指数、主力资金、板块轮动、主线扩散与核心共振同屏对照
- **全市场 5,000+ 股实时订单流**：云端持续归档 20 日 3 秒逐笔、自动除权前复权筹码峰与实时五档盘口联动
- **市场情绪 & 连板梯队**：按交易日归档的盘中情绪综述、涨跌停生态与高度复盘
- **分时回放舱 & K 线实战营**：按分钟轴重放历史行情切换，10 万模拟资金练盘感

---

<div align="center">

<sub>本组织所有开源项目与工具仅用于量化工程技术交流与历史数据研究，不构成任何证券投资建议。</sub>

</div>

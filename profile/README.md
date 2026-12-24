<div align="center">

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/logo-horizontal-white.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/logo-horizontal-black.png">
  <img alt="开盘见 · KaiPanJian" src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/logo-horizontal-black.png" width="280">
</picture>

<br/>
<br/>

**A 股免费实时行情数据源 · 量化策略回测引擎 · 交易工具开源社区**

*Free China A-share stock market data API, TradingView Pine Script v6 backtesting engine, and open-source quant tools by KaiPanJian (开盘见).*

<br/>

[![官网](https://img.shields.io/badge/%E5%AE%98%E7%BD%91-kaipanjian.cn-111827?style=for-the-badge&logo=googlechrome&logoColor=white)](https://kaipanjian.cn)
[![功能总览](https://img.shields.io/badge/%E5%8A%9F%E8%83%BD%E6%80%BB%E8%A7%88-Features-2563EB?style=for-the-badge)](https://kaipanjian.cn/features)
[![客户端下载](https://img.shields.io/badge/%E5%AE%A2%E6%88%B7%E7%AB%AF%E4%B8%8B%E8%BD%BD-Download-059669?style=for-the-badge)](https://kaipanjian.cn/download)
[![微信交流群](https://img.shields.io/badge/%E5%BE%AE%E4%BF%A1%E4%BA%A4%E6%B5%81%E7%BE%A4-%E5%BC%80%E7%9B%98%E8%A7%81%E9%87%8F%E5%8C%96-07C160?style=for-the-badge&logo=wechat&logoColor=white)](#交流群与赞助支持)
[![赞赏支持](https://img.shields.io/badge/%E8%B5%9E%E8%B5%8F%E6%94%AF%E6%8C%81-Sponsor-F59E0B?style=for-the-badge)](#交流群与赞助支持)

</div>

---

## 关于开盘见 · About KaiPanJian

**开盘见（KaiPanJian）** 是一个面向 A 股实战与量化研究的**多端协同看盘工作台**，把指数、主线热力、市场情绪、连板梯队、席位雷达、策略实验室、AI 模拟账本、分时回放舱与 K 线实战营收敛到同一条「盘前 — 盘中 — 盘后」工作流中。

在这里，我们把工程实践中沉淀下来的**通用底层协议库、纯前端量化引擎与可视化工具**以真开源方式回馈社区——零黑盒、零阉割、开箱即用。

---

## 开源矩阵 · Open-Source Projects

| 项目 | 定位 | 核心亮点 | 状态 |
| --- | --- | --- | --- |
| **[`tdxproto`](https://github.com/kaipanjian/tdxproto)** | A 股免费实时行情数据源（纯 Rust） | 免 Token / 免注册直连 7709 行情，支持五档快照/K线/分时/逐笔/竞价/资金流/F10（Rust 版 `pytdx`/`mootdx`，零 `unsafe`） | ✅ 已开源 |
| **[`pine-script-js`](https://github.com/kaipanjian/pine-script-js)** | 免费开源 Pine Script v6 回测引擎 | 纯 JS 零依赖浏览器免登录运行、K 线买卖点渲染与 AI 写策略提示词 · **[在线演练场 ↗](https://kaipanjian.github.io/pine-script-js/)** | ✅ 已开源 |
| **[`wyckoff-chip-js`](https://github.com/kaipanjian/wyckoff-chip-js)** | 无未来函数威科夫 + 筹码分布引擎 | 严格确认当根追加事件（零未来函数）、Canvas 双主题叠加渲染、150 档 CYQ 筹码峰 · **[在线演练场 ↗](https://kaipanjian.github.io/wyckoff-chip-js/)** | ✅ 已开源 |
| **`kline-blind-trainer`** | A 股 K 线双盲实战训练器 | 真实 A 股 T+1 / 涨跌停 / 分精度手续费撮合、分仓推演与净值复盘 | 规划中 |

---

## 实景功能演示 · Live Showcase

<div align="center">

| 🌐 [开盘见 · 看盘工作台（点击体验 ↗）](https://kaipanjian.cn) | 🔥 [开盘见 · 主线雷达热力（点击体验 ↗）](https://kaipanjian.cn) |
| :---: | :---: |
| <a href="https://kaipanjian.cn"><img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/kaipanjian-dashboard.png" alt="开盘见看盘工作台实景" width="460" /></a> | <a href="https://kaipanjian.cn"><img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/kaipanjian-heatmap.png" alt="开盘见主线雷达实景" width="460" /></a> |
| 情绪温度、AI 每日盘评、核心指数与资金生态一屏总览 | 465 条主线强弱排序、5 日走势与核心共振龙头股下钻 |

<br/>

| ⚡ [`pine-script-js` 浏览器在线回测演练场（免登录直接试玩 ↗）](https://kaipanjian.github.io/pine-script-js/) | 🦀 [`tdxproto` 纯 Rust 7709 协议实盘演示（26 个命令 ↗）](https://github.com/kaipanjian/tdxproto) |
| :---: | :---: |
| <a href="https://kaipanjian.github.io/pine-script-js/"><img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/pine-playground-demo.png" alt="pine-script-js 在线回测演练场" width="460" /></a> | <a href="https://github.com/kaipanjian/tdxproto"><img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/tdxproto-demo.gif" alt="tdxproto 纯 Rust 实盘演示" width="460" /></a> |
| 3ms 级纯浏览器 Pine v6 编译回测 · K 线买卖点与净值对比 | 87 项单测/属性测试全绿 · 直连 7709 拉取实时五档与 K 线 |

<br/>

| 📊 [`wyckoff-chip-js` 无未来函数威科夫 + 150 档筹码在线演练场（支持逐日回放验证 ↗）](https://kaipanjian.github.io/wyckoff-chip-js/) |
| :---: |
| <a href="https://kaipanjian.github.io/wyckoff-chip-js/"><img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/wyckoff-playground-demo.png" alt="wyckoff-chip-js 威科夫与筹码分布演练场" width="760" /></a> |
| 严格因果无未来函数 · 自动标注 TR / Spring / SOS / UTAD / SOW 与阶段 A–E · 右侧实时联动 150 档 CYQ 筹码峰 |

</div>

---

## 交流群与赞助支持

欢迎加入 **开盘见量化交流群** 一起交流 A 股量化开发、行情协议、Pine 策略回测与产品建议；如果我们的开源项目帮你省下了开发时间，也欢迎请作者喝杯咖啡 ☕，你的支持会直接加速更多底层引擎（威科夫、筹码分布、K 线训练器等）的开源发布！

<div align="center">

| 💬 微信交流群 · 开盘见量化交流群 | 💚 微信赞赏支持 | 💙 支付宝赞赏支持 |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/wechat-group.png" alt="开盘见量化交流群二维码" width="210" /> | <img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/sponsor-wechat.jpg" alt="微信赞赏支持" width="210" /> | <img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/sponsor-alipay.jpg" alt="支付宝赞赏支持" width="210" /> |
| 扫码进群交流技术与策略<br/><sub>若群码过期，请提 Issue 或访问 [kaipanjian.cn](https://kaipanjian.cn)</sub> | 微信扫码请作者喝杯咖啡 ☕<br/><sub>感谢支持开源社区持续维护</sub> | 支付宝扫码请作者喝杯咖啡 ☕<br/><sub>感谢支持开源社区持续维护</sub> |

</div>

---

## 如果你想直接使用完整版产品

开源仓库聚焦于**可独立复用的纯算法与协议底层**（不包含实时全市场行情服务与盘中主线扫描）。  
如果你希望开箱即用完整的 A 股看盘与复盘体验，欢迎直接访问 **[开盘见官网 (kaipanjian.cn)](https://kaipanjian.cn)**：

- **看盘工作台 & 主线热力**：大盘指数、主力资金、板块轮动、主线扩散与核心共振同屏对照
- **市场情绪 & 连板梯队**：按交易日归档的盘中情绪综述、涨跌停生态与高度复盘
- **分时回放舱 & K 线实战营**：按分钟轴重放历史行情切换，10 万模拟资金练盘感
- **桌面 Web & 移动客户端协同**：浏览器即开即用，也可下载桌面 / Android 客户端随时盯盘

---

<div align="center">

<sub>本组织所有开源项目与工具仅用于量化工程技术交流与历史数据研究，不构成任何证券投资建议。</sub>

</div>

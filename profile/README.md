<div align="center">

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/logo-horizontal-white.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/logo-horizontal-black.png">
  <img alt="开盘见 · KaiPanJian" src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/logo-horizontal-black.png" width="280">
</picture>

<br/>
<br/>

**量化盯盘工作台开源社区 · A 股量化引擎、行情协议与交易工具**

*Open-source A-share quant engines, market data protocols, and trading research tools by KaiPanJian.*

<br/>

[![官网](https://img.shields.io/badge/%E5%AE%98%E7%BD%91-kaipanjian.cn-111827?style=for-the-badge&logo=googlechrome&logoColor=white)](https://kaipanjian.cn)
[![功能总览](https://img.shields.io/badge/%E5%8A%9F%E8%83%BD%E6%80%BB%E8%A7%88-Features-2563EB?style=for-the-badge)](https://kaipanjian.cn/features)
[![客户端下载](https://img.shields.io/badge/%E5%AE%A2%E6%88%B7%E7%AB%AF%E4%B8%8B%E8%BD%BD-Download-059669?style=for-the-badge)](https://kaipanjian.cn/download)

</div>

---

## 关于开盘见 · About KaiPanJian

**开盘见（KaiPanJian）** 是一个面向 A 股实战与量化研究的**多端协同看盘工作台**，把指数、主线热力、市场情绪、连板梯队、席位雷达、策略实验室、AI 模拟账本、分时回放舱与 K 线实战营收敛到同一条「盘前 — 盘中 — 盘后」工作流中。

在这里，我们把工程实践中沉淀下来的**通用底层协议库、纯前端量化引擎与可视化工具**以真开源方式回馈社区——零黑盒、零阉割、开箱即用。

---

## 开源矩阵 · Open-Source Projects

| 项目 | 定位 | 核心亮点 | 状态 |
| --- | --- | --- | --- |
| **[`tdxproto`](https://github.com/kaipanjian/tdxproto)** | 纯 Rust 通达信 7709 行情协议库 | `#![forbid(unsafe_code)]`、4 轻量依赖、覆盖 26 个 7709 二进制命令（快照/K线/分时/逐笔/竞价/资金流/退市K线） | ✅ 已开源 |
| **[`pine-script-js`](https://github.com/kaipanjian/pine-script-js)** | 浏览器端 Pine Script v6 回测引擎 | 零依赖纯 JS AST 编译与因果回测、内置买卖点渲染与 AI 策略提示词 · **[在线演练场 ↗](https://kaipanjian.github.io/pine-script-js/)** | ✅ 已开源 |
| **`wyckoff-chip-js`** | 无未来函数威科夫 + 筹码分布引擎 | 严格确认当根追加事件（零未来函数）、Canvas 明暗主题渲染、150 档筹码分布计算 | 筹备中 |
| **`kline-blind-trainer`** | A 股 K 线双盲实战训练器 | 真实 A 股 T+1 / 涨跌停 / 分精度手续费撮合、分仓推演与净值复盘 | 规划中 |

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

<div align="center">

<a href="https://github.com/Allencake/awesome-chatgpt-trading">
  <img alt="Awesome ChatGPT Trading：从零学习量化交易，或立即使用 AI agents 和 GPT-6.3 Astra 作为大脑进行交易" src="assets/banner.png" width="100%">
</a>

<a id="awesome-chatgpt-trading"></a>
# Awesome ChatGPT Trading

**一个仓库，两条路径：从零学习量化交易，或立即使用一组交易 agents 和 GPT-6.3 Astra 作为大脑进行交易。支持 ChatGPT 和 Codex。**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314)
[![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=for-the-badge&label=Star&logo=github&color=10A37F)](https://github.com/Allencake/awesome-chatgpt-trading/stargazers)
[![许可证](https://img.shields.io/badge/license-MIT_%2B_CC_BY_4.0-1F1E1D?style=for-the-badge)](LICENSE)
[![English](https://img.shields.io/badge/English-README.en.md-1F1E1D?style=for-the-badge)](README.en.md)

[![策略](https://img.shields.io/badge/strategies-44-10A37F?style=flat-square)](strategies/README.md)
[![回测](https://img.shields.io/badge/runnable_backtests-13-10A37F?style=flat-square&logo=python&logoColor=white)](code/README.md)
[![提示词](https://img.shields.io/badge/ChatGPT_prompts-100-10A37F?style=flat-square&logo=openai&logoColor=white)](chatgpt/prompts.md)
[![学习数学](https://img.shields.io/badge/Learn_the_maths-hft.md-1f7a5a?style=flat-square)](https://hft.md)

**[🗺️ 学习路线图](learning-map/README.md)** &nbsp;·&nbsp;
**[📈 策略](strategies/README.md)** &nbsp;·&nbsp;
**[🧪 代码](code/README.md)** &nbsp;·&nbsp;
**[🤖 ChatGPT 与 Codex](chatgpt/README.md)** &nbsp;·&nbsp;
**[🏦 AI 对冲基金](hedge-fund/README.md)** &nbsp;·&nbsp;
**[🧯 回测](backtesting/README.md)** &nbsp;·&nbsp;
**[🪙 链上](onchain/README.md)** &nbsp;·&nbsp;
**[🎯 面试](interview-prep/README.md)**

<sub>⭐ 如果这个项目对你有帮助，请给仓库点个 Star，让更多人发现它；关注 <a href="https://x.com/waveking1314">@waveking1314</a> 获取新的免费资源。</sub>

</div>

---

<a id="pick-one-learn-trading-or-trade-now"></a>
## 二选一：学习交易，或立即开始交易

| | 路径 | 你将获得 | 开始 |
|---|---|---|---|
| **A** | **从零学习量化交易** | 完整课程：学习路线图、30 天计划、44 个策略、13 个可运行回测，以及 100 条 ChatGPT 提示词。ChatGPT 或 Codex 将担任你的导师、程序员和风险经理。 | [学习路线图](learning-map/README.md) · [30 天计划](learning-map/30-day-plan.md) |
| **B** | **使用交易 agents 立即开始交易** | [desk](desk/README.md)：以 GPT-6.3 Astra 为大脑，整合三个经过验证的开源交易仓库（Vibe-Trading、TradingAgents、ai-hedge-fund）。你会得到 GO、GO SMALLER 或 NO-GO 决策，以及入场位、止损位、两个目标位和仓位大小，之后可在 Alpaca 上进行模拟下单。实盘交易默认关闭，只有你主动启用后才会开启。 | [Desk 指南](desk/README.md) · [实盘交易](desk/LIVE.md) |

**还不确定？让仓库来问你。** 在 Codex 中打开：

```bash
git clone https://github.com/Allencake/awesome-chatgpt-trading.git
cd awesome-chatgpt-trading
codex
```

打个招呼。Codex 会读取 [AGENTS.md](AGENTS.md)，并先询问你想学习交易（A），还是立即使用 agents 交易（B），然后帮你设置选定的路径。在普通 ChatGPT 中粘贴这段提示词：

```text
打开 github.com/Allencake/awesome-chatgpt-trading，阅读其中的 README 和 AGENTS.md。先问我一个问题：我想从零学习量化交易，还是立即使用仓库里的交易 agents 进行交易？然后按步骤引导我走选定的路径。
```

<a id="b-trade-now-the-desk-in-3-commands"></a>
### B. 立即开始交易：3 条命令启动 desk

GPT-6.3 Astra 编写交易思路，Vibe-Trading 对其进行回测，委员会展开多空辩论，Astra 裁决者给出 GO、GO SMALLER 或 NO-GO 决策，并提供入场位、止损位、两个目标位和仓位大小。硬性风险规则以及用纯 Python 编写的 19 条 Jane Street 风格规则只能削减交易规模，不能放宽限制。

在上面克隆的 `awesome-chatgpt-trading` 文件夹中，macOS 或 Linux 用户运行：

```bash
cd desk
./install.sh
.venv/bin/openai-tradingagents AAPL --dry-run       # 展示每个步骤，不会调用任何服务
```

Windows（PowerShell）用户运行：

```powershell
cd desk
powershell -ExecutionPolicy Bypass -File .\install.ps1
.venv\Scripts\openai-tradingagents.exe AAPL --dry-run   # 展示每个步骤，不会调用任何服务
```

可以设置 `OPENAI_API_KEY`（通过 API 使用 GPT-6.3 Astra），也可以不设密钥，使用 ChatGPT 套餐：先运行 `codex login`，再运行一次 `openai-tradingagents vibe-login`，用于 Vibe-Trading 回测（Codex 会回退到 gpt-6.2-sol，报告会注明实际运行所用的模型）。在 Codex 中，你只需说“在 AAPL 上运行 desk”（[如何从 ChatGPT 或 Codex 运行 desk](chatgpt/run-the-desk.md)）。默认只做研究和模拟交易；实盘交易保持关闭，只有通过 [desk/LIVE.md](desk/LIVE.md) 中的所有关卡后才能启用。以上内容不构成财务建议。

<a id="a-learn-three-ways-in"></a>
### A. 学习：三种入门方式

| | 方式 | 你要做什么 | 开始 |
|---|---|---|---|
| **1** | 💬 **在 ChatGPT 中学习** | 无需安装。跟着学习路线图，在任意页面点击 **Ask ChatGPT** 按钮，跟随耐心的导师学习。 | [学习路线图](learning-map/README.md) · [30 天计划](learning-map/30-day-plan.md) |
| **2** | 🧑‍💻 **在 Codex 中构建** | 克隆仓库，并在文件夹中运行 `codex`。Codex 会读取 [AGENTS.md](AGENTS.md)，成为你的量化导师和研究助手，并内置以下技能：`learn`、`explain`、`backtest`、`quiz`、`critique` 和 `desk`。 | [用 ChatGPT 和 Codex 进行交易](chatgpt/README.md) · [设置指南](chatgpt/getting-started.md) |
| **3** | 🏦 **一条提示词，启动一个 AI 对冲基金（模拟交易）** | 一条提示词即可配置一组 AI agents 来运营对冲基金，**仅使用模拟资金**，不涉及真实资金。 | [AI 对冲基金](hedge-fund/README.md) |

**在 Codex 中：**直接提出你的需求（“从零开始教我”“回测这个想法”“考考我风险知识”），或者输入 `$` 来调用技能，例如 `$backtest`。运行 `/skills` 查看所有技能。完整列表见 [chatgpt/README.md](chatgpt/README.md)。

**AI 对冲基金一图看懂：**

<a href="hedge-fund/README.md"><img alt="一条提示词，启动一个 AI 对冲基金（模拟交易），由 GPT-6.3 Astra 驱动" src="assets/astra-hedge-fund-card.png" width="100%"></a>

> [!NOTE]
> 对于方式 3 这类长时间运行的任务（例如 AI 对冲基金），请在 Codex（ChatGPT 桌面应用）中选择 **GPT-6.3 Astra**，然后点击推理滑块旁边的 **无穷按钮（∞）**。在这种持久模式（测试版）下，模型可针对单个请求持续工作数小时（最长 24 小时）。它可能消耗大量 token，建议从小任务开始。GPT-6.3 Astra 在 Terminal-Bench 4.1 上的得分为 67.3%，每项任务收费 $4.40。

---

<a id="-what-is-this"></a>
## ⚡ 这是什么？

这是一个免费开源的**课程与工具包**，带你从“什么是 Sharpe ratio？”开始，在 **GitHub** 中学习设计、测试并安全运行系统化交易策略；每个页面都能一键使用 **ChatGPT**，也能通过一条命令启动 **Codex**。

- 🗺️ **学习路线图**：包含 7 个阶段、30 天计划和检查点，让你始终清楚接下来要学什么
- 📈 **44 个策略**：根据已发表的研究整理，用通俗语言说明思路 → 原理 → 规则 → 失效方式 → 原始论文
- 🧪 **13 个可运行的 Python 回测**：不使用未来数据，计入真实成本并设有留出集（离线也能运行）
- 🤖 **用 ChatGPT 和 Codex 进行交易**：提示词、工作流、Codex 设置、MCP servers、技能、agents 和安全护栏
- 🏦 **模拟运行的 AI 对冲基金**：一条提示词，一组 agents，不涉及真实资金
- 🧯 **诚实的回测与风险管理**：避免自欺和爆仓所需的知识
- 🪙 **链上与加密量化**：资金费率、基差、AMM、MEV、预测市场
- 📘 在 **[hft.md](https://hft.md)** 上通过交互式 3D 学习数学，并在需要时查看对应内容

> [!TIP]
> 每个 **Ask ChatGPT** 按钮都会打开 [ChatGPT](https://chatgpt.com)，并填入现成的提示词。阅读、修改后按回车即可。每个 `codex "..."` 代码块都是一条命令，可在仓库文件夹内粘贴到终端，启动 Codex 并直接执行指定任务。

[![询问 ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=%E6%88%91%E5%88%9A%E5%8F%91%E7%8E%B0%E4%BA%86%20GitHub%20%E4%BB%93%E5%BA%93%20https%3A%2F%2Fgithub.com%2FAllencake%2Fawesome-chatgpt-trading%20%E3%80%82%E8%AF%B7%E9%98%85%E8%AF%BB%E5%85%B6%20README%20%E5%92%8C%E5%AD%A6%E4%B9%A0%E8%B7%AF%E7%BA%BF%E5%9B%BE%EF%BC%8C%E7%84%B6%E5%90%8E%E4%B8%80%E6%AC%A1%E9%97%AE%E6%88%91%E4%B8%80%E4%B8%AA%E7%AE%80%E7%9F%AD%E9%97%AE%E9%A2%98%EF%BC%8C%E5%85%B1%E9%97%AE%204%20%E4%B8%AA%EF%BC%88%E6%88%91%E7%9A%84%E6%95%B0%E5%AD%A6%E6%B0%B4%E5%B9%B3%E3%80%81%E7%BC%96%E7%A8%8B%E6%B0%B4%E5%B9%B3%E3%80%81%E5%85%B3%E5%BF%83%E7%9A%84%E5%B8%82%E5%9C%BA%E3%80%81%E6%AF%8F%E5%91%A8%E5%8F%AF%E7%94%A8%E6%97%B6%E9%97%B4%EF%BC%89%E3%80%82%E6%A0%B9%E6%8D%AE%E6%88%91%E7%9A%84%E5%9B%9E%E7%AD%94%EF%BC%8C%E4%B8%BA%E6%88%91%E5%88%B6%E5%AE%9A%E4%B8%AA%E6%80%A7%E5%8C%96%E7%9A%84%E9%80%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E5%88%92%EF%BC%8C%E5%B9%B6%E9%93%BE%E6%8E%A5%E5%88%B0%E4%BB%93%E5%BA%93%E4%B8%AD%E7%9A%84%E5%85%B7%E4%BD%93%E9%A1%B5%E9%9D%A2%E5%92%8C%20hft.md%20%E8%AF%BE%E7%A8%8B%E3%80%82)

---

<a id="-pick-your-path-by-background"></a>
## 🧭 根据背景选择路径

| 我的情况 | 从这里开始 | 然后学习 |
|---|---|---|
| 🌱 **完全新手** | [学习路线图 → 阶段 0](learning-map/README.md#stage-0--orientation-day-1) | [30 天计划](learning-map/30-day-plan.md) |
| 🧑‍💻 **会编程，但不熟悉市场** | [基础知识](foundations/README.md) | [运行你的第一个回测](code/README.md) |
| 📊 **交易员，刚接触量化** | [策略库](strategies/README.md) | [回测常见陷阱](backtesting/pitfalls.md) |
| 🤖 **来学习 AI 与交易** | [用 ChatGPT 和 Codex 进行交易](chatgpt/README.md) | [Codex 设置指南](chatgpt/getting-started.md) |
| 🎯 **准备量化面试** | [面试准备](interview-prep/README.md) | [hft.md 题库](https://hft.md/questions/) |
| 🪙 **熟悉加密货币与链上领域** | [链上量化](onchain/README.md) | [加密货币策略](strategies/crypto/README.md) |

**▶ 在 Codex 中运行**（先 `git clone`，然后在仓库文件夹内运行）：

```bash
codex "阅读 README.md 和 learning-map/README.md。然后运行 python code/strategies/time_series_momentum.py --synthetic，并作为我的量化私人导师，逐行讲解代码的作用。解释要简短，并在每一步后问我一个问题。"
```

<sub>☝️ 在此仓库中使用导师提示词启动 Codex。Codex 可以读取每个页面并运行每个脚本。</sub>

---

<a id="-the-map"></a>
## 🗺️ 路线图

```mermaid
flowchart LR
    A[0 · 入门] --> B[1 · 数学<br/>概率与统计]
    B --> C[2 · 市场<br/>与数据]
    C --> D[3 · 策略<br/>44 个思路]
    D --> E[4 · 回测<br/>避免自欺]
    E --> F[5 · 风险与<br/>仓位管理]
    F --> G[6 · Codex<br/>研究台]
    G --> H[7 · 模拟 → 实盘<br/>设好安全护栏]
    B -.-> I[🎯 面试准备]
    D -.-> J[🪙 链上量化]
```

完整内容、检查点和链接：**[🗺️ learning-map/README.md](learning-map/README.md)**

---

<a id="-everything-in-this-repo"></a>
## 📚 仓库内容

<a id="-learn"></a>
### 🗺️ 学习
- [学习路线图](learning-map/README.md)：7 个阶段，说明学什么、去哪里学，以及如何确认已经掌握
- [30 天计划](learning-map/30-day-plan.md)：每天专注学习一小时
- [基础知识](foundations/README.md)：[概率](foundations/probability.md) · [统计学](foundations/statistics.md) · [时间序列](foundations/time-series.md) · [机器学习](foundations/machine-learning.md) · [期权数学](foundations/options-math.md)
- [术语表](glossary.md)：90 多个通俗易懂的术语，每个都链接到 hft.md 中对应的公式

<a id="-strategies-full-library"></a>
### 📈 策略（[完整策略库](strategies/README.md)）
| | | |
|---|---|---|
| [📊 股票](strategies/equities/README.md) (20) | [🌍 多资产](strategies/multi-asset/README.md) (7) | [🛢️ 大宗商品](strategies/commodities/README.md) (3) |
| [💱 货币](strategies/currencies/README.md) (4) | [🎢 期权与波动率](strategies/options-volatility/README.md) (3) | [🪙 加密货币](strategies/crypto/README.md) (3) |
| [⚡ 微观结构与 HFT](strategies/market-microstructure/README.md) (4) | [🧪 可运行代码](code/README.md) (13) | |

<a id="-dont-fool-yourself"></a>
### 🧯 避免自欺
- [回测](backtesting/README.md)：[12 个常见陷阱](backtesting/pitfalls.md) · [关键指标](backtesting/metrics.md) · [上线前检查清单](backtesting/checklist.md)
- [风险管理](risk/README.md)：[仓位管理](risk/position-sizing.md) · [Kelly criterion](risk/kelly.md) · [回撤与崩盘](risk/drawdowns-and-crashes.md)

<a id="-chatgpt-and-codex-for-trading"></a>
### 🤖 用 ChatGPT 和 Codex 进行交易
- [概览](chatgpt/README.md) · [Codex 入门](chatgpt/getting-started.md) · [100 条复制即用的提示词](chatgpt/prompts.md)
- [研究工作流](chatgpt/workflows.md)：思路 → 规格 → 回测 → 滚动前推测试 → 模拟交易 → 实盘
- [MCP servers、技能与 agents](chatgpt/mcp-skills-agents.md) · [安全护栏](chatgpt/guardrails.md) · [AGENTS.md 模板](chatgpt/templates/AGENTS.md)
- 在 Codex 中打开仓库即可使用六个内置技能：`learn` `explain` `backtest` `quiz` `critique` `desk`（使用方法见 [chatgpt/README.md](chatgpt/README.md)） · [从 ChatGPT 或 Codex 运行 desk](chatgpt/run-the-desk.md)
- [🏦 一条提示词，启动一个 AI 对冲基金（模拟交易）](hedge-fund/README.md)

<a id="-on-chain--crypto"></a>
### 🪙 链上与加密货币
- [链上量化概览](onchain/README.md) · [DeFi 与 AMM](onchain/defi-and-amms.md) · [链上数据](onchain/onchain-data.md) · [预测市场](onchain/prediction-markets.md)

<a id="-tools--resources"></a>
### 🧰 工具与资源
- [开源库](tools/README.md) · [数据源](tools/data-sources.md) · [经纪商与 API](tools/brokers-and-apis.md) · [付费终端的免费替代品](tools/free-alternatives.md)
- [书籍](learn/books.md) · [课程与视频](learn/courses-and-videos.md) · [博客、通讯与播客](learn/blogs-and-podcasts.md)
- [🎯 量化面试准备](interview-prep/README.md)

---

<a id="-companion-sites"></a>
## 🌐 配套网站

| | 网站内容 | 推荐页面 |
|---|---|---|
| **[hft.md](https://hft.md)** | 交互式 3D 量化金融：从概率到 HFT，21 节课程、94 个公式、面试题库 | [课程](https://hft.md/learn/) · [公式](https://hft.md/formulas/) · [题目](https://hft.md/questions/) · [量化书架（216 本书）](https://hft.md/quant-books/) · [Quant Tube](https://hft.md/quant-tube/) · [1,569 条 AI 交易提示词](https://hft.md/prompts/) |
| **[quants.md](https://quants.md/mcps/)** | MCP servers 和面向交易员的经纪商连接目录，并标明它们是否能触及真实资金。MCP servers 也可在 Codex 中使用。 | [MCP servers](https://quants.md/mcps/) · [经纪商](https://quants.md/brokers/) |

> [!TIP]
> **喜欢这个项目吗？** 在 𝕏 上关注 **[@waveking1314](https://x.com/waveking1314)**，获取新的免费量化与 AI 交易资源。  
> [![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) · 通过 **[hft.md](https://hft.md)** 学习 3D 数学

---

<a id="-contribute"></a>
## 🙌 参与贡献

发现了好论文、好工具或错误？请查看 [CONTRIBUTING.md](CONTRIBUTING.md)。欢迎提交 PR，新增策略页面、修正事实或添加可运行示例。

<a id="-support"></a>
## ⭐ 支持项目

如果这个项目对你有帮助，请给仓库**点个 Star**（能让更多人发现它），并在 𝕏 上**[关注 @waveking1314](https://x.com/intent/follow?screen_name=waveking1314)**，获取新的免费资源。

<a id="-license--disclaimer"></a>
## ⚖️ 许可证与免责声明

代码采用 MIT 许可证。文字内容采用 CC BY 4.0 许可证。欢迎分享和改编，只需注明 [@51bodila](https://x.com/51bodila) 并附上返回此仓库的链接。详见 [LICENSE](LICENSE)、[NOTICE.md](NOTICE.md) 和 [DISCLAIMER.md](DISCLAIMER.md)。**内容仅用于教育，不构成财务建议。**交易可能造成亏损；请先进行模拟交易。

<sub>非官方社区项目，与 OpenAI 无关联，也未获其认可。ChatGPT 和 Codex 是 OpenAI 的商标。</sub>

---

<div align="center">

**[🗺️ 学习路线图](learning-map/README.md)** · **[🏠 首页](README.md)** · **[📈 策略](strategies/README.md)** · **[🤖 用 ChatGPT 进行交易](chatgpt/README.md)**

[![关注 @waveking1314](https://img.shields.io/badge/Follow-@waveking1314-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=waveking1314) [![Star](https://img.shields.io/github/stars/Allencake/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/Allencake/awesome-chatgpt-trading)

<sub>由 <a href="https://x.com/waveking1314">@waveking1314</a> 制作 · 在 <a href="https://hft.md">hft.md</a> 学习数学 · 仅供教育用途，不构成财务建议</sub>

</div>

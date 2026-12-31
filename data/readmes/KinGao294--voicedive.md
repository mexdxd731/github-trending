<div align="center">

<a href="https://github.com/KinGao294/voicedive">
  <img src="docs/poster.png" alt="VoiceDive：说句话，Mac 就动起来" width="100%" />
</a>

<h1>VoiceDive</h1>
<p><strong>开源版 SkyDive · 动口不动手操控你的 Mac</strong></p>

<p>
  放下鼠标，按一次 <kbd>Q</kbd> + <kbd>Space</kbd>（按住 Q 点一下空格），之后全程只动嘴。<br />
  <strong>无需 ChatGPT 会员</strong>，接上 OpenRouter 就能用，一刻不停连用一小时约一块五；<strong>会开口回话，教过的词记得住，微信也能稳稳操控。</strong>
</p>

<p>
  <a href="https://github.com/KinGao294/voicedive/releases/latest/download/VoiceDive.zip"><img src="https://img.shields.io/badge/⬇️%20下载安装包-VoiceDive.zip%20(~2%20MB)-0071E3?style=for-the-badge" alt="下载 VoiceDive.zip" /></a>
</p>

<p>
  <a href="https://github.com/KinGao294/voicedive/releases/latest"><img src="https://img.shields.io/github/v/release/KinGao294/voicedive?style=flat-square&color=10B981" alt="Latest Release" /></a>
  <a href="#3-分钟安装与启动"><img src="https://img.shields.io/badge/macOS-26%2B%20Apple%20Silicon-0071E3?style=flat-square&logo=apple&logoColor=white" alt="macOS 26+ Apple Silicon" /></a>
  <a href="Package.swift"><img src="https://img.shields.io/badge/Swift-6.2%20%C2%B7%20Zero%20Deps-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift 6.2 Zero Dependencies" /></a>
  <a href="https://openrouter.ai"><img src="https://img.shields.io/badge/Powered%20by-OpenRouter-6366F1?style=flat-square" alt="Powered by OpenRouter" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0-0EA5E9?style=flat-square" alt="PolyForm Noncommercial 1.0" /></a>
  <a href="https://github.com/KinGao294/voicedive/stargazers"><img src="https://img.shields.io/github/stars/KinGao294/voicedive?style=flat-square&color=F59E0B&logo=github" alt="GitHub Stars" /></a>
</p>

<p>
  <strong>简体中文</strong> &nbsp;|&nbsp; <a href="README.en.md">English</a>
</p>

<p>
  <strong><a href="https://github.com/KinGao294/voicedive/releases/latest/download/VoiceDive.zip">直接下载</a></strong> ·
  <a href="#为什么选-voicedive">对比官方版</a> ·
  <a href="#四大核心功能">四大核心功能</a> ·
  <a href="#真实成本一小时约一块五">成本账单</a> ·
  <a href="#3-分钟安装与启动">3 分钟安装</a> ·
  <a href="#个性化配置">语音人设与记忆</a> ·
  <a href="#架构与隐私">架构与隐私</a> ·
  <a href="#常见问题">FAQ</a>
</p>

</div>

---

<div align="center">

<img src="docs/demo.gif" alt="实机演示：说“帮我写一首深海的诗”，诗就写进了文档" width="820" />

<sub>实机录制：说一句「帮我写一首深海的诗」，自动写入文档（中间等待的几秒已剪掉）。</sub>

</div>

---

## 为什么选 VoiceDive

OpenAI 推出的 [SkyDive](https://openai.com/index/meet-skydive/) 确实惊艳——对着电脑说话，电脑自己打开应用、点按钮、翻网页。但现实很骨感：**绝大多数人根本用不上**，因为它绑定 ChatGPT Pro / Business Premium 会员；就算买了会员，Pro 100 一周的额度全砸进去也只有约 **5 小时**（摊到每天 **43 分钟**，干听不干活也算时长），搞得每次张嘴前还得算计这句话值不值。

**VoiceDive** 就是为打破这个门槛而生的：纯 Swift 零第三方依赖编写，接上你自己的 [OpenRouter](https://openrouter.ai) 按量付费，**没有月费、没有每周时长上限**，而且把官方版缺失的体验一次性补齐：

| 对比维度 | VoiceDive（开源版） | OpenAI 官方 SkyDive |
| :--- | :--- | :--- |
| **账号与费用** | **无需 ChatGPT 会员**，接 OpenRouter 按量付费，连着使唤 **约 ¥1.5 / 小时** ² | 需 ChatGPT Pro / Business Premium 会员 ¹，每周限约 5–25 小时 |
| **微信兼容性** | **实测稳定可用**：直接打开微信、发消息、本地极速**抢红包** | 打开微信直接闪退（作者实测） |
| **语音反馈** | **会开口回话** + 屏幕文字；默认**「奴才遵旨」**，可自由定制「好的老板」「遵命，董事长」 | 仅屏幕显示文字，无语音回复 |
| **操作可视化** | 接管窗口四周亮起**渐变色蓝色光圈**，所控即所见，停手即灭 | 缺少直观的窗口边界高亮提示 |
| **长期记忆** | **本地持久记忆文档**，口头说一次「记住……」永久生效（如“欧卡 = Orca”） | 官方资料未提及，易重复纠正 |
| **跨 AI 协作** | 内置 **26 款 AI Agent 零模型直连转告**（Grok Bot、Codex、Claude、Cursor 等） | 未针对第三方 Agent 链路定制 |
| **可控与透明度** | **源码完全公开**，支持自换快/慢脑模型、查看实时用量统计与修改安全规则 | 闭源黑盒 |
| **综合聪明度** | 实话实说，目前综合聪明度大概做到官方六成，剩下的四成欢迎大家一起提 PR 补齐！ | 更强 |
| **运行平台** | macOS 26+（Apple 芯片） | macOS 26+、Windows |

<sub>¹ ChatGPT Plus 与 Business Standard 仅提供每周 1 小时的限时试用（截至 2027 年 1 月 2 日）。² 按作者实际连续使用 17 分钟（约 590 次模型调用、148 万 token、实花 $0.057，2026 年 12 月价格）折算，以 OpenRouter 实际账单为准。官方信息核对日期：2026 年 12 月 31 日。</sub>

---

## 四大核心功能

### 1. 全能语音操控 Mac——从飞书、浏览器、AI Agent 到稳定操控微信

按一次 <kbd>Q</kbd> + <kbd>Space</kbd>（按住 Q 点一下空格），之后双手离开键鼠。无论是日常办公软件、浏览器、系统开关，还是让 AI 去使唤另一个 AI，开口就办：

- **办公与浏览无缝操控**：打开 Chrome / Safari 滚动查资料、看屏问答、Gmail 自动拟标题写邮件并在你点头后发送、**飞书**建日程发消息、切换系统深浅色模式与音量。
- **AI 使唤 AI（内置 26 款 AI Agent 零成本转告）**：直接跨软件调度 **Grok Bot、Grok Build、Codex、Claude、Claude Code、Cursor、ChatGPT、Gemini、Kimi、豆包、DeepSeek、Orca** 等主流 Agent，原话直达输入框并回车，**不消耗云端模型费用**。
  > 🎙️ *「打开 Grok Bot」* → *「找到 Codex」* → *「让他做一个炫酷的网页，预测 2027 年的十大趋势」*
  > VoiceDive 会自动切窗口、找输入框、把任务递给 Codex，看它吭哧吭哧替你写代码。
- **微信稳定可用：发消息 + 极速抢红包**：OpenAI 官方 SkyDive 打开微信会直接闪退，而 VoiceDive 实测可稳定打开微信聊天、发消息，还内置了**零模型直出抢红包通道**（`RedPacket.swift`）——喊一声 *「抢红包」*，直接识别最新未拆红包、自动点击「開」并开口播报抢到的金额（如 *「抢到了，8.88 元」*）。

> [!WARNING]
> **关于微信自动化的郑重提醒**
> 微信对自动化操控管控非常严格，近期已有 Mac 用户反馈触发风控被强制退出登录。使用发消息与抢红包功能前请自行评估风险，**切勿拿重要主号测试**。

---

### 2. 自定义语音回复——开口回话，拒绝“哑巴”交互

官方 SkyDive 收到指令只在屏幕上出字，总让人觉得像对着空气说话。**你都开口了，它好歹得应你一声。**

VoiceDive 基于 macOS 原生语音合成（`Mouth.swift`）并做了启动预热、**回声消除**与**开口即打断**：
- 交代指令瞬间**开口应声**，干完活**语音汇报结果**，全程不用死盯屏幕；
- 提问类句子（如 *「张伟刚才说了什么？」*）跳过客套，直接开口报答案；
- **默认自带趣味仪式感**：收到吩咐先回你一句——**「奴才遵旨」**（英文默认 *“As you wish”*）；
- **随口一说就能换人设或静音**：受不了太恭敬？直接说 *「以后回话都说好的老板」* 或 *「把奴才遵旨改成遵命董事长」*，当场改口、永久生效；想安静一会儿，说 *「关闭语音回复」*，小窗会出现红色喇叭图标，点一下或说 *「语音回复我」* 即可恢复开口。

> 大半夜一个人加班，电脑冲你喊一声 **「遵命，董事长」**——你品一下。

---

### 3. 渐变色蓝色光圈 UI——所控即所见，告别黑盒失控感

让 AI 自己动鼠标打字，最让人发慌的是「不知道它此刻正在点哪个窗口」。

VoiceDive 在 `Glow.swift` 里专门做了一层**渐变色蓝色光圈**（Blue Gradient Glow Ring）：
- **动态锁定目标窗口**：一旦 VoiceDive 开始操作某款软件，该窗口内边缘会立即亮起一圈旋转呼吸的**深蓝 → 天蓝 → 冰蓝**渐变光圈；停手即刻平滑熄灭。
- **贴合真实圆角、零干扰**：自动通过 `ScreenCaptureKit` 采样目标窗口的实际圆角半径，点击完全穿透、不抢窗口焦点、截屏隐身避免自扰，且尊重 macOS「减弱动态效果」辅助设置。
- **原生 Liquid Glass 悬浮小窗**：基于 macOS 26 `.glassEffect` 打造，平时缩成一条小胶囊，会话中实时显示识别内容、运行状态，以及**本次会话的计时器、token 与花费**，自动跟随系统深色 / 浅色外观切换。

---

### 4. 持久记忆文档——越用越懂你，同一个错绝不犯第二次

中英混说时，语音识别经常把软件名听岔：比如把 **Orca** 听成「欧卡」，把 **Grok Bot** 听成「古罗伯」。在 VoiceDive 里，**教一次就够了**：

> 🎙️ *「请记住，我语音让你打开欧卡时是 Orca」*
> 🔊 *「记住了，欧卡就是 Orca」*

之后再说 *「打开欧卡」*，VoiceDive 在指令触发前就会自动把它纠正为 `Orca` 并直接打开，再也不会误搜成欧卡游戏或其他应用。

- **本地纯 Markdown，透明可改**：所有词条、偏好与说话习惯全部沉淀在 `~/Library/Application Support/VoiceDive/记忆.md`，随时用文本编辑器打开增删，**保存后下一句话立刻生效**。
- **拼音同音模糊纠错**：内置无声调拼音与前后鼻音/平翘舌容错（`Notebook.swift`）——教过 `古罗伯 = Grok Bot`，哪怕下次听成「古萝卜」也能精准命中。
- **不仅记专有名词，还能调教节奏**：记习惯（*「记住，发周报默认抄送产品组」*）、删记忆（*「忘掉古罗伯」*）、调耐心（觉得抢话就说 *「别抢话」*，嫌慢就说 *「反应快一点」*）。

---

## 真实成本：一小时约一块五

VoiceDive 采用「**本地零成本通道 + 快脑决策模型 + 慢脑多模态模型**」三层分流，只把真正需要思考的话发给 OpenRouter：

- **一刻不停满负荷实测**：小窗自带实时计时表，作者连续使唤 **17 分钟**（约 100 句话、近 600 次模型调用、148 万 token），实际花费 **$0.057**（约四毛人民币）——照这个强度连用满 **1 小时约 ¥1.5**（约 $0.20）。
- **连续 6 天高强度开发测试总账单**：总共只花 **$0.48 美元**（三块多人民币，一杯奶茶都买不到）。
- **大量高频操作完全免费（¥0）**：*「往下滑」「回到顶部」「打开微信」「深色模式」「抢红包」「让 Codex 跑测试」*、改应声词、记常用词，全部在本机完成，**一分钱不花**。
- **实时计时与每日用量账本**：悬浮小窗实时显示本次会话的**时长、token 与花费**；点击菜单栏图标 → **`用量统计`** 可查看**今天、最近 7 天、全部**汇总（仅存数字在本机，不上传）。

---

## 3 分钟安装与启动

### 第一步：把这句话丢给你的 Agent

打开你手头任意一个 AI Agent，**Grok Bot、Codex、Antigravity、Claude Code、Orca** 都行，能在你这台 Mac 上运行命令就可以。把下面这句话发给它：

```text
帮我自动化安装 VoiceDive，照着项目里的 INSTALL.md 一步步做完：https://github.com/KinGao294/voicedive
```

它会来问你能不能联网、能不能运行命令，都点允许，Codex 大概问两三次。下载、核对开发者签名、放进「应用程序」、打开，全是它的事。

### 第二步：照着弹出的窗口点几下

这几下 Agent 替不了你，得本人来：

1. **允许三项权限**：`麦克风`、`录屏与系统录音`、`辅助功能`。录屏勾好以后，点窗口里的「重新打开」。
2. **连接 OpenRouter**：点「在浏览器里连接」，登录并授权。已经有密钥的，点「我已经有密钥」直接粘贴。密钥只存进这台 Mac 的钥匙串，账户里要有一点余额。

### 第三步：开口

**按住 <kbd>Q</kbd>，点一下 <kbd>Space</kbd>，说话。** 说完了，喊一句 *「退下」*，或者再按一次 Q + 空格。

> 需要 **Apple 芯片、macOS 26 或更高版本** 的 Mac。以后要更新，把第一步那句话再发一遍。

<details>
<summary><strong>手边没有 Agent？直接下载安装包</strong></summary>

1. 点击下载：**[VoiceDive.zip](https://github.com/KinGao294/voicedive/releases/latest/download/VoiceDive.zip)**，2 MB 出头。
2. 解压，将 `VoiceDive.app` 拖进「应用程序」并双击打开。
3. 首次打开会被系统拦一下，前往 **「系统设置 › 隐私与安全性」**，往下翻点 **「仍要打开」**，这个版本之后就不会再拦。应用已带作者的开发者签名，苹果的公证还没批下来。

</details>

<details>
<summary><strong>还有两种装法：终端一行命令 / 从源码编译</strong></summary>

**终端一行命令**（下载、验签、安装或更新一步到位）：

```sh
curl -fsSL https://raw.githubusercontent.com/KinGao294/voicedive/main/scripts/install.sh | sh
```

**从源码编译**（先从 App Store 装好 **Xcode 26** 并打开一次等待组件装完）：

```sh
git clone https://github.com/KinGao294/voicedive.git
cd voicedive
scripts/bundle.sh
open build/VoiceDive.app
```

> 本地打包 `.dmg` 可运行 `scripts/package.sh --local`，签名公证详见 [开发文档](docs/development.md#签名和打包)。

</details>

> [!NOTE]
> VoiceDive 仍处于早期版本，它会真实地移动你的鼠标、打字和点击按钮。初次体验建议先在无关紧要的窗口里试试手。

### 装好以后，先试试这几句

| 你说 | VoiceDive 会做 | 是否花模型费 |
| :--- | :--- | :---: |
| *「打开谷歌浏览器」 / 「往下滑」 / 「回到顶部」* | 打开应用、丝滑滚动网页 | 免费（本地） |
| *「天黑了，帮我换成深色模式」* | 整台 Mac 切换为深色外观 | 免费（本地） |
| *「给客户写一封新年邮件，标题你来定」* | 在邮箱起标题、写好正文，等你发话 *「发出去」* | 极低 |
| *「约个飞书会议，明天下午四点到五点」* | 自动创建飞书日程并保存 | 极低 |
| *「发消息给小王，说明天十点开会」* | 找到联系人，打字并发送 | 极低 |
| *「让 Codex 做一个网页，预测 2027 年十大趋势」* | 切到 Codex，把你的话原样递过去并回车 | 免费（本地） |
| *「抢红包」* | 切到微信定位最新未拆红包，点「開」并报金额 | 免费（本地） |
| *「请记住，我语音让你打开欧卡时是 Orca」* | 写入本地记忆文档，以后说「打开欧卡」秒开 Orca | 免费（本地） |
| *「以后回话都说好的老板」* | 立刻更换语音应声人设 | 免费（本地） |
| *「停」* | 立即中止一切操作与播报 | 免费（本地） |

---

## 个性化配置

### 1. 定制你的语音回复人设（3 种方式任选）

VoiceDive 默认收到指令后回应 **「奴才遵旨」**，你可以通过以下任意一种方式改成 **「好的老板」「遵命，董事长」「收到」** 或任意 12 字以内的口头禅：

- **方式一：直接口头改口（最快）**
  - 说 *「以后回话都说好的老板」* / *「把奴才遵旨改成遵命董事长」* / *「以后应声说收到」*
  - 想暂时静音：说 *「关闭语音回复」*；恢复说话：点小窗红色喇叭或说 *「语音回复我」*。
- **方式二：菜单栏一键切换**
  - 点击顶部菜单栏 VoiceDive 图标 → **`应声：奴才遵旨`** → 选择内置人设（`奴才遵旨` / `好的老板` / `遵命，董事长` / `收到` / `好`），或点 **`自己写一句…`** 自定义。
  - 也可在菜单栏直接开关 **`语音回复`**。
- **方式三：直接写进记忆文档**
  - 在记忆文档的 `## 说话方式` 下添加一行 `- 应声：好的老板`，保存即生效。

### 2. 查看与编辑持久记忆文档

- **文件路径**：`~/Library/Application Support/VoiceDive/记忆.md`（若首次在英文环境下创建则为 `Memory.md`）
- **快捷打开**：点击菜单栏 **`记忆文档…`**，或直接语音说 *「打开记忆文档」*。
- **文件格式示例**（纯 Markdown，改完保存下一句话即生效）：

```markdown
# VoiceDive 的记忆

这份文档可以直接改，保存后下一句话就生效。说“记住……”会往这里加一条，说“忘掉……”会删掉一条。
每次请教模型时，这里的内容会一起发过去，所以不要写密码。

## 常用词（听到的 = 正确写法）
- 欧卡 = Orca
- 古罗伯 = Grok Bot

## 记住的事
- 周报默认发给产品团队群

## 说话方式
- 应声：遵命，董事长
- 停顿：1.0 秒
```

> 说话节奏也能口头调：觉得它抢话，说 *「别抢话」* 或 *「等我说完」*；嫌反应慢，说 *「反应快一点」*，它会自动调整 `停顿` 秒数（0.4–3.0 秒范围）。

### 3. 自定义快脑 / 慢脑模型

想换用 OpenRouter 上的其他模型？直接在终端执行 `defaults write`：

```sh
defaults write dev.voicedive.app fastModels -array "模型一" "模型二"
defaults write dev.voicedive.app slowModel "模型"
```

---

## 架构与隐私

### 三层执行引擎（纯 Swift · 零第三方依赖）

```text
麦克风 (Ear) ──▶ 本机语音识别 ──▶ 记忆文档拼音纠错 (Notebook)
                                        │
        固定口令 / 抢红包 / AI 转告 ─────┼──▶ 不调云端模型，本地秒执行（¥0）
                                        │
        复杂指令 ──▶ 快脑 (OpenRouter 决策模型，直连/代理双路竞速) ──▶ 有把握直接执行
                    慢脑 (多模态模型，看图问答 / 写作 / 多步规划)
                                        │
                        本地安全闸门 (Gate) ──▶ 键鼠执行 (Hands) + 蓝光圈 (Glow) + 语音播报 (Mouth)
```

| 模块 / 用途 | 说明 / 默认配置 |
| :--- | :--- |
| **`Sources/DiveCore`** | 跨界面纯逻辑核心：固定口令（`Reflex`）、AI 转告（`Relay`）、红包定位（`RedPacket`）、安全闸门（`Gate`）、记忆纠错（`Notebook`）、`Q + Space` 防误触判定（`Chord`）、用量账本（`Usage`）、候选动作与断句，含完整单元测试 |
| **`Sources/VoiceDive`** | macOS 原生应用：`Eyes`（看屏）、`Ear`（听音）、`Brain`（双脑路由）、`Hands`（操作）、`Mouth`（播报）、`Glow`（渐变蓝光圈）、`HUD`（液态玻璃小窗与实时计时）、`Welcome`（引导）、`Link`（OpenRouter 授权）、`Agent`（总控） |
| **默认快脑** | `perplexity/guardian-1-decider`（备用：`nvidia/nemotron-3.5-decision-8b`、`cloudflare/clef-flash`、`subquadratic/subq-snap-1.3`） |
| **默认慢脑** | `qwen/qwen3.8-flash` |

更多开发、演练（`scripts/rehearse.sh`）、Benchmark（`bench/decide.py`）与打包细节，请参阅 **[开发文档](docs/development.md)**。

### 隐私边界与本地安全闸门

| 数据去向 | 具体内容 |
| :--- | :--- |
| **绝对留在这台 Mac 上** | 麦克风录音、本机语音识别、本地 OCR 与屏幕流、TTS 语音播报、仅记录耗时与计数的日志（`~/Library/Logs/VoiceDive.log`）、每日数字用量统计（`~/Library/Application Support/VoiceDive/usage.json`）、OpenRouter 密钥（存 macOS 钥匙串） |
| **仅非本地指令时发给 OpenRouter** | 识别出的文字与最近几轮对话、当前窗口按钮与文字（**包含聊天内容**，需要视觉定位时附当前窗口截图）、其他窗口标题、记忆文档内容 |

**硬编码本地安全规则（`Gate.swift`，模型无法绕过）：**
- **密码区绝对禁区**：1Password、Bitwarden、Apple 密码、钥匙串访问、KeePassXC、LastPass、Dashlane、Enpass 及系统授权弹窗一律不读取、不上传、不操作；密码输入框禁止打字；记忆文档自动拒收包含密码/密钥/银行卡号等敏感词的条目。
- **高风险动作受控**：发送、删除、付款、退出登录、终端换行执行等高危动作，**仅在你亲口明说时才放行**（模型自行脑补不算数）。更稳妥可在菜单栏开启 **「发送、删除、付款前先问我」**。
- **防提示词注入**：屏幕上的任何文字严格作为资料处理，绝不当作指令，也不能修改记忆文档；文本框已有内容时不覆盖。
- **随时一键接管**：说 *「停」*、连按两下 <kbd>Esc</kbd>，或者**直接动一下鼠标/键盘**，VoiceDive 瞬间停手让位。

> 记忆文档以明文存放在本机，请勿在其中记录密码或私密凭据。安全规则可大幅降低风险，但不能完全消除风险。

---

## 常见问题

<details>
<summary><strong>按 Q + 空格 没反应怎么办？</strong></summary>

1. 先检查 **「辅助功能」** 权限是否已开启（VoiceDive 依靠它监听快捷键）；
2. 刚打完字的话停半秒再按，否则会被判定为仍在连续打字；
3. 光标停在密码框里时 macOS 不向任何应用透传按键，快捷键不会触发；
4. 任何时候都可以直接点悬浮小窗上的播放按钮，或菜单栏「开始说话」。

</details>

<details>
<summary><strong>Q 是个字母，平时打字或拼音选词会不会误触？</strong></summary>

不会。内置的 `Chord.swift` 专做时序区分：需要 **两个键同时按住一小会儿**（或按住 Q 再点空格）才触发快捷键；正常打字、拼音敲 `q` 再按空格选字都会原样放行。其他按键仅用来判断你是否正在打字，**绝不记录，也不上传**。

</details>

<details>
<summary><strong>它听错了、做错了怎么立刻叫停？</strong></summary>

三种方法毫秒级停手：
1. 直接喊一声 **「停」**；
2. 连按两下 <kbd>Esc</kbd>；
3. 直接动一下你的鼠标或键盘（它会自动停手并提示「你来，我停手了。说『继续』我再接着做」）。

若某个软件名总被听错，教它一次即可：*「记住，我说甲就是乙」*。

</details>

<details>
<summary><strong>内置认得哪些 AI 应用？</strong></summary>

支持 26 款主流 AI 应用与工具：**Claude、Claude Code、ChatGPT、Codex、Cursor、Gemini、Gemini CLI、Grok、Grok Bot、Grok Build、Kimi、豆包、DeepSeek、通义千问、腾讯元宝、Perplexity、GitHub Copilot、Windsurf、Trae、Kiro、Antigravity、OpenCode、Manus、Orca、Warp、Zed**。
如果 Agent 运行在终端或浏览器标签页里，先把该窗口置顶，然后直接说 *「跟它说……」* 即可。

</details>

<details>
<summary><strong>花了多少钱、用了多少 token 在哪里看？</strong></summary>

悬浮小窗上实时显示：会话一开自动计时，旁边同步展示本次会话消耗的 **token 与花费**。
想看历史累计，点顶部菜单栏 VoiceDive 图标 → **`用量统计`**，可查看 **今天、最近 7 天、全部**（仅存数字在本机，不记内容）。
注：中途被取消的请求不计入本地统计，精准金额以 OpenRouter 账单为准；*「往下滑」「打开微信」「抢红包」「让 Codex ……」* 等本地指令不花钱。

</details>

<details>
<summary><strong>实话实说：眼下还做不好什么？</strong></summary>

不吹牛，作者自评目前大概做到官方 SkyDive 的 **六成**，已知短板包括：
- 暂不支持**右键点击**与**鼠标拖拽**；
- 微信这类不暴露标准辅助功能按钮树的应用，只能依赖屏幕文字识别，偶尔会点偏；
- 旁人说话或视频外放声音可能被误收为指令（说 *「静音」* 或点麦克风图标可暂停收音）；
- 英文指令刚支持不久，测试覆盖度不如中文；
- 会话开启期间持续看屏，会增加一定耗电。

</details>

---

## Roadmap 与共建

六成的东西已经放在这儿了，剩下的四成，欢迎大家一起来补完：

- [ ] **苹果公证通过**（正式消除首次打开时的系统拦截提示）
- [ ] **右键点击与拖拽操作支持**
- [ ] **微信 / Electron 等无障碍树缺失应用的点击精准度提升**
- [ ] **声纹 / 背景人声抗干扰与续航功耗优化**
- [ ] **英文口语与跨应用指令深度打磨**

哪儿用着不爽，直接提 Issue 吐槽就行；会写 Swift 的朋友欢迎直接改代码提 PR；不会写代码也完全没关系——告诉我它**哪句话没听懂、哪个软件点歪了**，这比什么都有用。（提 Issue 时请记得打码或移除真实的屏幕内容和聊天记录。）

> 动动嘴，电脑就把活干了，这件事真的很爽。
> 我不想让它只属于买得起高价会员的人。
> **放下鼠标，来试试吧。**

---

## 许可证

本项目采用 **[PolyForm Noncommercial 1.0.0](LICENSE)** 协议：
- 个人使用、学习、研究，以及学校和公益组织使用**完全免费**；
- 允许自由查看源码、修改与分享，**但不可用于商业用途**。
- 因包含非商用限制，本协议不属于开源促进会（OSI）定义的“开源软件”。

<sub>独立社区项目，与 OpenAI 没有任何关联。SkyDive 是 OpenAI 的产品。</sub>

---

<div align="center">
  <strong>觉得 VoiceDive 好用？点个 ⭐ Star 让更多人解放双手！</strong>
</div>

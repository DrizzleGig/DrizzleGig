# 你好，我是 DrizzleGig（细雨歌）👋

DSH（[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)）插件作者，现在主要在做 **agent-beat** 和 **Magua** 两个项目。

> Hi, I'm DrizzleGig, a DSH (DeepSeek Harness) plugin author. I'm currently building **agent-beat** and **Magua** — a local decision ledger and pre-write checks for AI agents, and a desktop novel-writing agent. In both, I care about the same thing: AI can do more of the work, but the choices that matter should stay with the person making them.

---

## 🧭 agent-beat — 关键决定有迹可循

[![npm](https://img.shields.io/npm/v/agent-beat)](https://www.npmjs.com/package/agent-beat) · [GitHub](https://github.com/DrizzleGig/agent-beat) · MIT

[agent-beat](https://github.com/DrizzleGig/agent-beat) 是一个给 AI Agent 用的本地决策账本：把会改变结果的选择——问题、备选方案、推荐、证据和实际结果——记下来。之后可以沿着一个文件或一条事实追回到当初的决定，改选，再沿新的分支继续。

- **决策有账本** — 决策、依据、产物和审计事件保存在本地 `.agent-beat/ledger.json`。
- **人来拍板** — Agent 只能提出选项、转达草稿；确认与授权由人来做。可以用 CLI、MCP（10 个 `beat_*` 工具）、本地面板，或者 DSH 右侧边栏的决策树。
- **写入前检查** — 在 DSH、Claude Code、Codex 里，受支持的文件改动会先经过写前检查；`critical` / `every` 模式下，对不上已批准差异、也不是窄范围格式调整的写入会暂停并等待审阅。
- **本地、开源** — 核心无运行时依赖、无遥测、无网络请求。

`npm install -g agent-beat` · [README](https://github.com/DrizzleGig/agent-beat#readme) · [Releases](https://github.com/DrizzleGig/agent-beat/releases)

## 📖 Magua — 小说创作 Agent 桌面端

**Magua（麻瓜）** 是一款以 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 为源码底座、独立构建的**小说创作 Agent 桌面端**。从界面、交互到领域能力，都围绕长篇小说、同人、角色对话与创造四种创作方式重做。

「AI 能不能写」，并且它能不能在几十万字里记住该记住的、尊重已经定下的设定、写出作者想要的风格，并在关键处让作者拍板。**AI 可以承担更多工作，但故事的方向、取舍与最终判断，应该始终掌握在作者手中。**

| 模式 | 做什么 |
|:--|:--|
| 📖 **长篇小说** | 续写本章、推演剧情、查伏笔、核人设；候选稿和原文对照，采纳前确认，改稿可回退。 |
| 🪶 **同人小说** | 原著只读、分支有版本；把原著依据、人物约束与「按原作调整 / 有意偏离」的决定留在手边。 |
| 🎭 **角色对话** | 角色舞台、名册、场景与关系记忆；角色带着自己的口吻与知识边界与你对话。 |
| 🛠️ **创造模式** | 做自己的 Skill / 插件工程：编辑文件与离线样本、校验并定位问题、查看差异，再走安装与版本回滚。 |

设计上，四种模式各自拥有独立的会话、资料与工作区；作者能看清正在和谁协作、围绕哪本书或哪段关系，哪些交给 Agent、哪些仍由自己决定。

**状态：正在开发中，尚未公开发布。**

## 之前：DSH-novel

在 Magua 之前，我在 DeepSeek Harness 上做了 **DSH-novel** 系列：**15 个已发布在 npm 的小说插件**，覆盖从找资料、设定人物，到连载中的决策、记忆、文风，再到成稿与读者反馈。可以只装一个，也可以按创作阶段组合——详见[选型页](https://drizzlegig.github.io/dsh-novel-kit/)。

<details>
<summary><b>15 个插件一览</b></summary>

- 📚 **[kit](https://github.com/DrizzleGig/dsh-novel-kit)** — 独立的长篇小说工作台：章节计划、作者拍板、章节记忆、文风与同人 canon，写后可恢复地落账。
- 🧭 **拍板 · [beat](https://github.com/DrizzleGig/dsh-novel-beat)** — 剧情决策闸门：按章预览改动影响，安全回退；不写正文。
- 🎬 **[conductor](https://github.com/DrizzleGig/dsh-novel-conductor)** — 一章的 runbook：先拍板、再写、后核对收据。
- 🌫️ **褪色 · [fade](https://github.com/DrizzleGig/dsh-novel-fade)** — 长篇有损记忆：近章清晰、旧事淡化、关键契约不丢。
- 🖋️ **风格 · [voice](https://github.com/DrizzleGig/dsh-novel-voice)** — 文风档案：导入样本，写前简报，写后把 AI 味定位到句子。
- 🪶 **同人 · [fanfic](https://github.com/DrizzleGig/dsh-novel-fanfic)** — 原著 canon 资料库：人物关系、剧情经历、世界规则与 OOC 检查。
- 👤 **[persona](https://github.com/DrizzleGig/dsh-novel-persona)** — 人设圣经、全书最高约束与人设驱动写法库。
- 💬 **[character](https://github.com/DrizzleGig/dsh-novel-character)** — 角色卡与角色对话：带着原文记忆、口吻与知识边界。
- ✒️ **[punctuation](https://github.com/DrizzleGig/dsh-novel-punctuation)** — 标点指纹：写前给简报，写后检查全文，只改标点、不改字词。
- 🌟 **[idole](https://github.com/DrizzleGig/dsh-novel-idole)** — 明星 / CP 二创资料：素材、时间线、CP 档案、同人雷达与写前简报。
- 🎨 **[image](https://github.com/DrizzleGig/dsh-novel-image)** — 视觉设定：从正文抽取人物与场景设定，编译生图提示词，导入首稿还能读图回改。
- 🎮 **[game](https://github.com/DrizzleGig/dsh-novel-game)** — 游戏剧情 canon：把本地合法游戏副本里玩家可见的剧情、文本和设定整理成可查资料。
- 🔎 **[free](https://github.com/DrizzleGig/dsh-novel-free)** — 找书 / 链接整理：汇总公开小说入口，按平台去重、过滤死链；只整理链接，不抓正文。
- 📝 **[comment](https://github.com/DrizzleGig/dsh-novel-comment)** — AI 读者：按标签找书，给章节打 1–5 星、写章评段评，形成口味档案。
- 🔞 **[adult](https://github.com/DrizzleGig/dsh-novel-adult)** — 成人向长篇写作模式：四档强度、作者确认、严格 18+ 边界；默认关闭。

</details>

## 工具箱

`Windows 11` · `Node.js 24` · `pnpm` · `git` · `VS Code` · `DeepSeek Harness`

## 联系

各仓库的 Issues 都开着（[dsh-novel-beat](https://github.com/DrizzleGig/dsh-novel-beat) 还有 Discussions），欢迎反馈问题、提出建议，也欢迎交流 AI Agent、AI 写作与长篇小说创作。

Asia/Beijing · 中文 / English

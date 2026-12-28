# 细雨歌 · DrizzleGig

我给写小说的人做[麻瓜](https://github.com/DrizzleGig/magua-desktop)和 [15 款 DSH 插件](https://drizzlegig.github.io/dsh-novel-kit/)，也给用 AI 写代码的人做[选模、分工和改动追溯工具](#user-content-agent-tools)。

I build open-source tools for [fiction and character chat](https://github.com/DrizzleGig/magua-desktop#readme) and for [working with AI coding agents](#user-content-agent-tools).

**[下载麻瓜](https://github.com/DrizzleGig/magua-desktop/releases/latest)** · [按用途选插件](#user-content-dsh-plugins) · [npm](https://www.npmjs.com/~drizzlegig) · [给麻瓜提个愿望](https://github.com/DrizzleGig/magua-market/issues/new?template=wish.yml)

## 麻瓜 Magua

**船上只剩一个位置，谁先走？** 在私聊里告诉裴舟船票藏在哪儿，再请另一本书里的岑夏进群。看两个人怎么回答，也看看那句悄悄话留在了哪里。

[![麻瓜角色对话演示。标记私聊记忆，引用回复，邀请另一位角色进群，再回到私聊查看记忆。](https://raw.githubusercontent.com/DrizzleGig/magua-desktop/d8c3486c4b03413bf904cdb2252c8191b8c32690/assets/magua-chat-zh.gif)](https://github.com/DrizzleGig/magua-desktop/blob/main/README.zh.md#demo-chat)

- [写长篇和同人](https://github.com/DrizzleGig/magua-desktop/blob/main/README.zh.md#demo-book) · 为同一次重逢试写两个结局，对照原稿再决定保留哪一版。[看同人分支与 Skill 创作](https://github.com/DrizzleGig/magua-desktop/blob/main/README.zh.md#demo-studio)
- [让 Agent 帮忙](https://github.com/DrizzleGig/magua-desktop/blob/main/README.zh.md#demo-agent) · 把出门清单里最重要的一项存成待办，办完打勾。
- [看 Android 跨应用实测](https://github.com/DrizzleGig/magua-desktop/blob/main/README.zh.md#demo-boat) · 手动开启操作引导并确认步骤后，麻瓜可以去系统时钟查东京时间、去设置查看亮度，途中可暂停或停止。

[Windows · macOS · Android · iPhone 公开测试版](https://github.com/DrizzleGig/magua-desktop/blob/main/README.zh.md#downloads)　[安装指南](https://github.com/DrizzleGig/magua-desktop/blob/main/README.zh.md#install) · [iPhone 个人签名](https://github.com/DrizzleGig/magua-desktop/blob/main/README.zh.md#iphone-20019)

<a id="agent-tools"></a>

## Agent 开发工具

重写文件导出功能时，我会先问三个问题。这三款工具都能单独用。

**用哪个模型合适？**<br>
[agent-model-advisor](https://github.com/DrizzleGig/agent-model-advisor) · [离线页](https://github.com/DrizzleGig/agent-model-advisor/releases/latest) · [npm](https://www.npmjs.com/package/agent-model-advisor)<br>
在本地比较 Codex 和 Claude Code 的模型、思考档位与预计用量。工具只给建议，由你决定是否发送任务。

**谁改代码，谁写测试？**<br>
[agent-rolecast](https://github.com/DrizzleGig/agent-rolecast) · [下载](https://github.com/DrizzleGig/agent-rolecast/releases/latest) · [npm](https://www.npmjs.com/package/agent-rolecast)<br>
把实现和测试拆开，逐项核对 Codex 或 DSH 能读写哪些文件。确认后单独启动，返工时可以逐块比较和采纳。

**为什么还保留旧格式？**<br>
[agent-beat](https://github.com/DrizzleGig/agent-beat) · [快速上手](https://github.com/DrizzleGig/agent-beat#try-it) · [npm](https://www.npmjs.com/package/agent-beat)<br>
从改过的文件查到当时的选择和依据，也可以换个方案再比较。支持 CLI、MCP 和部分编辑操作的写入前检查。

<a id="dsh-plugins"></a>

## DSH 小说插件

在 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 里写长篇，可以从独立工作台 **[dsh-novel-kit](https://github.com/DrizzleGig/dsh-novel-kit)** 开始。它把章节计划、剧情选择、记忆、文风和同人设定放在一起。只想解决一个问题，也可以按需选装。

- **连载到一半，前面改了怎么办？**　[剧情拍板](https://github.com/DrizzleGig/dsh-novel-beat) · [记忆与伏笔](https://github.com/DrizzleGig/dsh-novel-fade) · [每章流程](https://github.com/DrizzleGig/dsh-novel-conductor)
- **角色在这一章知道多少？**　[原著核对](https://github.com/DrizzleGig/dsh-novel-fanfic) · [人物设定](https://github.com/DrizzleGig/dsh-novel-persona) · [角色试演](https://github.com/DrizzleGig/dsh-novel-character)
- **改完还是自己的写法吗？**　[文风简报](https://github.com/DrizzleGig/dsh-novel-voice) · [标点复核](https://github.com/DrizzleGig/dsh-novel-punctuation) · [AI 读者章评](https://github.com/DrizzleGig/dsh-novel-comment)
- **二创素材从哪里来？**　[找书](https://github.com/DrizzleGig/dsh-novel-free) · [游戏剧情](https://github.com/DrizzleGig/dsh-novel-game) · [明星和 CP 时间线](https://github.com/DrizzleGig/dsh-novel-idole)
- **专项创作**　[人物与场景视觉设定](https://github.com/DrizzleGig/dsh-novel-image) · [成熟主题写作（18+）](https://github.com/DrizzleGig/dsh-novel-adult)

[比较 15 款插件](https://drizzlegig.github.io/dsh-novel-kit/) · [查看 npm 包](https://www.npmjs.com/~drizzlegig) · [分享插件或 Skill](https://github.com/DrizzleGig/magua-market)

# SynthVCopilot SKILLS

作词、作曲编曲、Synthesizer V 调校。

> 本 SKILL 采用 Apache-2.0 + Commons Clause + 附加条款，**非开源**（source-available）。
>
> - **可以**：个人使用、公司内部使用、用于付费工作、自由修改、fork、分享
> - **可以**：产出物随便商用，作者不主张任何权利
> - **不可以**：转卖本 SKILL、打包进付费产品/服务/插件市场
>
> 产出物为 AI 辅助生成。请按所在平台或机构的要求披露 AI 参与；
> 作者不对任何产出物负责，也不为其背书。

## 内容

| 目录 | 覆盖 |
|---|---|
| [`lyric-writing/`](lyric-writing/) | 押韵与韵脚、倒字与咬字、意象与修辞、结构与叙事、语体与国风 |
| [`composition-arrangement/`](composition-arrangement/) | 乐理与和弦进行、律动与鼓组、配器与音色、段落结构、电子编曲 |
| [`synthv-tuning/`](synthv-tuning/) | Pit 音高线、语气与强弱、咬字与音素、拆轨与拆音、声库与参数、风格化调声 |
| [`synthv-agent/`](synthv-agent/) | 驱动 synthv-agent-bridge（本地 MCP/stdio 桥）安全操作 SynthV Studio 2 的运行手册：六工具工作流、Context/Guard、唱法 onboarding、安全写入不变量、乐谱导入、Demo 协议 |
| [`sv-copilot/`](sv-copilot/) | SV Studio 1 上通过 DLL pipe + Harmony Bridge 双通道驱动的运行手册（smart export、Harmony 读写、CMD Lua 通道、音频处理、项目生成等 11 个工具） |
| [`harmony-bridge/`](harmony-bridge/) | SV Studio 1 上纯文件桥（Harmony Bridge）协议参考：session 发现、项目状态读写、CMD Lua 通道、常见任务示例 |

`sv-copilot` 与 `harmony-bridge` 面向 SV Studio 1，来自迁移前的原型仓库，未按其余四个 skill 的规范重新精炼。

每个目录：`SKILL.md` 主文件，`references/` 分主题详解，`examples/` 完整实例。`synthv-tuning` 管「怎么调才好听」，`synthv-agent` 管「怎么把决定好的改动安全写进 SynthV」。

## 两个输入

开工前先确定两件事，用来决定介入方式：

| 输入 | 作用 |
|---|---|
| **身份** | 决定用什么术语、交付成什么形态 |
| **储备** | 决定介入多深：教学 → 引导 → 辅助 → 自主完成 |

没给就问一句，不想答走默认。用户随时可以切换。

创作主体是人，AI 承担技术负担。「自主完成」指自主完成技术性劳动。
档位越高，产出物里 AI 的成分越大，发布时的说明义务也越重。

## 安装

按 [Agent Skills 规范](https://agentskills.io/specification)编写，纯 markdown，不依赖运行时特性。
三个目录互相独立，可以只装其中一个。

```bash
# Claude Code
cp -r lyric-writing ~/.claude/skills/

# Codex / Copilot CLI / Gemini CLI
cp -r lyric-writing ~/.agents/skills/

# 项目级
mkdir -p .claude/skills && cp -r lyric-writing .claude/skills/
```

## 许可

| 文件 | 内容 |
|---|---|
| [`LICENSE`](LICENSE) | Apache-2.0 全文 + Commons Clause v1.0 条件 |
| [`LICENSE-ADDITIONAL.md`](LICENSE-ADDITIONAL.md) | 附加条款，是 License 的组成部分 |

SPDX 标识符：`LicenseRef-SynthVCopilot-SKILLS`

许可文本以英文为准，中文说明仅供参考，冲突时以英文原文为准。

附加条款第 1(b) 条：**产出物不是本软件**。用这些 skill 写出来的歌词、编曲、调校工程，
商用、转让、出售均不受限制，作者不主张任何权利，也不承担任何责任。

# SynthVCopilot SKILLS

作词、作曲编曲、Synthesizer V 调校。

> [!IMPORTANT]
> **🎉 v2.0 重大更新公告：新增 Gemini 等原生音频模态支持（Audio-Capable Hosts）**
>
> 本版本正式引入面向 **Gemini** 等原生音频理解模型的听觉闭环能力：新增 [`synthv-audio-critique/`](synthv-audio-critique/) 技能，支持直接听审 SynthV 干声/伴奏、参考人声短窗扒腔、音频辅助 LRC/多轨逐字对齐及 A/B 响度校准复听；同时将 [`synthv-agent/`](synthv-agent/) 全面对齐至 SynthV 2.3.0 与 Bridge v0.3.2+。
>
> **🎉 v2.0 Major Release Announcement: Native Audio-Modality Support for Gemini & Audio-Capable Hosts**
>
> This release introduces closed-loop audio perception workflows tailored for **Gemini** and other audio-capable Agent hosts: adding [`synthv-audio-critique/`](synthv-audio-critique/) (direct dry/mix vocal critique, phrase-window reference breakdown, audio-assisted LRC/multi-track lyric alignment, and loudness-calibrated A/B re-listening) and aligning [`synthv-agent/`](synthv-agent/) with SynthV 2.3.0 and Bridge v0.3.2+.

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
| [`synthv-audio-critique/`](synthv-audio-critique/) | **音频能力宿主扩展**：直接听审 SynthV 捕获/导出干声与伴奏、参考人声短窗扒腔、音频辅助 LRC/多轨逐字对齐，以及 A/B 响度校准复听闭环 |
| [`synthv-agent/`](synthv-agent/) | 驱动 synthv-agent-bridge（本地 MCP/stdio 桥）安全操作 SynthV Studio 2 的运行手册：六工具工作流、Context/Guard、唱法 onboarding、安全写入不变量、乐谱导入、Demo 协议 |
| [`synthv-inject/`](synthv-inject/) | **可选**进程注入插件运行手册：当 Lua 桥做不到时（真正渲染/导出 WAV、枚举/点击 JUCE 界面、原生对话框），通过注入 DLL 完成高级操作。强大但脆弱、强版本绑定（SV1/SV2/Flat/Sharp 各需 Profile），**不含任何破解** |

每个目录：`SKILL.md` 主文件，`references/` 分主题详解，`examples/` 完整实例。`synthv-tuning` 管「怎么调才好听」，`synthv-audio-critique` 管「支持听音频的 Agent 如何听审诊断与做 A/B 复听闭环」，`synthv-agent` 管「怎么把决定好的改动安全写进 SynthV（同版本、安全桥）」，`synthv-inject` 管「桥够不到时的高级注入操作（可选、版本绑定）」。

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

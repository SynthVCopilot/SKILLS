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

| 目录 | 用途 |
|---|---|
| [`lyric-writing/`](lyric-writing/) | 中文歌词创作：押韵与韵脚、意象与修辞、结构与叙事、字数与咬字 |
| [`composition-arrangement/`](composition-arrangement/) | 作曲编曲：乐理与和弦进行、律动与鼓组、配器、段落结构、电子编曲 |
| [`synthv-tuning/`](synthv-tuning/) | Synthesizer V 调校：Pit 音高线、语气强弱、咬字与音素、拆轨拆音、风格化调声 |

每个目录里：`SKILL.md` 是主文件，`references/` 是按主题展开的深度内容，
`examples/` 是「问题 → 诊断 → 怎么改」实例。

## 怎么用

```bash
# 个人级（所有项目可用）
cp -r lyric-writing ~/.claude/skills/

# 项目级（只在当前项目可用）
mkdir -p .claude/skills && cp -r lyric-writing .claude/skills/
```

放好之后，聊到相关话题时会自动调用；也可以直接说「用 lyric-writing 帮我看看这段词」。

## 许可

| 文件 | 内容 |
|---|---|
| [`LICENSE`](LICENSE) | Apache-2.0 全文 + Commons Clause v1.0 条件 |
| [`LICENSE-ADDITIONAL.md`](LICENSE-ADDITIONAL.md) | 附加条款，是 License 的组成部分 |

SPDX 标识符：`LicenseRef-SynthVCopilot-SKILLS`

> Commons Clause 不是 SPDX 注册的 exception，写 `Apache-2.0 WITH Commons-Clause` 部分工具不认；
> 只写 `Apache-2.0` 会被扫描器误判成标准开源许可。所以用 `LicenseRef-` 前缀。

许可文本以**英文为准**，中文说明仅供参考，冲突时以英文原文为准。

附加条款里最要紧的是第 1(b) 条：**产出物不是本软件**。用这些 skill 写出来的歌词、编曲、
调校工程，商用、转让、卖钱都不受限制，作者不主张任何权利——相应地也不承担任何责任。

以上为对许可的通俗转述，非法律意见。

## 说明

涉及具体参数与操作时，以你手上软件的实际表现为准。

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

## 两个输入

三个 SKILL 开工前都会先确定两件事，用来决定介入方式：

| 输入 | 作用 |
|---|---|
| **身份** | 用户怎么定位自己（词作者 / 编曲 / 调校师 / 独立音乐人 / 学生 / 制作人 / 甲方）。决定用什么术语、交付成什么形态 |
| **储备** | 用户在该领域的知识与能力。决定介入多深：**教学 → 引导 → 辅助 → 自主完成** |

没给就问一句，不想答则走默认（独立音乐人 + 辅助档）。用户随时可以切换。

底线是**创作主体是人，AI 承担技术负担**——「自主完成」指自主完成技术性劳动，
不包括替用户决定作品要表达什么。储备低的用户尤其不直接给成品：
能让人独立走完一遍流程，比替他走一遍有价值。

档位越高，产出物里 AI 的成分越大，发布时的说明义务也越重。
细则见各 SKILL 的 `references/协作模式.md`。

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

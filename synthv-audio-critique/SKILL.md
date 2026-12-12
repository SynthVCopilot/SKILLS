---
name: synthv-audio-critique
description: 面向具备原生音频理解能力的 Agent 宿主的 Synthesizer V 听觉闭环技能。当 Agent 可直接听取本地音频文件或 MCP audio 内容块，且任务涉及「听审 SynthV 干声/混音质检、参考原唱音频扒腔并转化为调校参数、结合原唱音频做 LRC/双轨逐字歌词对齐、通过 Toneshuttle（synthv-toolbox）捕获片段做 Listen→Diagnose→Edit→Re-listen A/B 迭代精修」时使用。将主观听感与客观 DSP 指标（响度/削波/对齐）及 synthv-agent-bridge 确定性读写严格结合。
license: LicenseRef-SynthVCopilot-SKILLS (Apache-2.0 + Commons Clause + Additional Terms). LICENSE and LICENSE-ADDITIONAL.md have complete terms
metadata:
  author: SynthVCopilot
  version: "1.0"
---

# SynthV 原生音频模态听审闭环

本技能专为**支持原生音频理解的 Agent 宿主**设计。传统纯文本或截图工作流依赖用户口述听感或在 DAW 中截频谱图；当你具备直接听音频的能力时，应当把「听觉感知」与 **`synthv-agent-bridge`** 的确定性工程读写、**`synthv-tuning`** 的调校方法论、以及 **Toneshuttle（`synthv-toolbox`）** 的本地音频捕获/切片工具连成闭环。

> **能力定位**：音频理解负责“听感、咬字、情绪、技巧定性”；精确音高、blick 坐标、响度差/削波、指纹守卫仍以 Bridge 与客观指标为准，最后仍由用户拍板最终审美。

## 0. 协作模式与底线

沿用 `SKILLS` 统一的 **「身份 × 储备（教学 / 引导 / 辅助 / 自主完成）」** 协作模式与 AI 披露准则（详见 [`synthv-tuning`](../synthv-tuning/SKILL.md)）：
- 音频听审用于**替代用户的机械性听检轮次**（抓倒字、查电音、校咬字、做 A/B 自检），**不替代创作主体**。
- 在「自主完成」档位下，AI 最多自动推进少量收敛轮次后呈现清晰对比与结论；作品表达情绪与审美取舍仍由用户决定。

## 1. 三级音源优先级（从低摩擦到高摩擦）

按下列顺序获取可听片段，避免让用户反复手动导出整首歌：

1. **进程级直录（首选，免导出）**：若已连接 Toneshuttle 本地 MCP（`toolbox_internal` → `creative`），用 `capture_synthv_clip` 直接回环录制当前 SynthV standalone 正在处理的乐句（Windows WASAPI / macOS Core Audio Process Tap），可选 `includeInlineAudio: true`、`previewSampleRate: 16000`。
2. **用户已导出的局部干声 / 混音**：直接读取本地 WAV / MP3；若超过 20 秒，先切为短窗再听。
3. **参考人声 / 伴奏 / 原唱文件**：用于“听音扒腔”或“音频辅助歌词对齐”；同样必须先切片再逐句听审。

## 2. 乐句短窗与时间轴锚定纪律（严禁整首盲听）

**长音频整首直接听会丢失字级定位并消耗大量上下文。必须遵守：**

1. **短窗限制**：单次听审片段严格控制在 **8–20 秒**（1–2 个完整乐句，含句首气口与句尾收音）。若源文件更长，先调用 Toneshuttle 的 `toolbox_internal` → `creative.slice_audio_clip`（上限 30 秒，携带 `includeInlineAudio: true` 时上限 20 秒并自动控制体积在 1 MiB 以内）。
2. **时间轴锚定**：听之前先经 `synthv-agent-bridge` 的 `sv_query` 调用 `convert_time`（秒 ↔ blick）和 `get_phrase_context`（带 `contextMode: "writeIntent"`），建立一张精确对照表：
   - `音频区间 [startSeconds, endSeconds]` ↔ `trackIndex / groupIndex` ↔ `noteIndex` ↔ `歌词` ↔ `音素` ↔ `当前参数/唱法`。
3. **双轨对照原则**：调声精修至少听两遍——**干声单独听**（抓音素、音头、电音、尾韵、接缝），**带伴奏听**（查频段打架、响度埋没、律动抢/拖拍、情绪档位匹配）。

## 3. 四步听觉闭环（Listen → Diagnose → Edit → Re-listen A/B）

```text
[1. 捕获/切片短窗] ──▶ [2. 听审定性 + 时间锚定]
        ▲                        │
        │                        ▼
[4. 校准响度后 A/B 复听] ◀── [3. 经 Bridge 单步守卫写入]
```

1. **Listen（捕获基线 A 并锚定）**：
   - 保持 SynthV 处于 `stopped` 状态再调用 `capture_synthv_clip`（捕获器会自动跳转、播放、停播并恢复播放头）；或用 `slice_audio_clip` 切出待检短窗。
   - 听完后必须用**具体到字/音符序号/秒数**的语言写下诊断（例如：“第 3 字‘风’音头下沉带出明显生硬滑入；第 6 字‘开’的 `ai` 尾韵 `i` 拖过半拍导致咬字糊”），禁止空泛评价。
2. **Diagnose（按映射表译为参数）**：
   - 对照 [`references/听觉直诊与Bridge映射.md`](references/听觉直诊与Bridge映射.md) 确定最小改动集合。
   - **单轮聚焦**：一轮只修 1–2 个主导听感问题（例如先定音头与尾韵，再调动态与气声），避免同时乱改 5 个参数导致 A/B 无法归因。
3. **Edit（Bridge 守卫写入）**：
   - 使用同一会话新鲜 `contextId` 与 `guardToken` 调用最小动作（同组多维度联动优先 `apply_group_tuning`，单类微调优先 `set_note_phoneme_properties` / `set_automation_points` / `edit_notes` / `add_pitch_controls`）。
   - 严格遵守 `synthv-agent` 规则：**绝不为咬字在短语内音符之间制造微小正间隙**；**绝不靠听音猜未触碰唱法（Vocal Mode）名**。
4. **Re-listen A/B（消除响度偏置后再复听）**：
   - 写入返回 `verified: true` 后，重新捕获同时间区间作为候选 B。
   - **必须先调用 `compare_synthv_clips` 读取 `loudnessDeltaDb` 与 `clippedSampleRatio`**——人耳天然偏好更响的片段，若 B 仅是比 A 响 1–2 dB，不得误判为“表现力变好了”。确认无削波且排除响度偏置后，再双耳复听确认目标缺陷是否消除、是否引入新瑕疵（如咬字变吞或电音感）。
   - **收敛停机规则**：同一短窗连续改进 **最多 3 轮** 仍未收敛（或指标退化），立即停止自动迭代，给出 A/B 差异摘要与建议备选方案交由用户裁决或撤回。

## 4. 听觉定性 vs 确定性数据分工

| 判断对象 | 由音频理解负责 | 由 Bridge / 工具链确定性读取负责 |
|---|---|---|
| 音准与音符坐标 | 听出走调感、音头滑入/音尾拖音是否自然 | `get_phrase_context`、`get_computed_group_data` 的精确 MIDI 音高、blick 与秒数 |
| 咬字与发音 | 听出倒字（像另一个字）、吞辅音、尾韵太散、齿音刺耳 | `get_note_phoneme_data` 的音素序列、时值、强度与 `phonesetOverride` |
| 音色与动态 | 听出卡痰、金属电音感、干瘪/刺耳、气息衔接违和 | `get_group_voice`、`get_automation` 的 `definition.range` 实时范围与控制点 |
| A/B 变化幅度 | 判断“更好听还是更假” | `compare_synthv_clips` 的 `loudnessDeltaDb`、`peakDeltaDb`、`alignedLagMs`、`similarityPercent` |
| 歌手与唱法 | 听出当前音色偏向哪种风格（仅作参数参考） | **人工 onboarding**（官方 API 无法读取歌手名与未触碰唱法列表，严禁猜测） |

## 5. 两大高频专项流程

- **听觉直诊与 Bridge 参数映射**：见 [`references/听觉直诊与Bridge映射.md`](references/听觉直诊与Bridge映射.md)
- **参考人声短窗扒腔 & 音频辅助 LRC / 双轨逐字对齐**：见 [`references/原唱扒腔与LRC逐字对齐.md`](references/原唱扒腔与LRC逐字对齐.md)

## 6. 实操示例

- [`examples/01-听音修倒字与尾韵过长.md`](examples/01-听音修倒字与尾韵过长.md)
- [`examples/02-原唱扒腔与AB双轨复检.md`](examples/02-原唱扒腔与AB双轨复检.md)

# 听觉直诊与 SynthV Agent Bridge 动作映射

> 适用前提：已经通过 `capture_synthv_clip` 或 `slice_audio_clip` 拿到 8–20 秒短窗，并用 `convert_time` / `get_phrase_context` 将异常秒数对应到了具体的 `noteIndex` 与音素。

## 1. 高频听感问题速查表

| 编号 | 听到的症状（干声 / 混音） | 鉴别要点（排除误判） | 优先读取核对 | 推荐 Bridge 写入动作与方向 | 复听验收标准 |
|---|---|---|---|---|---|
| 1 | **中文倒字**（字调被旋律/音头带偏，听像别的字） | 听清是**句首/字头滑入方向**与声调冲突，还是**前字尾音拉扯** | `get_phrase_context`、`get_pitch_controls` | 用 `set_automation_points`（`pitchDelta`）或 `add_pitch_controls` 抹平无参自带反向滑入；若因上声字（三声）需要微落再起，仅在前字尾部或本字辅音段给轻微下沉，元音起点回准 | 单独听该字声调辨识清晰，不歧义 |
| 2 | **无参音头自带生硬滑入/甩尾**（每字像机器人在“飘”） | 干声放慢听每个元音前 50–120 ms 是否有非预期 `pitchDelta` 拐弯 | `get_computed_group_data`（带音高采样）、`get_automation`（`pitchDelta`） | 用 `set_automation_points`（`pitchDelta`）或 `apply_expression_preset` 清理非预期拐弯；只保留主情绪需要的下沉音头 | 音头干净落稳，只在需要强调的字出现刻意过渡 |
| 3 | **咬字糊 / 辅音被吞 / 尾韵散开**（如 `ai` 的 `i` 太长、`ang` 鼻音太早进） | 区分是**声母太短/太弱**，还是**复韵母/鼻韵尾占太满** | `get_note_phoneme_data` | 用 `set_note_phoneme_properties`：① 重拍字微拉长首辅音时长并适度加 `strength`（如 `+0.15..+0.4`），弱拍字收短；② 压缩收尾音素（`i`/`u`/`n`/`N`）占比，保留辨字底线；不靠制造音符间隙解决咬字 | 歌词不看字幕也能听清，且不出现刻意切碎的断句感 |
| 4 | **AI 声库张力过零“发哑/卡痰”** | 低张力段落听到喉音发粘、粗糙或断层，常见于 `tension` 跨过 `0` 点附近 | `get_group_voice`、`get_automation`（`tension`、`toneShift`、`definition.range`） | AI 声库优先改用 `toneShift`（音区偏移）压低或抬高发声档位打底；必须用 `tension` 时把过零点画成平缓 S 形过渡（`interpolationMethod: "cubic"` on 2.3.0+），绝不在零点上下急跳 | 喉音卡顿消失，强弱过渡音色连贯 |
| 5 | **金属感 / 电音感 / 音色不自然** | 高频有塑料颗粒感或共振峰像变声器 | `get_group_voice`、`get_automation`（`tension`、`gender`、`breathiness`） | 检查是否 `tension` 顶满或 `gender` 偏移过大；回退过激 `tension`，用 `loudness` 补足响度差，收窄 `gender` 幅度；若仅个别字异常可先试 `generate_note_retake`（音色重唱） | 人声回复自然人声质感，伴奏中不刺耳 |
| 6 | **颤音像抽搐 / 机械等幅抖动** | 尾音颤音一上来就满幅，或频率过快/像采样漂移 | `get_track_notes`（音符颤音属性）、`get_automation`（`vibratoEnv`） | 先检查并清零采样声库自带颤音深度/关自动抖动（`edit_notes` 更新音符属性）；再用 `vibratoEnv` 画“淡入 → 稳态 → 淡出”包络，或 `apply_expression_preset`（`vibrato`） | 颤音从自然直音推进、幅度先小后收 |
| 7 | **高音挤卡 / 换声区撕裂** | 进入高音突然挤嗓、单薄或亮得发劈 | `get_phrase_context`、`get_automation`（`toneShift`、`voicing`、`breathiness`） | 若需假声/气声混声过渡，微降 `voicing`、微升 `breathiness` 或下调 `toneShift` 调用柔和音区；必要时先确认音符歌词本身是否属于极窄闭口元音，经用户确认后再调同义近音词 | 高音进入顺滑，不破音、不刺耳 |
| 8 | **呼吸音（气口）撞到下字辅音 / 太假** | 吸气声后半段和下一字爆破音/擦音叠在一起，像抢气 | `get_phrase_context`、`get_automation`（`loudness`） | 单独音符组的呼吸音缩短尾端并留出极短喘息空档；用 `set_automation_points`（`loudness`）给呼吸音画柔和收尾，不在呼吸音上画 Pit（纯噪波无效） | 换气自然，下字字头清脆不被淹没 |
| 9 | **多引用或拆轨拼接处“断层 / 音量跳变”** | 两个音之间突然换了一个人格或音量掉半格 | `get_phrase_context`、`get_track_mixer`、`get_automation`（`loudness`） | 核对目标音符组是否被多处引用共享（遵守 `sharedGroupPolicy`）；用 `loudness` 交叉平滑或调整对应 `pitchDelta` 衔接；确认 2.3.0+ 轨道 `fx` 差异 | 听不出明显拼接缝隙 |
| 10 | **干声很好但配伴奏就埋没 / 打架** | 伴奏一进来主唱发闷、被吉他/合成器挡住或律动不贴 | `get_track_mixer`、`get_phrase_context`、`get_time_axis` | ① 若是律动微抢/拖拍，用 `transform_notes` 或 `humanize_notes` 在不制造非法缝隙的前提下微调重拍对齐；② 若是中低频发闷，先检查是否 `toneShift`/`gender` 压太暗、`tension` 太低，微调动态轮廓抬出存在感，同时向用户提示混音/编曲侧让频建议 | 配伴奏听清歌词主干，主唱稳定站在靠前位置 |

## 2. 写入参数安全底线（V0.3.2 / SynthV 2.3.0+）

- **绝不硬编码自动化上下限**：写 `tension`、`breathiness`、`loudness`、`toneShift`、`pitchDelta`、`vibratoEnv`、`voicing`、`gender`、`mouthOpening`、`rapIntonation` 前，一律以同一次新鲜读取的 `definition.range` 为准（例如 SynthV 2.3.0 上 `tension` 为 `±2`）。
- **善用单 Undo 原子批处理**：同一音符组内联动改 Voice/唱法 + 音符属性/音素 + 多条自动化曲线时，优先单次调用 `apply_group_tuning`，确保全部改动落在同一条 SynthV 撤销记录里。
- **唱法（Vocal Mode）只在已 onboarding 后使用**：音频能告诉你“需要更气声还是更实”，但各声库的唱法标签名（如 `Soft` / `Power` / `Airy` 等）必须由用户从面板给出；未给出前只调通用 Voice 参数、Pit 与音素。

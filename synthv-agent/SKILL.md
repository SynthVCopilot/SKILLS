---
name: synthv-agent
description: 通过 synthv-agent-bridge（本地 MCP/stdio 桥）实际操作 Synthesizer V Studio 2 Pro 工程的运行手册。当需要让 Agent「连上 SynthV、读工程/轨道/音符/选区/自动化、做带指纹守卫的安全写入、增删改音符与歌词、设置调式与插值、调唱法（Vocal Mode）与音素/X-SAMPA、画 Smart Pitch、生成 Retake、导入本地 MusicXML/MIDI、跑《小星星》Demo、开启省 token 模式」时使用；也就是把 synthv-tuning 或 synthv-audio-critique 里决定好的「怎么调」落到 SynthV 里的执行层。用户说「连接 SynthV」「读一下当前工程」「把选中的音符…」「运行 Demo」「导入这个 midi」「sv_status / sv_query / sv_command」时适用。本技能只管「怎么安全地驱动桥」；具体的调声审美与手法见 synthv-tuning，音频听审闭环见 synthv-audio-critique。
license: LicenseRef-SynthVCopilot-SKILLS (Apache-2.0 + Commons Clause + Additional Terms). LICENSE and LICENSE-ADDITIONAL.md have complete terms
metadata:
  author: SynthVCopilot
  version: "1.1"
  bridge: SynthVCopilot/synthv-agent-bridge (v0.3.2, protocol v3, six-tool surface)
---

# SynthV Agent 运行手册

这份技能是 **synthv-agent-bridge** 的驾驶手册。桥本身只做确定性执行——它不解析 `.svp`、不开网络端口、不自己调 AI API。**艺术判断在 Agent，机械执行在桥。** 你负责「为什么改、改哪里、改多少」；桥的 TypeScript MCP 层和 Lua 执行层负责把这个明确决定紧凑、当前化、校验、可撤销地落地；SynthV 存结果；用户做最终听感裁决。

> 「怎么调才好听」在 **`synthv-tuning`**；「怎么直接听音频闭环诊断」在 **`synthv-audio-critique`**。本手册只讲「怎么把决定好的改动安全地写进 SynthV」。

## 0. 架构与前置

```text
本地 stdio MCP 宿主
        │ MCP over stdio
        ▼
TypeScript MCP server (dist/src/cli.js)
        │ 关联式 JSON 文件 IPC（协议 v3）
        ▼
SynthVAgentBridge.lua（常驻）
        │ SynthV 脚本 API
        ▼
打开着的 Synthesizer V Studio 2 Pro 工程
```

前置：Synthesizer V Studio **2 Pro 2.1.2+**（已在 **2.2.1 / 2.3.0** 上验证）、Node **20.10+**、支持本地 stdio 的 MCP 宿主。桥仓库自带项目级配置示例（如 `.codex/config.toml` 与 `.mcp.json`），统一启动命令为 `node dist/src/cli.js`。

装桥/连桥/诊断的完整步骤交给桥仓库的 Quickstart 与 `npm run doctor`，不在本技能重复。

## 1. 六个稳定工具（全部动作从这里进）

公开 MCP 面只有六个工具；每个具体 SynthV 动作的 schema 由 `sv_describe` **即时**返回，不塞进上下文。

| 工具 | 用途 |
|---|---|
| `sv_status` | 读连接、Session、宿主能力、trace、组件构建一致性状态（`bridge`/`host`/`ping`/`reload`/`diagnostics`）。 |
| `sv_describe` | 列动作 / 返回某个 Query·Command·UI·Review 动作的紧凑 schema。 |
| `sv_query` | 跑只读投影（17 个读动作）；带 `contextMode: "writeIntent"` 时创建写上下文。 |
| `sv_command` | 跑校验过的编辑、删除、克隆、导入与有界批处理（39 个动作定义，其中 7 个因稳定性禁用）。 |
| `sv_ui` | 控制选区、视口、剪贴板、对话框、吸附、坐标、播放（9 个界面动作）。 |
| `sv_review` | 仅 `operation: "status"`，只读查询可选原生连接侧栏的运行时状态；从不读写工程数据。 |

**标准写入序列：**
1. 短语调校前，紧邻编辑调用 `get_phrase_context`；改 Group Voice / 唱法（Vocal Mode）时用**不带 locator** 的 `get_group_voice` 命中当前钢琴卷帘 Group；其它工作只读将要改的那个对象。
2. 构造一个小的、可复核的改动（先向用户简短展示拟改计划）。
3. 复用该次新鲜 `writeIntent` 读取返回的 `contextId`（以及需要的 note/curve `guardToken` 或完整指纹）。
4. 调**能完成该改动的最小写工具**：一遍能改完同一音符组的 Voice/唱法 + 音符/音素 + 多条自动化时优先 `apply_group_tuning`；单类局部改动用 `edit_notes`、`transform_notes`、`set_note_phoneme_properties`、`set_automation_points` 等。
5. 遇到任何 `STALE_*` 或 `SYNTHV_SESSION_CHANGED` 就**重新读取**，不要猜。

一次紧凑读喂一整批相关改动。只改了 Group Voice，就别重读整首歌来刷新 `contextId`。

索引一律 **1-based**（对齐 SynthV Lua API）；音符/自动化坐标默认是 group-local blicks（每四分音符 `705,600,000`，除非字段明确写 `absolute`）；播放位置和 `*Seconds` 字段单位是秒。

## 2. Context 与 Guard（省 token、防串改的核心）

- `sv_query` 带 `contextMode: "writeIntent"` 才能为随后的 `sv_command` 铸出写能力 Context；只带 locator 的 `readOnly` Context **不授权写**。
- `contextId` 只在 Node 内存里存 locator 与并发守卫，**绑定目标 kind 与来源 scope**。用不兼容的动作复用它、或和冲突的显式 locator/guard 混用，会以 `CONTEXT_SCOPE_MISMATCH` **fail closed**，不会静默改目标。
- 紧凑读返回短的不透明 `guardToken`（只活在当前 MCP 进程），代替冗长 `fingerprint`；`set_note_phoneme_properties`、`set_automation_points`、`apply_group_tuning` 等都能直接使用，桥在触达 file IPC 前自动解回完整指纹。
- **Session 变了会怎样：** MCP v3 检测到 SynthV/Bridge session token 变化，会清掉所有 Context 和 Guard。此后写会返回 `SYNTHV_SESSION_CHANGED`——**不要重试旧 `contextId`/guard**，重读目标、用新鲜 context 重建写。读可以直接进行并报 `sessionReset`。`UNKNOWN_GUARD_TOKEN` 或被逐出同样要重读。

`responseMode: "compact"` 可用于 `get_note_phoneme_data` / `get_automation` / `sample_automation` / `set_note_phoneme_properties` / `set_automation_points`；短语调校优先 `get_phrase_context`（可无选区定位当前 Group，按 `include` 合并 `notes`、`voice`、`automation`、`analysis`、`recommendations`、`pitchAnalysis`、`selection`、`diagnostics` 于一次请求，嵌套指纹自动降为短 `guardToken`）。响应超约 20,000 字符的无界默认 Query 会带收窄指引失败，而不是淹没上下文。

## 3. 唱法（Vocal Mode）onboarding —— 官方 API 的硬限制

SynthV 官方脚本 API **读不到当前歌手身份，也枚举不出未触碰的默认唱法名与参数**。因此：

- **只有当请求会用到或修改唱法时**，在第一次这类写入前，请用户：① 在 SynthV 里选中目标 Note Group；② 选定/指派它的 Vocal（歌手/声库）；③ 然后**截图完整唱法面板**，或**逐字打出每个唱法名**（保留拼写大小写）。
- 不依赖唱法的显式机械编辑（改时值/音高/音素长度等）**不需要**这个交接。
- 歌手没选定，唱法名不会出现。**不要猜唱法名**，也不要在拿到信息前做依赖唱法的写入。
- **换 Vocal 后**必须重新提供完整面板截图或全部唱法名，**绝不复用上一个 Vocal 的列表**。
- 若没有合适 Group 或唱法还看不见，可（让 Agent）在无害位置的一个临时非主 Note Group 里建一个临时音符，选中它和它的 Vocal，再截面板——这是普通请求下唯一的 bootstrap 例外。
- 用一句话向用户解释这个官方限制即可。

> 若需要跨 Group 复制已存储的歌声设置，可使用实验性动作 `copy_group_voice`（合并参数与唱法轴，不重置未覆盖字段，但**不能读取或复制歌手身份**，仍需先在 SynthV 手动选好歌手）。

中文交流时，首次出现写作 `唱法（Vocal Mode）`，之后用 `唱法`；除非必须引用 SynthV 原标签，不要在面向用户的中文里裸用 `Vocal Mode`。

## 4. 安全写入的不变量

- 音符 edit/delete 必须带**当前指纹**。指纹含 group UUID、note index、onset、duration、pitch、detune、lyrics、phonemes、language、musical type、pitch mode、rap accent、retake count、note attributes——防止把旧计划套到用户已改过的音符上。单批 `edit_notes`/`delete_notes` 虽然协议上限 512 音符，但 SynthV 对超大批次较脆弱，建议单批控制在约 **60 个音符**以内。
- **Note Group 内容是跨所有 reference 共享的。** 内容写（含音符、歌词、音素与 2.3.0+ 的 Group `scale`）默认 `sharedGroupPolicy=reject`；当新鲜 reference count > 1，必须显式传 `sharedGroupPolicy: "allowAllReferences"` 并给出匹配的新鲜 `expectedReferenceCount`。offset、mute 等 reference-local 字段不受此限。
- **当前已禁用的 7 个原生高风险动作**（曾导致 SynthV 2.2.1 原生崩溃，请求在到达 SynthV 前即以 `EXPERIMENTAL_CAPABILITY_DISABLED` 拒绝）：`clone_note_group`、`clone_track`、`clone_track_shell`、`create_harmony_track`、`apply_transaction`、`rollback_transaction`，以及带 `cloneIntent: "isolated"` 的 `clone_group_reference`。关联式引用克隆（`clone_group_reference` 且 `cloneIntent: "linked"`）仍可正常使用。不要围绕已禁用动作做方案设计。
- **音符连接规则（只对本次任务新建的音符）**：同一歌词短语内相邻音符必须严丝合缝——前一个的 end 等于后一个的 onset。除非用户或表演明确要求休止/断连，**绝不为了塑造发音制造微小正间隙**（会让 SynthV 渲染不出可用人声）；发音/咬字用音素时值·力度、Voice 或自动化去做。对**既有音符**（音符、歌词、onset、时值、间隙、休止）视为用户拥有的乐谱结构，除非用户明确要求那处结构改动，一律保留；来源不确定就当成用户所有。
- UI 控制动作必须返回 host 执行后的**实际状态**：选区写重读选区，视口写序列化结果导航态，播放返回当前状态/播放头。
- 不在 startup 或每次会话开始探测调参范围。默认区间：Group Voice loudness `-48..12`；Group Voice tension/breathiness/gender/tone shift `-1..1`（随宿主版本变化时以当前读回为准）；唱法 pitch/timbre/pronunciation 轴 `0..150`；phoneme position/activity `0..1`；phoneme strength `-1..1`；phoneme `leftOffset` 是有限秒数无桥侧界。自动化必须使用**同一次新鲜读回的 `definition.range`**，不要硬编码固定表（例如 SynthV 2.3.0 上 `tension` 为 `±2`）。

## 5. SynthV 2.3.0+ 运行时差异

当请求涉及以下能力时，先用 `sv_status`（`operation: "host"`）确认宿主版本：

- **轨道主音符组不可放音符：** `add_notes` 默认 `grouping: "ensureNonMain"`，目标若是轨道主 Group 会自动新建独立音符组；对主 Group 传 `grouping: "target"` 会被拒绝。
- **音符组调式（Scale）：** `list_note_groups`、`get_track_notes` 返回 Group `scale`（`{ root, type }`），`update_group` 可设置。`root` 仅用升号序列 `C`…`B`（如 `C#` 而非 `Db`），`type` 来自宿主 `SV:scaleTypes()`（如 `Major`、`NaturalMinor`、`Dorian`）；属于共享 Group 内容。
- **自动化曲线插值：** `set_automation_points` 在 2.3.0+ 支持 `interpolationMethod`（`linear`、`cosine`、`cubic`）。
- **音素与语言扩展：** 支持 `phonesetOverride`（对应 X-SAMPA 开关）、气嗓音素 `vf`（vocal fry），`languageOverride` 新增 `french`、`german`、`italian`、`portuguese`。
- **轨道混音器效果：** `get_track_mixer` 返回只读 `fx`（压缩、EQ、混响、房间），暂无写入动作。
- **音高自动模式：** 可读不可改；试图改动会在创建撤销记录前返回 `UNSUPPORTED_HOST_CAPABILITY`。

## 6. 首次连接须知 & 省 token 模式

会话里**第一次做工程改动性使用**时，简短告诉用户：
- 有可选的引导 Demo：回复 `运行《小星星》Demo。` / `Run the Twinkle Star demo.` 会创建并调校一个隔离示例，不动既有素材。
- AI 编辑前先存重要工作；桥写入进行时别改同一目标。
- 撤销或手动改过 Agent 将要改的目标后，Agent 只会紧凑重读那个目标；无关编辑不必重读。
- 一句话说明上面的唱法官方限制（仅当会用到唱法时）。
- 不展示固定的「使用说明」或「预检清单」；只问当前请求还缺的、用户拥有的决定；写前给一个小预览；新鲜读/守卫/预检/验证保持内部。只有当结果真的 `undoRequired: true` 才显示撤销指引。

用户可要**省 token 模式**：普通命令返回 `verified: true` 后，Agent 跳过额外的独立事后 `sv_query` 重读。新鲜目标读、桥侧全部校验、host 后置条件检查仍在；恢复读、UI 状态读、Demo 读**不跳**。描述它为「省掉多余的独立事后重读」，绝不说成「关掉验证」。

## 7. 本地乐谱导入（import-only，有界）

- 只解析**显式给出的绝对本地路径** `.xml` `.musicxml` `.mxl` `.mid` `.midi`，在 Node 里解析，**绝不解析 `.svp`**。
- 拒绝 URL、`.svp`、XML `DOCTYPE`/`ENTITY`、变化的 SHA-256、模糊/复调 lane、超 512 音符的导入。
- 先 `inspect_score_file`：返回 SHA-256 file guard 与可选 parts/voices/staves 或 tracks/channels，预览一条有界单音 lane，不改 SynthV。
- 必须 `rightsConfirmed: true`（用户确认有权使用）才 `import_monophonic_score`，经同一条守卫 `add_notes` 路径写入；**源 tempo 只汇报、不隐式套用**到工程。搜索结果、在线 URL、文件可得性都**不等于**授权。

## 8. 《小星星》Demo 协议（Agent 拥有的编排）

用户明确开启后，动手前先完整读桥仓库 `examples/twinkle-star-demo.json`，以它为乐谱·调校·安全·验证的唯一真源；不新增公开 MCP 工具，不把它的音乐决定挪进 TS/Lua。每阶段先打对应的本地化短标题，再至多一句状态，不暴露原始 MCP 载荷：
- `Demo 1/5` 检查连接与安全位置
- `Demo 2/5` 创建隔离 Note Group
- `Demo 3/5` 暂停做 Vocal 与唱法 onboarding（因官方 API 限制）
- `Demo 4/5` 用一个 `apply_group_tuning` 批处理施加全曲调校与音高曲线
- `Demo 5/5` 重读、验证、循环播放

Demo 只在既有内容之后创建并调校它**新建的非主 Group**，绝不动用户的轨/Group/音符/歌词/几何/自动化/mixer。创建乐谱后停下，请用户选中 Demo Group、选/指派其 Vocal、给出完整唱法面板，再自动继续。精确核算声明的 5 处短语间间隙，短语内不留间隙也不重叠。

## 9. 常见错误码速查

| 结果 | 含义 | 该做什么 |
|---|---|---|
| `STALE_*` | 目标在读之后被改 | 重读目标，用新指纹重建 |
| `SYNTHV_SESSION_CHANGED` | SynthV 重启/桥热重载，缓存已清 | 别重试旧 context/guard，重读 |
| `UNKNOWN_GUARD_TOKEN` | guard 被逐出或过期 | 重读目标 |
| `SHARED_GROUP_WRITE` | Note Group 被多个 Reference 共享 | 先确认是否改全部引用（`allowAllReferences` + `expectedReferenceCount`） |
| `QUERY_RESPONSE_BUDGET_EXCEEDED` | 单次读取响应过大 | 缩小时间范围、分页或减少 `include` 字段 |
| `HOST_POSTCONDITION_FAILED` | host 未保留请求值（量化/忽略/老 Voice） | 若 `undoRequired` 先撤回一次，再重读并换路径 |
| `UNSUPPORTED_HOST_CAPABILITY` | 如 `setPitchAutoMode` 该 host 不支持 | 不要重试，告知版本限制，撤销记录未创建 |
| `EXPERIMENTAL_CAPABILITY_DISABLED` | 属于已禁用的 7 个高风险动作之一 | 改用稳定替代路径（如 `cloneIntent: "linked"` 或单步写入） |
| `BUILD_MISMATCH` / `PROTOCOL_MISMATCH` | Node 与 Lua 组件版本不一致或非 v3 | 让用户 `npm run update`、SynthV 重新扫描并重启 Bridge 与宿主 |

## 10. 当前边界（别向用户误报能力）

- 一次只能有一个请求在途；客户端超时是**模糊**的——SynthV 可能仍在完成，读当前工程再决定是否重试写。
- 当前稳定面**禁用**了 7 个动作：`clone_note_group`、`clone_track`、`clone_track_shell`、`create_harmony_track`、`apply_transaction`、`rollback_transaction`，以及 `clone_group_reference` 的 `isolated` 变体；`clone_group_reference`（`linked`）可用，`copy_group_voice` 为实验性可用。
- 官方脚本 API **不暴露**：Undo 命令、工程保存、音频渲染、按显示名选声库、读 Vocal 身份、Voice Panel scale/mode。撤销要用户点主编辑器再 Ctrl+Z（或 Edit>Undo）。
- Retake API 不枚举 Take ID、不暴露活动 Take ID；桥只激活/删除默认 Take 或它自己生成并记录的 ID。
- 可选原生侧栏（`sv_review`）仅为只读连接状态监控，不收集或执行编辑。
- 桥尚未对每个 SynthV 2.x 补丁与每个声库验证过。

## 11. 音频能力宿主的扩展闭环

当当前 MCP 宿主具备原生音频理解能力，且配合 Toneshuttle（`synthv-toolbox`）的本地 MCP 接口（`toolbox_internal` → `creative`）时，可把“盲写参数”升级为“读 → 写 → 捕获/切片 → 听审 A/B 复检”：

1. 用 `sv_query`（`convert_time`、`get_phrase_context`、`get_computed_group_data`）把待检查乐句锁定到精确秒数区间 `[startSeconds, endSeconds]`。
2. 先捕获基线：调用 `toolbox_internal` 的 `creative.capture_synthv_clip`（可选 `includeInlineAudio: true`、`previewSampleRate: 16000`；或由用户提供本地 WAV 并用 `creative.slice_audio_clip` 裁成 8–20 秒短窗），注意捕获期间 Bridge 播放头由捕获器自动驱动、完成后恢复。
3. 直接听审捕获短片（遵循 **`synthv-audio-critique`** 的诊断映射），经 `sv_command` 做一轮小步写入。
4. 再次捕获候选片段并用 `creative.compare_synthv_clips` 核对 `loudnessDeltaDb` / `clippedSampleRatio`，排除响度偏置后再复听确认。

## 12. 例子（更多见桥仓库 examples/prompts.md）

```text
读当前 SynthV 工程，汇总每条轨、Group、Voice 与音域。
```
```text
读当前钢琴卷帘选区，先展示计划改动，再只把最后一个音符延长半个四分音符。用最新一次读回的指纹。
```
```text
读当前 Group 的响度自动化，在选中短语上加一段柔和的 3 dB 渐强，不删该范围外的点。
```
```text
把当前音符组的调式设为 D Dorian；若该音符组被多个引用共享，先提示我确认再使用 allowAllReferences。
```
```text
读取第 1 轨的音符组 1 并在第 2 轨创建一个关联引用副本（cloneIntent: "linked"），放在第 33 拍位置。
```
```text
在不编辑 SynthV 的前提下检查 D:\scores\melody.musicxml：展示可选 part/voice/staff、overlap、SHA-256 与音符预览。在我确认有权使用前不要导入。
```
```text
运行《小星星》Demo。
```

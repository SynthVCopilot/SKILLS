---
name: synthv-inject
description: Synthesizer V Studio 的**可选**进程注入插件运行手册——当官方 Lua 脚本 API 做不到时（真正渲染/导出为 WAV、枚举/点击 JUCE 界面、处理原生对话框），通过把一个 DLL 注入 SV 进程完成高级操作。当用户要「用注入插件导出/渲染音频、smart export、枚举 SV 界面元素、无焦点点击按钮、自动处理弹窗、触发 Harmony 快捷键」，或问 sv_smart_export / sv_bounce / DLL 管道 / 注入 / 兼容不同 SV 版本(SV1/SV2/Flat/Sharp) 时使用。这是强大但脆弱、强版本绑定的能力，**不包含任何破解**，只借鉴了注入模拟技术。与 synthv-agent（安全的同版本 Lua 桥）互补：桥够用就别注入，注入是够不到时的最后手段。
license: LicenseRef-SynthVCopilot-SKILLS (Apache-2.0 + Commons Clause + Additional Terms). LICENSE and LICENSE-ADDITIONAL.md have complete terms
metadata:
  author: SynthVCopilot
  version: "1.0"
  status: 可选高级插件（版本绑定，需按版本校准）
---

# SynthV 注入插件 运行手册

一个**可选的、强大的、带兼容层的**插件：把一个 DLL 注入 Synthesizer V Studio 进程，完成官方 Lua 脚本 API 够不到的高级操作。**不是常规路径**——能用 [[synthv-agent]] 的 Lua 桥（同版本、安全、可撤销）就用桥；只有当任务需要"桥做不到的事"时才动注入。

> **底线（务必先读）**：我们只做两件事——**把兼容做好**（能在用户的 SV 安装上稳定工作，不管那安装是什么状态）和**我们自己的扩展功能**。我们**不制作、不分发、不依赖任何破解**；技术上只逆向借鉴了"注入模拟"方法（加载器如何挂起启动并注入 DLL），与破解无关。**用户拿自己的软件做什么——破解、打补丁、改我们的插件——都是用户自己的事，我们不碰、不评判、不干预。** 代码里的 `obsidian.dll`/`obsidian.exe` 是第三方补丁、**不属于本插件**，我们不携带不注入；用户自己的安装里若已存在，插件只是**兼容共存**，既不依赖也不评价。

## 1. 为什么需要注入（Lua 桥做不到的事）

SV 官方 Lua 沙箱 API **没有**这些能力，注入进程内才能做到：

| 能力 | Lua 桥 | 注入插件 |
|---|---|---|
| 读写音符/参数/唱法（同版本） | ✅（首选） | 也能，但没必要 |
| **真正渲染/导出为 WAV** | ❌ | ✅ **核心价值** |
| 枚举 JUCE 界面元素（按钮/输入框/坐标） | ❌ | ✅ `list_ui` |
| **无焦点**点击/填充/拖拽/滚动界面 | ❌ | ✅ |
| 处理原生对话框、自动确认 | ❌ | ✅ `auto_handle` |
| 读任意进程内存（轨道/采样率/bounce 标志） | ❌ | ✅ |

**渲染/导出**是注入相对 Lua 的不可替代能力——CVRS 跨版本桥要的那个 wav，最终就得靠它（见 [[synthv-agent]] 生态里 CVRS 的渲染缺口）。

## 2. 稳定路线：注入模拟 + 自建 hook 导出（混合）

这个插件有过**多个尝试变体**，最稳定的是两者混合：

1. **注入 = 逆向"注入模拟"加载器**：像一个加载器那样挂起启动 SV → 注入我们的 DLL → 恢复运行（或附加到已运行的 SV）。技术源自逆向，**不含破解**。
2. **导出 = 我们自建的 hook 导出函数**：直接 hook / 调用 SV 内部的渲染导出函数，把工程渲染落地成文件——**而不是**去模拟点击导出界面。

对照当前源码里的两条导出路径：

| 路径 | 实现 | 稳定性 |
|---|---|---|
| **hook 导出（目标）** | `execute_bounce` —— 现为占位桩(`INFRASTRUCTURE_READY`)，只验证能定位面板；**要补成真正 hook 内部导出函数** | 稳（版本校准后） |
| UI 驱动导出（回退） | `execute_export`/`execute_smart_export` —— 枚举界面、按"导出为文件"文本定位并合成点击、轮询输出目录判完成 | 脆（本地化文本+绝对坐标） |

**结论**：优先把导出做成 hook 内部函数；UI 驱动只作为无法 hook 时的兜底。

## 3. 架构与连接

```
launcher(注入模拟) ──注入──▶ sv_copilot.dll（在 SV 进程内）
                                   │ 命名管道 \\.\pipe\sv_copilot（magic 'SVCP'=0x50435653）
                                   ▼
                          编排层 / MCP(sv_* 工具) / pi-agent
```

- **管道协议**：消息模式管道，头 `{magic,type,size,seq}` + payload；单实例串行（一次一请求一响应，无并发）；先发 magic 头否则被丢弃。
- **注入两模式**：LAUNCH（挂起启动 SV→注入→恢复）/ ATTACH（`--attach [PID]`，注入已运行的 SV，按进程名 `synthv-studio.exe` 找 PID）。注入需足够权限，失败提示以管理员运行。
- **构建**：`build.bat`（MinGW/MSVC）或 `build_zig.bat`（zig cc，跨编译友好）。产物 `sv_copilot.dll` + `sv_copilot_launcher.exe`。

## 4. 能力清单（管道消息 / sv_* 工具）

| 消息 | 作用 | 备注 |
|---|---|---|
| `PING` | 探活 | **永远先调**确认 DLL 管道通 |
| `GET_STATE` | 采样率/bounce 标志/工程路径 | 直接读内存 |
| `GET_TRACKS` | 轨道名/索引/renderEnabled | 直接读内存 |
| `BOUNCE` | （目标）hook 内部渲染 → WAV | 现为占位桩 |
| `PREPARE_EXPORT` | 预检：轨道+采样率+导出按钮是否可见 | 只读 |
| `EXPORT` | 驱动"导出为文件"按钮 | UI 路径 |
| `SMART_EXPORT` | 一次性：存状态→设轨(写 renderEnabled)→导出→轮询 wav→还原 | **唯一推荐的导出入口** |
| `LIST_UI` | 枚举 JUCE 元素（类型/文本/坐标/`vtableRva`） | 见 §5 |
| `CLICK_UI`/`CLICK_POINT`/`FILL_UI`/`DRAG`/`SCROLL_UI` | 无焦点界面操作 | 见 `references/机制内幕.md` |
| `AUTO_HANDLE`/`DISMISS_NATIVE_DIALOG` | 自动处理/关闭对话框 | 受黑名单约束 |
| `GET/SET_BLACKLIST` | 危险操作黑名单 | 安全护栏 |
| `TRIGGER_HARMONY` | 读 settings.xml 快捷键触发 Harmony 桥脚本 | 打通与 Lua 桥的联动 |
| `ALLOW_FOREGROUND`/`UNLOAD` | 前台许可 / 卸载 DLL | |

标准导出流程：`PING` 确认连通 → `SMART_EXPORT`（给 trackNames/destFolder/prefix，`restoreAfter=1`）→ 拿回文件列表与大小报告用户。

## 5. 兼容性核心：vtableRva 与"逐版本特征"

**这是本插件最关键、也最脆弱的地方。** 插件靠**硬编码的 RVA/偏移/vtable/界面文本/坐标**在 SV 进程里定位对象——这些**全部随 SV 的具体二进制而变**。

- **`vtableRva`（语言无关锚点）**：每个界面对象首 8 字节是 C++ vtable 指针，减去 SV 模块基址 = 模块内相对偏移(RVA)。同一个类的所有实例 RVA 相同，且**与显示文本/语言无关**——按钮文本会因中/英/日或图标按钮而不可读，`vtableRva` 却能稳定标识它的 C++ 类。这是"文本未知时定位控件"的兼容手段。**但 RVA 只在同一二进制版本内稳定，绝不跨版本。**
- **逐版本依赖特征**：SV1 / SV2 / **Flat**（`synthv-flat.exe`，免费版）/ **Sharp** 是不同的可执行文件，各自有**不同的 RVA/偏移/vtable/界面文本/工具栏坐标**。一套硬编码只对一个构建有效，换版本即失效（枚举拿不到组件、或读到垃圾、或写坏 SV 状态）。
- **因此插件必须携带"逐版本 Profile"**：把 Desktop::instance RVA、panel vtable RVA、组件分类 vtable、结构体字段偏移、导出按钮文本、工具栏坐标等做成**按 SV 版本键控的配置表**，而不是编译期常量。新版本 = 用 Frida 重新逆向校准一份 Profile。

详见 `references/版本兼容.md`（逐版本 Profile 该含哪些字段、如何用 Frida 校准、SV1/SV2/Flat/Sharp 的差异面）。

## 6. 安全姿态

- **无焦点、不动物理鼠标**：点击/拖拽/滚动走 `PostMessage` 自定义消息 + `WH_GETMESSAGE` 钩子改写成原生 `WM_LBUTTONDOWN`，配合 IAT hook 让 `GetForegroundWindow` 恒返回 SV 窗口（使 JUCE `isActive()` 恒真），**不抢前台、不移动光标**。例外：文本填充用 `SendInput` 键盘、关原生对话框用物理鼠标点击——这两条会真实动键盘/光标。
- **黑名单硬拦危险操作**：默认拦 `Delete Track`/`Delete All`/`Clear Project`（精确匹配）；点击/填充前命中即拒。**注意默认项是英文——中文界面下要重设黑名单**，否则拦不住。
- **单写者**：管道单实例串行，一次一操作；写 `renderEnabled` 等直接改 SV 堆内存，版本偏移错会破坏工程状态——**务必先用对应版本 Profile 校准**。

## 7. 硬性边界（别向用户误报能力）

- `execute_bounce` 目前是**占位桩，不渲染任何东西**；真正导出走 `SMART_EXPORT`。
- `SMART_EXPORT` 的 `destFolder` **只用于轮询判完成，不重定向 SV 输出目录**——实际输出路径由 SV 导出设置决定。
- 导出完成判定 = "文件数不变且大小连续 2 轮稳定"，大文件/慢盘可能误判早停或超时。
- UI 驱动导出按硬编码简中"导出为文件"文本 + ~2560 宽绝对坐标，**非中文界面/换分辨率/换 DPI 即失效**。
- `TRIGGER_HARMONY` 依赖用户已给"Harmony 桥接"脚本配了快捷键。
- 20 轨上限截断大工程。
- **强版本绑定**：SV 更新/重编译 → 所有 RVA/偏移/vtable/坐标失效，需重新逆向。这不是 bug，是注入方案的固有代价。

## 8. 何时用注入、何时用桥

| 场景 | 用 |
|---|---|
| 读写音符/参数/唱法、同版本安全编辑 | **synthv-agent Lua 桥**（首选） |
| 渲染/导出 WAV、跨版本要 wav | **注入插件**（Lua 做不到） |
| 枚举/点击界面、处理弹窗 | 注入插件 |
| 不确定 | 先桥后注入；注入是"够不到时"的最后手段 |

参考：`references/机制内幕.md`（注入/hook/管道/UI枚举/导出的实现细节）、`references/版本兼容.md`（逐版本 Profile 与校准）。相关技能 [[synthv-agent]]（Lua 桥运行手册）、[[synthv-tuning]]（调声手法）。

# SV Copilot Skill

## Overview
SV Copilot controls **Synthesizer V Studio 1** (SV1) — a JUCE-based vocal synthesis DAW. Two communication layers:

1. **DLL pipe** (`\\.\pipe\sv_copilot`) — injected into SV process, provides smart export and Harmony hotkey
2. **Harmony Bridge** (file-based JSON protocol) — bidirectional project data sync via `{uuid}_out.json` / `{uuid}_in.json` / CMD channel

## Available Tools (11 high-level smart tools)

### Connection
- `sv_connect` — Check if DLL pipe is responding. **Always call first.**

### Export (smart — one call does everything)
- `sv_smart_export` — One-shot: save track state → set tracks → export → poll WAV files → restore. **Only export tool.**

### Harmony API (file protocol)
- `sv_harmony_session` — Check if bridge running, get session info + track renderEnabled + note counts
- `sv_harmony_toggle` — Start/stop Harmony bridge via configured hotkey
- `sv_harmony_read` — Read full SV project state from `{uuid}_out.json`
- `sv_harmony_write` — Write modified JSON to `{uuid}_in.json` (applies in 1-3s)
- `sv_harmony_cmd` — Execute Lua code inside SV Studio (full API, no modal dialogs)

### Audio Processing
- `ffmpeg` — Run FFmpeg commands (convert, trim, mix, extract segments). Uses ffmpeg-static or system PATH.

### AI Models
- `download_model` — Download Whisper/HuggingFace models with resume. Cached to `~/.cache/sv-copilot/models/`.
- `stt` — Speech-to-text via whisper.cpp. Requires model downloaded first. Returns transcribed text.

### Project Generation
- `sv_generate_project` — Generate complete SVP project with lyrics + pitches, write to Harmony `_in.json`. Pass notes array with lyrics, pitch (MIDI), onset/duration (blicks).

## Workflow Patterns

### Export tracks
1. `sv_connect` → verify SV is running
2. `sv_smart_export` with trackNames, destFolder, filenamePrefix
3. Returns file list with sizes — report to user

### Harmony bidirectional workflow
1. `sv_harmony_session` → check if bridge running
2. If not running: `sv_harmony_toggle` to start it
3. `sv_harmony_read` → get full project state
4. Modify JSON (notes, parameters, track settings)
5. `sv_harmony_write` → push changes back to SV
6. SV applies changes within 1-3 seconds

### Query SV internals via Lua
1. Ensure Harmony bridge running with CMD enabled
2. `sv_harmony_cmd` with Lua code: `return SV:getProject():getNumTracks()`

## Harmony Bridge Protocol Details

### Session files (in `%USERPROFILE%\Documents\Dreamtonics\Synthesizer V Studio\Harmony\`)
| File | Direction | Purpose |
|------|-----------|---------|
| `Harmony_Session.json` | — | Session list with UUIDs and state |
| `Harmony_Lock.json` | toggle | Start/stop signal |
| `Harmony_Config.json` | — | Bridge config (interval, mode, cmdEnabled) |
| `{uuid}_out.json` | SV → External | Full project state (SVP JSON format) |
| `{uuid}_in.json` | External → SV | Modified project to import |
| `{uuid}_cmd_in.json` | External → SV | Lua execution request |
| `{uuid}_cmd_out.json` | SV → External | Lua execution result |

### Time units
All time values use **blicks**: `1 quarter note = 705,600,000 blicks`.
Pitch: MIDI note number (60=C4, 69=A4).

### Parameters (cubic spline curves, flat array `[blick, value, ...]`)
| Parameter | Range | Description |
|-----------|-------|-------------|
| pitchDelta | −12 to +12 | Pitch deviation (semitones) |
| vibratoEnv | 0.0 to 2.0 | Vibrato envelope |
| loudness | −12 to +12 (dB) | Volume |
| tension | −1.0 to +1.0 | Vocal tension |
| breathiness | 0.0 to 1.0 | Breath mix |
| voicing | 0.0 to 1.0 | Voicing ratio |
| gender | −1.0 to +1.0 | Formant shift |
| toneShift | −1.0 to +1.0 | Tone shift |

### CMD channel
- Must be enabled in Harmony Settings (opt-in)
- Lua code runs in SV scripting sandbox, full API available
- No modal dialogs (will crash bridge coroutine)
- Max code size: 64KB, max result: 1MB
- Write `{uuid}_cmd_in.json` → poll for `{uuid}_cmd_out.json`

## Key Paths
- Harmony files: `%USERPROFILE%\Documents\Dreamtonics\Synthesizer V Studio\Harmony\`
- SV settings: `%USERPROFILE%\Documents\Dreamtonics\Synthesizer V Studio\settings\settings.xml`
- SV scripts: `%USERPROFILE%\Documents\Dreamtonics\Synthesizer V Studio\scripts\`

## Constraints
- No direct UI control exposed to AI — only smart high-level tools
- All DLL automation is non-interactive (no SetForegroundWindow, no physical mouse)
- Harmony bridge is Lua-based, runs inside SV scripting sandbox
- One bridge instance per SV editor at a time
- Switching .svp projects requires stopping bridge first
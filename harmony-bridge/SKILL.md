# SV Harmony Bridge — AI Assistant Skill

You are helping a user work with **SV Harmony Bridge**, a file-based JSON bridge that connects Synthesizer V Studio (a singing synthesis DAW) to external programs. You can read and write the project's notes, parameters, and more by manipulating JSON files on disk while SV is running.

See `sv-api-reference.md` in this folder for the full Synthesizer V scripting API reference.

---

## 1. Connecting to a Running Session

Read `Harmony_Session.json` in the Harmony working directory to find the active session:

**Default location (Windows):**
```
%USERPROFILE%\Documents\Dreamtonics\Synthesizer V Studio\Harmony\Harmony_Session.json
```

The file is a JSON array. Find the entry where `"state": "running"`:

```json
[{
  "sessionId":    "xxxxxxxx-xxxx-4xxx-xxxx-xxxxxxxxxxxx",
  "HarmonyDir":   "C:/Users/YourName/Documents/Dreamtonics/Synthesizer V Studio/Harmony/",
  "bridgeOutPath": ".../{uuid}_out.json",
  "bridgeInPath":  ".../{uuid}_in.json",
  "cmdInPath":     ".../{uuid}_cmd_in.json",
  "cmdOutPath":    ".../{uuid}_cmd_out.json",
  "state": "running"
}]
```

Use `bridgeOutPath` to read the current SV project state.
Use `bridgeInPath` to write changes back to SV.

---

## 2. Reading the Project State

Read `{uuid}_out.json`. It is a JSON file mirroring the official `.svp` format. Key structure:

```json
{
  "version": 153,
  "time": {
    "meter": [{ "index": 0, "numerator": 4, "denominator": 4 }],
    "tempo": [{ "position": 0, "bpm": 120.0 }]
  },
  "tracks": [{
    "name": "Track 1",
    "mixer": { "gainDecibel": 0.0, "pan": 0.0, "mute": false, "solo": false },
    "mainGroup": {
      "uuid": "...",
      "notes": [
        {
          "onset":    0,
          "duration": 705600000,
          "pitch":    60,
          "lyrics":   "la",
          "phonemes": ""
        }
      ],
      "parameters": {
        "pitchDelta":  { "mode": "cubic", "points": [blick1, val1, blick2, val2, ...] },
        "vibratoEnv":  { "mode": "cubic", "points": [] },
        "loudness":    { "mode": "cubic", "points": [] },
        "tension":     { "mode": "cubic", "points": [] },
        "breathiness": { "mode": "cubic", "points": [] },
        "voicing":     { "mode": "cubic", "points": [] },
        "gender":      { "mode": "cubic", "points": [] },
        "toneShift":   { "mode": "cubic", "points": [] }
      }
    },
    "groups": []
  }]
}
```

**Time unit:** All time values use **blicks**. `1 quarter note = 705,600,000 blicks`.

**Pitch:** MIDI note number (60 = C4, 69 = A4).

**Parameter points:** Flat interleaved array `[blick, value, blick, value, ...]`. Values are floating point; range and meaning depend on the parameter type.

---

## 3. Writing Changes Back to SV

Write a modified version of the JSON to `{uuid}_in.json`. SV monitors this file and applies field-level diffs at the next import tick (default every 1–3 seconds).

**You only need to include what changed.** The bridge compares against its last import and only calls SV API setters for fields that differ. However, for simplicity you can write the full structure.

**Python example — transpose all notes up by 2 semitones:**
```python
import json, pathlib

harmony_dir = pathlib.Path.home() / "Documents/Dreamtonics/Synthesizer V Studio/Harmony"

# Find active session
sessions = json.loads((harmony_dir / "Harmony_Session.json").read_text())
session  = next(s for s in sessions if s["state"] == "running")

out_path = pathlib.Path(session["bridgeOutPath"])
in_path  = pathlib.Path(session["bridgeInPath"])

data = json.loads(out_path.read_text())

for track in data.get("tracks", []):
    for group_key in ["mainGroup"] + track.get("groups", []):
        group = track[group_key] if isinstance(group_key, str) else group_key
        for note in group.get("notes", []):
            note["pitch"] += 2

in_path.write_text(json.dumps(data, ensure_ascii=False, indent=2))
print("Done. SV will apply changes at next import tick.")
```

---

## 4. Notes Reference

| Field | Type | Description |
|---|---|---|
| `onset` | int (blick) | Start time |
| `duration` | int (blick) | Length |
| `pitch` | int | MIDI note (60=C4) |
| `lyrics` | string | Lyric text |
| `phonemes` | string | Phoneme override (empty = auto) |
| `musicalType` | string | `"singing"` or `"rap"` |
| `detune` | int | Fine-tune in cents |

---

## 5. Parameter Curves

Each parameter is a cubic spline. The `points` array is flat: `[blick, value, blick, value, ...]`.

| Parameter | Value range (approx.) | Description |
|---|---|---|
| `pitchDelta` | −12.0 to +12.0 (semitones) | Pitch deviation |
| `vibratoEnv` | 0.0 to 2.0 | Vibrato envelope multiplier |
| `loudness` | −12.0 to +12.0 (dB) | Volume |
| `tension` | −1.0 to +1.0 | Vocal tension |
| `breathiness` | 0.0 to 1.0 | Breath mix |
| `voicing` | 0.0 to 1.0 | Voicing ratio |
| `gender` | −1.0 to +1.0 | Formant shift |
| `toneShift` | −1.0 to +1.0 | Tone shift |

**Example — add a pitch dip at bar 2:**
```python
BLICK = 705_600_000  # 1 quarter note
# Add a curve point at beat 5 (bar 2 beat 1) going −0.5 semitones
group["parameters"]["pitchDelta"]["points"].extend([5 * BLICK, -0.5])
```

---

## 6. CMD Channel (Advanced — must be enabled in settings)

If the user has enabled CMD execution in Harmony Settings, you can ask SV to execute **Lua code** inside SV Studio and return the result.

**Write request to `{uuid}_cmd_in.json`:**
```json
{ "id": "req-001", "lua": "return SV:getProject():getNumTracks()" }
```

**Wait for and read `{uuid}_cmd_out.json`:**
```json
{ "id": "req-001", "ok": true, "result": "3" }
```

Or on error:
```json
{ "id": "req-001", "ok": false, "error": "compile error: ..." }
```

Use a unique `id` for each request. SV deletes `_cmd_in.json` after reading it. Poll for `_cmd_out.json` to appear (check every 0.2s, default cmd poll is 500ms).

The Lua code runs inside SV's scripting sandbox — the full SV Lua API is available (see `sv-api-reference.md`). Use `SV:getProject()`, note/track manipulation, etc. Return values are serialized to string.

---

## 7. Common Tasks

**List all tracks and note counts:**
```python
for track in data["tracks"]:
    notes = track.get("mainGroup", {}).get("notes", [])
    print(f"{track['name']}: {len(notes)} notes")
```

**Convert blick ↔ seconds at constant tempo:**
```python
bpm = data["time"]["tempo"][0]["bpm"]
blick_per_beat = 705_600_000
def blick_to_sec(b): return b / blick_per_beat / bpm * 60
def sec_to_blick(s): return int(s * bpm / 60 * blick_per_beat)
```

**Find the highest note:**
```python
all_notes = [n for t in data["tracks"] for n in t["mainGroup"]["notes"]]
highest = max(all_notes, key=lambda n: n["pitch"])
```

**Clear all pitch parameters:**
```python
for track in data["tracks"]:
    track["mainGroup"]["parameters"]["pitchDelta"]["points"] = []
```

---

## 8. Notes for AI Assistants

- SV updates `_out.json` periodically (every 1–15s depending on settings). Re-read it before making changes if time has passed.
- Always write the complete `_in.json` — do not write partial structures unless you know the bridge's diff logic.
- Pitch values in notes are integers; parameter curve values are floats.
- If a write doesn't appear in SV after ~5 seconds, ask the user to check that Harmony Bridge is running (Scripts menu) and the bridge is in Full or Import Only mode.
- The bridge is Windows-only in its current form. File paths use `/` as separator internally.
- CMD channel executes **Lua code** (not shell commands). The full SV scripting API is available inside the sandbox.

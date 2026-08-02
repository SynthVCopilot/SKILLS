# Synthesizer V Studio Scripting API Reference

Source: https://resource.dreamtonics.com/scripting/  
Version: SV Studio 2 Pro (Lua 5.4 / JavaScript ES5.1)

---

## Overview

Synthesizer V Studio 2 Pro supports scripting through **JavaScript** (ECMAScript 5.1 via Duktape) and **Lua 5.4**. Scripts can create, read, modify, and delete notes, groups, parameters, and tracks; control playback; display dialogs; and execute asynchronous callbacks via `setTimeout`.

### Lua vs JavaScript differences

| | Lua | JavaScript |
|---|---|---|
| Indexing | 1-based | 0-based |
| Method call | `Object:Method(...)` | `Object.Method(...)` |
| Property access | `Object.property` | `Object.property` |

---

## Global Object: `SV`

The single entry point for all scripting operations.

### Conversion utilities

| Method | Description |
|---|---|
| `SV:blick2Quarter(blick)` | Convert blicks to quarter notes |
| `SV:blick2Seconds(blick)` | Convert blicks to seconds (at current tempo) |
| `SV:quarter2Blick(quarter)` | Convert quarter notes to blicks |
| `SV:seconds2Blick(seconds)` | Convert seconds to blicks |
| `SV:blickRoundDiv(blick, div)` | Round blicks to nearest division |
| `SV:blickRoundTo(blick, to)` | Round blicks to nearest value |
| `SV:freq2Pitch(hz)` | Convert frequency (Hz) to MIDI pitch |
| `SV:pitch2freq(pitch)` | Convert MIDI pitch to frequency (Hz) |
| `SV:blackKey(pitch)` | Returns true if pitch is a black key |

**1 quarter note = 705,600,000 blicks**

### Project & view access

| Method | Description |
|---|---|
| `SV:getProject()` | Returns the current `Project` |
| `SV:getMainEditor()` | Returns `MainEditorView` |
| `SV:getArrangement()` | Returns `ArrangementView` |
| `SV:getPlayback()` | Returns `PlaybackControl` |

### Dialog methods (blocking)

| Method | Description |
|---|---|
| `SV:showMessageBox(title, msg)` | Show info dialog |
| `SV:showOkCancelBox(title, msg)` | Returns `true`/`false` |
| `SV:showYesNoCancelBox(title, msg)` | Returns `"yes"`, `"no"`, or `"cancel"` |
| `SV:showInputBox(title, msg, default)` | Returns entered string |
| `SV:showCustomDialog(form)` | Show widget-based dialog, returns result table |

### Async variants

All blocking dialogs have `Async` variants (e.g. `SV:showMessageBoxAsync(title, msg, callback)`). Use with `SV:setTimeout`.

### Miscellaneous

| Method | Description |
|---|---|
| `SV:setTimeout(ms, fn)` | Schedule `fn` to run after `ms` milliseconds |
| `SV:finish()` | End script execution |
| `SV:print(msg)` | Output to SV debug console |
| `SV:T(key)` | Translate string using SV's current UI language |
| `SV:create(className)` | Instantiate a new SV object (e.g. `SV:create("Note")`) |
| `SV:getHostInfo()` | Returns host app info table |
| `SV:getHostClipboard()` | Read system clipboard string |
| `SV:setHostClipboard(str)` | Write to system clipboard |
| `SV:refreshSidePanel()` | Redraw side panel |
| `SV:getComputedAttributesForGroup(groupRef)` | Get computed note attributes for a group |
| `SV:getComputedPitchForGroup(groupRef)` | Get computed pitch values |
| `SV:getPhonemesForGroup(groupRef)` | Get phoneme data for group |

---

## Project

Root object for the entire project.

| Method | Description |
|---|---|
| `proj:getFileName()` | Full path to .svp file (string) |
| `proj:getNumTracks()` | Number of tracks |
| `proj:getTrack(index)` | Get `Track` at 1-based index (Lua) |
| `proj:addTrack()` | Create and add a new track, returns it |
| `proj:removeTrack(track)` | Remove a track |
| `proj:getNumNoteGroupsInLibrary()` | Number of note groups in library |
| `proj:getNoteGroup(index)` | Get library `NoteGroup` at index |
| `proj:addNoteGroup()` | Create new library note group |
| `proj:removeNoteGroup(group)` | Remove library note group |
| `proj:getTimeAxis()` | Returns `TimeAxis` |
| `proj:getDuration()` | Project length in blicks |
| `proj:newUndoRecord()` | Create undo checkpoint |
| `proj:getScriptData(key)` | Get per-project script metadata |
| `proj:setScriptData(key, value)` | Set per-project script metadata |
| `proj:hasScriptData(key)` | Check if metadata key exists |
| `proj:clearScriptData()` | Remove all script metadata |

---

## Track

| Method | Description |
|---|---|
| `track:getName()` | Track name string |
| `track:setName(name)` | Set track name |
| `track:getNumGroups()` | Number of group references (including main) |
| `track:getGroupReference(index)` | Get `NoteGroupReference` at index |
| `track:addGroupReference(groupRef)` | Add a group reference |
| `track:removeGroupReference(groupRef)` | Remove a group reference |
| `track:getMixer()` | Returns `TrackMixer` |
| `track:getDuration()` | Track length in blicks |
| `track:getDisplayColor()` | Track color string |
| `track:setDisplayColor(color)` | Set track color |
| `track:getDisplayOrder()` | Display order number |
| `track:isBounced()` | Whether track is bounced |
| `track:setBounced(bool)` | Set bounce state |
| `track:clone()` | Duplicate the track |

**Note:** `track:getGroupReference(1)` (Lua) is the main group reference.

---

## NoteGroupReference

A placed instance of a NoteGroup on a track, with time/pitch offsets.

| Method | Description |
|---|---|
| `ref:getTarget()` | Returns the referenced `NoteGroup` |
| `ref:setTarget(group)` | Change the referenced group |
| `ref:getOnset()` | Start time in blicks |
| `ref:getDuration()` | Duration in blicks |
| `ref:setTimeRange(onset, duration)` | Set both at once |
| `ref:getTimeOffset()` | Time offset in beats |
| `ref:setTimeOffset(beats)` | Set time offset |
| `ref:getPitchOffset()` | Pitch transposition in semitones |
| `ref:setPitchOffset(semitones)` | Set pitch offset |
| `ref:getVoice()` | Voice configuration table |
| `ref:setVoice(voiceTable)` | Set voice configuration |
| `ref:isMuted()` | Whether muted |
| `ref:setMuted(bool)` | Toggle mute |
| `ref:isMain()` | Whether this is the main group |
| `ref:isInstrumental()` | Whether this is instrumental |

---

## NoteGroup

Container for notes and parameters.

| Method | Description |
|---|---|
| `group:getName()` | Group name |
| `group:setName(name)` | Set group name |
| `group:getUUID()` | Unique identifier string |
| `group:getNumNotes()` | Number of notes |
| `group:getNote(index)` | Get `Note` at 1-based index (Lua) |
| `group:addNote(note)` | Add a `Note` object |
| `group:removeNote(index)` | Remove note at index |
| `group:getParameter(paramId)` | Returns `Automation` for parameter |
| `group:getNumPitchControls()` | Number of pitch control curves |
| `group:getPitchControl(index)` | Get `PitchControlCurve` at index |
| `group:addPitchControl()` | Add a pitch control curve |
| `group:removePitchControl(index)` | Remove pitch control curve |
| `group:clone()` | Duplicate the group |

### Parameter IDs (for `getParameter`)

| ID | Description |
|---|---|
| `"pitchDelta"` | Pitch deviation (semitones, −12 to +12) |
| `"vibratoEnv"` | Vibrato envelope (0 to 2) |
| `"loudness"` | Volume (dB, −12 to +12) |
| `"tension"` | Vocal tension (−1 to +1) |
| `"breathiness"` | Breath mix (0 to 1) |
| `"voicing"` | Voicing ratio (0 to 1) |
| `"gender"` | Formant shift (−1 to +1) |
| `"toneShift"` | Tone shift (−1 to +1) |

---

## Note

| Method | Description |
|---|---|
| `note:getOnset()` | Start time in blicks |
| `note:setOnset(blick)` | Set start time |
| `note:getDuration()` | Duration in blicks |
| `note:setDuration(blick)` | Set duration |
| `note:setTimeRange(onset, duration)` | Set both at once |
| `note:getEnd()` | End time = onset + duration |
| `note:getPitch()` | MIDI pitch (int, 60=C4) |
| `note:setPitch(pitch)` | Set MIDI pitch |
| `note:getLyrics()` | Lyric text string |
| `note:setLyrics(str)` | Set lyric text |
| `note:getPhonemes()` | Phoneme override string |
| `note:setPhonemes(str)` | Set phoneme override (empty = auto) |
| `note:getDetune()` | Fine-tune offset in cents |
| `note:setDetune(cents)` | Set fine-tune |
| `note:getMusicalType()` | `"singing"` or `"rap"` |
| `note:setMusicalType(type)` | Set musical type |
| `note:getLanguageOverride()` | Language override string |
| `note:setLanguageOverride(lang)` | Set language |
| `note:getPitchAutoMode()` | Pitch auto mode setting |
| `note:setPitchAutoMode(mode)` | Set pitch auto mode |
| `note:getRapAccent()` | Rap accent setting |
| `note:setRapAccent(accent)` | Set rap accent |
| `note:getAttributes()` | Returns attributes table |
| `note:setAttributes(table)` | Set attributes |
| `note:getRetakes()` | Returns `RetakeList` |
| `note:clone()` | Duplicate the note |
| `note:getScriptData(key)` | Per-note script metadata |
| `note:setScriptData(key, value)` | Set per-note metadata |

---

## Automation (Parameter Curve)

Controls a single parameter's automation curve.

| Method | Description |
|---|---|
| `auto:getDefinition()` | Parameter definition table |
| `auto:getType()` | Parameter type string |
| `auto:getInterpolationMethod()` | Interpolation type |
| `auto:getAllPoints()` | Returns flat array `[blick, val, blick, val, ...]` |
| `auto:getPoints(fromBlick, toBlick)` | Get points in range |
| `auto:get(blick)` | Get interpolated value at blick |
| `auto:getLinear(blick)` | Get linearly interpolated value |
| `auto:add(blick, value)` | Add a control point |
| `auto:remove(blick)` | Remove point at blick |
| `auto:removeAll()` | Clear all points |
| `auto:simplify(threshold)` | Reduce point density |
| `auto:clone()` | Duplicate the automation |

---

## TimeAxis

Manages tempo and time signature markers.

| Method | Description |
|---|---|
| `axis:getAllTempoMarks()` | Array of tempo mark tables `{position, bpm}` |
| `axis:getTempoMarkAt(blick)` | Tempo mark at blick position |
| `axis:addTempoMark(blick, bpm)` | Add tempo marker |
| `axis:removeTempoMark(blick)` | Remove tempo marker |
| `axis:getAllMeasureMarks()` | Array of time signature tables |
| `axis:getMeasureMarkAt(measure)` | Time sig at measure number |
| `axis:getMeasureMarkAtBlick(blick)` | Time sig at blick position |
| `axis:addMeasureMark(measure, num, denom)` | Add time signature |
| `axis:removeMeasureMark(measure)` | Remove time signature |
| `axis:getSecondsFromBlick(blick)` | Convert blick to seconds |
| `axis:getBlickFromSeconds(seconds)` | Convert seconds to blick |
| `axis:getMeasureAt(blick)` | Measure number at blick |

---

## TrackMixer

| Method | Description |
|---|---|
| `mixer:getGainDecibel()` | Volume in dB |
| `mixer:setGainDecibel(db)` | Set volume |
| `mixer:getPan()` | Pan (−1.0 left to +1.0 right) |
| `mixer:setPan(pan)` | Set pan |
| `mixer:isMuted()` | Mute state |
| `mixer:setMuted(bool)` | Toggle mute |
| `mixer:isSolo()` | Solo state |
| `mixer:setSolo(bool)` | Toggle solo |

---

## PlaybackControl

| Method | Description |
|---|---|
| `pb:getStatus()` | Playback state: `"playing"`, `"paused"`, `"stopped"` |
| `pb:getPlayhead()` | Current playhead position in blicks |
| `pb:play()` | Start playback |
| `pb:pause()` | Pause |
| `pb:stop()` | Stop |
| `pb:seek(blick)` | Move playhead |
| `pb:loop(fromBlick, toBlick)` | Enable loop |

---

## MainEditorView / ArrangementView

| Method | Description |
|---|---|
| `view:getCurrentGroup()` | Active `NoteGroupReference` (MainEditor only) |
| `view:getCurrentTrack()` | Active `Track` (MainEditor only) |
| `view:getNavigation()` | Returns `CoordinateSystem` |
| `view:getSelection()` | Returns selection state object |

---

## Selection State

**TrackInnerSelectionState** (piano roll):

| Method | Description |
|---|---|
| `sel:getSelectedNotes()` | Array of selected `Note` objects |
| `sel:selectNote(note)` | Select a note |
| `sel:unselectNote(note)` | Deselect a note |
| `sel:clearNotes()` | Deselect all notes |
| `sel:getSelectedGroups()` | Selected groups |
| `sel:hasSelectedContent()` | Any selection present |
| `sel:hasUnfinishedEdits()` | Pending edits exist |
| `sel:registerSelectionCallback(fn)` | Register change listener |
| `sel:registerClearCallback(fn)` | Register deselection listener |

---

## Custom Dialog (showCustomDialog)

Pass a form table to `SV:showCustomDialog(form)`:

```lua
local form = {
  title   = "My Dialog",
  message = "Description shown at top",
  buttons = {"OK", "Cancel"},
  widgets = {
    {
      name    = "myCheckbox",
      type    = "CheckBox",
      label   = "Enable feature",
      default = false,
    },
    {
      name    = "myCombo",
      type    = "ComboBox",
      label   = "Choose option",
      choices = {"Option A", "Option B"},
      default = 0,  -- 0-based index
    },
    {
      name    = "myText",
      type    = "TextBox",
      label   = "Enter value",
      default = "",
    },
    {
      name    = "mySlider",
      type    = "Slider",
      label   = "Amount",
      minValue = 0.0,
      maxValue = 1.0,
      interval = 0.01,
      default  = 0.5,
    },
  }
}

local result = SV:showCustomDialog(form)
-- result.status = "OK" or "Cancel"
-- result.answers.myCheckbox = true/false
-- result.answers.myCombo = selected index (0-based)
-- result.answers.myText = string
```

Widget types: `CheckBox`, `ComboBox`, `TextBox`, `Slider`

---

## Script Entry Points

SV calls these functions if defined:

| Function | When called |
|---|---|
| `function main()` | When user runs the script |
| `function getTranslations(langCode)` | When SV scans for i18n strings; return array of `{english, translated}` pairs |

`SV:finish()` must be called (or reached naturally) to end the script. For async scripts using `setTimeout`, call `SV:finish()` inside the final callback.

# Vestax VCI-400 — Mixxx controller mapping

A custom Mixxx controller mapping for the Vestax VCI-400, written with the  
Components JS framework and JavaScript-side MIDI binding (`midiIn`/  
`midiOut`): the XML file registers the mapping and the GUI settings, and  
every control binding lives in the script — no `<controls>` element.  
Written and wire-verified against Mixxx 2.6 (the XML declares `2.6+`).  
This is the most developed of the sibling mappings and the reference  
example for the shared standard (see [Development](#development)); it is  
under active development (see  
[Known issues](#known-issues-fixes-planned)).

## The controller

The Vestax VCI-400 is a four-deck DJ controller: two jog wheels with a  
two-zone platter (touch-sensitive top, bend-only rim), per-side channel  
strips (gain trim, three-band EQ, filter, line fader, PFL), eight  
performance pads per side in four banks, four track pads next to each  
play button behind a three-stage mode switch, transport sections  
(play, cue, sync, load, pitch fader, vinyl mode), beatjump/beatloop  
encoders with pushes, a browse encoder, an FX section on each side  
(three parameter knobs, dry/wet, enable buttons), a crossfader and a  
master section with cue mix and headphone gain. A hardware DECK SELECT  
switch per side re-channels the physical deck controls between hardware  
decks A–D — the mapping binds all four decks at once (details below).

## How the mapping is structured

- **All four hardware decks are bound permanently** — no script-side  
  deck switching. The hardware DECK SELECT switch re-channels the  
  physical controls on the wire; the mapping simply has every deck  
  listening on its own MIDI channel. Which Mixxx deck each hardware  
  deck drives is a GUI setting.
- **Element-object layout** — every control is described by an `Element`  
  object (control number plus derived status bytes), grouped into maps:  
  `midiMapGlobal`, `midiMapDecks('A'…'D')` and `midiMapFX('left'/'right')`.  
  A factory constructs and caches the map instances, so every consumer  
  of a map shares one instance. This layout style is the standard (§3);  
  the sibling mappings are migrating to it.
- **Per hardware deck, two containers**: `Deck` (transport, performance  
  pads, track pads, encoders, pitch fader, jog wheel) and `Channel`  
  (channel strip: trim, EQ, filter, PFL, line fader, sync, load, FX  
  assign) — both bound to the Mixxx deck chosen in the settings.
- **FX left/right containers** — one per FX section, each driving the  
  Mixxx effect unit chosen in the settings.
- **Library and master containers** — global, always active.
- **SHIFT** — one shift button per hardware deck, on the deck channel:  
  shift re-channels with the deck like every other deck control. Every  
  component is registered to all four shift buttons, so any shift press  
  shifts everything (see [Known issues](#known-issues-fixes-planned)  
  for the ×4 duplication).

## Hardware facts and conventions

Wire-verified against the unit with `--controller-debug`; this section is  
the evidence record the verification workflow in AGENTS.md refers to.  
Control names and callout numbers follow the official Owner's Manual  
(controls table P.15–16). The `script` source rows are derived from the  
layout and double as the wire-capture list.

### MIDI channel architecture

The VCI-400 spans several MIDI channels simultaneously — unlike the  
Akai AMX (everything on one channel) and the Denon DN-SC-2000 (two at a  
time, one per layer) — so the channel plan is part of the signal picture:

| Channel        | Carries                                                     | Source        |
| -------------- | ----------------------------------------------------------- | ------------- |
| 1 / 2          | DECK SELECT report (left / right unit)                      | wire          |
| 1              | crossfader                                                  | script        |
| 1–4            | encoder-push controls (deck A→1, B→2, C→3, D→4)             | script        |
| 1 / 4 / 7 / 10 | cue pads (deck A / B / C / D)                               | script        |
| 3–6            | per-deck controls (deck A–D): buttons, jog, encoders, EQ, faders | wire + script |
| 12             | browse click                                                | script        |
| 13 / 14        | FX section (left / right)                                   | script        |
| 15             | global: cue mix, master, head split, center pads, mini fader, browser turn | script |

**DECK SELECT SWITCH (#17)**, wire-verified: a latching two-position  
toggle per side; the left reports on MIDI ch 1, the right on ch 2.  
Position encoding: ctrl `0x22` = position A (left) / B (right), ctrl  
`0x23` = position C (left) / D (right); flipping sends the old  
position's off edge, then the new position's on edge, 1 ms apart. Value-  
coded edges on NOTE_ON status: on `0x7F`, off `0x00` (velocity-zero  
note-on). The report controls are unmapped in the script — by design:  
the mapping binds all four decks permanently, and the switch's job is  
to re-channel the physical deck controls.

### Buttons

Buttons report as NOTE pairs with value-coded edges on NOTE_ON status:  
press `0x7F`, release `0x00` (velocity-zero note-on — no `0x80`-status  
off pairs). Status bytes are channel-relative (`0x9x` on the control's  
channel per the plan above). The deck controls are momentary pairs; two  
hardware latches deviate — VINYL (press-only, its own section below)  
and the DECK SELECT switch (channel section above). Toggles in the  
script bind the press edge only; buttons that need the release edge  
(sync, load, hotcues) bind both.

Wire-verified: SHIFT, CUE, PLAY on all four decks (CUE `0x19`, PLAY  
`0x1A` — uniform per-deck layout; an earlier right-deck PLAY capture of  
`0x19` was a mispress of the CUE button, resolved). Play sent no LED  
lines — the script leaves the play button's `midiOut` commented out.

### Shift mechanism

**SHIFT BUTTON (#11)**, wire-verified: two physical buttons, one per  
side, on the deck channel of the current DECK SELECT position (A→3,  
B→4, C→5, D→6) — shift re-channels with the deck controls. Press  
`0x7F`, release `0x00`. The script echoes every incoming shift edge  
back verbatim; the shift LED is hardware-driven by that echo. Shift is  
fully software-side: no re-channeling or gating of other controls.

### VINYL mode (hardware-held) and the jog wheel

**VINYL button**, wire-verified (per deck, on the deck channel): NOTE on  
ctrl `0x06`, one message per press — no release signal. The value  
encodes the new state: `0x7F` = enabled, `0x00` = disabled. No outgoing  
lines while the button's light toggles on the unit — the vinyl mode is  
hardware-held: gate state and LED live in the controller, invisible to  
the mapping. The script binds only the CC on `0x06` (the beatloop-size  
encoder), so the NOTE is unbound.

The vinyl mode does not gate the jog touch — it re-numbers it: the touch  
pair lands on `0x27` with vinyl enabled, on `0x28` with vinyl disabled  
(value-coded pairs, `0x7F` press / `0x00` release). `0x28` is unbound in  
the script, so with vinyl off the touch never reaches the mapping and  
no scratch engages. Wire-verified jog behavior:

- **Rotation** (CC `0x13`) flows in every case — ungated by the vinyl  
  mode and by touch: `0x41` CW / `0x3F` CCW, ±1 per message at slow and  
  moderate hand speed; a fast spin accumulates smoothly to about ±29  
  and decays back through the same values as the hand slows — the  
  speed-scaled family, like the DN-SC-2000.
- **Two-zone platter**: a rim-only turn sends rotation but no touch  
  pair, slow or fast — the rim never triggers the touch sensor; the  
  bend stays a bend even in vinyl mode.
- With vinyl enabled, the scratch lives through the whole touch and the  
  deceleration stream continues briefly past the release.

### Relative encoders

The deck-side endless encoders are `0x40`-centered: the direction comes  
from comparing the value against the center. The FX dry/wet encoder  
instead expects the classic direction pair `0x7F` / `0x01`. Opcode  
multiplexing on shared ctrl numbers occurs three times: `0x05`  
(beatjump-size encoder CC + PFL NOTE), `0x06` (beatloop-size encoder CC  
+ VINYL NOTE) on the deck channel, and the FX controls (parameter/dry-wet  
CC + enable/PFL NOTE) on the FX channels.

### Absolute controls

High-resolution controls use CC pairs (14-bit MSB/LSB) — the pitch fader  
and the line fader — not a single `0xE0` pitch-bend like the DN-SC-2000.  
The remaining potentiometers are single-CC (7-bit). All  
script-derived so far (capture list).

### Outputs (LEDs)

The shift LED is hardware-driven (echo, above); the play button's  
`midiOut` is commented out (wire-confirmed: no LED lines); the vinyl LED  
is hardware-held; the LOAD LED is claimed by a script comment to be  
hardware-triggered (unverified); the track-pad mode LED color indicates  
the mode (manual, unverified). The center-stage track pads declare  
`midiOut` in the script — whether those buttons light at all is a wire  
question. The script's LED values: `LED_ON = 0x4A`, `LED_OFF = 0x4B`.  
VU meter outputs are declared in the layout but the meter code is  
commented out (see Known issues).

### Control numbers

Layout keys are the entries of the script's Element maps. The unbound  
controls are included for completeness. "Source" separates wire-verified  
rows from script-derived rows (the capture list).

Buttons:

| Control                                  | Layout key                        | Ctrl             | Channel      | Wire pattern                   | Source |
| ---------------------------------------- | --------------------------------- | ---------------- | ------------ | ------------------------------ | ------ |
| SHIFT (#11)                              | `shift`                           | `0x0F`           | deck 3–6     | momentary pair                 | wire   |
| CUE                                      | `cue`                             | `0x19`           | deck 3–6     | momentary pair                 | wire   |
| PLAY / PAUSE                             | `play`                            | `0x1A`           | deck 3–6     | momentary pair                 | wire   |
| VINYL                                    | — (NOTE unbound)                  | `0x06`           | deck 3–6     | press-only latch, value = new state | wire |
| DECK SELECT (#17), left unit            | — (unmapped by design)            | `0x22` / `0x23`  | 1            | latching toggle pair           | wire   |
| DECK SELECT (#17), right unit           | — (unmapped by design)            | `0x22` / `0x23`  | 2            | latching toggle pair           | wire   |
| SYNC                                     | `sync`                            | `0x01`           | deck 3–6     | momentary pair                 | script |
| LOAD                                     | `load`                            | `0x02`           | deck 3–6     | momentary pair                 | script |
| PFL                                      | `pfl`                             | `0x05`           | deck 3–6     | momentary pair (CC `0x05` = beatjump encoder) | script |
| FX assign left / right                   | `fxAssignLeft` / `fxAssignRight`  | `0x03` / `0x04`  | deck 3–6     | momentary pair                 | script |
| BEATJUMP-size encoder push              | `encoderLeftPush`                 | `0x11`           | 1–4          | momentary pair                 | script |
| BEATLOOP-size encoder push              | `encoderRightPush`                | `0x14`           | 1–4          | momentary pair                 | script |
| Track pads, mode left (4)               | `transport1`–`transport4`         | `0x1B`–`0x1E`    | deck 3–6     | momentary pair; unbound        | script |
| Track pads, mode center (4)             | `transport5`–`transport8`         | `0x1F`–`0x22`    | deck 3–6     | momentary pair                 | script |
| Track pads, mode right (4)              | `transport9`–`transport12`        | `0x23`–`0x26`    | deck 3–6     | momentary pair; unbound        | script |
| Cue pads, bank I (8)                    | `mainPadI1`–`mainPadI8`           | `0x29` + 4n      | 1/4/7/10     | momentary pair                 | script |
| Cue pads, bank II (8)                   | `mainPadII1`–`mainPadII8`         | `0x2A` + 4n      | 1/4/7/10     | momentary pair                 | script |
| Cue pads, bank III (8)                  | `mainPadIII1`–`mainPadIII8`       | `0x2B` + 4n      | 1/4/7/10     | momentary pair                 | script |
| Cue pads, bank IV (8)                   | `mainPadIV1`–`mainPadIV8`         | `0x2C` + 4n      | 1/4/7/10     | momentary pair                 | script |
| Center pads 1–4 (library / focus)       | `centerPad1`–`centerPad4`         | `0x6B`–`0x6E`    | 15           | momentary pair                 | script |
| Browser click (#37 push)                | `browseClick`                     | `0x71`           | 12           | momentary pair                 | script |
| Head split                               | `headSplit`                       | `0x6A`           | 15           | momentary pair                 | script |
| FX enable 1–3 (per effect)              | `fxControl1`–`fxControl3` (NOTE)  | `0x01`–`0x03`    | 13/14        | momentary pair                 | script |
| FX PFL                                   | `fxControl4` (NOTE)               | `0x04`           | 13/14        | momentary pair                 | script |
| FX master / FX mode                     | `fxSelect1` / `fxSelect2`         | `0x08` / `0x09`  | 13/14        | momentary pair                 | script |

Relative encoders:

| Control                | Layout key                 | Ctrl    | Channel  | Encoding                       | Source |
| ---------------------- | -------------------------- | ------- | -------- | ------------------------------ | ------ |
| BEATJUMP-size encoder  | `encoderLeft`              | `0x05`  | deck 3–6 | `0x40`-centered                | script |
| BEATLOOP-size encoder  | `encoderRight`             | `0x06`  | deck 3–6 | `0x40`-centered                | script |
| Jog wheel rotation     | `jogWheel`                 | `0x13`  | deck 3–6 | `0x40`-centered, speed-scaled | wire   |
| Browser turn (#37)     | `browseTurn`               | `0x28`  | 15       | `0x40`-centered                | script |
| FX dry/wet             | `fxControl4` (CC)          | `0x04`  | 13/14    | direction pair `0x7F` / `0x01` | script |

Jog touch (NOTE pairs `0x7F` / `0x00`, on the deck channel):

| Function              | Layout key                     | Ctrl    | Wire pattern   | Source |
| --------------------- | ------------------------------ | ------- | -------------- | ------ |
| Touch, vinyl enabled  | `jogScratch` / `jogTouch`      | `0x27`  | momentary pair | wire   |
| Touch, vinyl disabled | — (unbound)                    | `0x28`  | momentary pair | wire   |

Absolute controls, 14-bit (MSB and LSB control numbers):

| Control             | Layout key               | MSB    | LSB    | Channel  | Source |
| ------------------- | ------------------------ | ------ | ------ | -------- | ------ |
| Pitch fader (TEMPO) | `pitchMSB` / `pitchLSB`  | `0x12` | `0x32` | deck 3–6 | script |
| Line fader          | `faderMSB` / `faderLSB`  | `0x11` | `0x31` | deck 3–6 | script |

Absolute controls, 7-bit:

| Control                       | Layout key                        | Ctrl             | Channel  | Source |
| ----------------------------- | --------------------------------- | ---------------- | -------- | ------ |
| Trim (gain)                   | `trim`                            | `0x0C`           | deck 3–6 | script |
| EQ high / mid / low           | `eqHi` / `eqMid` / `eqLow`        | `0x0D`–`0x0F`    | deck 3–6 | script |
| Filter                        | `filter`                         | `0x10`           | deck 3–6 | script |
| Cue mix                       | `cueMix`                         | `0x2A`           | 15       | script |
| Master knob                   | `master`                         | `0x2B`           | 15       | script |
| Mini fader (headphone gain)   | `miniFader`                      | `0x27`           | 15       | script |
| Crossfader                    | `crossFader`                     | `0x14`           | 1        | script |
| FX parameter 1–3              | `fxControl1`–`fxControl3` (CC)    | `0x01`–`0x03`    | 13/14    | script |

Declared but unbound outputs (the VU meter code is commented out):

| Control                 | Layout key                       | Ctrl             | Channel  | Source     |
| ----------------------- | -------------------------------- | ---------------- | -------- | ---------- |
| VU meter, deck          | `vuMeter`                        | `0x11`           | deck 3–6 | unverified |
| VU meter, master L / R  | `vuMeterLeft` / `vuMeterRight`   | `0x2B` / `0x2C`  | 15       | unverified |

## Controls reference

What each control does in Mixxx, by container. The Mixxx control names  
are in the script (`AGENTS.md` documents how it is structured); this  
reference is code-verified against it. All deck/strip/FX tables apply  
once per hardware deck (A–D) or per FX side, driving the Mixxx deck or  
effect unit chosen in the settings.

### Deck transport and tempo

| Control                | Function                                            | With SHIFT   |
| ---------------------- | --------------------------------------------------- | ------------ |
| PLAY / PAUSE           | play/pause that deck                                | —            |
| CUE                    | cue                                                 | —            |
| SYNC                   | tap: one-shot sync; hold: sync lock                  | quantize    |
| LOAD                   | load the selected track into that deck               | keylock     |
| Pitch fader (TEMPO)    | tempo (rate)                                        | —            |
| Jog wheel, turn        | pitch bend; scratch while the touch is active        | —            |
| VINYL                  | (hardware) enable/disable the touch-scratch mode     | —            |

### Beatjump / beatloop encoders

| Control                     | Function                             | With SHIFT     |
| --------------------------- | ------------------------------------ | -------------- |
| BEATJUMP-size encoder, turn | beat-jump size ×2 / ÷2 per click     | —              |
| BEATJUMP encoder push       | beat jump forward                    | beat jump backward |
| BEATLOOP-size encoder, turn | beat-loop size ×2 / ÷2 per click     | —              |
| BEATLOOP encoder push       | activate a beatloop                  | reloop toggle  |

### Performance pads (eight per deck, four banks)

- **Bank I — hotcues 1–8** (`HotcueButton`): set/jump; SHIFT clears.  
  Pads 9–12 come from bank IV (with an off-by-one — see Known issues).
- **Bank II — loops ⅛–16 beats**: activate the sized beatloop; SHIFT  
  toggles it (LED on while enabled).
- **Bank III — beat jumps ½–64 beats**: jump forward; SHIFT jumps  
  backward.
- **Bank IV — intro/outro + extra hotcues**: pads 1–4 set intro  
  start/end and outro start/end; SHIFT clears them (LEDs). Pads 5–8  
  carry hotcues 9–12 (intended — see Known issues for the current  
  off-by-one).

### Track pads (center mode stage, next to PLAY)

| Pad  | Function                            | With SHIFT                          |
| ---- | ----------------------------------- | ------------------------------------ |
| 1    | beat jump backward                  | beat jump 1 backward                 |
| 2    | beat jump forward                   | beat jump 1 forward                  |
| 3    | activate a beatloop (LED)           | reloop toggle                        |
| 4    | set the loop anchor (LED, toggle)   | move the beatgrid to the play position |

The left and right mode stages are unbound.

### Channel strip

| Control               | Function                                       | With SHIFT |
| --------------------- | ---------------------------------------------- | ---------- |
| TRIM                 | channel pregain                                | —          |
| EQ high / mid / low  | channel equalizer                              | —          |
| FILTER               | channel filter (QuickEffect super knob)        | —          |
| PFL                  | headphone cue on/off (LED)                     | —          |
| Line fader           | channel volume                                 | —          |
| FX assign left/right | enable this deck in the left/right FX unit (LED) | —        |

### FX section (left / right)

| Control            | Function                                   | With SHIFT            |
| ------------------ | ------------------------------------------ | --------------------- |
| Parameter 1–3      | effect 1–3 meta parameter                  | —                     |
| FX enable 1–3      | toggle effect 1–3 (LED)                    | —                     |
| Dry/wet encoder    | unit mix, ±0.05 per click                  | chain-preset selector |
| FX PFL             | headphone cue for the unit (LED)           | —                     |
| FX master          | enable the unit on master output (LED)     | next chain preset     |
| FX mode            | toggle the unit mix mode (LED)             | previous chain preset |

### Library and master (always active)

| Control                 | Function                              | With SHIFT            |
| ----------------------- | ------------------------------------- | --------------------- |
| Browser encoder, turn   | move through the track list           | move across columns   |
| Browser encoder, push   | open the selected item                | sort the focused column |
| Center pad 1            | show the maximized library (LED)      | —                     |
| Center pad 2            | show the effect rack (LED)            | —                     |
| Center pad 3            | move the library focus backward       | —                     |
| Center pad 4            | move the library focus forward        | —                     |
| Crossfader              | crossfader position                   | —                     |
| Master knob             | main output gain                      | —                     |
| Cue mix                 | headphone mix                         | —                     |
| Mini fader              | headphone gain                        | —                     |
| Head split              | toggle headphone split (LED)          | —                     |

## Settings

The XML declares two settings groups ("Deck assignement" and "Fx  
assignement" — the labels' spelling is verbatim from the XML):

| Option      | Range   | Default | Meaning                                       |
| ----------- | ------- | ------- | --------------------------------------------- |
| channel A   | 1–4     | 1       | Mixxx deck driven by hardware deck A          |
| channel B   | 1–4     | 2       | Mixxx deck driven by hardware deck B          |
| channel C   | 1–4     | 3       | Mixxx deck driven by hardware deck C          |
| channel D   | 4       | 4       | Mixxx deck driven by hardware deck D (fixed) |
| FX Left     | 1–4     | 1       | Effect unit driven by the left FX section     |
| FX Right    | 1–4     | 2       | Effect unit driven by the right FX section    |

Unlike the Denon's channel-set matching, no such matching is needed here:  
the mapping binds all four decks permanently and the hardware deck  
select re-channels the physical controls; the settings only choose which  
Mixxx deck each hardware deck drives. Note that channel D is effectively  
locked (min = max = 4).

## Installation

**1. Requirements.** Mixxx 2.6 or later.

**2. Fetch the components library.** The mapping needs a custom copy of  
the Components JS library: the stock `midi-components-0.0.js` extended  
with JavaScript-side midiIn/midiOut registration  
([PR #15491](https://github.com/mixxxdj/mixxx/pull/15491), open upstream —  
until it ships in Mixxx, the library is fetched from the PR branch). It is  
deliberately not shipped in this repository — one authoritative source, no  
per-repo drift. Fetch it next to the mapping files, under the name the XML  
loads:

```sh
curl -L -o midi-components-0-inout.js \
    https://raw.githubusercontent.com/FlorisVedder/mixxx/support-dynamic-binding-components/res/controllers/midi-components-0.0.js
```

The `inout` qualifier marks what the fork adds — JavaScript-side  
`midiIn`/`midiOut` registration — and keeps the name distinct from the  
stock `midi-components-0.0.js` that Mixxx itself ships. (Until the XML's  
`<scriptfiles>` rename lands — see Known issues — save the file under  
the old name `midi-components-0-FV.js`, which the current XML loads.)

**3. Copy the files** into the user presets folder — Preferences →  
Controllers → *Open User Preset Folder*, or directly: Linux  
`~/.mixxx/controllers`, Windows `%LOCALAPPDATA%\Mixxx\controllers`, macOS  
`~/Library/Containers/org.mixxx.mixxx/Data/Library/Application Support/Mixxx/`  
`controllers`. Files: `Vestax-VCI400.midi.xml`, `Vestax-VCI400-scripts.js`,  
the components library.

**4. Load the mapping.** Restart Mixxx, then Preferences → Controllers →  
the Vestax VCI-400 → load the *Vestax VCI400 Mixxx 2.6+* preset.

## Development

- [AGENTS.md](AGENTS.md) in the repository root is the standard this  
  mapping follows: project structure, code style and the verification  
  workflow. This mapping is the reference example for the Element-object  
  layout the standard settles (§3).
- The repository carries npm tooling (`package.json`, ESLint) for linting  
  the scripts during development (`npm ci` to install) — see Known issues  
  for the file's copy-paste leftovers.
- Binding changes are verified on the hardware with `--controller-debug`;  
  the observed wire facts live in the hardware section above and are kept  
  in sync with it. The `script`-source control-number rows are the  
  capture list.

## Known issues (fixes planned)

- **Extra-hotcues off-by-one (bank IV, code-verified)** — the loop that  
  builds the extra hotcues runs `i = 8…12` over `mainPadIV4`–`mainPadIV8`,  
  constructing `hotCue8`–`hotCue12`. Two effects: it overwrites the  
  bank-I `hotCue8` (built moments earlier from `mainPadI8`) before that  
  component is ever connected — bank-I pad 8 is dead — and it double-binds  
  `mainPadIV4`: the pad drives both `outroEnd` and hotcue 8. Fix: build  
  hotcues 9–12 on pads 5–8.
- **Shift-subscriber duplication (×4, latent)** — all four per-deck  
  `VCI400.ShiftButton` instances share one closure collection, and every  
  container is registered with all four: every shift press calls each  
  container's `shift()`/`unshift()` 4×. Harmless while every shift body  
  stays an idempotent inKey assignment; a reconnecting shift would leak.  
  Fix: the unified per-instance ShiftButton (standard §6).
- **`syncButton` re-implements the library SyncButton** — a plain  
  `components.Button` with a custom input duplicating the library  
  subclass's logic (one-shot sync on tap, sync lock on hold, SHIFT to  
  quantize). Fix: the same two-option `components.SyncButton` the sibling  
  mappings use (the standard's job-subclass rule).
- **`package.json` / `package-lock.json` copy-paste leftovers** from the  
  DN-SC-2000 repo: name `mixxx-denon-dn-sc2000-fv`, a Denon description,  
  main `Denon-SC2000-scripts.js`.
- **XML still loads `midi-components-0-FV.js`** — the repository (per the  
  standard) ships no library copy, so the `<scriptfiles>` entry must follow  
  the rename to `midi-components-0-inout.js` (installation step 2  
  accounts for both states).
- **VU meters unbound** — the unbuffered-connection meter code in  
  `Channel` is commented out, and the declared output numbers are  
  unverified: the deck meter's `0x11` collides with the line-fader MSB on  
  the same channel.
- **Play LED off** — the `PlayButton`'s `midiOut` is commented out  
  (wire-confirmed: no LED lines).
- **Jog-wheel double assignment (cosmetic)** — `this.jogWheel =` appears  
  twice on one line; harmless, but it should read as a single assignment.
- **Unresolved wire questions** — the `script`-source rows above are the  
  capture list: the cue-pad bank selector mechanism is unknown, the  
  track-pad stage-to-group order needs pinning, the pitch/line fader  
  MSB/LSB encoding is uncaptured, the LOAD LED claim is unverified, and  
  the jog `wheelResolution` 2600 is sourced nowhere.

## Links and license

- [AGENTS.md](AGENTS.md) — the mapping standard.  
- Sibling mappings: [Akai AMX](https://github.com/FlorisVedder/Mixxx-Controller-Mapping-Akai-AMX)  
  · [Denon DN-SC-2000](https://github.com/FlorisVedder/Mixxx-Controller-Mapping-Denon-DN-SC2000)

- [Mixxx 2.6 manual](https://manual.mixxx.org/2.6/en/) ·  
  [Mixxx Controls reference](https://manual.mixxx.org/2.6/en/chapters/appendix/mixxx_controls.html)
- [Components JS wiki](https://github.com/mixxxdj/mixxx/wiki/Components-JS) ·  
  [MIDI scripting wiki](https://github.com/mixxxdj/mixxx/wiki/Midi-Scripting) ·  
  [Vestax VCI-400 (archived product page)](https://web.archive.org/web/20130814194728/http://www.vestax.com/v/products/detail.php?cate_id=186&parent_id=8)

License: GPL-3.0-or-later (see `package.json`).

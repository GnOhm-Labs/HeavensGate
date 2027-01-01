Heavens Gate is a MIDI arpeggiator and step sequencer.

ARP turns the chord you hold into a pattern. REC records notes and chords step by step from your keyboard. STEP is a classic sequencer with up to 128 steps that stays in a scale. Also: velocity, rest and tie per step, ratchet, 303-style slide, drag MIDI into your DAW, Euclidean rhythm, chance and mutate, presets, and seven skins.

VST3 for 64-bit Windows. An early build (0.1.2). Unzip and copy the HeavensGate.vst3 folder to C:\Program Files\Common Files\VST3, then rescan in your DAW.

Manual, pictures and updates: https://github.com/GnOhm-Labs/HeavensGate

Made by GnOhm-Labs, 

Framework made with Claude Code.

**Made with [Claude Code](https://claude.com/claude-code):** the ideas, the choices and the testing
are GnOhm-Labs'; Claude, Anthropic's AI, wrote the code for me.

Version 0.1.2, an early build.

![The ARP page: holding Cmaj7, with the notes it plays and their velocities](docs/screenshots/arp.png)

**Seven skins:** White, Striped, Black, Cyberpunk, Vintage, Black & White and White & Black. Right-click an empty spot on the panel for the menu.

![The striped look](docs/screenshots/striped.png)

![The Cyberpunk look](docs/screenshots/cyber.png)

![The Vintage look](docs/screenshots/vintage.png)

![The plain black look](docs/screenshots/plain.png)

![The Black & White look](docs/screenshots/mono.png)

![The White & Black look](docs/screenshots/inverted.png)

## Download

Get **HeavensGate-windows.zip** from the [releases page](https://github.com/GnOhm-Labs/HeavensGate/releases)
(64-bit Windows). Unzip it, copy the **HeavensGate.vst3** folder to

    C:\Program Files\Common Files\VST3

(Windows asks for permission), then restart your DAW or rescan.

> **Updating:** writing to that folder takes administrator rights, so the **get** button shows
> "couldn't update" there. Download the new zip and replace the folder instead.

## What it is

Heavens Gate takes the keys you hold, or a line you have recorded or drawn, and turns them into notes in time with
your DAW. It makes **no sound of its own**: put it on a track before a synth.

## What it does

- **ARP**: up, down, up/down, join, spread and random, over 1 to 4 octaves, with a velocity, rest and tie for each
  step and a length of 1 to 32 steps if you want a short loop.
- **REC**: step-record notes, chords, rests and ties from your keyboard, set each step's velocity, then transpose the line by holding a key.
- **STEP**: a slider sequencer of 1 to 128 steps that stays in the scale you pick.
- **Ratchet**: strike any step 1 to 4 times.
- **Slide**, 303 style: overlapping notes, or pitch bend for synths without legato glide.
- **Orders** for REC and STEP: forward, reverse, ping-pong, pendulum, zigzag, walk and random.
- **Rhythm**: Euclidean fills and rotation, gate length, chance and mutate, with a seed that makes it repeatable.
- **Playing**: loop, chaos or once; re-trigger on a new chord, a new note, every bar or never; latch.
- **Drag MIDI**: drag the pattern on to a track as a MIDI file.
- **Chord names** on the display.
- **Skins**: White, Striped, Black, Cyberpunk, Vintage, Black & White or White & Black, from a right-click menu.
- **Presets**: save, load and step through them from the panel.
- **Updates**: the display says when a newer version is out, and **get** installs it.

![The REC page: a recorded line of chords with their velocities](docs/screenshots/rec.png)

![Ratchet: steps struck up to four times](docs/screenshots/ratchet.png)

![Slide on the STEP page, using pitch bend](docs/screenshots/slide.png)

![The STEP page: 24 steps in A harmonic minor](docs/screenshots/step.png)

The full guide is [Manual.pdf](Manual.pdf), and what changed is in [CHANGELOG.md](CHANGELOG.md).

## What is ours, and what comes from others

| Part | Who made it | License |
|---|---|---|
| The plugin: arpeggiator, sequencer, panel, presets, updater and manual | GnOhm-Labs/Claude Code | free download |
| Plugin interface: the VST 3 SDK | Steinberg | [MIT](licenses/VST3.txt) |
| Window toolkit: VSTGUI | Steinberg | [BSD 3-clause](licenses/VSTGUI.txt) |

This repository holds the downloads and the manual. The source code is not published.

## Known limits

- When its window is opened, it asks GitHub for the number of the latest version, to show the line on the display.
  Nothing is downloaded unless you press **get**.
- Windows only, and not code-signed.
- Tested mostly in Reaper.

Found something wrong? [Open an issue](https://github.com/GnOhm-Labs/HeavensGate/issues).

VST is a registered trademark of Steinberg Media Technologies GmbH.

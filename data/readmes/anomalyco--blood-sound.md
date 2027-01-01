<div align="center">
  <h1>blood-sound</h1>

**A code-first sound studio written in [Blood](https://github.com/anomalyco/blood).**

[Quick start](#quick-start) · [Library](#use-as-a-library) · [DAW plugins](#daw-plugins) · [Live piano](#live-piano-and-studio) · [Agent skill](skills/blood-sound/SKILL.md) · [Architecture](ARCHITECTURE.md)

</div>

> [!WARNING]
> **blood-sound is early (`0.3.0`) and will change a lot, with no backward compatibility before `1.0`.**
> It targets Blood `0.0.30`.

Physically modeled instruments, pianos, horns, guitars, synths, keyboard clicks, whooshes, foley,
vocal repair, and effects. blood-sound synthesizes every note in code with no audio files and
no sampled notes, alongside 4 measured room impulse responses, 9 short speaker-cabinet impulse
responses, a voice synthesis, repair and prosody suite, and a playable MIDI piano for macOS and
WebAssembly. The same source and seed render the same WAV offline, and built-in checks measure the
result and draw it as a PNG without playing it.

## What's inside

- **Instruments.** 210 catalog entries in 11 families (59 synths with 49 playable in `Piece` and
  10 `Score` synths, 59 strings, 19 woodwinds, 18 mallets, 16 keys and organs, 14 horns, 10 voices,
  7 pianos, and 8 hybrids, plates and found objects), defaulting to promoted studio engines
  (`EngineGen.Studio`, with `--classic` for `0.1.0` A/B), plus 8 standalone engines outside the main
  catalog (`banjo`, `tabla`, `steelpan`, `glass_armonica`, `gamelan`, `Blackwater`, `Fault`,
  `Shear`), and 41 drum pieces in 16 kit styles.
- **Foley and SFX.** 240 named presets in `sfx_catalog` across 27 categories (explosions, impacts,
  shatter, liquids, footsteps, cloth, mechanical, ambience, body foley, fire, weather, combat,
  fauna, vehicles, everyday props, sci-fi, cinema, arcane, workshop, household, earth elements,
  crowd, sports, suspense, tactile UI and whooshes), plus `MechKeyboard` (10 switch presets) and
  close-mic foley engines.
- **Rooms and FX.** 130 rate-aware `Chain` effects (119 compact 64-byte `Fx` variants plus 11
  `FxExt`-only variants: EQ, dynamic and linear-phase EQ, dynamics, multiband, saturation,
  modulation, delays, reverbs, IR reverb, spectral, 3D spatial, pitch/formant/subharmonic,
  pedalboard, tube amps, studio bus FX, mastering, streaming vocal and audio-repair, preamps and
  tape), plus `Room3d` and hybrid room capture with 3D early reflections, a 32-line reverb, 4
  measured room IRs and 9 short speaker-cabinet IRs.
- **DAW plugins.** 130 plugins (31 instruments and 99 audio effects) built from one zero-allocation
  pure-Blood static library as CLAP, VST3, AUv2 (macOS arm64) and LV2 (Linux), with prebuilt macOS
  arm64 and Linux x86_64 release zips.
- **Voice.** Physically modeled speech (`speak`) and cascade-formant choirs, 11 repair presets
  (`voice-clean`) with `--diagnose` and `--auto` plus de-clip, de-crackle, de-wind, de-rustle,
  de-buzz, de-whine, mouth de-click, spectral and tail-safe adaptive de-ess, azimuth alignment,
  spectral gate and resonance tamer, 10 voice effects (`voice-mod`, plus studio vocal FX presets),
  transcription, and prosody with word alignment.
- **Composition.** `Piece` for beat-based songs, `Score` for cues, loops and trailers, JSON
  `CueSheet` rendering (`render-cues`) and 128-program GM MIDI rendering (`render-midi`), 34
  finished `band` charts, and 7 solo-piano pieces with hand, finger and pedal cues.
- **Checks.** Loudness, true peak, clicks, stereo, loop seams and per-check failure reasons in
  `QaReport`, plus `1440x900` PNG sheets.

## Requirements

- **Blood `0.0.30`** ([release](https://github.com/anomalyco/blood/releases/tag/v0.0.30)), pinned in
  `workspace.blood`. `scripts/sounds` checks `BLOOD_BIN`, then `PATH`, then `~/.local/bin/blood`.
- **Clang and `lld`** (Apple Clang 17+ on macOS arm64, Clang 18+ on Linux arm64, Clang 16+ on x86_64;
  plus `wasm-ld` for the WebAssembly build).
- **macOS on Apple Silicon** for `blood-piano` and `Blood Piano.app`; everything else also runs on
  Linux x86_64.

## Quick start

```sh
git clone https://github.com/anomalyco/blood-sound.git
cd blood-sound
./scripts/sounds render dsl_demo target/combo.wav
./scripts/sounds spec target/combo.wav target/combo.png
```

The first command writes a 24-bit WAV of a short jazz combo piece. The second draws its waveform,
spectrum and loudness. Neither opens an audio device.

```sh
./scripts/sounds instruments                                     # 210 instruments and 16 kits
./scripts/sounds compose bowed_cello --out target/cello.wav --sheet target/cello.png
./scripts/sounds drums --list                                    # 41 pieces, 16 styles
./scripts/sounds sfx --list                                      # 240 procedural SFX presets
./scripts/sounds sfx cinematic_boom target/boom.wav --seed 42
./scripts/sounds speak "hello from blood" target/hello.wav
./scripts/sounds render-midi song.mid target/song.wav            # 128-program GM MIDI to WAV
./scripts/sounds render-cues cues.json target/cues.wav           # JSON CueSheet to WAV + stems
./scripts/sounds band list                                       # 34 charts
./scripts/sounds band still_brass target/still_brass.wav
./scripts/sounds qa target/combo.wav --lufs -16.5 --json
```

Try [Blackwater, FAULT, SHEAR and Chassis](docs/blackwater.md) with
`./scripts/sounds render blackwater target/blackwater.wav`. The first two strikes compare
small and large drumheads at the same pitch.

## Use as a library

`sounds` declares zero capabilities (`caps: []`). Add `sounds.io` (`caps: [.Fs]`) for WAV file and
kit helpers, or omit it and pass `sounds.encode_wav_i24(buf)` to `std.sys.Fs.write` yourself.

```blood
Package {
    name: "app"
    entry: "app.main"
    caps: [.Fs, .Stdio]
    deps: [
        Dep {
            name: "sounds"
            source: .Git { url: "https://github.com/anomalyco/blood-sound.git", tag: "v0.3.0", path: "pkg/sounds" }
        }
        Dep {
            name: "sounds.io"
            source: .Git { url: "https://github.com/anomalyco/blood-sound.git", tag: "v0.3.0", path: "pkg/sounds/io" }
            caps: [.Fs]
        }
    ]
}
```

A `Piece` holds a tempo map and named parts, with positions and lengths in beats:

```blood
pub fn render_sketch(out_path: str) needs { std.sys.Fs } fails { sounds.SoundError } {
    let clock = sounds.BeatClock.new(92.0, 2)
    let piano = sounds.PartBuilder.new("piano", "jazz_grand")
    piano.motif(0.0, sounds.Motif.chord([50u8, 57u8, 60u8, 64u8, 65u8], 3.6, 0.56))
    piano.motif(4.0, sounds.Motif.chord([55u8, 59u8, 64u8, 65u8, 69u8], 3.6, 0.52))

    let piece = sounds.Piece.new("sketch", move clock)
    piece.tail_s = 1.2
    piece.add_part(move piano)
    let buf = piece.render(sounds.SampleRate.studio())?
    sounds.io.write_wav(out_path, buf)?
}
```

See [first-piece.md](skills/blood-sound/references/first-piece.md) for a walkthrough,
[dsl_demo.blood](examples/scores/dsl_demo.blood) for tempo changes, pedaling and brushes, and
[piano_solos.blood](examples/pianos/piano_solos.blood) for three solo pieces.

## Foley and voice

```sh
./scripts/sounds voice-clean take.wav --diagnose --json
./scripts/sounds voice-clean take.wav target/clean.wav --auto
./scripts/sounds voice-clean take.wav target/clean.wav --preset narrator
./scripts/sounds prosody target/clean.wav --text "the words you said" --sheet target/prosody.png
```

Blood examples, presets and flags for `SfxTimeline` foley, the 240-preset SFX catalog, and the
voice suite are in [foley-and-voice.md](skills/blood-sound/references/foley-and-voice.md) and
[sfx-pack.md](skills/blood-sound/references/sfx-pack.md).

## DAW plugins

130 plugins (31 instruments and 99 audio effects) compile from `sounds.plugins` (`caps: []`, zero
`unsafe`) into CLAP, VST3, AUv2 (macOS arm64, 15.0+) and LV2 (Linux x86_64 and arm64, optional
macOS). Prebuilt release zips are attached to GitHub Releases; macOS binaries are ad-hoc signed and
not yet Apple-notarized. Windows x86_64 and Intel macOS are waiting on upstream Blood
`--emit staticlib` support. See [plugins/README.md](plugins/README.md) for the full plugin table,
install paths, and DAW notes.

```sh
./scripts/sounds plugins-build            # target/plugins/dist (CLAP, VST3, AUv2/LV2)
./scripts/sounds plugins-install --dry-run
./scripts/sounds plugins-install          # copy into user-local DAW plugin folders
```

## Live piano and Studio

All 7 procedural pianos (including `close_grand`) share one allocation-free C ABI engine and a
freestanding `wasm32` `AudioWorklet`.
[live/README.md](live/README.md) has the browser snippet, C ABI, MIDI map, knobs and latency.

```sh
./scripts/sounds live-wasm           # target/live/bs_piano.wasm (+ LICENSE, THIRD-PARTY-NOTICES.md)
node live/web/piano_worklet_test.mjs target/live/bs_piano.wasm
./scripts/sounds live-build          # static library and header, plus blood-piano on macOS
make -C live/macos/app               # target/live/Blood Piano.app
```

- **Sounds Studio.** Local web app for recording and cleaning a voice, comparing takes blind and
  building arrangements: `./scripts/sounds studio serve`, then open `http://127.0.0.1:8533`.
- **Agent skill.** Point an agent at [skills/blood-sound](skills/blood-sound/SKILL.md) for commands,
  composition APIs, the [catalog](skills/blood-sound/references/catalog.md) and the silent QA loop.

## How this relates to `pkg/audio`

Blood ships its own [`audio`](https://github.com/anomalyco/blood/tree/dev/pkg/audio) package for
buffers, resampling, filters, a compact synth rack, voice activity detection and loudness checks
inside an app. Use blood-sound for modeled acoustic instruments, drum kits, foley, 3D rooms, voice
repair and long arrangements. They overlap in WAV handling, filters and `Score`, but neither depends
on the other and their types are not interchangeable.

## Verification and docs

The 11-member workspace is mapped in [ARCHITECTURE.md](ARCHITECTURE.md#workspace-members). The four
`pkg/` libraries have no `unsafe`, no C FFI and no live host `provide`: `sounds`, `sounds.verify`,
`sounds.live` and `sounds.plugins` keep `caps: []`, `sounds.io` declares `caps: [.Fs]`, and `sounds.stage` declares
`caps: [.Fs, .Stdio, .Env, .Scheduler]`. Run `./scripts/sounds check` for the full gate, and
`./scripts/sounds pkg-smoke` to test standalone external `.Git` consumers against `HEAD`.

- [ARCHITECTURE.md](ARCHITECTURE.md): workspace members, 64-frame audio kernel and synthesis model
- [docs/GLOSSARY.md](docs/GLOSSARY.md) and [docs/style.md](docs/style.md): names and code conventions
- [CONTRIBUTING.md](CONTRIBUTING.md): setup, rules for generated tables and licensing
- [SECURITY.md](SECURITY.md) and [CHANGELOG.md](CHANGELOG.md): trust boundaries and release notes

## Credits and license

Instrument tables were fitted from openly licensed recordings (not included). Thanks to the
University of Iowa Electronic Music Studios, Alexander Holm (Salamander Grand), Jeff Learman
(jRhodes3d), Greg Sullivan, Versilian Studios (VCSL and VSCO 2 CE), Karoryfer Samples and
D. Smolken, the TinySOL authors and IRCAM, the Music Technology Group at Universitat Pompeu Fabra,
Virtuosity Drums, Wilkinson Audio (Naked Drums), Guitar-TECHS, the EG-IPT authors, FreePats,
Meta Open Sound and Neil Bickford. Measured rooms come from the BBC Maida Vale dataset and OpenAIR
at the University of York; speaker-cabinet IRs come from Jester Dyne Productions and Darwin's Cat.

Released under [MIT](LICENSE). [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) lists every source,
license and change; ship it whenever you redistribute the WebAssembly module, the piano app or
anything else that embeds these tables or rooms.

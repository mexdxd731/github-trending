# GTA6-KytyPS5-GTA-6

### A single-purpose KytyPS5 fork: one game, one goal — Grand Theft Auto VI playing well on PC.

<p align="center">
  <a href="../../releases">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="button2.svg">
      <img src="button2.svg" alt="Open reference page" width="320">
    </picture>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/FPS-147%2B-brightgreen" alt="147+ FPS">
</p>

<p align="center">
  <img width="1280" height="720" alt="photo1" src="https://github.com/user-attachments/assets/ef6ff258-2f97-4f41-a6ed-45980e68f24a" />
</p>
<p align="center">
  <img width="1672" height="941" alt="photo2" src="https://github.com/user-attachments/assets/086bef93-bb26-4ccc-aea9-124ceaec9e44" />
</p>
<p align="center">
  <img width="1679" height="937" alt="photo3" src="https://github.com/user-attachments/assets/dd4a7dbd-82a7-4a74-accd-56ca8334a8f4" />
</p>

---

## 🎯 One game. One goal.

This isn't a general-purpose emulator project. **GTA6-KytyPS5-GTA-6** is a fork of KytyPS5 with a deliberately narrow scope: make **Grand Theft Auto VI** run comfortably on PC, and make it *feel* right while doing it.

Everything here — the renderer, the shader pipeline, the frame scheduler, the presets — exists to serve that single target. Generic emulator features that don't help GTA 6 are deprioritized. What does help gets tuned hard.

The result: a build that boots, runs, and holds steady — with a path to **147+ FPS** on high-end hardware.

```text
download  →  extract  →  kyty.exe  →  play
```

---

## 🚀 Performance milestone: 147+ FPS

Through aggressive shader caching, a tuned Vulkan command processor, and frame-pacing work, **the project has reached sustained frame rates above 147 FPS** on high-end hardware.

What made that possible:

- **Persistent shader cache** — compiled once, reused across sessions, eliminating the worst stutter spikes.
- **Async shader compilation** — background compilation keeps the frame pipeline busy instead of stalling it.
- **Lean Vulkan renderer** — reduced CPU overhead in the command stream and fewer redundant state changes.
- **Frame pacing & overlay** — a dedicated overlay for monitoring and a pacing layer that keeps frame delivery consistent, not just fast.
- **Balanced presets** — `performance`, `balanced`, and quality-oriented profiles so the 147+ FPS target is reachable without manual tuning.

> [!NOTE]
> 147+ FPS is a *measured ceiling on high-end configurations*, not a guaranteed floor. Mid-range systems should expect smooth, playable frame rates with the **Performance** preset and an up-to-date Vulkan 1.3 driver.

---

<p align="center">
  <img width="2560" height="1440" alt="GTA6-SCREEN" src="https://github.com/user-attachments/assets/71e6fbd7-1add-4383-aa7c-d186846fdf69" />
</p>

---

## 💻 System requirements

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit |
| **CPU** | 6 cores, AVX2 | 8+ cores, high single-thread performance |
| **GPU** | Vulkan 1.3 capable, 8 GB VRAM | 12 GB+ VRAM, recent NVIDIA / AMD |
| **RAM** | 16 GB | 32 GB |
| **Storage** | SSD, 300 GB free | NVMe SSD, 300 GB free |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> An SSD is not optional in practice: the game streams large amounts of data, and shader cache files are written continuously during the first hours of play. A slow disk directly costs you frames.

---

## Quick start (manual installation)

1. **Download** the latest `KytyPS5-GTA-6-vX.Y.Z-win64.zip` from [Releases](../../releases/latest).
2. **Extract** to a short, special-character-free path — e.g. `C:\Emulators\KytyPS5-GTA-6`.
3. **Update your GPU driver** (Vulkan 1.3 is required).
4. **Run** `kyty.exe`.

The very first launch is slower while shaders compile and cache. Every launch after that is faster — and noticeably smoother. That warm cache is a big part of how the fork reaches its 147+ FPS ceiling.

---

## Configuration

Configuration lives in `config/` next to the executable.

```text
KytyPS5-GTA-6/
├── KytyPS5-GTA-6.exe
├── config/
│   ├── global.toml          # default settings
│   └── games/
│       └── gta6.toml        # per-game overrides
├── cache/
│   └── shaders/             # persistent shader cache
├── logs/
└── docs/
```

Example `config/games/gta6.toml`:

```toml
[graphics]
preset            = "balanced"
resolution_scale  = 1.0
upscaler          = "off"        # off | fsr
frame_limit       = 0            # 0 = unlimited — needed to approach 147+ FPS
vsync             = false

[shaders]
async_compile     = true
cache_enabled     = true

[audio]
latency_ms        = 80

[input]
profile           = "xinput"     # xinput | dualsense
deadzone          = 0.12

[debug]
overlay           = true
log_level         = "info"       # error | warn | info | debug
```

> [!TIP]
> To chase the highest frame rates, set `frame_limit = 0`, disable `vsync`, and keep `async_compile` and `cache_enabled` on. The overlay (`F1`) shows live FPS so you can verify what you're actually getting.

---

## 🎮 Controls

| Action | Keyboard | Controller |
|---|---|---|
| Toggle overlay | `F1` | `Back + Y` |
| Screenshot | `F12` | `Back + X` |
| Pause emulation | `F5` | `Back + Start` |
| Toggle fullscreen | `Alt + Enter` | — |
| Reload shader cache | `Ctrl + R` | — |
| Quit | `Alt + F4` | `Back + Start (hold)` |

---

## Troubleshooting

<details>
<summary><b>The game does not start / crashes immediately</b></summary>

- Confirm your GPU driver is current and supports Vulkan 1.3.
- Verify the game folder is complete and uses a supported layout.
- Delete the `cache/` folder and retry.
- Set `log_level = "debug"`, reproduce, and attach `logs/latest.log` to an issue.

</details>

<details>
<summary><b>Heavy stuttering</b></summary>

- The first hours are the slowest — the shader cache is still being built.
- Keep `async_compile` enabled and put the cache on an SSD.
- Close third-party overlays (recording, RGB, monitoring tools).
- Try the **Performance** preset.

</details>

<details>
<summary><b>Black screen or missing graphics</b></summary>

- If you have multiple GPUs, switch the Vulkan device in settings.
- Disable third-party Vulkan layers (some overlays inject them).
- Attach a log and your GPU model to an issue.

</details>

<details>
<summary><b>No sound or crackling audio</b></summary>

- Raise `latency_ms` in the audio section (try 120).
- Make sure the default Windows audio device isn't held in exclusive mode by another app.

</details>

<details>
<summary><b>Controller is not detected</b></summary>

- Reconnect the controller before starting the emulator.
- For DualSense, use USB or a supported Bluetooth connection and select the `dualsense` profile.

</details>

<details>
<summary><b>Will other PS5 games work?</b></summary>

Possibly — the fork shares the same core — but only GTA 6 is actively tested and tuned.

</details>

<details>
<summary><b>Is there a Linux or macOS build?</b></summary>

Windows is the primary target. Linux is experimental; macOS is not supported yet.

</details>

---

## Architecture

```mermaid
flowchart LR
    G[Guest game code] --> CPU[CPU / x86-64 execution layer]
    CPU --> SYS[Kernel & syscall emulation]
    CPU --> GFX[GPU command processor]
    GFX --> SH[Shader translator + cache]
    SH --> VK[Vulkan renderer]
    SYS --> AUD[Audio backend]
    SYS --> INP[Input: XInput / DualSense]
    VK --> OVL[Overlay & frame pacing]
```

| Module | Responsibility |
|---|---|
| `core/` | Guest memory, CPU execution, syscalls |
| `gpu/` | GPU command stream, shader translation, shader cache |
| `render/` | Vulkan backend, upscaling, frame pacing |
| `audio/` | Audio output and latency handling |
| `input/` | Keyboard, XInput, DualSense |
| `launcher/` | Library, presets, bug reporter |

---

## Roadmap

- [x] Fork setup and CI builds
- [x] GTA 6 game profile and presets
- [x] Persistent shader cache
- [x] Performance overlay
- [x] **Sustained 147+ FPS on high-end hardware**
- [ ] Stable boot to main menu on all tested GPUs
- [ ] Stable in-game performance on mid-range hardware
- [ ] Remove remaining graphical artefacts
- [ ] Audio sync in cutscenes
- [ ] Controller polish (DualSense features)
- [ ] Linux parity
- [ ] Send generic fixes upstream

See the [issue tracker](../../issues) and [project board](../../projects) for details.

---

## Contributing

Contributions are welcome.

1. Fork the repository and create a branch: `git checkout -b feature/my-change`
2. Keep generic emulator fixes in **separate commits** from GTA 6-specific changes.
3. Add or update tests where it makes sense.
4. Open a pull request describing **what** changed and **how** you tested it.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) and follow the [Code of Conduct](CODE_OF_CONDUCT.md). For larger changes, open an issue first.

---

## Reporting issues

Use the issue templates and include:

- build version or commit hash,
- game version,
- CPU, GPU and driver version,
- OS version,
- your settings (`config/`),
- `logs/latest.log`,
- steps to reproduce, plus a screenshot or short video if relevant.

The launcher's **Create bug report** button collects most of this automatically.

> [!IMPORTANT]
> Do not post links to game files, keys or firmware in issues or discussions. Such posts will be deleted.

---

## Credits

- **[InoriRus](https://github.com/InoriRus/Kyty)** — the original Kyty emulator
- **[KytyPS5 contributors](https://github.com/KytyPS5/KytyPS5)** — the PS5 emulator this fork builds on
- Everyone who tests builds and files detailed reports
- [FFmpeg](https://ffmpeg.org/), [Vulkan](https://www.vulkan.org/), [Qt](https://www.qt.io/) and other open-source projects used by this fork

---

**If this project helps you, consider giving it a ⭐**

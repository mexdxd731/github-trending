<div align="center">

# ⚡ RustTools — Ultra-Light FPS Optimizer & Stutter Fix for Rust

**Under 4 MB executable. Zero background bloat. Dominate 200+ pop raids.**  
A featherweight Windows utility engineered specifically for the Steam version of **Rust** — loads fresh optimization profiles on launch and exits cleanly when you play.

[📥 **Download RustTools v1.0.0 (.zip)**](https://github.com/atharvamali07/rust-fps-optimizer/releases/download/1.0.0/RustTools.zip) • [📊 **Benchmarks**](#-real-world-impact) • [✨ **Features**](#-key-features) • [🛡️ **Safety & EAC**](#%EF%B8%8F-security--easy-anti-cheat) • [❓ **FAQ**](#-faq)

</div>

---

## 🎯 Why Your High FPS Still Feels Laggy in Rust

An average counter showing **110 FPS** means nothing if your game freezes for **120 ms** the exact second a rocket hits your base or you turn toward a clan compound. 

**RustTools** doesn't use bloated 300 MB launchers or generic "PC cleaner" gimmicks. Packaged into a **sub-4 MB executable** that dynamically fetches the latest optimization rules on startup, it targets the **three real architectural bottlenecks** of Rust's Unity engine:

1. **🔄 Unity Garbage Collection (GC) Stutters**  
   Rust allocates memory rapidly on busy servers and periodically pauses the main thread to clean it up—causing rhythmic freezes even when standing still. **RustTools** calculates the exact `gc.buffer` allocation tailored to your physical RAM so collections happen far less often without triggering Windows page-file thrashing.
2. **🧠 Severe CPU Bottlenecks (Entity & Shadow Overhead)**  
   On 200+ player servers, your GPU often sits at 50% usage while your CPU drowns in shadow casters, draw distance calculations, and explosion debris. Our presets strip CPU-heavy clutter while preserving crystal-clear player visibility.
3. **🗑️ Broken "Placebo" Launch Options**  
   Outdated YouTube guides still tell players to paste flags like `-high`, `-cpuCount`, `-exThreads`, or `-malloc=system`. In modern Rust builds, these do nothing—or worse, starve Discord/in-game voice chat of CPU priority. We purge dead flags and apply only verified startup arguments.

---

## 📊 Real-World Impact

> *Tested on a mid-range rig (Ryzen 5 5600, RTX 3060 12GB, 32GB DDR4, NVMe SSD, 1080p) running a 2-minute loop around a massive clan compound on a full 200-player server.*

| Metric | Default Rust Settings | With **RustTools** (*Raid Ready*) | Improvement |
| :--- | :---: | :---: | :---: |
| **Average FPS** | 96 FPS | **134 FPS** | `+39.5%` 🚀 |
| **1% Low FPS** *(Smoothness)* | 38 FPS | **86 FPS** | `+126%` 🔥 |
| **Stutters (>50 ms freezes)** | 23 freezes | **1 freeze** | `-95.6%` ⚡ |
| **Worst Frame Spike** | 112 ms | **48 ms** | `-57%` 🎯 |

---

## ✨ Key Features

* **🪶 Sub-4 MB Native Footprint & Cloud-Synced Rules**  
  The entire `RustTools.exe` binary is **under 4 MB** (and just ~1.4 MB zipped)—no heavy frameworks, no installers, and no disk clutter. On launch, it dynamically pulls the latest up-to-date optimization profiles so your configs stay compatible with fresh Rust patches without constant manual re-downloads.
* **🧠 RAM-Aware `gc.buffer` Engine**  
  Automatically scales memory headroom to your hardware (`4096 MB` for 32GB+, `2048 MB` for 16GB, safe default for 8GB) to eliminate periodic GC freezes.
* **🎛️ Purpose-Built `client.cfg` Presets**
  * ⚔️ **Raid Ready *(Recommended)*:** Built for maximum combat clarity. Kills shadow cascades, grass, ambient occlusion, and explosion gibs (`effects.maxgibs 0`) while locking draw distance at `1500` so you never miss a distant base or heli.
  * 🥔 **Potato Mode:** Squeezes every last frame out of older quad-core CPUs and gaming laptops without turning enemies into unrecognizable blobs.
  * ⚖️ **Balanced:** Clean visuals and smooth frame pacing for casual roaming and building.
* **🚀 Steam Launch Options Sanitizer**  
  Automatically cleans legacy junk from your Steam startup string and applies `-window-mode exclusive` and `-nolog` for lower input latency.
* **⚡ Windows Gaming Pipeline Tweaks**  
  One-click configuration for Windows **Game Mode**, **Hardware-Accelerated GPU Scheduling (HAGS)**, **High Performance** power plan, and disabling **Game Bar** background recording.
* **📈 Built-in Frame-Time Benchmark**  
  Don't trust blind promises—measure it yourself. Record a 2-minute baseline run before optimizing, apply a preset, and compare your **Average FPS**, **1% Lows**, and **Freeze Count** side-by-side.
* **🛡️ Diff Preview & One-Click Restore**  
  Before writing a single byte, **RustTools** shows you every exact value it plans to change and creates a timestamped local backup. Revert to your original setup anytime in 1 click.

---

## 🆚 Why Choose RustTools?

| Feature | **RustTools** | Generic Boosters *(Razer, etc.)* | Copy-Paste Reddit Guides |
| :--- | :---: | :---: | :---: |
| **App Size** | ✅ **< 4 MB** *(Portable)* | ❌ 200–500 MB+ bloat | ✅ N/A |
| **Dynamic Config Updates on Launch** | ✅ Automatic | ⚠️ Heavy client updates | ❌ Outdated fast |
| **Rust-Specific `gc.buffer` RAM Calculation** | ✅ Automatic | ❌ None | ⚠️ One-size-fits-all |
| **Strips Harmful/Placebo Launch Flags** | ✅ Yes | ❌ No | ❌ Usually adds them |
| **Zero Background Processes During Gameplay** | ✅ Closes completely | ❌ Eats RAM/CPU in tray | ✅ N/A |
| **Instant 1-Click Backup & Diff Restore** | ✅ Yes | ⚠️ Partial | ❌ Manual file hunting |
| **Account / Telemetry / Ads** | ✅ **Zero** | ❌ Account + Ads | ✅ None |

---

## 🛡️ Security & Easy Anti-Cheat

Because **RustTools** is distributed as a pre-built executable, we follow strict transparency standards so you always know what runs on your PC:

* **100% Easy Anti-Cheat Safe:** RustTools acts purely as a smart configuration editor. It **never** injects into `RustClient.exe`, **never** reads game memory, **never** modifies protected game assets, and uses **no** in-game overlays. Every tweak it applies is identical to typing official commands into the `F1` console or Steam Properties. *(Disclaimer: As an independent tool, we cannot speak officially on behalf of Facepunch Studios).*
* **Zero Background Footprint:** Once you click **Apply**, you can close RustTools completely. Nothing stays running in the background while you play.
* **No Accounts or Ads:** No logins, no personal data tracking, and zero ads.
* **Verifiable Builds:** Every release on GitHub includes `SHA256SUMS.txt` hashes and a direct **VirusTotal** scan report link.

---

## 🚀 Quick Start Guide

1. **Download:** Grab [**RustTools.zip (v1.0.0)**](https://github.com/atharvamali07/rust-fps-optimizer/releases/download/1.0.0/RustTools.zip) and extract `RustTools.exe` (`< 4 MB`) to any folder.
2. **Measure Baseline *(Optional)*:** Launch Rust, open the **Benchmark** tab in RustTools, and walk a 2-minute route near a large base to log your current frame times.
3. **Close Rust & Steam:** Exit both completely *(required so Steam doesn't overwrite your new launch options)*.
4. **Apply Preset:** Run **RustTools.exe** (it automatically fetches the latest optimization rules on startup), pick **Raid Ready**, review the exact config diff, and hit **Apply**.
5. **Play & Verify:** Launch Rust and re-run your benchmark route to see the difference in 1% lows and freeze counts.

> 💡 **Pro Tip:** Major Rust patches occasionally reset `client.cfg`. Toggle **"Auto-Reapply After Updates"** in Settings so your optimizations survive wipe day automatically.

---

## ❓ Frequently Asked Questions

<details>
<summary><b>Is RustTools free to use?</b></summary>
<br>
Yes! RustTools is free to download and use with no hidden subscriptions or paywalled FPS presets.
</details>

<details>
<summary><b>Why is RustTools.exe under 4 MB?</b></summary>
<br>
RustTools is built without bloated UI frameworks or bundled megabytes of static assets. On startup, it dynamically loads the latest lightweight optimization profiles and rules, keeping the executable fast, portable, and clean.
</details>

<details>
<summary><b>Why does Windows SmartScreen show an "Unknown Publisher" warning?</b></summary>
<br>
Independent Windows apps without an expensive Extended Validation (EV) code-signing certificate trigger a standard SmartScreen prompt on new builds. You can verify file integrity using the <code>SHA256SUMS.txt</code> file and the VirusTotal link attached to every GitHub Release.
</details>

<details>
<summary><b>Will this fix rubberbanding, high ping, or delayed hit markers?</b></summary>
<br>
No. Rubberbanding and delayed doors are <b>network lag</b> caused by your internet connection or server tick-rate drops. RustTools fixes <b>client-side frame lag</b> (stutters, low FPS, and GC freezes). Use the built-in Frame-Time chart to tell them apart: if your frame-time line is flat while players teleport, it's the server.
</details>

<details>
<summary><b>How do I undo all changes?</b></summary>
<br>
Open RustTools, navigate to <b>Backups → Original Configuration</b>, and click <b>Restore</b>. Your original <code>client.cfg</code>, Steam launch options, and Windows power settings will be restored immediately.
</details>

---

## 📄 License & Legal

Copyright © 2026 **RustTools**. All rights reserved.  
Licensed for personal, non-commercial use. Redistribution, decompilation, or reverse engineering of the binary is prohibited.

*RustTools is an independent utility and is not affiliated with, endorsed by, or sponsored by Facepunch Studios, Valve Corporation, or Epic Games, Inc. Rust, Steam, and Easy Anti-Cheat are trademarks of their respective owners.*


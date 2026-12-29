# StutterPulse — EXPERIMENTAL BETA

> [!WARNING]
> **This is an incomplete experimental beta.** It is not a final release, it is not guaranteed to be stable, and it does not promise to eliminate stutter. It may contain bugs, incorrect diagnoses, features not yet verified on real hardware/games, and changes that temporarily make performance worse. Use it only if you know what you are doing, keep backups, and prefer dry-run/rollback whenever available.

StutterPulse is an Italian-developed Windows project for measuring frametimes, looking for correlations with CPU/GPU/disk/RAM/shader/streaming activity, and comparing one reversible change at a time with before/after measurements.

## Current status

- Source version: **5.1.0 beta**.
- Desktop UI, running-game detection, simulated capture, and PresentMon integration are included.
- Native ETW helper and shader backend are included as source code, but require building and verification on a real Windows system.
- No signed EXE is included.
- PresentMon and SCSKiller are optional external tools and are not included in this repository.
- No external tool can guarantee zero stutter: shader compilation, asset streaming, CPU/GPU/disk limits, and game-engine behavior may remain outside its control.
- Anti-cheat: StutterPulse does not inject DLLs and does not read game memory, but **that does not mean it is approved or safe with every anti-cheat**. Always check the rules of the game.

## Running on Windows

1. Download this repository as a ZIP from GitHub and extract it to a normal folder, for example `C:\StutterPulse\`.
2. Run `0_DOWNLOAD_EVERYTHING.bat` to prepare Python/an isolated environment and download the official verified PresentMon.
3. Start `StutterPulse.bat`.
4. Real PresentMon/ETW capture may require `3_START_APP_ADMIN.bat`.

The full downloader mode may also install C++/CMake build tools to compile native helpers. Read `READ_ME_FIRST.txt` before using it. Some internal documents are still being translated.

## Safety rules

- One change at a time.
- Dry-run before real fixes.
- Rollback when a change is applied by the program.
- Never suspend the game, anti-cheat, drivers, or hardware services.
- Shader-cache cleanup is not routine maintenance and may temporarily increase stutter.

## Privacy

Diagnostics and logs stay local. Always review reports and debug bundles before sharing them: they may contain game/process names and PC specifications.

## Reporting bugs

Useful reports include: game, GPU/CPU/RAM, Windows version, capture mode, capture duration, repeatable scene, and before/after comparison. Do not send passwords, tokens, keys, or unchecked logs.

## License

No open-source license has been selected for this repository yet. Until a license is added, all rights are reserved by the author. Third-party component licenses are listed in `THIRD_PARTY_NOTICES.txt`.
<img width="1217" height="762" alt="Screenshot 2026-12-29 011539" src="https://github.com/user-attachments/assets/7020372b-8cab-41a5-a357-a0c046d396be" />
<img width="1216" height="761" alt="Screenshot 2026-12-29 011439" src="https://github.com/user-attachments/assets/f73d4135-d4c4-449a-af9a-8933488a4b0a" />


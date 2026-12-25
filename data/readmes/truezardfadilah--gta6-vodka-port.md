<img width="459" height="212" alt="image_2026-12-26_00-46-55" src="https://github.com/user-attachments/assets/260ea8aa-57d8-4836-84ac-98881e2c2d4e" />


# Vodka Launcher

**A modern PC launcher and modding platform for Grand Theft Auto VI.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/yourusername/vodka-launcher/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg)]()
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/yourusername/vodka-launcher/pulls)
[![Contributors](https://img.shields.io/github/contributors/yourusername/vodka-launcher.svg)](https://github.com/truezardfadilah/gta6-vodka-port)
[![Stars](https://img.shields.io/github/stars/truezardfadilah/gta6-vodka-port.svg?style=social)](https://github.com/truezardfadilah/gta6-vodka-port)

[![Windows](https://img.shields.io/badge/Windows-10%2B-0078D6.svg?logo=windows&logoColor=white)]()
[![Linux](https://img.shields.io/badge/Linux-Ubuntu%2020.04%2B-FCC624.svg?logo=linux&logoColor=black)]()
[![macOS](https://img.shields.io/badge/macOS-12%2B-999999.svg?logo=apple&logoColor=white)]()
[![C++](https://img.shields.io/badge/C%2B%2B-20-00599C.svg?logo=cplusplus&logoColor=white)]()
[![CMake](https://img.shields.io/badge/CMake-3.20%2B-064F8C.svg?logo=cmake&logoColor=white)]()
[![ImGui](https://img.shields.io/badge/ImGui-Docking-FF6600.svg)]()

[![Repo Size](https://img.shields.io/github/repo-size/yourusername/vodka-launcher.svg)](https://github.com/truezardfadilah/gta6-vodka-port)

[![Code Quality](https://img.shields.io/badge/code%20quality-A-brightgreen.svg)]()

---

## Screenshot
<img width="1679" height="937" alt="photo_2026-12-26_00-58-40" src="https://github.com/user-attachments/assets/abe7bd80-4cbc-47ab-8755-7d9e201d3dec" />
<img width="1044" height="713" alt="image_2026-12-26_00-47-17" src="https://github.com/user-attachments/assets/4be33201-321d-43b9-ad90-8b593a027f12" />


---

## About

**Vodka Launcher** is a desktop application for managing, launching, and modding *Grand Theft Auto VI* on PC. It provides a unified interface for game installation, mod management, configuration profiles, and version control.

> **Note:** GTA VI is a trademark of Rockstar Games and Take-Two Interactive. This project is not affiliated with or endorsed by Rockstar Games.

---

## Features

- **Game Management** — install, update, and launch the game from a single interface
- **Mod Manager** — install, enable, disable, and remove mods with dependency resolution
- **Profile System** — save and switch between configuration profiles
- **Version Control** — manage multiple game versions and roll back updates
- **Download Manager** — resumable, parallel downloads with integrity verification
- **Custom UI** — built with Dear ImGui, fully themeable
- **Multi-language Support** — localization system with community translations
- **Plugin API** — extend functionality with native C++ plugins
- **Crash Reporting** — automatic crash dumps with stack traces
- **Auto-updater** — signed, verified updates

---

## Tech Stack

![C++](https://img.shields.io/badge/C%2B%2B-20-00599C.svg?logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-3.20%2B-064F8C.svg?logo=cmake&logoColor=white)
![ImGui](https://img.shields.io/badge/ImGui-Docking-FF6600.svg)
![DirectX](https://img.shields.io/badge/DirectX-12-0078D6.svg?logo=directx&logoColor=white)
![Vulkan](https://img.shields.io/badge/Vulkan-1.3-AC162C.svg?logo=vulkan&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-4.6-5586A4.svg?logo=opengl&logoColor=white)
![spdlog](https://img.shields.io/badge/spdlog-1.13-009900.svg)
![nlohmann/json](https://img.shields.io/badge/nlohmann%2Fjson-3.11-009900.svg)

---

## Installation

### Prerequisites

| Requirement | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 / Ubuntu 20.04 / macOS 12 | Windows 11 / Ubuntu 22.04 / macOS 14 |
| CPU | 4-core | 8-core |
| RAM | 8 GB | 16 GB |
| GPU | Vulkan 1.2 or DirectX 12 capable | Dedicated GPU |
| Storage | 2 GB free | 5 GB free |
| Compiler | MSVC 2022 / GCC 11 / Clang 14 | MSVC 2022 |

### Building from Source



Usage
Launch vodka-launcher

Select or add a game installation

Configure mods and profiles as needed

Press Play to launch

Detailed documentation is available in the Wiki.

Configuration
The launcher stores its configuration in:

Windows: %APPDATA%\VodkaLauncher\config.json

Linux: ~/.config/vodka-launcher/config.json

macOS: ~/Library/Application Support/VodkaLauncher/config.json

See docs/configuration.md for all available options.

Contributing
Contributions are welcome. Please read CONTRIBUTING.md before submitting a pull request.

Fork the repository

Create a feature branch (git checkout -b feature/my-feature)

Follow the code style in .clang-format

Add tests for new functionality

Open a Pull Request

Discussions: GitHub Discussions

Discord: Join the server

License
Distributed under the MIT License. See LICENSE for more information.

Acknowledgments
Rockstar Games for creating the Grand Theft Auto series

The Dear ImGui, Vulkan, and CMake communities

All contributors and testers

<div align="center">
© 2026–2027 Vodka Launcher Team

![Windows Game Benchmark & Frametime Analyzer](assets/banner.png)

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License">
  <img src="https://img.shields.io/badge/platform-Windows-blue" alt="Windows">
  <img src="https://img.shields.io/badge/runtime-.NET%2010-purple" alt=".NET 10">
  <img src="https://img.shields.io/badge/status-Active-brightgreen" alt="Active Development">
  <img src="https://img.shields.io/badge/price-Free-orange" alt="Free">
</p>

**A powerful free Windows game benchmarking and FPS monitoring application for gamers, PC enthusiasts, hardware reviewers, and performance testers.** Capture frame times, analyze FPS stability, monitor CPU and GPU performance, and compare gaming benchmarks through an intuitive desktop interface — without using the command line.

## ⬇️ Installation

**Download the Windows application**

1. Open the repository's [Releases](https://github.com/rust923/windows-game-benchmark-frametime-analyzer/releases) page.
2. Download the latest release archive **`Windows Game Benchmark & Frametime Analyzer 4.3.3.zip`**.
3. Extract the archive into a folder of your choice.
4. Keep **`Windows Game Benchmark & Frametime Analyzer 4.3.3.exe`** and `libvlc.dll` together in that folder.
5. Double-click **`Windows Game Benchmark & Frametime Analyzer 4.3.3.exe`** to launch the application.


## ✨ Features

- 🎮 **Real-Time FPS Counter** — Monitor frames per second while gaming and understand how smoothly your games actually run.
- 📊 **Frametime Capture and Analysis** — Record frame delivery data and identify stuttering, inconsistent frame pacing, and performance fluctuations.
- ⚡ **Advanced Benchmarking** — Capture repeatable gaming benchmark sessions to evaluate hardware, drivers, graphics settings, and system configurations.
- 🖥️ **Customizable In-Game Overlay** — Display live performance statistics using configurable overlay layouts, visual styles, and positioning.
- 🔧 **CPU and GPU Monitoring** — Track hardware performance alongside frame statistics for a more complete picture of gaming performance.
- 📈 **Performance Comparison** — Compare captured sessions and evaluate differences between graphics configurations, hardware upgrades, and driver versions.
- 🎨 **Overlay Layout Editor** — Customize on-screen monitoring elements with flexible tile-based designs and ready-to-use layouts.
- 🚀 **DirectX and Vulkan Compatibility** — Capture supported graphics workloads using integrated Windows frame presentation monitoring.
- 📸 **Benchmark Screenshot Export** — Save analysis visuals to share performance results, document testing sessions, and create hardware reviews.
- 🌍 **Multilingual Interface** — Work with an interface available in multiple languages.

## 🖼️ Overview

![Features](assets/features.png)

## 🚀 Usage

The application is designed to make PC gaming performance testing accessible to beginners while providing detailed information for experienced benchmark enthusiasts.

1. **Launch the application** — Open the Windows desktop interface and configure your preferred monitoring options.
2. **Select your capture settings** — Adjust the capture duration, monitoring preferences, and overlay configuration.
3. **Start your game** — Run a supported game or graphics application.
4. **Capture performance data** — Start a benchmark recording to collect FPS, frametime, and available hardware statistics.
5. **Review the results** — Open the analysis interface and inspect performance graphs and captured metrics.
6. **Compare benchmark sessions** — Evaluate different configurations to understand changes in gaming performance.
7. **Export your findings** — Save screenshots of your results for documentation and sharing.

## 📊 Performance Metrics Explained

Understanding the relationship between FPS and frametime is essential when evaluating gaming performance.

| Metric | Description |
|---|---|
| Average FPS | Average frames rendered per second |
| Frametime | Time required to present an individual frame |
| 1% Low FPS | Performance indicator highlighting slower frames |
| 0.1% Low FPS | Indicator of particularly slow frame delivery |
| Frame Pacing | Consistency of frame presentation |
| CPU Monitoring | Available processor performance statistics |
| GPU Monitoring | Available graphics processor statistics |

### Why Frametime Matters

Average FPS alone does not describe the complete gaming experience.

Two systems can achieve similar average FPS while delivering noticeably different frame pacing. Irregular frametimes can create visible stuttering, even when the FPS counter displays an apparently high number.

Frametime analysis helps identify these inconsistencies and provides additional context when comparing:

- Graphics quality presets.
- Different GPU and CPU configurations.
- Graphics driver updates.
- Game updates and patches.
- Upscaling and frame generation settings.
- Power and performance profiles.

## 🎯 Who Is This Software For?

### Gamers and PC Enthusiasts

Measure gaming performance, investigate stuttering, and understand how graphics settings affect smoothness.

### Hardware Reviewers

Collect benchmark information and create visual performance comparisons for GPU and CPU reviews.

### PC Benchmark Enthusiasts

Build repeatable testing workflows and compare performance across different system configurations.

### Game Developers

Investigate frame pacing behavior and monitor performance during graphics testing.

### Technical Support and Troubleshooting

Collect performance information that can help diagnose unexpected gaming slowdowns and rendering inconsistencies.

## 🖥️ Technology and Compatibility

The application combines Windows desktop technology with frame presentation monitoring and hardware telemetry.

| Component | Technology |
|---|---|
| Operating system | Windows |
| Application runtime | .NET 10 |
| Frame monitoring | PresentMon integration |
| Graphics APIs | DirectX and Vulkan |
| Overlay system | Integrated rendering components |
| Hardware telemetry | BENCHLAB service integration |
| Distribution | Installer and portable packages |

### Windows Compatibility

Designed for modern Windows gaming systems, including 64-bit Windows environments.

The distribution packages include the components required for the integrated overlay functionality, including architecture-specific graphics integration components.

A compatible .NET 10 Desktop Runtime (x64) is required.

## 🎨 In-Game Performance Overlay

The integrated overlay allows you to monitor performance without repeatedly switching away from your game.

Overlay capabilities include:

- Configurable information tiles.
- Multiple visual layout designs.
- Editable overlay appearance.
- Live performance statistics.
- Flexible screen positioning.
- Lightweight rendering improvements.

The tile-based editor makes it possible to create layouts suited to different games, display sizes, and monitoring preferences.

## 📈 Benchmarking Best Practices

For meaningful performance comparisons, consistency is important.

We recommend:

1. Use the same game version for each test.
2. Keep graphics settings identical when comparing hardware.
3. Allow the system to reach a consistent operating temperature.
4. Repeat benchmark runs to account for normal variation.
5. Compare frametime graphs alongside average FPS.
6. Record relevant driver and hardware configuration details.

**Tip:** When investigating stuttering, pay particular attention to frametime spikes rather than relying exclusively on average FPS.

## 🔒 Security and Privacy

Transparency and user control are important for desktop monitoring software.

- **Open Source:** Source code is available for inspection and independent auditing.
- **No Telemetry or Tracking:** The application is intended for local performance analysis without advertising trackers or behavioral analytics.
- **Local Benchmarking:** Captured performance information can be stored and analyzed locally.
- **Signed Components:** Distributed application and dependency binaries are signed.
- **Transparent Distribution:** Installer and portable packages provide alternative ways to run the software.

### Reporting Security Issues

If you discover a potential security vulnerability:

- Avoid publishing sensitive vulnerability details in a public issue.
- Contact the project maintainers through an appropriate private reporting channel.
- Include the affected component, operating system, and reproducible observations where possible.

For ordinary application problems, use GitHub Issues to report bugs and compatibility concerns.

## 🛠️ Troubleshooting

### Application Does Not Start

- Verify that the .NET 10 Desktop Runtime (x64) is installed.
- Check that Windows is up to date.
- Review application logs for startup errors.
- Make sure the extracted portable directory is complete.

### FPS or Frametime Data Is Missing

- Confirm that the target application is supported.
- Check that capture is enabled.
- Verify that the relevant graphics integration components are available.
- Update to the latest stable release.

### Vulkan Overlay Is Not Displaying

- Check whether the Vulkan layer is registered correctly.
- Verify the matching architecture-specific components.
- Restart the affected application after changing layer registration.
- Check for conflicts with other graphics overlays.

### Benchmark Results Look Inconsistent

- Repeat the capture under comparable conditions.
- Avoid changing graphics settings between comparison runs.
- Check background CPU and GPU activity.
- Examine frametime graphs for isolated spikes.

## 🤝 Contributing

Contributions from the open-source community are welcome.

You can help improve the project by:

- Reporting reproducible bugs.
- Suggesting useful benchmarking features.
- Improving documentation.
- Testing Windows compatibility.
- Contributing code improvements.
- Reviewing pull requests.

### Contribution Guidelines

1. Search existing issues before opening a new report.
2. Describe the problem or proposed improvement clearly.
3. Include relevant Windows and hardware information.
4. Keep pull requests focused on a specific change.
5. Test your changes before submitting them.

## ❓ Frequently Asked Questions

**Is this a free FPS counter for Windows?**

Yes. The application is distributed as free, open-source Windows desktop software.

**Can I use it to benchmark games?**

Yes. It captures frame presentation information and provides tools for analyzing and comparing gaming performance.

**Does it show frametime graphs?**

Yes. Frametime analysis is a central part of the application and helps identify inconsistent frame delivery.

**Can I monitor CPU and GPU performance?**

Yes. Integrated hardware monitoring provides additional performance information alongside captured frame statistics.

**Does it support DirectX and Vulkan?**

The application includes graphics integration components for supported DirectX and Vulkan monitoring workflows.

**Does it include an in-game overlay?**

Yes. The integrated overlay supports configurable layouts and customizable performance tiles.

**Is a command line required?**

No. Normal operation is controlled through the Windows graphical desktop interface.

**Can I use the portable edition?**

Yes. A portable distribution is available for users who prefer extracting and running the application from a directory without using the standard installer.

**Which runtime is required?**

The application requires the .NET 10 Desktop Runtime (x64).

## 📄 License

This project is distributed under the **MIT License**. You are free to use, modify, and distribute the software according to the terms of the license.

---

<p align="center">
  <strong>Capture smarter. Benchmark accurately. Game smoothly.</strong>
</p>

<p align="center">
  Built for Windows gamers, benchmark enthusiasts, and PC performance explorers.
</p>
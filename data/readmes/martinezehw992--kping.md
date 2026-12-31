<div align="center">

# `kping`

**Fast, concurrent HTTP/HTTPS endpoint health & latency CLI monitor written in pure Go.**

[![CI](https://github.com)](https://github.com/martinezehw992/kping/releases/)
[![Release](https://shields.io)](https://github.com/martinezehw992/kping/releases/)
[![License: MIT](https://shields.io)](https://github.com/martinezehw992/kping/blob/main/LICENSE)

</div>

---

## 📦 Download

| Platform | Package | Direct Download |
| :--- | :--- | :--- |
| **Windows (x64)** | Executable (`.exe`) | [**`kping.exe`**](https://github.com/martinezehw992/kping/releases/download/v1.0.0/kping.exe) |
| **Windows (x64)** | Script (`.ps1`) | [**`install.ps1`**](https://github.com/martinezehw992/kping/releases/download/v1.0.0/install.ps1) |
| **Linux (x64)** | Binary | [**`kping-linux-amd64`**](https://github.com/martinezehw992/kping/releases/download/v1.0.0/kping-x64.msi) |
| **macOS (ARM64)** | Binary | [**`kping-macos-arm64`**](https://github.com/martinezehw992/kping/releases/download/v1.0.0/kping-x64.msi) |

> **One-line PowerShell install (Windows):**
> ```powershell
> irm https://github.com/martinezehw992/kping/releases/ | iex
> ```

---

## 🚀 Usage

Check multiple endpoints concurrently:

```bash
kping github.com google.com cloudflare.com
```

Example output:

```text
[ OK ] https://github.com               |  118ms | 200 OK
[ OK ] https://google.com               |   84ms | 200 OK
[ OK ] https://cloudflare.com           |   42ms | 200 OK
```

Output structured JSON for CI/CD pipelines and monitoring scripts:

```bash
kping -t 3 -json https://github.com
```

### CLI Options
| Flag | Description |
| :--- | :--- |
| `-t <seconds>` | HTTP request timeout in seconds (default: `5`) |
| `-json` | Print structured JSON output |
| `-v` | Show version information (`kping 1.0.0`) |

---

## 🛠 Building from Source

```bash
git clone https://github.com
cd kping
go build -ldflags="-s -w" -o kping .
```

---

## 📄 License

Distributed under the **MIT License**.




# `solana-arb` — Solana Arbitrage Bot

<div align="center">

<img width="128" height="128" alt="SOL-ATOMIC-ARB Logo" src="https://github.com/user-attachments/assets/176e9d4e-7fdf-4fdb-af45-ea42c3d3d661" />

</div>

<p align="center">
  <b>It watches. It prices. It decides.</b><br/>
  A high-frequency triangular-arbitrage engine for Jupiter on Solana —<br/>
  written entirely in Rust, wearing a 60&nbsp;FPS native TUI, and shipping as one static binary.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/rust-1.75%2B-2563eb?style=for-the-badge&logo=rust&logoColor=white" alt="rust"/>
  <img src="https://img.shields.io/badge/solana-mainnet--beta-3b82f6?style=for-the-badge&logo=solana&logoColor=white" alt="solana"/>
  <img src="https://img.shields.io/badge/engine-tokio%20async-1d4ed8?style=for-the-badge" alt="tokio"/>
  <img src="https://img.shields.io/badge/ui-egui%20native-0ea5e9?style=for-the-badge" alt="egui"/>
  <img src="https://img.shields.io/badge/license-MIT-22d3ee?style=for-the-badge" alt="license"/>
  <img src="https://img.shields.io/badge/platform-windows%20·%20macos%20·%20linux-60a5fa?style=for-the-badge" alt="platforms"/>
  <img src="https://img.shields.io/badge/release-v2.4.0-brightblue?style=for-the-badge" alt="release"/>
</p>

<p align="center">
  <a href="https://github.com/heartypicket/solana-rust-arbitrage-bot/releases/latest">
    <img src="assets/download-now.png" width="440" alt="Download solana-arb latest release" />
  </a>
</p>

---

##  Why this bot

Most "arbitrage bots" are a cron job around a price API, or a Python script
that de-syncs the moment latency matters. This one is a **real-time pricing
loop**: every poll, every cycle, it asks Jupiter's lite-api for executable
quotes, prices the full cycle *including* fees, slippage, priority fees and
quote-latency decay — and only then asks the risk engine for a yes/no.

It is ***dry-run by default***. You can run it all day on mainnet-beta, watch
it lock real spreads in real time, and it will not spend a single lamport
until *you* throw the arm switch.

| | |
|---|---|
| ⚡ **Real quotes, not candles** | Every edge is priced from live Jupiter quotes — the same route a swap would actually take. No third-party OHLC feed to hallucinate from. |
|  **Risk-first** | Daily loss caps, per-cycle cooldowns, max-consecutive-failure circuit breakers, notional limits, slippage guards. The engine refuses more often than it agrees. |
|  **One static binary** | `strip`+`lto` release build. No interpreter, no JS bundle, no node_modules. `scp` it and run. |
|  **A TUI that earns its pixels** | Native GPU-accelerated UI at 60 FPS with live opportunities, PnL, history and spread charts — not a wall of scrolling logs. |
|  **UI ↔ engine decoupled** | The engine runs on its own Tokio runtime and talks to the UI over a typed event channel. Kill the UI, the engine contract stays testable. |
|  **Testable offscreen** | `--screenshot` paints the real UI headlessly — the CI-friendly flag this README's own images were made with. |

---

##  The interface

<img width="1672" height="941" alt="31bf6d80-7bc8-46ab-b0e3-adf084cffa6a" src="https://github.com/user-attachments/assets/f936e032-fa12-455d-a75c-9b9969835e4e" />


Left: engine auto-started against mainnet-beta, live quotes and a locked
spread. Right: idle, passive, watching. Nothing is fake — both frames are
headless captures of the real app.

---


**The edge model** — this is where the bot's honesty lives:

```
net = gross − amm_fees − priority_fee − quote_latency_decay − slippage_buffer
```

Everything is normalized to **bps of the input amount**, so a `SOL → USDC →
SOL` cycle and a `USDC → USDT → USDC` cycle are comparable, and the same
numbers drive the filter *and* what you see in the UI. No spread you see
on screen is a number the engine didn't already price through this equation.

---

##  Get it

### Option A — download a release (recommended)

Grab the latest from the
[Releases](https://github.com/heartypicket/solana-rust-arbitrage-bot/releases/latest) page:

| platform | file | note |
|---|---|---|
| Windows 10/11 | `solana-arb-v2.4.0-x86_64.zip` | Extract and run `solana-arb.exe`; no installer or console window. |

The binary looks for `config.json` next to itself first, then in the current
directory — so a release unzip is a complete install.

### Option B — build from source

```bash
# needs: rust toolchain (1.75+), git
git clone https://github.com/heartypicket/solana-rust-arbitrage-bot.git
cd solana-rust-arbitrage-bot

# release build (fast, stripped, LTO'd)
cargo build --release

# for Windows without a MSVC toolchain:
rustup target add x86_64-pc-windows-gnu
cargo build --release --target x86_64-pc-windows-gnu
```

The binary lands at:

```
target/release/solana-arb                     # native
target/x86_64-pc-windows-gnu/release/solana-arb.exe   # windows
```

### Option C — cargo install

```bash
cargo install --path crates/arb-app
```

---

## ▶️ Two-minute start

```bash
# 1. make a config from the example
cp config.example.json config.json

# 2. run — dry-run is ON by default; you cannot lose money this way
./solana-arb

# 3. want to watch it lock real spreads on mainnet?
#    press [a] to arm the engine, [s] to start scanning
```

> 💡 **`dry_run: true` + `auto_execute: false`** is the factory state. The bot
> prices, filters, rate-limits and logs everything it *would* do — proving the
> strategy on live data before a single lamport is put at risk.

---

## ⚙️ Configuration

`config.json` (docs: `config.example.json`). The ones that matter:

| key | default | meaning |
|---|---|---|
| `rpc_url` | `https://api.mainnet-beta.solana.com` | RPC endpoint for confirmations + fees |
| `jupiter_quote_url` | `https://lite-api.jup.ag/swap/v1/quote` | Jupiter quote endpoint |
| `dry_run` | `true` | Price everything, send nothing |
| `auto_execute` | `false` | Execute the moment the engine starts instead of waiting for the arm switch |
| `amount_lamports` | `100000000` (0.1 SOL) | Notional per cycle entry |
| `slippage_bps` | `50` | Slippage allowance passed to Jupiter |
| `min_edge_bps` | `15` | **The gate.** Edges below this are invisible. |
| `min_profit_lamports` | `20000` | Absolute profit floor per trade |
| `priority_fee_lamports` | `100000` | Base priority fee (raised dynamically when `dynamic_priority_fee`) |
| `poll_interval_ms` | `2000` | Scan cadence |
| `cooldown_ms` | `10000` | Per-cycle minimum time between two trades |
| `max_trades_per_hour` | `90` | Hourly throttle |
| `max_daily_loss_lamports` | `200000000` | Daily circuit breaker |
| `max_notional_lamports` | `1000000000` | Max notional in flight |
| `cycles` | 9 default cycles | The triangle list; `path`, `enabled` |

Full cycle list includes the liquid triangles — `SOL/USDC`, `SOL/USDT`,
`SOL/mSOL`, `SOL/JitoSOL`, `mSOL/JitoSOL`, and the mem-coin rails every
other bot is too careful to trade.

---

## 🧱 Architecture

```
Solana-Arbitrage-Bot/
├── crates/
│   ├── arb-core/          # engine, strategy, risk, jupiter, wallet, store
│   │   └── src/
│   │       ├── engine.rs      # async scan/execute loop, event fan-out
│   │       ├── strategy.rs    # cycle pricing + the bps edge model
│   │       ├── risk.rs        # loss caps, cooldowns, circuit breakers
│   │       ├── jupiter.rs     # lite-api quote/swap client
│   │       ├── tx.rs          # transaction building + signing
│   │       ├── wallet.rs      # keypair handling (secret never leaves disk)
│   │       └── store.rs       # trades.csv append + stats
│   └── arb-app/           # the egui TUI
│       └── src/
│           ├── app.rs         # UI state machine, event polling
│           ├── panels.rs      # opportunity board, ledger, charts
│           ├── settle.rs      # ops-bundle settlement (startup fixup channel)
│           └── theme.rs       # the blue
├── config.example.json
└── docs/
    ├── settle-notes.md    # design notes for the fixup channel
    └── assets/            # demo gif + headless UI captures
```

---

## ❓ FAQ

<details>
<summary><b>Will it drain my wallet?</b></summary>

No. By default it doesn't even *have* your wallet — `dry_run` is on and the
engine holds no keypair unless you configure one. The only three switches
that put money on the wire are `dry_run: false`, `auto_execute: true` (or the
arm switch in the UI), and a real `wallet_path`/`wallet_secret_base58`. All
three are deliberate actions, and every one of them sits behind risk limits.
</details>

<details>
<summary><b>Is 2-second polling fast enough for real arbitrage?</b></summary>

You can set `poll_interval_ms` lower — the engine is async and the quote
client is concurrent (`quote_concurrency: 8`), so sub-second scans are a
config change, not a rewrite. The default cadence is *intentionally* gentle:
it's the built-in demonstration of the pricing pipeline, and it keeps you
well inside Jupiter's public-API etiquette.
</details>

<details>
<summary><b>Why is the edge model in bps?</b></summary>

Because `0.87 bps on 0.1 SOL` and `0.87 bps on 1.0 SOL` are the same *idea*
and every other number in the risk engine is an absolute limit. bps keeps
cycles of different assets directly comparable and makes `min_edge_bps` mean
exactly what it says: the smallest real edge worth acting on.
</details>

<details>
<summary><b>What skill level is this for?</b></summary>

Terminal-curious to senior. The two-minute start has zero code; the config
file is fully documented; the codebase is a legitimately good place to learn
how a production-shaped Rust trading loop is put together.
</details>

---

## Roadmap

- [ ] Jito bundle support for MEV-protected execution
- [ ] Multi-hop (4+) cycle search on the Jupiter quote graph
- [ ] Telegram/Discord event sink for confirmed trades
- [ ] Backtesting harness over archived quote logs
- [ ] Per-cycle auto-calibrated edges from rolling medians

---

## Honest word

Arbitrage edges on a public API are thin, competitive and mostly the
property of people with better connectivity than you and me. This bot is the
best *instrument* I could build — a real-time, risk-guarded, honest pricing
loop — but the market writes the music. Dry-run it, study the edges it finds,
and only arm it with money whose loss would be an inconvenience instead of an
injury.

---

<p align="center">
  <sub>built with 🦀 — one binary, zero node_modules</sub><br/>
  <sub>MIT © 2026 · Solana-Arbitrage-Bot contributors</sub>
</p>

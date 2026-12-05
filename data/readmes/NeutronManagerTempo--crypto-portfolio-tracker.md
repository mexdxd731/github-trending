# Crypto Portfolio Tracker

A free desktop app to see all your crypto in one place and get a rough tax number at the end of the year. It connects to exchanges by API key or reads public wallet addresses, then builds one clean portfolio view.

[![Release](https://img.shields.io/github/v/release/NeutronManagerTempo/crypto-portfolio-tracker?color=2ea44f&label=release)](https://github.com/NeutronManagerTempo/crypto-portfolio-tracker/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6?logo=windows&logoColor=white)](https://github.com/nordbyte/crypto-portfolio-tracker/releases/latest)

## Contents

- [Overview](#overview)
- [Features](#features)
- [What it connects to](#what-it-connects-to)
- [At a glance](#at-a-glance)
- [Requirements](#requirements)
- [Installation](#installation)
- [Setup](#setup)
- [Tax report](#tax-report)
- [Privacy](#privacy)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [License](#license)

## Overview

Most people keep crypto in three or four places: an exchange, a second exchange, a hot wallet and something on a hardware wallet. The balances are easy to lose track of, and the tax number at the end of the year is worse.

This app brings those places into one view. Add an exchange with a read only API key, add a wallet with a public address, and the dashboard fills in. Cost basis and profit are calculated per coin, and a report can be exported at the end of the year.

It is a local app. There is no account and no sync service. Your keys and balances stay on your disk.

## Features

- 40+ exchanges and wallets
- Live prices and 24h change
- Cost basis and profit per coin
- Tax estimate with FIFO
- CSV and PDF reports
- Manual entries for staking and airdrops
- Multiple portfolios for different goals
- Read only API keys, withdrawals stay off
- All data stored locally

## What it connects to

| Type | Examples | How |
| --- | --- | --- |
| Exchanges | Binance, Bybit, Kraken, Coinbase, OKX | Read only API key |
| Wallets | Bitcoin, Ethereum, Solana, TRON | Public address |
| Hardware | Ledger, Trezor | Public address or xpub |
| Manual | Staking, airdrops, gifts | Add by hand |

If an exchange is missing, you can still add it as a manual account and track the total.

## At a glance

| Item | Value |
| --- | --- |
| Version | 2.4.1 |
| Released | November 21, 2026 |
| Platform | Windows 10 and 11, 64 bit |
| Installer size | 88 MB |
| License | MIT |
| Exchanges | 40+ |
| Tax method | FIFO |

## Requirements

| Item | Minimum | Recommended |
| --- | --- | --- |
| System | Windows 10 64 bit | Windows 11 |
| RAM | 4 GB | 8 GB |
| Disk | 200 MB free | 1 GB free |
| Network | Needed for prices | Wired |
| Account | Exchange API key or wallet address | Both |

## Installation

1. Open the [Releases page](https://github.com/nordbyte/crypto-portfolio-tracker/releases/latest).
2. Download `CryptoPortfolioTracker-2.4.1-setup.exe`.
3. Run the installer and start the app.
4. Follow the setup wizard.

Data is stored in `%APPDATA%\CryptoPortfolioTracker`. Back up that folder if you want to move to another PC.

## Setup

1. Add an exchange and paste a read only API key.
2. Or add a wallet by pasting a public address.
3. Repeat for every account you have.
4. The dashboard fills in as data loads.
5. Set your country and currency in Settings.

For tax reports, open the Reports tab and pick a year. The app uses the transactions it has synced. If an exchange is missing data, add the missing trades by hand.

## Tax report

The report shows cost basis, proceeds and gain or loss per coin. FIFO is the default because most countries accept it. The export comes in CSV and PDF.

This is an estimate, not a filing. Rules differ by country. Check the numbers with a local accountant before you file.

## Privacy

- Keys are stored with Windows data protection.
- No account, no cloud sync.
- Prices come from a public API; the rest stays on disk.
- You can run the app fully offline after the first price sync.

Give every exchange a read only key. If a key leaks, nobody can move funds.

## FAQ

<details>
<summary>Is my data uploaded?</summary>

No. Prices come from a public API, the rest stays on your disk.

</details>

<details>
<summary>Does it handle staking and airdrops?</summary>

Yes. Add them as manual entries if the exchange does not report them.

</details>

<details>
<summary>How accurate is the tax number?</summary>

It is an estimate based on FIFO. Check with a local accountant before filing.

</details>

<details>
<summary>Can I use more than one portfolio?</summary>

Yes. Separate portfolios are useful for long term, trading and a business account.

</details>

<details>
<summary>Why does Windows warn about a new installer?</summary>

New signed apps still get a SmartScreen prompt for a while. Click More info and Run anyway.

</details>

## Roadmap

- More tax methods, including LIFO
- Price alerts
- Import from CSV files
- Mobile read only view

## License

MIT. See [LICENSE](LICENSE).

The tax report is a helper. It is not a substitute for an accountant.

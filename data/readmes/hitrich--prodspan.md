<p align="center">
  <a href="https://hitrich.github.io/prodspan/">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="docs/readme/cover.png">
      <img src="docs/readme/film.webp" alt="ProdSpan. Watch the 31-second film with sound and captions. Follow a customer complaint into Idea Radar, compare a competitor, and check the outcome after launch." width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <strong><a href="https://hitrich.github.io/prodspan/">Watch film (31s)</a></strong>
  · <a href="#install-prodspan-desktop">Install</a>
  · <a href="#design-with-ai">Design with AI</a>
  · <a href="#contribute">Contribute</a>
</p>

<p align="center">
  <strong>Decide what to build, design a fix and see if it worked.</strong><br>
  ProdSpan brings customer feedback, an AI Copilot and your launch plan into one workspace for product developers.
</p>

<p align="center">
  <a href="https://github.com/hitrich/prodspan/releases/download/desktop-v0.3.0/ProdSpan-macOS-arm64.dmg"><img src="docs/readme/download-mac-apple.svg" width="248" height="76" alt="Download ProdSpan for macOS with Apple silicon (DMG)"></a>
  <a href="https://github.com/hitrich/prodspan/releases/download/desktop-v0.3.0/ProdSpan-macOS-x64.dmg"><img src="docs/readme/download-mac-intel.svg" width="248" height="76" alt="Download ProdSpan for macOS with an Intel processor (DMG)"></a>
  <a href="https://github.com/hitrich/prodspan/releases/download/desktop-v0.3.0/ProdSpan-Windows-x64-Setup.exe"><img src="docs/readme/download-windows.svg" width="248" height="76" alt="Download ProdSpan for Windows x64 (EXE)"></a>
</p>

<p align="center">
  <strong>AI Copilot is included.</strong> Open the app and work offline. No account, API key, Docker or server setup.<br>
  <a href="desktop/README.md#install">Installation guide</a> · <a href="https://github.com/hitrich/prodspan/releases/tag/desktop-v0.3.0">What’s new in 0.3.0</a>
</p>

## Install ProdSpan Desktop

**Mac** · Open **Apple menu → About This Mac**. Choose Apple silicon for an Apple chip, or Intel for an Intel processor. Open the download and drag **ProdSpan** into **Applications**. Requires macOS 13 or later.

**Windows** · Open the 64-bit installer, choose **Install** and then **Finish**. Next time, find **ProdSpan** in the Start menu.

The Mac app isn’t notarized by Apple and the Windows installer is unsigned. Your computer may show a warning or block installation. [Get installation help](desktop/README.md#if-your-computer-blocks-installation).

The download includes a small AI model that runs on your computer. Open ProdSpan and follow the guide, or choose **Skip guide** to go straight to your workspace.

## Why can’t customers finish checkout?

Four customers say they can’t pay. One says the page freezes. Another says the Pay button stays gray. Do you redesign checkout, or is there a smaller fix?

Open **Data sources → Add surface**. A surface is the part of your product you want to improve. Name it **Checkout** and choose **Create surface**. Add your own feedback or try the four fictional reports below.

<details>
<summary><strong>Try the checkout example</strong></summary>

Under **Try a sample**, choose **CSV**. Replace the example in **Import content** with these lines. The copy button is in the top right of the code block.

```csv
title,body,account_id
Checkout freezes,The payment form stops responding after I change my address.,coast
Checkout on mobile,After editing my delivery address I cannot tap Pay.,birch
Checkout blocked,I changed the street name and the payment button stopped responding.,field
Checkout problem,The pay button stays disabled after I update my address.,maple
```

Select **Checkout** under **Product surface**, then choose **Import signals → View latest signals**. Each row opens the original customer report.

</details>

Open **Ask expert** with <kbd>⌘</kbd> + <kbd>J</kbd> on Mac or <kbd>Ctrl</kbd> + <kbd>J</kbd> on Windows. Choose **Scout** and ask *“Which problems do customers report in Checkout?”*

![ProdSpan Desktop working offline. Scout points to the address change and shows a customer's original report beside the four checkout tickets.](docs/readme/desktop-copilot.png)

Choose **View sources** to read the reports. All four customers had just edited their address. That gives you a specific step to test before you change the whole checkout.

## Design with AI

**Compare two fixes.** Choose **Map possible solutions** or ask Copilot *“Should we keep Pay available while we check the address, or explain why it’s disabled? What would a customer see in each case?”*

**Write the test.** Ask *“How could I tell whether the new design works?”* For this example, ask someone to change the street number on a phone and finish the order. Watch where they pause. Keep the reports and the design decision together in **Strategic bets**.

**Check the release.** Plan the rollout in **Launch**. After you ship, bring in the next round of feedback and compare it with the original reports in **Signals**. If the same complaint returns, you can trace it back to the change you made.

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/readme/crew.png">
    <img src="docs/readme/crew.svg" alt="Span and the ten ProdSpan helpers pass a wave along a golden orbit" width="100%">
  </picture>
</p>

## What runs on your computer?

The desktop app includes all 15 workspace pages and ten AI helpers. Explore requests in **Idea Radar**, compare alternatives in **Competitors**, set **Check rules** and review proposed changes in the **AI inbox**. **Ask expert** uses the built-in Qwen model by default. Check its answers against the linked reports.

Your projects and conversations stay on this computer. Automated checks run while ProdSpan is open. Connecting a service can send data to that service. Some advanced AI tasks, such as translating a question into a search filter, need a separate model connection. [See what’s included and how to back up your work](desktop/README.md#keep-a-backup).

**Upgrading from 0.2?** ProdSpan copies your own projects into the new workspace once. Find them in **Surfaces**. **File → Open 0.2 Projects** opens the originals, including the old sample. Later edits stay separate.

## Work with a team

If your team already uses ProdSpan, choose **File → Connect to a Team** and paste its address. A shared workspace lets you invite colleagues, share live links and receive updates from other tools when your computer is off. Choose **File → Open Local Workspace** to return. Your personal and team workspaces stay separate.

<details>
<summary><strong>See how a team investigates a checkout problem</strong></summary>

In the [Acme demo](docs/demo.md), customers sign in and land back on the sign-in page. Open the checkout issue to see 19 quotes from four accounts. Together, those customers pay $142,000 a year.

<picture>
  <source media="(max-width: 540px)" srcset="docs/readme/issue-phone.png">
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/issue-dark.png">
  <img src="docs/readme/issue.png" width="100%" alt="Checkout sign-in loop after release v2.14.0. The quote map connects Zendesk reports to four affected accounts and shows the revenue tied to each.">
</picture>

In **Ask expert**, ask Scout when the reports started. Switch to Val to see how customers described the problem. Open **View sources** to check the original reports, then compare the timing with the latest release.

<picture>
  <source media="(max-width: 540px)" srcset="docs/readme/expert-phone.png">
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/expert-dark.png">
  <img src="docs/readme/expert.png" width="100%" alt="The expert panel opens beside the current workspace with questions tailored to the selected helper.">
</picture>

When an AI suggestion needs approval, the **AI inbox** shows the proposed edit alongside the current value and the reports behind it. You decide whether to apply it.

![The AI inbox shows the proposed change and the original customer report.](docs/readme/inbox.png)

[Reviewing AI suggestions](docs/workspace-and-reviews.md) · [Try the Cutroom AI example](docs/cutroom.md)

</details>

<details>
<summary><strong>See how a team checks a launch</strong></summary>

Use **Idea Radar** to see which requests support a feature. Compare it with alternatives in **Competitors** and pick a result to measure before you build.

In **Strategic bets**, open **Preview workspace imports**. More teams than expected used it after a week, but too few were still active after a month. In **Launch**, select a step to see where people left.

![Launch shows how many people reached each step and which campaigns brought them there.](docs/readme/launch.png)

[From discovery to launch](docs/growth.md) · [Set up a team project](docs/setup-paths.md)

</details>

## Contribute

You can help without writing code. Tell us where the first few minutes felt confusing, share a product decision you struggled with or suggest a clearer example. Leave out private customer details.

**[Report a bug or share an idea](https://github.com/hitrich/prodspan/issues/new/choose)** · [Contribution guide](CONTRIBUTING.md) · [Design notes](DESIGN.md) · [Report a security issue privately](SECURITY.md)

For code changes, fork the repository, sign off commits with `git commit -s` and open a pull request against `main`. The [desktop development guide](desktop/README.md#run-from-source) covers running the app without Docker.

## Run locally

For personal use, just [install ProdSpan Desktop](#install-prodspan-desktop). Developers can also run the team demo below.

<details>
<summary><strong>Start the team demo with sample data</strong></summary>

Use Git and Docker Compose v2 with `--wait` support. The [demo walkthrough](docs/demo.md) uses 90 days of fictional activity and works without an AI account.

```sh
git clone --depth 1 https://github.com/hitrich/prodspan.git
cd prodspan
docker compose up --build --wait
```

Open [localhost:3000](http://localhost:3000/overview). The demo signs you in as an owner and saves changes. Keep it on loopback and use sample data only. Run `docker compose down` to stop it and keep your work.

For real customer data, [set up a private workspace](infra/README.md) first. From **Data sources**, import a CSV, add a transcript or paste feedback. For continuous updates, create an ingestion key in **Settings**.

[TypeScript SDK](packages/sdk) · [Python SDK](packages/sdk-python) · [Event format](packages/sdk/schemas/open-product-signal.v1.schema.json) · [Connector starter](templates/connector-starter)

</details>

## Develop locally

<details>
<summary><strong>Run the web app and API from source</strong></summary>

Use Node.js 22.14 or newer, pnpm 10.30.3 and Docker Compose v2. Stop the team demo first to free ports 3000 and 4000. Run these commands from the repository root on the Docker host.

```sh
pnpm install --frozen-lockfile
docker compose -p prodspan-dev -f compose.yaml -f compose.dev.yaml up --build --wait postgres clickhouse valkey
. ./infra/dev-env.sh
pnpm db:migrate
pnpm run doctor
pnpm seed:acme
HOST=127.0.0.1 pnpm dev
```

The browser uses port 3000. Next.js proxies `/v1` to the API on port 4000. If Docker runs on a separate host, use a private tunnel to reach its loopback ports and keep the browser origin consistent with `PRODSPAN_ORIGIN`.

[Architecture](docs/implementation.md) · [Run the tests](docs/verification.md) · [Implementation audit](docs/audit/README.md) · [Release preparation](docs/release.md)

[Agent bridge](packages/agent-bridge/README.md) · [MCP server](packages/mcp-server) · [Skill starter](templates/skill-starter)

</details>

## License

ProdSpan’s core uses the [Apache 2.0 license](LICENSE). The SDKs, OpenProductSignal schema, agent bridge, skill packs and bundled Chrome UI use MIT. See [NOTICE](NOTICE) for attribution and the [open core pledge](OPEN_CORE_PLEDGE.md) for what stays in the community edition.

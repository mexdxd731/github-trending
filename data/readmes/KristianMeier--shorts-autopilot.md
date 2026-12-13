# shorts-autopilot

**A Claude Code agent that runs a YouTube Shorts channel while you sleep — and waits for your OK before it spends a cent or publishes anything.**

Every night it researches the GitHub repos gaining stars fastest in your niche and the day's AI news, writes five
fact-checked Shorts scripts from the primary sources, and opens a GitHub issue for you. In the morning you reply
`/approve all`. It then records the avatar, draws the graphics in code, renders, makes the thumbnails and schedules
all five in YouTube Studio.

Built from the workflow behind [@ClaudeBriefly](https://www.youtube.com/@ClaudeBriefly), a channel about Claude Code
that publishes 5 Shorts a day.

```
02:00  /shorts-nightly   research → 15 candidates → 5 scripts → fact-check → originality check → approval issue
07:30  you               "/approve all"   (or /approve 1 3 5 · /reject 2 too close to last week)
08:00  /shorts-approve   HeyGen avatar → graphics → render → thumbnail → YouTube Studio: 5 scheduled videos
```

## How it works

```mermaid
flowchart LR
    A[GitHub star growth<br/>+ AI news + changelogs] --> B[15 candidates<br/>primary source each]
    B --> C[5 scripts<br/>one per cluster]
    C --> D[fact-checker agents<br/>+ originality check]
    D --> E{GitHub issue<br/>your approval}
    E -->|/approve| F[HeyGen avatar clips]
    F --> G[graphics-designer agents<br/>code-drawn scenes]
    G --> H[render + mix −14 LUFS<br/>+ thumbnail]
    H --> I[Claude in Chrome<br/>schedules in YouTube Studio]
```

More detail, including every file the agent writes: [docs/architecture.md](docs/architecture.md).
What the approval issue looks like: [examples/approval-issue.md](examples/approval-issue.md).
What a night's log looks like: [examples/nightly-log.md](examples/nightly-log.md).

## What makes it more than a content farm

- **You approve every video.** The issue shows title, script, description, visibility and publish time. Nothing costs
  money and nothing goes public before your reply. Only your own GitHub account's comments count.
- **Primary sources, checked twice.** Scripts are written from the repo, docs or changelog — never from another
  creator's video — and a separate fact-checker agent re-reads the source and corrects every number.
- **Honest by design.** A "catch" line only when the limitation is real (about 1 in 3 videos), credits in every
  description, an originality check against other creators *and* against your own earlier videos.
- **Graphics drawn in code.** Every frame is deterministic; a reading check proves each text is on screen long enough
  to read. No stock footage, no logos, no screenshots of other people's videos.

## Install

In Claude Code:

```
/plugin marketplace add KristianMeier/shorts-autopilot
/plugin install shorts-autopilot
/shorts-setup
```

`/shorts-setup` checks your tools, installs the render engine, creates `~/shorts-workspace/config.yaml`, connects
HeyGen and walks you through scheduling.

## Requirements

- Claude Code (desktop app recommended, for scheduled tasks on your computer).
- Node.js 20+, Python 3.11+, ffmpeg 7+, git, and the GitHub CLI (`gh auth login`).
- A **HeyGen** account with your own avatar and voice, connected through the HeyGen connector. HeyGen costs money:
  every video uses credits from your plan.
- **Claude in Chrome** in a Chrome profile signed in to your YouTube channel. Uploads run through your browser, so
  your computer must be on, with Chrome open, during the morning run.
- A GitHub repo of yours for the approval issues (private is fine).

## Commands

| Command | What it does |
|---|---|
| `/shorts-setup` | One-time setup: tools, engine, config, HeyGen, scheduling |
| `/shorts-nightly` | Research, scripts, fact-check, approval issue (schedule it nightly) |
| `/shorts-approve` | Reads your reply; produces and schedules the approved videos (schedule it hourly in the morning) |
| `/shorts-status` | What is planned, pending and how far ahead the channel is |

Scheduling options (Desktop local tasks, cloud tasks, cron): [docs/scheduling.md](docs/scheduling.md).

## What's inside

```
.claude-plugin/          plugin.json, marketplace.json
commands/                shorts-setup, shorts-nightly, shorts-approve, shorts-status
agents/                  fact-checker, graphics-designer
skills/
  shorts-research/       trending_repos.py (star growth between nights), news_digest.py (HN + changelog diffs)
  shorts-script/         script format, fact-check template, similarity.py (originality check)
  shorts-approval/       approval_issue.py (open / read / close the GitHub issue)
  shorts-produce/        project template, timing, cut plan, render, ending check, thumbnail, style + graphics guide, 2 finished examples
  shorts-publish/        upload packaging, YouTube Studio helpers for Claude in Chrome
scripts/                 setup.sh, shorts_lib.py (config, workspace, ledger)
docs/                    architecture, scheduling, safety
examples/                approval issue, nightly log, a finished script with facts
config.example.yaml      every setting, commented
```

## Configure it for your niche

Everything channel-specific lives in `config.yaml`: the niche words that start every hook and title, the GitHub topics
and keywords to watch, official sources to diff every night, publish slots, the CTA, avatar looks and voice, and the
approval repo. Point it at "Python", "Home Assistant" or "Figma plugins" and the same pipeline works.

## Honest limitations

- The YouTube Studio helpers drive Studio's web interface. The flow comes from the one used on @ClaudeBriefly with the Danish Studio
  UI; English labels are included but less battle-tested. When YouTube changes its interface, the helpers stop with a clear error rather than
  guessing — the labels live in one table at the top of `studio_helpers.js`.
- On the first night there is no star snapshot yet, so growth is the average since creation (young repos favoured).
  From the second night it is the real growth between nights.
- The agent writes scripts in English. Other languages need a voice and caption check of your own.
- Rendering is CPU work: about 2–6 minutes per video depending on the machine.

## Safety

The rules the agent follows — approval before money or publishing, no passwords, prompt-injection handling, content
rules — are listed in [docs/safety.md](docs/safety.md).

## Credits

Render engine: [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) by Lemomo (LemoLab), MIT code, downloaded by
setup. Fonts under the SIL OFL. Full list: [CREDITS.md](CREDITS.md).

## License

MIT for the code (see [LICENSE](LICENSE)); the style guide `dark-shorts-style.md` is CC BY-NC 4.0 and the fonts are OFL
(see [CREDITS.md](CREDITS.md)).

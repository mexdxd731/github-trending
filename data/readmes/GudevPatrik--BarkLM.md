<div align="center">

<img src="assets/img/hero.jpg" alt="BarkLM — canine vocal translation engine" width="100%">

<br>

<img src="assets/img/logo.svg" width="64" alt="">

# BarkLM

**BarkLM — a multimodal dog bark translator**<br>
<sub>bark audio + facial expression → <b>OpenAI GPT-6.3 Astra</b> → a human phrase · on-device bark detection in 18 ms on a Raspberry Pi riding on the dog's back</sub>

<br>

![version](https://img.shields.io/badge/BarkLM-1.0.0-7c5cff?style=flat-square&labelColor=0b1026)
![python](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12-22d3ee?style=flat-square&labelColor=0b1026)
![core](https://img.shields.io/badge/core-OpenAI%20GPT--6.3%20Astra-7c5cff?style=flat-square&labelColor=0b1026)
![pytorch](https://img.shields.io/badge/edge-PyTorch%202.x-22d3ee?style=flat-square&labelColor=0b1026)
![edge](https://img.shields.io/badge/edge-Raspberry%20Pi%205-22d3ee?style=flat-square&labelColor=0b1026)
[![ci](https://img.shields.io/github/actions/workflow/status/GudevPatrik/BarkLM-/ci.yml?branch=main&style=flat-square&label=ci&labelColor=0b1026)](https://github.com/GudevPatrik/BarkLM-/actions/workflows/ci.yml)
![license](https://img.shields.io/badge/license-MIT-e8ecff?style=flat-square&labelColor=0b1026)

[**Signal path**](#-00--signal-path) ·
[**Field log**](#-01--field-log) ·
[**Datasheet**](#-02--datasheet) ·
[**Results**](#-04--results) ·
[**Quick start**](#-05--three-commands) ·
[**Fleet**](#-06--kennel-control-running-the-fleet) ·
[**Hardware**](#-07--hardware)

</div>

<br>

<img src="assets/anim/hero-live.gif" width="100%" alt="BarkLM live">

> [!NOTE]
> **Dogs don't speak in words — and BarkLM doesn't pretend they do.** GPT-6.3 Astra listens to the bark (and looks at the dog's face), then predicts a calibrated distribution over eight communicative intents (alert, play, attention, hunger, outside, anxiety, greeting, pain) and the dog's affective state (arousal / valence). The phrase is a human-readable caption for that prediction, and its intensity follows the dog's arousal. When the model isn't sure, it says so.

<br>

## ▍00 · Signal path

A single bark passes through seven stations. Each one is a separate module with one input and one output, so any of them can be swapped without touching the rest.

<img src="assets/anim/signal-path.svg" width="100%" alt="signal path">

<img src="assets/anim/bark-to-text.svg" width="100%" alt="bark to text">

<details>
<summary><b>What happens at each station</b></summary>

<br>

| # | Station | Module | Input → output |
|:-:|---------|--------|----------------|
| `01` | **Capture** | [`fleet/agent.py`](barklm/fleet/agent.py) | harness microphone → 100 ms chunks |
| `02` | **Detect** | [`audio/detector.py`](barklm/audio/detector.py) | stream → bark boundaries, F0, HNR, inter-bark interval |
| `03` | **Spectra** | [`audio/features.py`](barklm/audio/features.py) | 2 s → `[2 × 64 × 201]` PCEN log-mel at two scales |
| `04` | **Face** | [`vision/landmarks.py`](barklm/vision/landmarks.py) | 46 face points → ears, eyes, brows, mouth, tongue |
| `05` | **GPT-6.3 Astra** | [`llm/openai_astra.py`](barklm/llm/openai_astra.py) · [`models/barknet.py`](barklm/models/barknet.py) | bark audio + face frame + edge hints → OpenAI `gpt-6.3-astra` → strict JSON (intent, affect, phrase, cues); BarkNet-Edge on the rig as prior and offline fallback |
| `06` | **Decode** | [`translate/decoder.py`](barklm/translate/decoder.py) | posterior → phrase or an honest "not sure" |
| `07` | **Kennel** | [`fleet/`](barklm/fleet) · [`serve/`](barklm/serve) | events, owner feedback, canary releases |

</details>

<br>

## ▍01 · Field log

<table>
<tr>
<td width="50%"><img src="assets/img/field-1.jpg" alt="BarkLM rig — first fitting"></td>
<td width="50%"><img src="assets/img/field-2.jpg" alt="BarkLM rig — recording session"></td>
</tr>
<tr>
<td><sub><b>Fig. 1</b> — first fitting of the prototype rig: Raspberry Pi on the harness, foam-covered mic on the side strap, sensor band under the bandana, cables everywhere.</sub></td>
<td><sub><b>Fig. 2</b> — a recording session with a treat as the trigger; the rig is still tethered by cable. The 1.0 target setup is a LiPo pack and Wi-Fi.</sub></td>
</tr>
</table>

```text
v0.1  │ rig · single USB mic · CNN on a single spectral scale
v0.4  │ second scale + PCEN — barks stop depending on distance to the mic
v0.7  │ head-band camera, 46 face points · the model learns when there is no face
v1.0  │ OpenAI GPT-6.3 Astra core · gated fusion on the edge · Kennel Control · canary rollout
```

<br>

## ▍02 · Datasheet

<table>
<tr><td>

| Parameter | Value |
|---|---|
| Translation core | **OpenAI GPT-6.3 Astra** · `gpt-6.3-astra` · audio + image in, Structured Outputs |
| On-device model | BarkNet-Edge · 2.77 M parameters · prior + offline fallback |
| Audio input | 16 kHz · 2 s window · 2 scales (hop 10 / 20 ms) |
| Video input | 46 face points · 10 fps · optional |
| Outputs | 8 intents · arousal · valence · dog embedding |
| Phrases | 3 intensity tiers per intent |
| Edge latency | **≈ 18 ms** per window (2 CPU cores) |
| Edge | Raspberry Pi 5 · nano config · ONNX |
| Fleet | SQLite registry · REST · dashboard · canary |

</td><td>

<img src="assets/img/face-mesh.jpg" width="100%" alt="46 landmarks">
<sub><b>Fig. 3</b> — station 04: the face track. Ears, brows, eye opening and lip position carry what the sound alone doesn't.</sub>

</td></tr>
</table>

<br>

## ▍03 · Architecture

BarkLM is hybrid. The rig always runs **BarkNet-Edge**: it finds the bark bout, measures prosody and gives a fast posterior. When the hub has an `OPENAI_API_KEY`, the 2-second bark window, an optional face frame and those edge hints go to **OpenAI GPT-6.3 Astra**, which writes the final translation as strict JSON. No key, no network, or an API error — the edge answer is returned and marked `barknet-edge`.

Straight from [`notebooks/01_walkthrough.ipynb`](notebooks/01_walkthrough.ipynb): one clip, its detected barks and both spectral scales the edge model sees.

<img src="assets/img/notebook-signal.jpg" width="100%" alt="notebook: waveform, detected barks, two-scale PCEN spectrogram">

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0e1430','primaryTextColor':'#e8ecff','primaryBorderColor':'#7c5cff','lineColor':'#22d3ee','secondaryColor':'#10183a','tertiaryColor':'#070b1c','fontFamily':'monospace'}}}%%
flowchart LR
    subgraph RIG["🐕 rig · Raspberry Pi 5"]
        W["mic · 16 kHz"] --> D["bark detector<br/>F0 · HNR · IBI"]
        D --> E["BarkNet-Edge<br/>2-scale PCEN · Transformer<br/>gated face fusion"]
        CAM["camera"] --> L["46 landmarks"] --> E
    end
    subgraph CLOUD["☁ OpenAI"]
        G{{"GPT-6.3 Astra<br/>gpt-6.3-astra<br/>audio + image in"}}
    end
    D -- "2 s bark window (wav)" --> G
    CAM -- "face frame (jpg)" --> G
    E -- "prior: top-3 intents · arousal · prosody" --> G
    G -- "strict JSON<br/>intent · confidence · arousal<br/>valence · phrase · cues" --> O(["“Let's go outside!”"])
    E -. "no key / offline / API error" .-> O
```

<img src="assets/img/notebook-posterior.jpg" width="100%" alt="notebook: prosody, translation and intent posterior">

> [!TIP]
> Inside BarkNet-Edge, the fusion gate is multiplied by `has_face`. When the camera loses the face, the model **mathematically** reduces to its audio branch — `test_audio_only_equals_gate_closed` checks this, and 20 % modality dropout teaches the model to work in that mode. More in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

<br>

## ▍04 · Results

Reference run of the **on-device BarkNet-Edge** on the synthetic **Kennel-Zero** dataset (`barklm synth --n 100` → 800 clips, 12 "dogs", 8 intents), 12 epochs on CPU. GPT-6.3 Astra is not benchmarked here: synthetic barks say nothing about how a general audio model hears real dogs, so its evaluation waits for the real-recording set described in [`docs/DATA.md`](docs/DATA.md).

<table>
<tr><td valign="top" width="42%">

**Test split** (n = 77, single run, seed 63)

| Metric | BarkNet-Edge | audio-only |
|---|:-:|:-:|
| Accuracy | **0.961** | 0.974 |
| Macro-F1 | **0.943** | 0.965 |
| ECE ↓ | **0.032** | 0.037 |
| Temperature | 0.75 | 0.60 |

The audio-only ablation (`--no-face`) is on par with the full model on synthetic data: the gap is one clip out of 77, i.e. within noise. That is expected — in Kennel-Zero the intent is almost entirely encoded in the sound and the synthetic face moves very little. The contribution of vision is only worth measuring on real recordings, which is what the gate is for.

</td><td valign="top">

<img src="assets/img/notebook-confusion.jpg" width="100%" alt="notebook: confusion matrix">

</td></tr>
</table>

> [!WARNING]
> This is **an engineering check, not science**. The synthetic barks are generated from parametric intent profiles, so high numbers here only mean the pipeline trains and calibrates correctly. An honest evaluation on real dogs needs recordings from ≥ 20 dogs with a *by-dog* split — see the protocol in [`docs/DATA.md`](docs/DATA.md) and limitations in [`docs/MODEL_CARD.md`](docs/MODEL_CARD.md).

<details>
<summary><b>Intent vocabulary</b> — what the model can "say"</summary>

<br>

| | Intent | calm | engaged | urgent |
|:-:|---|---|---|---|
| 🚨 | `alert` | Someone's out there. | Heads up! A stranger is at the door. | ALERT! Intruder at the door! |
| 🎾 | `play` | Wanna play? | Let's play! Throw it! | PLAY! NOW! THROW IT! |
| 👀 | `attention` | Look at me. | Give me a minute, please. | I'M RIGHT HERE! Pay attention! |
| 🍖 | `hunger` | Looks like dinner time. | I'm hungry. Feed me, please. | FOOD! I haven't eaten in forever! |
| 🚪 | `outside` | Maybe a walk? | Let's go outside! | OUTSIDE! URGENT! |
| 😟 | `anxiety` | I feel a bit uneasy. | Don't leave me alone. | Come back! I'm really scared! |
| 👋 | `greeting` | Oh, hi. | You're home! I missed you! | YOU'RE BACK! BEST DAY EVER! |
| 🩺 | `pain` | I don't feel quite right. | It hurts. Please take a look. | It hurts a lot! Help! |

All phrases live in [`barklm/translate/lexicon.yaml`](barklm/translate/lexicon.yaml). The tier is picked from predicted arousal, and the phrase within a tier is chosen deterministically by clip hash: the same bark always gets the same translation.

</details>

<br>

## ▍05 · Three commands

<img src="assets/anim/terminal.svg" width="100%" alt="terminal session">

```bash
git clone https://github.com/GudevPatrik/BarkLM-.git && cd BarkLM-
pip install -e '.[all]'          # CPU torch wheels: --extra-index-url https://download.pytorch.org/whl/cpu

make train                       # synth → train the edge model → runs/barklm/best.pt
export OPENAI_API_KEY=sk-...     # enables the GPT-6.3 Astra core (omit → edge-only)
barklm translate data/kennel-zero/audio/outside-0000.wav --checkpoint runs/barklm/best.pt
```

<details>
<summary><b>All CLI commands</b></summary>

<br>

| Command | What it does |
|---|---|
| `barklm synth --n 100` | generates Kennel-Zero: wav + face tracks + `manifest.jsonl` |
| `barklm train --config configs/barklm.yaml` | training, early stopping, temperature calibration |
| `barklm train --no-face` | audio-only ablation |
| `barklm eval --json metrics.json` | accuracy, macro-F1, ECE, confusion matrix |
| `barklm translate *.wav --face-image face.jpg --json` | translate files via GPT-6.3 Astra |
| `barklm translate *.wav --edge-only` | on-device BarkNet-Edge only, no API call |
| `barklm export --out barklm.onnx` | ONNX for the edge |
| `barklm serve` | hub: REST API + Kennel Control dashboard on `:8063` |
| `barklm agent --replay folder/` | edge agent (microphone or wav replay) |
| `barklm kennel add-dog / add-rig / ls / release / canary / evaluate / stats` | fleet management from the terminal |
| `barklm demo` | seeds a demo kennel: 6 dogs, 6 rigs, 400 events |

</details>

<details>
<summary><b>Python API</b></summary>

```python
import numpy as np
from barklm.audio.io import load_audio
from barklm.infer import Translator

tr = Translator.from_checkpoint("runs/barklm/best.pt")
t = tr.translate_file("data/kennel-zero/audio/outside-0000.wav",
                      face="data/kennel-zero/face/outside-0000.npy",   # landmarks → edge model
                      face_image="frame.jpg")                          # camera frame → GPT-6.3 Astra

t.engine              # 'openai/gpt-6.3-astra'  (or 'barknet-edge' without OPENAI_API_KEY)
t.cues                # acoustic / facial cues the model relied on

# edge-only, no API call — the output below is a real run:
t, _ = tr.edge(load_audio("data/kennel-zero/audio/outside-0000.wav", 16000), np.load("data/kennel-zero/face/outside-0000.npy"))
print(t)              # 🚪  Leash is by the door, I'm ready.   [outside · p=0.88 · arousal=0.72 · barknet-edge]
t.top                 # [('outside', 0.878), ('greeting', 0.094), ('play', 0.027)]
t.prosody             # {'n_barks': 3, 'mean_f0_hz': 438.5, 'mean_ibi_s': 0.67, 'bark_rate_hz': 2.05, ...}
```

</details>

<br>

## ▍06 · Kennel Control: running the fleet

Every dog wears its own rig. The hub knows all of them: who is online, battery and CPU temperature, which model version runs on each dog's back, what each dog "said" today and how often owners agree with the translation.

<img src="assets/anim/kennel-radar.svg" width="100%" alt="kennel radar">

<img src="assets/img/dashboard.jpg" width="100%" alt="Kennel Control dashboard">

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0e1430','primaryTextColor':'#e8ecff','primaryBorderColor':'#7c5cff','lineColor':'#22d3ee','actorBkg':'#0e1430','actorBorder':'#7c5cff','actorTextColor':'#e8ecff','signalColor':'#22d3ee','signalTextColor':'#e8ecff','noteBkgColor':'#10183a','noteTextColor':'#e8ecff','fontFamily':'monospace'}}}%%
sequenceDiagram
    autonumber
    participant R as 🐕 Rig (Pi 5)
    participant H as 🛰 Hub
    participant O as 👩‍🔬 Owner / operator
    loop every 30 s
        R->>H: heartbeat · battery · °C · model
        H-->>R: target_model · ring
    end
    R->>R: bark → StreamingTranslator → phrase
    R->>H: event {intent, p, arousal, text}
    Note over R,H: no network → ~/.barklm/spool.jsonl, flushed later
    H->>O: live feed on the dashboard
    O->>H: "correct?" → feedback = online labels
```

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0e1430','primaryTextColor':'#e8ecff','primaryBorderColor':'#7c5cff','lineColor':'#22d3ee','fontFamily':'monospace'}}}%%
stateDiagram-v2
    direction LR
    [*] --> draft: kennel release
    draft --> canary: canary --fraction 0.1
    canary --> canary: fewer than 200 labelled events
    canary --> stable: accuracy ≥ stable − 2 pp
    canary --> rolled_back: regression → rigs return to stable
    stable --> retired: a newer stable ships
```

```bash
export BARKLM_ADMIN_TOKEN=change-me
barklm demo && barklm serve                                   # http://localhost:8063
barklm kennel add-dog --name Luna --breed Labrador
barklm kennel add-rig --name rig-luna --dog 1               # → device_id + token (shown once)
barklm kennel release --version 1.0.1 --uri s3://barklm/1.0.1/best.pt
barklm kennel canary  --version 1.0.1 --fraction 0.1
barklm kennel evaluate --version 1.0.1 --apply               # promote / rollback from owner feedback
```

Full protocol and endpoints — [`docs/FLEET.md`](docs/FLEET.md). The hub ships as a [`Dockerfile`](Dockerfile) / [`docker-compose.yml`](docker-compose.yml); a Kubernetes manifest is in [`deploy/k8s/hub.yaml`](deploy/k8s/hub.yaml).

<br>

## ▍07 · Hardware

| Part | Recommended |
|---|---|
| Edge node | Raspberry Pi 5 + active cooler |
| Microphone | USB mic with foam windscreen / 4-ch MEMS |
| Camera | 160° CSI module on a head band |
| IMU | 9-DoF breakout (I²C) |
| Power | 5000 mAh LiPo + 5 V / 5 A buck |
| Carrier | padded MOLLE harness |

Build notes, the agent's systemd unit and the **dog welfare rules** are in [`docs/HARDWARE.md`](docs/HARDWARE.md).

> [!IMPORTANT]
> Sessions ≤ 30 minutes, kit ≤ 8 % of the dog's body weight, only the owner puts the harness on. Any sign of stress ends the session. `pain` and `anxiety` are signalling classes, not a diagnosis: BarkLM does not replace a veterinarian.

<br>

## ▍08 · Repository map

```text
BarkLM-/
├── barklm/
│   ├── audio/        02·03  bark detector, prosody, two-scale PCEN, augmentations
│   ├── vision/       04     46 face points → expression geometry
│   ├── data/                manifest, Dataset, synthetic Kennel-Zero
│   ├── llm/          05     OpenAI GPT-6.3 Astra core (audio + image → strict JSON)
│   ├── models/       05     BarkNet-Edge + multi-task loss
│   ├── translate/    06     decoder + phrase lexicon
│   ├── train/               trainer, metrics, calibration
│   ├── infer/               Translator, StreamingTranslator, ONNX
│   ├── serve/        07     FastAPI hub
│   ├── fleet/        01·07  registry, edge agent, canary rollout, dashboard
│   └── cli.py               the `barklm` command
├── configs/                 barklm.yaml · barklm-edge.yaml
├── deploy/                  systemd (rig) · k8s (hub)
├── docs/                    ARCHITECTURE · DATA · FLEET · HARDWARE · MODEL_CARD
├── notebooks/               01_walkthrough.ipynb — one bark through every station
├── scripts/                 make_readme_svgs.py — the animations in this README
├── tests/                   27 tests: audio, vision, model, cloud core, decoder, fleet, API, streaming
└── assets/                  images and SMIL animations
```

<br>

<div align="center">

```text
 ·  ·  ✦  ·       listening carefully.       ·  ✦  ·  ·
```

<sub>Uses the OpenAI API; not affiliated with or endorsed by OpenAI. GPT-6.3 Astra is a model by OpenAI.<br>MIT · [CHANGELOG](CHANGELOG.md) · [CITATION](CITATION.cff) · [CONTRIBUTING](CONTRIBUTING.md) · [SECURITY](SECURITY.md)</sub>

</div>

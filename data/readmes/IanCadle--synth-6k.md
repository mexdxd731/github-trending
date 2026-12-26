# Synth-6K v6.1.0

**WebGPU / Slang 12-Channel PBR Material Synthesizer & GPU-Native Neural Texture Codec**

[![Synth-6K vs Real 4K CC0 Textures — Click for Full 1080p 60 FPS Video](evidence/synth6k-vs-real-4k-zoom-preview.webp)](https://github.com/IanCadle/synth-6k/releases/download/v6.0.0/synth6k-vs-real-4k-zoom.mp4)

> **Video preview ([1080p 60 FPS MP4](https://github.com/IanCadle/synth-6k/releases/download/v6.0.0/synth6k-vs-real-4k-zoom.mp4)):** Side-by-side zoom of 5 CC0 PBR scans (`danger_sign`, `ornate_mosaic`, `tartan_plaid`, `molten_lava`, `chainlink_fence`) comparing the source scan against Synth-6K hardware BC7 outputs (`395 KiB – 1.45 MiB` `.s6k` files). *All standard `presets/ntc/` scores below are measured at **`1024×1024`**; see [True-4K (`4096²`) Evaluation](#true-4k-4096²-evaluation--trade-offs) for `presets/ntc-4k/` and [Head-to-Head Codec Benchmark](#head-to-head-benchmark-synth-6k-vs-avif-vs-ktx2--basis-universal-1024²-post-bc7) for honest wins and losses vs. AVIF and KTX2.*

---

## What Synth-6K Does (and Where It Wins)

Synth-6K packages two distinct GPU-native PBR workflows inside one zero-dependency WebGPU runtime, **41 single-source Slang compute kernels**, and one documented, fuzz-hardened binary `.s6k` container ([`docs/FORMAT.md`](docs/FORMAT.md)):

1. **Beats KTX2 / Basis Universal ETC1S at the Same Byte Budget (`1024²` Post-BC7):** Across 11 diverse PBR materials at **`~523 KiB` vs. `~552 KiB`** (`ETC1S q=160`), Synth-6K Tier 3 `NTC` wins **every measured quality metric** — **`+4.46 dB`** higher median albedo PSNR (`33.14` vs. `28.68 dB`, `10/11` wins), **`34%`** lower normal angular error (`3.53°` vs. `5.37°`, `11/11` wins), **`2.1×`** lower roughness MAE (`0.0088` vs. `0.0187`, `10/11` wins), **`0.9899` vs. `0.9688`** Wang MS-SSIM (`10/11`), and **`3.2×`** lower VGG-19 LPIPS (`0.0182` vs. `0.0574`, `10/11`) — while using **`33%` less resident BC7 VRAM** (`2.67` vs. `4.00 MiB` glTF 3-map) and packing up to **12 aligned PBR channels** (including Height, Cutout SDF Opacity, HDR Emissive, and Double-Angle Anisotropy) into a single file.
2. **Honest Trade-Off vs. AVIF & KTX2 UASTC:**
   - **vs. AVIF at the same total byte budget (`126 vs. 123 KiB` Blueprint; `523 vs. 501 KiB` NTC):** Plain AVIF images win **albedo PSNR (`8/11` materials, median `35.91` vs. `33.14 dB` NTC)** and **albedo LPIPS (`8/11` NTC, `10/11` Blueprint)**. **Synth-6K wins PBR normal accuracy (`9/11` materials in both Blueprint `5.78° vs. 6.13°` and NTC `3.53° vs. 4.14°`) and NTC roughness MAE (`7/11`, `0.0088 vs. 0.0101`)**, packs 12 channels in one file (without charging AVIF for Height), and bakes directly to hardware **`bc7-rgba-unorm`** or **`astc-4x4-unorm`** on the GPU instead of leaving `16.0 MiB` uncompressed RGBA8 textures or adding a CPU-decode + GPU-reencode pass.
   - **vs. KTX2 UASTC+Zstd (`2,348 KiB` median, `4.5×` larger):** UASTC wins image fidelity (`37.93 dB`, `2.45°`, `0.0081` LPIPS) at `4.5×` the file size; NTC matches roughness (`0.0088 vs. 0.0090`) and outperforms UASTC on smooth metals like `brushed_steel` (`46.96 dB / 0.84°` at `374 KiB` vs. `42.76 dB / 1.09°` at `1,909 KiB`).
3. **`5–11 KiB` Stochastic Neural Texture Synthesis (Tier 1 `Classic` / `Ultra`):** Trains an 8-octave Neural Cellular Automaton (`5–11 KiB`) that synthesizes **new, non-repeating statistical lookalikes** from any seed directly on the GPU — an operating point where AVIF and KTX2 cannot represent a 3-map PBR material. It is **stochastic synthesis, not lossless or 1:1 image compression**: ideal for organic/granular surfaces (`17/34` rated `good`, `11/34` `usable`), unsuitable for crisp geometry or typography (`6/34` rated `unsuitable` in `datasets/pbr-bench/manifest.json`).
4. **Production WebGPU Runtime Features (`v6.1.0`):**
   - **Portable GPU ASTC 4×4 LDR (`astc-4x4-unorm`)** with automatic `bc7 -> astc -> rgba8` fallback (`131,072/131,072` valid Khronos Data Format Spec Section C.2 blocks on `1024²` `red_brick`: `40.39 dB` `tex0` / **`28.80 dB` `tex1` beating BC7 `28.72 dB`**; *not yet hardware-sampled on a physical phone*).
   - **Fuzz-Hardened Binary Decoder (`docs/FORMAT.md`):** `S6kFormatError` + `S6K_CODEC_LIMITS` verified across **4,000** seeded valid-CRC32C fuzz cases spanning all 4 tiers (`0` raw exceptions, `0` slow decodes `> 10×`, `132/132` real presets pass).
   - **Zero-Dependency Off-Main-Thread Worker Decode (`synth-6k/worker`):** `decodeS6kAsync()` runs across Browser Web Workers and Node `worker_threads` with bit-exact parity.
   - **Visible Anti-Repetition (`bakeMaterial({ antiRepeat })` / `applyAntiRepeat`)** and **Localized `32×32` Spot Edits (`applySurfaceEdit`, `0/0` untouched pixels outside dirty rect)** on both RGBA8 and compressed BC7/ASTC surfaces.
   - **Strict Robustness:** `S6kSizeError`, `S6kBakeError`, `S6kDeviceLostError`, GPU `validation` & `out-of-memory` error scopes, `0 B` GPU leak across invalid sizes and mid-bake `device.lost`, and bit-exact parallel `Promise.all` baking.

---

## Architecture: Unified `.s6k` Tiers

| Tier / Profile | Preset Size | Target Role | Strengths | Honest Limits |
|---|---:|---|---|---|
| **Tier 1 `Classic` / `Ultra`** | `5.2 KiB` / `11.2 KiB` | Stochastic synthesis (non-aligned) | Infinite seed-varied organic/granular lookalikes (`17/34 good`, `11/34 usable`) | Not 1:1 compression; `6/34` geometric/structured materials rated `unsuitable` (trainer warns automatically) |
| **Tier 2 `Blueprint`** | `74–151 KiB` (med `126.2 KiB`, `<= 160 KiB`) | Compact 1K 12-channel PBR | `21.6×` smaller than 1K 2-tex BC7 (`43.2×` vs 4-map glTF); beats `2.75×`-larger KTX2 ETC1S q=24 on PSNR/normals/roughness; beats AVIF normals (`9/11`) | Lower 1K albedo PSNR & LPIPS than same-size AVIF; 1K-targeted (does not preserve 4K grain) |
| **Tier 3 `NTC` (1K)** | `322–1,489 KiB` (med `522.9 KiB`, `<= 1.5 MiB`) | High-fidelity 1K 12-channel PBR | `5.2×` smaller than 1K 2-tex BC7 (`10.4×` vs 4-map); **sweeps KTX2 ETC1S q=160 (`10/11–11/11`)** at same size; beats AVIF normals (`9/11`) & roughness (`7/11`); handles typography (`danger_sign`) | Standard `presets/ntc/` (`G1=304²..624²`) targets `1024²` and scores below 1K-bicubic at `4096²`; lower 1K albedo PSNR than same-size AVIF (`8/11`) |
| **Tier 3 `NTC-4K` (`--train-4k`)** | `2.26–3.75 MiB` (`presets/ntc-4k/`, `G1=1024² Q4`) | True `4096²` PBR preservation | **`8.5×–14.2×` smaller** than 4K 2-tex BC7 mip0 (`11.4×–18.9×` vs `42.67 MiB` mipped); **beats 1K-bicubic on 4/4 materials at `4096²`** (`+0.86` to `+8.92 dB`) | Larger files (`2.3–3.8 MiB`) and heavier JS decode (`~114–146 ms` — use `decodeS6kAsync()` worker) |

---

## Head-to-Head Benchmark: Synth-6K vs. AVIF vs. KTX2 / Basis Universal (`1024²` Post-BC7)

Measured deterministically across all **11 v6.0 benchmark materials** at **`1024×1024`** after hardware BC7 compression (`tools/bench-vs-codecs.mjs` -> [`evidence/benchmark-vs-codecs.json`](evidence/benchmark-vs-codecs.json)). AVIF (`Pillow 13` native `libavif`, `speed=6`) and KTX2 (`Basis Universal v1.16.4`, `-ktx2 -mipmap`, Zstd lvl 9) encode standard glTF 2.0 multi-map sets (`BaseColor` [RGBA if cutout], `Normal`, `ARM`, + optional `Emissive`/`Anisotropy` = `3–4` maps; Height is **not** charged to AVIF/KTX2). See [BENCHMARK_REPORT.md](BENCHMARK_REPORT.md) for per-material tables, AVIF raw-RGBA8 metrics, and shared-GPU-load timing notes.

| Codec / Operating Point (`1024²` Post-BC7) | Median Size | Resident BC7 VRAM | Albedo PSNR ↑ | Normal Err ↓ | Roughness MAE ↓ | Wang MS-SSIM ↑ | VGG-19 LPIPS ↓ |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Synth-6K `Classic`** *(stochastic synthesis)* | `5.2 KiB` | **`2.67 MiB`** | `17.33 dB` *(unaligned)* | `11.82°` | `0.0458` | `0.2729` | `0.6065` |
| **Synth-6K `Blueprint`** (`<= 160 KiB`) | `126.2 KiB` | **`2.67 MiB`** | `28.61 dB` | **`5.78°`** | `0.0161` | `0.9516` | `0.1166` |
| **AVIF** *(matched to Blueprint bytes)* | `122.5 KiB` | `4.00 MiB` *(or `16.0` RGBA8)* | `28.18 dB` *(wins `8/11`)* | `6.13°` | **`0.0147`** | **`0.9647`** | **`0.0659`** |
| **KTX2 ETC1S** (`q=24`, mipped) | `347.1 KiB` | `4.00 MiB` | `27.04 dB` | `5.61°` | `0.0209` | `0.9532` | `0.0879` |
| **Synth-6K `NTC`** (`<= 1.5 MiB`) | `522.9 KiB` | **`2.67 MiB`** | `33.14 dB` | **`3.53°`** | **`0.0088`** | `0.9899` | `0.0182` |
| **AVIF** *(matched to NTC bytes)* | `501.1 KiB` | `4.00 MiB` *(or `16.0` RGBA8)* | **`35.91 dB`** *(wins `8/11`)* | `4.14°` | `0.0101` | **`0.9940`** | **`0.0111`** |
| **KTX2 ETC1S** (`q=160`, mipped) | `551.5 KiB` | `4.00 MiB` | `28.68 dB` | `5.37°` | `0.0187` | `0.9688` | `0.0574` |
| **AVIF** *(fixed `q=80`)* | `744.2 KiB` | `4.00 MiB` *(or `16.0` RGBA8)* | `36.67 dB` | `4.41°` | `0.0093` | `0.9930` | `0.0114` |
| **KTX2 UASTC+Zstd** (`rdo=2.0`, mipped) | `2,348.0 KiB` | `4.00 MiB` | **`37.93 dB`** | **`2.45°`** | `0.0090` | `0.9925` | **`0.0081`** |

**Head-to-Head Win Tallies (11 Materials, Post-BC7):**
- **NTC (`523 KiB`) vs. KTX2 ETC1S q=160 (`552 KiB`):** NTC wins **`10/11`** PSNR, **`11/11`** Normal°, **`10/11`** Roughness, **`10/11`** MS-SSIM, **`10/11`** LPIPS.
- **Blueprint (`126 KiB`) vs. KTX2 ETC1S q=24 (`347 KiB`):** Blueprint wins **`7/11`** PSNR, **`8/11`** Normal°, **`9/11`** Roughness at `2.75×` smaller size.
- **NTC (`523 KiB`) vs. AVIF same-bytes (`501 KiB`):** AVIF wins **`8/11`** PSNR, **`8/11`** MS-SSIM, **`8/11`** LPIPS; **NTC wins `9/11` Normal° and `7/11` Roughness**.
- **Blueprint (`126 KiB`) vs. AVIF same-bytes (`123 KiB`):** AVIF wins **`8/11`** PSNR, **`8/11`** MS-SSIM, **`10/11`** LPIPS; **Blueprint wins `9/11` Normal°**.

---

## True-4K (`4096²`) Evaluation & Trade-Offs

Multi-resolution verification (`tools/verify-s6k-v6.mjs` -> [`evidence/verification-v6.json`](evidence/verification-v6.json)) and Lane F2 True-4K R&D ([`evidence/f2-4k-grid-sweep.json`](evidence/f2-4k-grid-sweep.json)) evaluated every tier at **`1024²`, `2048²`, and `4096²`** directly against the 4K scan and against a `1024²` copy of the scan upscaled to `4096²`:

1. **Standard `presets/ntc/` (`~523 KiB`, `G1=304²..624²`, trained at `1024²`) is a 1K-targeted tier:** At `4096²` (RGBA8), median PSNR is `29.08 dB` vs. `29.21 dB` 1K-bilinear (`3/11` beat 1K-bilinear, `0/11` beat 1K-bicubic).
2. **True-4K (`--train-4k` + `G1=1024² Q4` in `presets/ntc-4k/*.s6k`) beats 1K-bicubic on 4/4 audited materials at `4096²` (Dawn WebGPU live-verified, `0 px` shift, `0 B` leak):**

| Material (`4096²` RGBA8) | 1K-Upscaled Bicubic | Standard `presets/ntc/` (1K-trained) | `--train-4k` `<=1.5 MiB` (`G1=688²–832²`) | **`presets/ntc-4k/` (`G1=1024² Q4`)** | `G1=1536² Q4` (RD ceiling) |
|---|---:|---:|---:|---:|---:|
| **`ornate_mosaic`** | `26.08 dB` | `25.58 dB` (`489 KiB`) | **`32.88 dB`** (`1.13 MiB`, **`+6.80 dB`**) | **`35.00 dB`** (`2.26 MiB`, **`+8.92 dB`**, `14.2×` vs 4K BC7 mip0) | **`37.13 dB`** (`4.20 MiB`, `+11.05 dB`) |
| **`danger_sign`** | `25.79 dB` | `25.50 dB` (`1.45 MiB`) | **`27.15 dB`** (`1.48 MiB`, **`+1.36 dB`**) | **`28.18 dB`** (`3.26 MiB`, **`+2.39 dB`**, `9.8×` vs 4K BC7 mip0) | **`30.42 dB`** (`7.23 MiB`, `+4.64 dB`) |
| **`red_brick`** | `27.16 dB` | `24.67 dB` (`1.31 MiB`) | `26.87 dB` (`1.35 MiB`, beats 1K-bil) | **`28.62 dB`** (`3.75 MiB`, **`+1.46 dB`**, `8.5×` vs 4K BC7 mip0) | **`31.73 dB`** (`7.58 MiB`, `+4.57 dB`) |
| **`pebbles`** | `31.32 dB` | `29.08 dB` (`1.09 MiB`) | `31.25 dB` (`1.44 MiB`, beats 1K-bil) | **`32.18 dB`** (`3.09 MiB`, **`+0.86 dB`**, `10.3×` vs 4K BC7 mip0) | **`34.30 dB`** (`5.91 MiB`, `+2.98 dB`) |

---

## Limitations & Support Matrix

1. **AVIF Beats Synth-6K on Albedo PSNR/LPIPS at Same Bytes:** Use plain AVIF if you only need 2D colour photographs and can afford uncompressed RGBA8 VRAM or a separate GPU transcode pass. Use Synth-6K when you want joint multi-channel PBR normal accuracy, single-file 12-channel packaging, direct GPU BC7/ASTC baking, `5 KiB` stochastic synthesis, anti-repetition, or localized spot edits.
2. **Standard `presets/ntc/` Is 1K-Targeted:** For genuine `4096²` detail surpassing 1K-bicubic across all textures, train with `--train-4k` (`2.26–3.75 MiB`, `presets/ntc-4k/`).
3. **ASTC 4×4 Mobile Hardware Untested:** `cs_encode_astc_pair` produces `131,072/131,072` Khronos C.2 spec-valid `astc-4x4-unorm` blocks (`40.39 dB` `tex0`, `28.80 dB` `tex1`), verified bit-for-bit by an independent reference decoder on desktop — **it has not yet been hardware-sampled on a physical Android or iOS device**.
4. **WebGPU-Only Runtime:** Only **WebGPU** (Dawn in Node.js and Chromium) has a working, tested runtime today. Unfinished Unity and Godot placeholder adapters were removed in `v6.1.0`. Precompiled SPIR-V (`spirv-val`), GLSL 450, and HLSL (`dxc`/`fxc`) kernels in `build/shaders/` are build-validated shader artifacts for future native engines.
5. **Default `detailSeed` vs. `antiRepeat`:** Tier 2's built-in `detailSeed` micro-perturbation is subtle (`0.021/255` mean delta at `detailStrength = 1.0`). To visibly eliminate tile repetition on large walls and terrain, use `bakeMaterial(bytes, { antiRepeat: { enabled: true, uvRepeat: 4 } })` or `applyAntiRepeat()`.
6. **Hardware & Browser Support Matrix:**

| Target | Status | Notes |
|---|---|---|
| Windows 11 + NVIDIA RTX 3060 (Dawn Node.js & Chromium WebGPU) | **Tested** | Full automated GPU test & verification suites |
| Linux CI + Mesa Lavapipe (Software Vulkan via Dawn) | **CI-Wired** | `.github/workflows/ci.yml` (`unit-types-pack` + `gpu-lavapipe`) |
| AMD / Intel GPUs (Windows / Linux) | **Untested** | — |
| Apple Silicon / macOS / Safari WebGPU / Firefox WebGPU | **Untested** | — |
| Physical Android & iOS phones | **Untested** | ASTC 4×4 validated by Khronos C.2 decoder on desktop only |
| Vulkan / DirectX 12 / Unity / Godot runtimes | **Not implemented** | 41 precompiled SPIR-V/GLSL/HLSL kernels validated at build time only |

---

## Visual Evidence

All visual proofs below are decoded from hardware BC7 textures baked on an RTX 3060 (Dawn / Chrome WebGPU). Machine-readable audit JSONs live in [`evidence/`](evidence/): [`benchmark-vs-codecs.json`](evidence/benchmark-vs-codecs.json), [`verification-v6.json`](evidence/verification-v6.json), [`verification-v5-torture.json`](evidence/verification-v5-torture.json), [`verification-classic.json`](evidence/verification-classic.json), and [`verification-ultra.json`](evidence/verification-ultra.json).

### 1. v6.1 Visible Anti-Repetition Proof (`red_brick` Blueprint & `pebbles` NTC at 1:1 `4×4` Tile Scale)

![Synth-6K v6.1 Anti-Repetition 4x4 Proof](evidence/b5-antirepeat-proof.png)

### 2. v6.0 11-Material `1024²` Comparison (Source vs. Classic `5 KiB` vs. Blueprint `<=160 KiB` vs. NTC `<=1.5 MiB`)

![Synth-6K v6.0 11-Material Comparison](evidence/v6-1to1-photographic-comparison.png)

### 3. `2048×2048` Baked Crops & Signage Typography (`danger_sign`)

![Synth-6K v6.0 2048px Crops and Signage](evidence/v6-zoom-2048-and-hero-signage.png)

### 4. Physical PBR Channels: Castaño BC7 Cutout Mips, Dual-Exposure HDR Lava, Anisotropic Steel GGX & `detailSeed`

![Synth-6K v6.0 Physical Channels and detailSeed](evidence/v6-physical-channels-and-detailseed.png)

### 5. Tier 1 (`5–11 KiB`) Stochastic Synthesis Held-Out Gallery (`17 good / 11 usable / 6 unsuitable`)

![Synth-6K 29-Material Classic Contact Sheet](evidence/contact-sheet-classic.png)

![Synth-6K v5.0 Unseen 5-Material Torture Showcase](evidence/v5-torture-showcase.png)

- Additional proofs: [`v5-fast-vs-quality-vs-ultra.png`](evidence/v5-fast-vs-quality-vs-ultra.png) · [`contact-sheet-ultra.png`](evidence/contact-sheet-ultra.png) · [`v4-l7-aux-gltf-proof.png`](evidence/v4-l7-aux-gltf-proof.png) · [`v5-castano-mips-and-aniso.png`](evidence/v5-castano-mips-and-aniso.png) · Living weathering ([`living-basalt_rock.png`](evidence/living-basalt_rock.png), [`living-cobblestone.png`](evidence/living-cobblestone.png), [`living-red_brick.png`](evidence/living-red_brick.png)) · Gelatin Ultra Water showcase ([`uw-v6-opening.png`](evidence/showcase/uw-v6-opening.png), [`uw-v6-zoom-sheet-1-coast-pier-flora.png`](evidence/showcase/uw-v6-zoom-sheet-1-coast-pier-flora.png), [`uw-v6-zoom-sheet-2-rock-coral-props-aerial.png`](evidence/showcase/uw-v6-zoom-sheet-2-rock-coral-props-aerial.png)).

---

## Quick Start (Fresh Clone)

> **Package availability:** `synth-6k` (`v6.1.0`, clean **`1.82 MiB`** packed tarball via `npm pack`, down from `249.5 MB`) is **not yet published on the public npm registry**. Clone this repo or install from a local tarball (`npm pack && npm install ./synth-6k-6.1.0.tgz`).

### 1. Zero-Dependency Browser Studio (Chrome / Edge WebGPU)

```bash
git clone https://github.com/IanCadle/synth-6k.git
cd synth-6k
npm run viewer
# Open http://127.0.0.1:5179/ in Chrome / Edge 113+
```

### 2. Reproducible Automated Test Suite & Type Check

```bash
npm ci                 # Installs webgpu, @webgpu/types, typescript from package-lock.json
npm run test:unit      # Runs pure-CPU unit, fuzz (4,000 cases), security, types & provenance tests
npm run typecheck      # Strict tsc --noEmit across all 8 typed entry points
npm test               # Auto-discovers and runs all test/*.test.mjs (CPU + Dawn WebGPU)
```

### 3. Train Your Own Material (Optional Python + CUDA)

```bash
pip install -r requirements.txt
npm run fetch-bench    # 100% public CC0-1.0 Poly Haven / AmbientCG URLs + SHA-256 verification

# Encode Tier 2 Blueprint (<= 160 KiB) or Tier 3 NTC (<= 1.5 MiB, 1K-targeted)
python tools/s6k-train-ntc.py --profile blueprint --only ornate_mosaic --pack-dir presets/blueprint
python tools/s6k-train-ntc.py --profile ntc --only danger_sign --hero-4k --pack-dir presets/ntc

# Encode True-4K (4096²-supervised) NTC preset beating 1K-bicubic at 4096²
python tools/s6k-train-ntc.py --profile ntc --only ornate_mosaic --train-4k --eval-4k --pack-dir presets/ntc-4k
```

---

## Standard WebGPU / `@gelatin/engine` Usage

### 1. Off-Main-Thread Worker Decode + Drop-In 12-Channel PBR Material (Auto BC7 -> ASTC -> RGBA8)

```js
import { createGelatinSynth6k } from 'synth-6k';
import { decodeS6kAsync } from 'synth-6k/worker';

// Decode off the main thread (Browser Web Worker or Node worker_threads; rejects bad inputs with S6kFormatError)
const decoded = await decodeS6kAsync(presetBytes);

const s6k = createGelatinSynth6k(renderer); // GPUDevice or { device / renderer / gpu / getDevice() }
const mat = await s6k.bakeGelatinMaterial(decoded, {
  size: 1024,          // validated power-of-2 in [64..4096] (throws S6kSizeError otherwise)
  format: 'auto',      // bc7-rgba-unorm -> astc-4x4-unorm -> rgba8unorm
  includeHeight: true,
  includeAux: true,
});

const material = new Material(mat.materialProps);
s6k.releaseScratch();  // frees compute scratch; baked textures remain alive
```

### 2. Anti-Repetition & Localized `32×32` Spot Edits

```js
// Break up tiling on large walls/terrain (height-modulated integer-periodic hex/tri stochastic blend)
const wall = await s6k.bakeMaterial(redBrickBlueprintBytes, {
  size: 1024,
  format: 'auto',
  antiRepeat: { enabled: true, uvRepeat: 4.0, seed: 7 },
});

// Localized scorch / wet-puddle / wear stamp in-place on BC7, ASTC, or RGBA8 (0 untouched pixels outside dirty tiles)
await s6k.applySurfaceEdit(wall, {
  centerU: 0.5, centerV: 0.5, radius: 0.08,
  wetness: 0.85, roughnessDelta: -0.5, heightDelta: -0.1,
});
```

### 3. Pipelined Mixed-Tier Atlas Array & 4K Mode-Q / Virtual Tile Cache

```js
const atlas = await s6k.bakeAtlasArray([
  { preset: sandDryClassicBytes,    albedoRoughLayer: 0, normalAoHeightLayer: 1 },
  { preset: redBrickBlueprintBytes, albedoRoughLayer: 2, normalAoHeightLayer: 3 },
  { preset: dangerSignNtcBytes,     albedoRoughLayer: 4, normalAoHeightLayer: 5, auxChannel: 0 },
], { size: 1024, format: 'auto', generateMips: true, totalLayers: 7, auxLayer: 6, pipeline: true });

// 4K Mode-Q tiled bake (42.67 MiB resident BC7, 0-px seam diff)
const sign4k = await s6k.bakeMaterial(ntc4kBytes, { size: 4096, mode: 'tiled', format: 'auto' });

// 32-material virtual tile cache
const vcache = s6k.createVirtualCache({ maxMaterials: 32, poolSlots: 24 });
await vcache.registerMaterial(0, redBrickBlueprintBytes);
await vcache.ensureQuadrant(0, 1, 2);
```

---

## Single-Source Slang Shaders (`shaders/s6k/*.slang`)

All **41** compute kernels across 13 modules (including `cs_encode_astc_pair`, `cs_antirepeat_blend`, and `cs_spot_edit`) compile via `npm run compile-shaders` with `0` warnings and `0` register spills. **Only WGSL (WebGPU) has a tested runtime today**; SPIR-V, GLSL 450, and HLSL outputs are precompiled and validator-checked only:

| Target | Output Directory | Build Validation | Tested Runtime Status |
|---|---|---|---|
| **WGSL** | `build/shaders/wgsl/*.wgsl` + `src/compiled-wgsl.js` | Dawn / Chromium WebGPU | **Tested** (Node Dawn + Chromium on RTX 3060) |
| **SPIR-V** | `build/shaders/spirv/*.spv` (**41** kernels) | `spirv-val` (`0` errors) | **No runtime yet** (shader artifact only) |
| **GLSL 450** | `build/shaders/glsl/*.glsl` (**41** kernels) | `slangc` (`0` errors) | **No runtime yet** (shader artifact only) |
| **HLSL CS 6.0** | `build/shaders/hlsl/*.hlsl` + `dxil/*.dxil` (**41** kernels) | `dxc -T cs_6_0` & `fxc` (`0` errors) | **No runtime yet** (shader artifact only) |

---

## Repository Layout & Documentation

- **[`docs/FORMAT.md`](docs/FORMAT.md)** — Complete third-party-implementable `"S6K2"` binary format specification (64-byte header, Castagnoli CRC32C check vector, FourCC directory, Codecs `0..4`, `CORE`/`NCAP`/`NTCB` layouts, quantization math, `S6K_CODEC_LIMITS`)
- **[`BENCHMARK_REPORT.md`](BENCHMARK_REPORT.md)** — Full 11-material `1K/2K/4K` multi-resolution audit, head-to-head AVIF & KTX2/Basis tables (wins + losses), F2 True-4K Pareto sweep, ASTC 4×4 verification, and 34-material Tier 1 suitability & provenance tables
- **[`CHANGELOG.md`](CHANGELOG.md)** · **[`CONTRIBUTING.md`](CONTRIBUTING.md)** · **[`SECURITY.md`](SECURITY.md)**
- `src/` & `types/` — Zero-dependency WebGPU SDK (`gelatin-synth6k.js`, `s6k-baker.js`, `s6k-codec.js`, `s6k-worker-decode.js`, `s6k-schema.js`, `s6k-virtual-cache.js`, `s6k-ledger.js`) with exact per-entry TypeScript `.d.ts` declarations (`0` `node:*` imports in browser bundles)
- `shaders/s6k/*.slang` & `build/shaders/` — 41 single-source Slang kernels compiled to WGSL, SPIR-V, GLSL 450, and HLSL
- `datasets/pbr-bench/manifest.json` — 100% public CC0-1.0 provenance (`41/41` materials, `125/125` files with direct HTTPS URLs + SHA-256 + Tier 1 suitability ratings)
- `presets/` — Packed `.s6k` presets (`classic/`, `ultra/`, `blueprint/`, `ntc/`, `ntc-4k/`, `uw-v6/`)
- `tools/` — Fetcher (`fetch-pbr-bench.py`), trainers (`s6k-train-ntc.py`, `s6k-train-nca.py`), multi-res verifier (`verify-s6k-v6.mjs`), head-to-head codec benchmark (`bench-vs-codecs.mjs`), Slang compiler (`compile-portable-shaders.mjs`)

---

## License

Released under the [MIT License](LICENSE). All **41** benchmark training scans (`125` source files) are public-domain **CC0-1.0** photogrammetry assets from [Poly Haven](https://polyhaven.com) and [AmbientCG](https://ambientcg.com), verified by direct URL and SHA-256 in [`datasets/pbr-bench/manifest.json`](datasets/pbr-bench/manifest.json).

[![smear — audio and video tools in Blood](assets/smear.png)](docs/README.md)

# smear

**smear** is a media toolkit for Linux and macOS written in [Blood](https://github.com/anomalyco/blood).
Use familiar FFmpeg arguments to trim video, change containers, extract audio,
make thumbnails or encode a new file. If smear can’t handle a whole command
itself, it passes the original arguments to an installed FFmpeg.

[Command guide](docs/everyday.md) · [All tools](docs/tools.md) · [Agent skill](.agents/skills/smear/SKILL.md) · [Contributing](CONTRIBUTING.md)

## Install

### Homebrew

Use this repository as the tap on **Apple silicon with macOS 15 or later**
or **Linux x86-64 with AVX2 and glibc 2.34 or later**.

```sh
brew tap alecharmon/smear https://github.com/alecharmon/smear.git
brew install alecharmon/smear/smear
```

This installs `smear` and `smear-probe`. Your existing `ffmpeg` and `ffprobe`
commands stay in place. Install FFmpeg separately for fallback.

### Linux without Homebrew

Download and verify the [release](https://github.com/alecharmon/smear/releases/tag/v0.1.0)
in a fresh directory. The installer uses `~/.local` by default.

```sh
base=https://github.com/alecharmon/smear/releases/download/v0.1.0
file=smear-linux-x86_64.tar.gz
curl -fLO "$base/$file"
curl -fLO "$base/$file.sha256"
sha256sum -c "$file.sha256" &&
  tar -xzf "$file" &&
  ./smear-linux-x86_64/install.sh
export PATH="$HOME/.local/bin:$PATH"
```

The Linux HTTPS helper uses OpenSSL 3. Set `PREFIX` to change the install
directory. Run the same `install.sh --remove` to uninstall a matching release.

### Build from source

Install [Blood 0.0.25](https://github.com/anomalyco/blood/releases/tag/v0.0.25).
Keep FFmpeg on your path for fallback and install ffprobe for comparisons.

```sh
git clone https://github.com/alecharmon/smear.git
cd smear
mkdir -p build
blood build dropin --release -o build/smear
ln -s smear build/smear-probe
export PATH="$PWD/build:$PATH"
```

| Platform | Build |
| --- | --- |
| Linux x86-64 with AVX2 | The command above builds the CLI. [Add HTTPS support](docs/dropin.md) with `dropin.tls.main` and OpenSSL 3. |
| macOS on Apple silicon | Use the same CLI build. For frame interpolation and HDR conversion, see the [separate Mac GPU tool](docs/mac-gpu.md). |

## Try it

```sh
# Trim ten seconds without re-encoding
smear -ss 10 -i input.mp4 -t 10 -c copy clip.mp4

# Save the audio from a video with an AAC track
smear -i input.mp4 -vn -c:a copy audio.m4a

# Scale a video and see which program ran the command
SMEAR_SAY=1 smear -i input.mp4 -vf scale=-2:480 -c:v libx264 -crf 28 -c:a copy small.mp4
```

Inspect the result with `smear-probe -show_streams -of json clip.mp4`.

## Agent skill

The [smear skill](.agents/skills/smear/SKILL.md) teaches agents how to choose
a command, check its output and tell when FFmpeg handled the job. Read the
bundled instructions offline, or install them with the [Skills CLI](https://github.com/vercel-labs/skills).

```sh
smear --skill
npx skills add alecharmon/smear --skill smear
```

Agents that read `.agents/skills` can discover the skill in a checkout directly.

> Use $smear to extract the AAC audio from my video without re-encoding it
> and verify the saved file.

## What’s inside

- [**FFmpeg-compatible CLI**](dropin/) with stream copy, filters, audio conversion and video encoding.
- [**ffprobe-compatible CLI**](docs/ffprobe.md) for streams, chapters, metadata and packets.
- [**Media libraries**](libs/) for containers, codecs, subtitles and image processing.
- [**Apple silicon pipelines**](docs/mac-gpu.md) for slow motion, frame rate conversion and GPU filters.

## License

[MIT](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)

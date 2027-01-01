# Crayon Humans

A 3D character editor that runs in the browser — open-source, local-first, and zero install.

[![GitHub Stars](https://img.shields.io/github/stars/hyp3rclaw/crayon-humans?style=flat-square)](https://github.com/hyp3rclaw/crayon-humans/stargazers)
[![Try Crayon](https://img.shields.io/badge/Try%20Crayon-app.usecrayon.ai-d93712?style=flat-square)](https://app.usecrayon.ai/)
[![Watch Demo on YouTube](https://img.shields.io/badge/YouTube-Watch%20Demo-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/9uydIC8mLM8)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/G2WgtQnN8g)
[![Follow on X](https://img.shields.io/badge/X-%40TusharXo-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/TusharXo)
[![License: Apache-2.0](https://img.shields.io/badge/Code-Apache%202.0-blue?style=flat-square)](LICENSE)
[![Art: CC BY 4.0](https://img.shields.io/badge/Art-CC%20BY%204.0-lightgrey?style=flat-square)](licenses/CC-BY-4.0.txt)
[![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A520-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)

![The eight people you start from](docs/images/crew.jpg)

Pick a person, change the body, face, skin, hair and clothes, sculpt by hand, choose from more than 2,000 animations, and export for Blender, Unity, Unreal, Godot, Three.js or as a plain file. There is no account and no server. Your characters stay on your computer.

> **Built by [Crayon](https://app.usecrayon.ai/)** — [watch the walkthrough on YouTube](https://youtu.be/9uydIC8mLM8), [try Crayon](https://app.usecrayon.ai/) to turn your characters into full playable 3D games, or join the [Crayon Discord](https://discord.gg/G2WgtQnN8g) to share what you make and drop feedback.

![The editor: ready-made outfits on the left, Cole walking in one of them on the right](docs/images/editor.jpg)

## Run it

You need [Node.js](https://nodejs.org) 20 or newer.

**1. Get the files.** With [Git](https://git-scm.com):

```
git clone https://github.com/hyp3rclaw/crayon-humans.git
cd crayon-humans
```

Without Git: press **Code**, then **Download ZIP**, and unpack it. In a terminal, go into the unpacked folder:

```
cd path/to/crayon-humans-main
```

**2. Start it.** There is nothing to install, so no `npm install`:

```
npm start
```

**3. Open** http://localhost:8080 in your browser. To stop it, press Ctrl + C in the terminal.

For another port: `PORT=9000 npm start`. Chrome, Safari and Firefox work, see [which browsers were tested](docs/troubleshooting.md#questions).

The files take about 280 MB, most of it textures, clothes and animations. With its history, a clone needs about 500 MB of disk.

## Start here

**[The tutorial](docs/tutorial.md)** goes from an empty folder to a character that you walk around with on your own web page, in about 15 minutes.

| Guide | What is in it |
| --- | --- |
| [Tutorial](docs/tutorial.md) | The whole way, step by step, with pictures. Also for Blender, Godot, Unity and Unreal |
| [The editor](docs/editor.md) | Every screen, with numbered pictures |
| [The human rig](docs/rig.md) | Every bone and what it does, joint angles, skin weights, the 52 face shapes, names in Unity, Unreal and Mixamo |
| [Animations](docs/animations.md) | Find, edit and bring your own |
| [Export](docs/export.md) | Detail levels, file types, programs, and using a character in code |
| [Scripting](docs/scripting.md) | Control the editor with JavaScript or an AI agent |
| [AGENTS.md](AGENTS.md) | The short page for Codex, Claude Code, Cursor and other AI agents that work in this folder |
| [How it works](docs/how-it-works.md) | The code, for people who want to change it |
| [When something goes wrong](docs/troubleshooting.md) | Problems and questions |

## The rig

![The main bones](docs/images/rig-body.jpg)

All people share one skeleton with the bone names of the Unreal mannequin, full hands, 52 face shapes and helper bones that keep elbows, knees and wrists in shape. [The human rig](docs/rig.md) explains it with pictures.

## Export

![The four detail levels](docs/images/lods.jpg)

Press **Export** at the top.

- Every detail level (LOD 0 to 3) has its own download, with its triangle count and size.
- So does every asset: body, hair, top, bottom, shoes, animations and pieces you made. They share one skeleton. The body leaves out skin that the clothes cover, so it fits that outfit only.
- Formats: GLB, FBX, USDZ, VRM, glTF, BVH, OBJ, STL and PLY.
- **Send to a program** makes a zip for one program. Its add-on finds the zip, asks you, and brings the character in.

**Save file** keeps a character so that you can open it again later.

## Add-ons

| Program | Version |
| --- | --- |
| Blender | 4.2 or newer |
| Unity | 2021.3 or newer |
| Unreal | 5.3 or newer |
| Godot | 4.3 or newer |
| Three.js and other code projects | Node.js 18 or newer |

Get them on the export screen. The sources are in `addons/`. The Unity and Unreal add-ons have not been run in those programs yet. [Export](docs/export.md#what-has-been-tested) says what was tested where.

## What is where

| Folder | What it is |
| --- | --- |
| `site/` | The editor, as the browser loads it |
| `site/ui/` | Panels, icons, typefaces and the export screen |
| `site/t`, `site/fab`, `site/wear`, `site/q`, `site/play` | Textures, fabrics, clothes and body shapes |
| `site/moves_*`, `site/more_*`, `site/cmu_*` | Animations |
| `site/see/` | MediaPipe, for reading a pose or a face from a picture |
| `docs/` | The guides |
| `examples/threejs/` | A small page to walk around with your character |
| `addons/` | Sources of the add-ons |
| `source/cloth.c` | The cloth solver, in C |
| `tools/cloth.mjs` | Builds the cloth solver, `npm run cloth` |
| `tools/addons.mjs` | Packs the add-ons into `site/addons.json` |
| `test/` | Automatic checks, `npm test` |

The tools that made the bodies, clothes and animations are not included, so the data files cannot be rebuilt from here. The cloth solver can: its source is `source/cloth.c`.

## Try Crayon, Feedback & Community

Crayon Humans is built by **Crayon**.

- **Try Crayon:** [app.usecrayon.ai](https://app.usecrayon.ai/) — build and play 3D games with your characters.
- **YouTube walkthrough:** [Watch the demo](https://youtu.be/9uydIC8mLM8) — see Crayon Humans in action.
- **Discord (feedback & showcase):** [discord.gg/G2WgtQnN8g](https://discord.gg/G2WgtQnN8g) — drop feedback, request outfits/animations, or share what you made.
- **X / Twitter:** [@TusharXo](https://x.com/TusharXo) — updates, demos, and releases.
- **Bugs & feature ideas:** [Open an issue](https://github.com/hyp3rclaw/crayon-humans/issues) right here on GitHub.
- **Direct contact:** <tushar@usecrayon.ai>. For a security problem, see [SECURITY.md](SECURITY.md).

If Crayon Humans saved you time or made it into your project, **drop a star on this repository** — it helps more creators and game developers discover it.

## Licences

| Part | Licence |
| --- | --- |
| Code | [Apache 2.0](LICENSE) |
| Blender add-on | [GPL 3.0 or later](licenses/GPL-3.0.txt) |
| Art and the characters you export | [CC BY 4.0](licenses/CC-BY-4.0.txt) |

Credit for art and characters: "Made with Crayon Humans by Crayon".

Work by other people keeps its own licence. [CREDITS.md](CREDITS.md) lists every source. The CMU motion data may be used in games and other products, but must not be sold on its own as animations.

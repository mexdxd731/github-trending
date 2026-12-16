# Skribbl Auto-Draw Image

![example](example.png)
![thumbnail](thumbnail.png)

A browser userscript that lets you upload a picture and automatically draws it on [skribbl.io](https://skribbl.io/) using the game's own palette colors, brush sizes, and canvas strokes.

Made by [Evan Zim](https://github.com/jimmytherat33).

## Features

- Upload any image and auto-draw it on the skribbl canvas
- Matches each pixel to the closest color in the current palette
- Optional smallest brush selection for finer detail
- Adjustable pixel step (detail) and stroke delay
- Option to skip white backgrounds
- Draggable, collapsible control panel with live progress
- Stop button to cancel mid-draw

## How to use

### 1. Install Agent Huang

First, install [agent-huang](https://github.com/jimmytherat33/agent-huang) and follow the setup instructions in its README.

### 2. Copy the script

Open [skribble-autodraw-picture.txt](skribble-autodraw-picture.txt), copy the whole thing, and paste it in as the script where Agent Huang runs userscripts (the script is already wrapped with the `GM_*` shims Agent Huang expects, so no extra setup is needed).

### 3. Draw

1. Go to [skribbl.io](https://skribbl.io/) and join a lobby.
2. Wait until it is **your turn to draw** (the canvas must be visible).
3. The **Skribbl Auto-Draw** panel appears in the top-right corner.
4. Upload an image, tweak the brush size, detail and delay if you want.
5. Hit **Draw** and watch it go. Hit **Stop** any time.

## Tips

- The smaller the **Pixel Step**, the more detailed (and slower) the drawing.
- If the drawing looks off, try selecting the smallest brush and lowering the stroke delay.
- Make sure you are in a lobby with a full color palette, otherwise the color matching has nothing to work with.

## Files

| File | Description |
| --- | --- |
| `skribble-autodraw-picture.txt` | The userscript |
| `example.png` | Example of a drawing made with the script |
| `thumbnail.png` | Preview image |

## Credits

- Script by [Evan Zim](https://github.com/jimmytherat33)
- Runs on top of [agent-huang](https://github.com/jimmytherat33/agent-huang)

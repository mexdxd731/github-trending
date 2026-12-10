<p align="center"><img src="docs/banner.png" alt="Meshmuse banner" width="100%"></p>

<h1 align="center">Meshmuse</h1>

<p align="center"><b>An AI assistant and MCP bridge that lives inside Blender.</b><br>
Describe what you want in plain words, and a local or cloud model builds the objects, materials and lights for you, step by step, with a checkpoint before every change.</p>

<p align="center">
<img src="docs/badges/blender.svg" alt="Blender 4.2+">
<img src="docs/badges/platform.svg" alt="Windows x64">
<img src="docs/badges/license.svg" alt="License">
<img src="docs/badges/built-by.svg" alt="Built by Meshmuse">
<img src="docs/badges/mcp.svg" alt="MCP server built in">
<img src="docs/badges/models.svg" alt="Local and cloud models">
</p>

<p align="center"><a href="../../releases/latest"><img src="docs/badges/download.svg" alt="Download" height="56"></a></p>

<p align="center">
<a href="#install-and-create">Install</a> ·
<a href="#what-meshmuse-does">What it does</a> ·
<a href="#features">Features</a> ·
<a href="#screenshots">Screenshots</a> ·
<a href="#your-first-scene">First scene</a> ·
<a href="#connecting-external-ai-clients">External clients</a> ·
<a href="#settings">Settings</a> ·
<a href="#faq">FAQ</a> ·
<a href="#how-it-works-inside">How it works</a>
</p>

---

## Install and create

1. Download `meshmuse.zip` from [Releases](../../releases/latest). Keep it as a ZIP, there is no need to unzip it.
2. In Blender, open **Edit → Preferences → Get Extensions → menu (˅) → Install from Disk**.
3. Select the ZIP, enable **Meshmuse**, then open **3D Viewport → N → Muse**.
4. In **Edit → Preferences → Add-ons → Meshmuse**, pick a connection profile: choose a provider (a local model server or a cloud provider), add your connection details or key, select a model and press **Test Connection**.
5. Back in the **Muse** tab, type a request such as *"Add a small wooden table with a lamp on it"* and press **Send**.

The release bundle targets Windows x64 with Blender 4.2 or later. Keep Blender open while you work with the Muse tab or with an external AI client, because the assistant talks to the scene that is currently loaded.

---

## What Meshmuse does

Blender can do almost anything, but getting there often means dozens of small clicks: add a mesh, scale it, move it, bevel it, make a material, set a colour, add a light, aim it, check the view, repeat. Meshmuse lets you hand that routine work to an AI model and keep your attention on the idea.

You write what you want, the way you would explain it to a colleague. The assistant reads the current scene, makes a short plan, and then performs real Blender operations one by one: it creates objects, edits transforms, assigns and tunes materials, adds and adjusts lights, and takes a quick viewport snapshot to check that the result looks right. Everything it does is a normal Blender change. It lands in your undo history, shows up in the Outliner and can be edited by hand afterwards.

Meshmuse also runs a small **MCP server** (Model Context Protocol) inside Blender. That means other AI tools you already use, such as a desktop chat app or an agent in your code editor, can connect to the same scene and use the same set of tools, under the same permissions.

### Who it is for

- **Artists and designers** who want to block out a scene, a room or a product shot in minutes and then polish it by hand.
- **Game developers** who need quick greybox layouts, props and lighting passes for level ideas.
- **Teachers and students** who want to see how a scene is built, step by step, with every operation visible in the log.
- **Technical artists** who want a safe, permission-based way to let AI agents operate Blender without giving them free rein.
- **Anyone new to Blender** who knows what they want to see but does not yet know where every button is.

---

## Features

### Chat right in the 3D Viewport
- A **Muse** tab in the sidebar (press **N**) with a full conversation history per file.
- Every reply shows the exact tool calls that were made, with targets and timings, so you always know what changed.
- Choose the scope of a request: the whole scene, the selected objects or a single collection.

### A plan you can follow
- For larger requests the assistant first writes a numbered plan, then ticks steps off as it builds.
- **Pause**, **Stop and Keep** or **Stop and Undo** at any moment.
- New objects go into a dedicated collection, so assistant work stays tidy and easy to find.

### Objects, materials and lighting
- Creates and edits meshes with sensible names, real-world dimensions and clean transforms.
- Builds materials with base colour, roughness, metallic, coat and emission, and reuses them across objects.
- Places and tunes point, spot, area and sun lights, including colour temperature and power.
- Adjusts the world, the camera and the viewport shading when you ask for a mood such as "evening" or "studio".

### Checkpoints and review
- A **checkpoint** is saved before every batch of changes. Restore any of them from the Checkpoints panel.
- **Review mode** lists every planned change (added, edited, deleted) and lets you apply all of them, some of them or none.
- Changed objects can be highlighted in the viewport while you review.

### Built-in MCP server
- Starts with Blender or on demand, on a port you choose.
- Accepts connections from this computer only by default, protected by a client token.
- Shows every connected client, when it connected and how many calls it made.
- One click copies the client setup snippet for your AI app.

### Tool permissions
- Each tool group can be **allowed**, set to **ask every time** or **turned off**.
- Running Python suggested by the model and deleting objects ask for confirmation by default.
- Rendering to file is off until you allow it.

### Any model you like
- Connection profiles for a local model server on your own machine or for cloud providers with an API key.
- Switch profiles in one click, for example a fast model for quick edits and a stronger model for big scenes.
- Context options decide what the model sees: a scene summary, the current selection and an optional viewport snapshot.

### Activity log
- A separate Activity window lists every tool call with time, source (panel chat or an external client), tool, target, duration and result.
- Select an entry to see its details, select the affected object or undo back to that point.
- Logs are kept for as many days as you choose and can be exported.

---

## Screenshots

**Chat in the viewport.** A request in the Muse tab became a finished desk corner. Each reply lists the tool calls it made.

<p align="center"><img src="docs/01-chat-in-viewport.png" alt="Muse tab with a conversation next to a rendered desk scene" width="100%"></p>

**Step-by-step plan.** The assistant shows its plan and builds group by group, so you can stop it at any point.

<p align="center"><img src="docs/02-step-by-step-plan.png" alt="Plan checklist in progress with a half-built scene" width="100%"></p>

**Tool activity.** Every call from the panel and from external clients, with timings and results.

<p align="center"><img src="docs/03-tool-activity.png" alt="Activity window with a table of tool calls" width="100%"></p>

**MCP server and clients.** See who is connected and decide what each tool group is allowed to do.

<p align="center"><img src="docs/04-mcp-server-and-clients.png" alt="MCP server panel with connected clients and tool permissions" width="100%"></p>

**Model provider settings.** Profiles for local and cloud models, context options and a connection test.

<p align="center"><img src="docs/05-model-provider-settings.png" alt="Add-on preferences with provider, model and server settings" width="100%"></p>

**Review changes.** Approve the assistant's changes before they touch your scene.

<p align="center"><img src="docs/06-review-changes.png" alt="Review dialog listing planned changes" width="100%"></p>

---

## Your first scene

1. Open a new file or a scene you are working on and press **N** in the 3D Viewport. Select the **Muse** tab.
2. Check the status line at the top of the tab. A green dot and the model name mean the connection works.
3. Start with something concrete: *"Add a desk 1.6 m wide against the back wall, with a lamp on the right and a stack of books on the left."*
4. Watch the plan appear. The assistant creates the desk, then the lamp, then the books, and checks the view after each group.
5. Refine with short follow-ups: *"Make the lamp brass"*, *"Warmer light, less blue fill"*, *"Move the books closer to the edge."*
6. If you do not like a result, press **Restore** on the last checkpoint or simply use **Ctrl+Z**.
7. Switch the viewport to rendered shading to see the lighting the assistant set up.

### Tips for good results
- Give sizes and positions when they matter: "1.2 m tall", "against the left wall", "next to the mug".
- Name the mood instead of every number: "soft morning light", "studio product shot", "dark and moody".
- For big scenes, ask for a block-out first and the details second.
- Turn on **Review mode** when you work on an important file and want to approve each batch.
- Smaller local models do best with one clear task per message.

---

## Connecting external AI clients

Meshmuse speaks the Model Context Protocol, so AI tools that support MCP can work with your Blender scene directly.

1. Open the **Muse** tab and expand **MCP Server**. Make sure the status says **running**.
2. Press **Copy Client Setup**. This copies a ready-made configuration snippet with the port and the client token.
3. Paste it into the MCP settings of your desktop chat app or your code-editor agent and restart that app.
4. Ask the external assistant something like *"What objects are in my Blender scene?"* The client appears in the **Connected clients** list.
5. Use **Tool Permissions** to decide what external clients may do. The same rules apply to the built-in chat.

Every call from an external client is recorded in the Activity window with its source, so you always know which tool made which change.

---

## Settings

**Add-on preferences (Edit → Preferences → Add-ons → Meshmuse)**

| Setting | What it does |
|---|---|
| Active profile | Which connection profile the Muse tab uses right now |
| Provider type | Local model server or a cloud provider |
| Model | The model used for replies and tool calls |
| API key | Stored for cloud profiles; not needed for local servers |
| Temperature | Lower values give more predictable building |
| Max tool steps per reply | Upper limit of operations in one answer |
| Reply language | Language of the assistant's messages |
| Assistant style | *Careful builder* asks before big changes, *Fast drafter* goes straight to work |
| Context | Send a scene summary, the selection and an optional viewport snapshot |
| Start with Blender | Start the MCP server automatically |
| Port | The port the MCP server listens on |
| Accept from | This computer only, or your local network |
| Client token | Secret that external clients must present; can be regenerated |
| Sidebar tab name | Rename the Muse tab if you like |
| Checkpoint first | Save a checkpoint before every batch of changes |
| Run Python from model | Allow, ask every time or off |
| Delete objects | Allow, ask every time or off |

**Muse tab panels**

- **Conversation**: chat, scope selector and checkpoint toggle.
- **MCP Server**: status, port, uptime, connected clients, copy setup, disconnect all.
- **Tool Permissions**: allow, ask or off for each tool group.
- **Activity**: filters, log retention, highlight touched objects, open the Activity window.
- **Review Mode**: when to apply changes, grouping, preview and highlight options.
- **Checkpoints** and **History**: restore earlier states and see past requests.

---

## FAQ

**Do I need an internet connection?**
Not if you use a local model server on your own computer. Cloud profiles need a connection and an API key from your provider.

**Which models work best?**
Models that support tool calling (function calling). Larger models handle long multi-step scenes better; smaller ones are fast for single edits.

**Can the assistant break my file?**
Every batch of changes is preceded by a checkpoint and lands in the normal undo history. Deleting objects and running Python ask for confirmation by default, and Review mode lets you approve changes before they are applied.

**Does it work with my existing scenes?**
Yes. The assistant reads the objects, materials and lights already in the file and can edit them. Use the scope selector to limit it to the selection or one collection.

**Can I use it together with a desktop AI app?**
Yes. Turn on the MCP server, copy the client setup into the app and it will see the same scene and tools as the built-in chat.

**Is my scene sent anywhere?**
Only what the Context options allow is sent to the model you selected. With a local model server nothing leaves your computer. The MCP server accepts connections from this computer only unless you change it.

**Can I rename the sidebar tab?**
Yes, in the add-on preferences under **Sidebar tab name**.

**Where are the logs?**
Open **Activity → Open Activity Window**. Logs are kept for the number of days you choose and can be exported.

---

## How it works inside

Meshmuse has three parts that run inside Blender's own Python environment.

- **Tool layer.** A set of small, typed operations (read scene, get object info, create object, set transform, set material, add or set light, set world, viewport snapshot, import local asset, delete object, run Python) built on Blender's API. Each call is executed on Blender's main thread through a timer queue, wrapped in an undo step and recorded in the activity log.
- **Assistant loop.** The Muse tab sends your message, a compact scene summary and the tool list to the selected model. The model answers with tool calls; Meshmuse checks each call against the permission rules, runs it, returns the result and repeats until the reply is complete or the step limit is reached. Checkpoints are taken before the first change of each batch.
- **MCP server.** A lightweight server inside the add-on exposes the same tool layer over the Model Context Protocol. External clients authenticate with the client token; their calls go through the same permission checks, undo steps and log as the built-in chat.

Settings and connection profiles are stored in Blender's add-on preferences; conversations and checkpoints are stored per .blend file.

---

## Compatibility and limits

- **Blender:** 4.2 or later (installed as an extension from disk).
- **System:** Windows x64.
- **Models:** any provider profile that supports tool calling; results depend on the model you connect.
- Very large scenes are summarised by visible collections to keep requests fast.
- Rendering to file is disabled until you allow it in Tool Permissions.
- The assistant works on the scene that is open in Blender, so keep Blender running while external clients are connected.

---

<p align="center">Built by Meshmuse · Made for people who would rather describe a scene than click it together</p>

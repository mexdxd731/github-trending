# Transfuse

A 1.9 MB API client for Mac, Windows and Linux. It imports your Postman and Bruno collections and needs no account. Written in [Blood](https://blood-lang.org).

[![Watch the 21-second film](docs/film.jpg)](docs/film.mp4)

[Watch the 21-second film](docs/film.mp4)

## Download

Get it from [Releases](https://github.com/s-kris/transfuse/releases).

- **Mac:** Apple silicon, macOS 15 or later. Apple hasn't checked this app, so your Mac blocks it the first time. Try to open it once, then go to System Settings, Privacy & Security, and choose Open Anyway.
- **Windows (beta):** Windows 10 or 11, x64. The app isn't signed. If Windows stops it, choose More info, then Run anyway.
- **Linux (beta):** x64. See [what it needs](#windows-and-linux).

Transfuse is free and open source, for personal and commercial use.

![The window, showing a reply from the GitHub API](docs/mac.png)

## What it does

1. Sends a request with a method, an address, headers and a body.
2. Shows the reply with its status, time and size. JSON is laid out and coloured.
3. Keeps every request you send as a `.http` file in `~/Transfuse`. There is no account.
4. Sorts requests into [folders](#folders), and searches them.
5. Switches between [environments](#environments-and-variables), such as local and production.
6. Imports Postman collections, in the v2.0 and v2.1 formats, and Bruno collections, in the YAML and `.bru` formats.
7. Lets AI tools send your saved requests, [through MCP](#use-it-from-ai-tools).

On Windows and Linux, press Ctrl instead of Command.

| Keys | Does |
|---|---|
| Return in the address, or Command-Return anywhere | Sends |
| Command-N | Starts a new request |
| Command-S | Saves now. Changes to a saved request are also saved by themselves. |
| Escape | Cancels the request |

## Folders

1. To put a request in a folder, type the folder in its name: `Shop/Users/List`. The folder is made for you.
2. To start a new request in a folder, click `+` beside the folder.
3. To find a request, type part of its name, folder or address in Search.

Folders are real folders in `~/Transfuse`. To rename, move or delete a whole folder, do it in Finder or your file manager, then open Transfuse again.

## Environments and variables

1. Click the menu at the top right and choose New environment.
2. Give it a name and write one value a line, such as `host=api.example.com`.
3. Use the value in an address, header or body as `{{host}}`.
4. To switch, choose another environment from the same menu.

Values are filled in when you send. The saved request keeps `{{host}}`. If an address or a header uses a name without a value, the request isn't sent and the app says which name it is.

A folder can have values of its own, and so can all requests together. Choose which ones to edit in the Variables tab. If a name has more than one value, the closest one is used, in this order:

1. A folder inside another folder.
2. The environment.
3. The top folder, which is the collection in an import.
4. All requests.

In a header, `Authorization: Basic name:password` is encoded for you, so `Basic {{name}}:{{password}}` works too.

Environments are `.env` files in `~/Transfuse`, and the values of a folder are in its `variables.env`. A line that starts with `#` is off.

## Size and memory

Transfuse 0.1.0 and Postman 12.42.3, on the same machine for each system, on 29 December 2026.

| | Transfuse | Postman |
|---|---|---|
| **Mac**, installed | 1.7 MB | 479 MB |
| **Mac**, memory when idle | 59 MB | about 400 MB |
| **Windows**, installed | 1.8 MB | 583 MB |
| **Windows**, memory when idle | 82 MB | 361 MB |
| **Linux**, installed | 9.3 MB | 580 MB |
| **Linux**, memory when idle | 162 MB | 556 MB |

- Postman was on its first screen, before any request. It also does far more than Transfuse, and that is part of the difference.
- Most of Transfuse's memory is the window's own pixels, so a larger window uses more.
- The Mac is a real one with a Retina screen. Windows and Linux ran on GitHub's machines, which have no graphics card and draw in software. Both apps use more memory that way.
- On Linux, 7.7 MB of the app is `wgpu-native`, the graphics library that Blood's windows need there.
- Memory is the "Footprint" on the Mac, the private working set on Windows and the proportional set size on Linux.

## Windows and Linux

![Transfuse on Windows](docs/windows.png)

![Transfuse on Linux](docs/linux.png)

- **Windows** needs Windows 10 or 11 on x64, which come with curl. The app isn't signed, so Windows warns about it.
- **Linux** needs x64, `curl`, a Vulkan driver, FreeType, HarfBuzz and Fontconfig. Import also needs `zenity`. Chinese, Japanese and Korean text needs the Noto Sans Mono CJK font, and still shows as boxes in request names and addresses.
- The Platforms workflow on GitHub uses the app on both like a person would. It sends requests, pastes a body, copies a reply, imports a collection through the system's file dialog and checks that closing the window saves. We have not tried it on other Windows or Linux computers.

## Import from Postman

1. In Postman, open the menu beside a collection, choose Export and save the JSON file.
2. In Transfuse, click Import and pick that file.

To bring all your collections at once:

1. In Postman, open Settings, Account settings, Account, Export Data. Choose collections and environments, then Request Data Export. In a team, only admins can do this.
2. Postman emails you a link to a zip file. The link works for two days.
3. In Transfuse, click Import and pick the zip. You don't need to unpack it.

Each collection becomes a folder, and its own folders stay as they are. Its variables are kept with the folder, and global variables apply to all requests. Environments come across from a backup, or from an environment you export by itself. Bearer, basic and API key sign-ins become headers. Headers that were switched off are kept as lines that start with `#`, which aren't sent.

Scripts, form uploads, other kinds of sign-in and Postman's history don't come across. The app lists the requests that need a look.

## Import from Bruno

1. In Transfuse, click Import and open your collection's folder.
2. Pick `opencollection.yml`. In an older collection, pick `bruno.json`. A single YAML file exported from Bruno works too.

Folders, inherited headers and sign-ins, variables and environments come across. Secrets don't, because Bruno keeps them outside the collection.

Scripts, tests, file and multipart forms, gRPC, WebSocket and other kinds of sign-in are left out. The app lists what it skipped. It doesn't change your Bruno files.

## Use it from AI tools

Transfuse is also an MCP server. Claude Code, Cursor and other AI tools can list, read, send and save requests with it. Open the app once first, so your system lets it run.

For Claude Code on a Mac, with the app in Applications:

```
claude mcp add transfuse -- /Applications/Transfuse.app/Contents/MacOS/transfuse mcp
```

For other tools, add this to their MCP settings. On Windows and Linux, use the path of `Transfuse.exe` or `transfuse`.

```json
{
  "mcpServers": {
    "transfuse": {
      "command": "/Applications/Transfuse.app/Contents/MacOS/transfuse",
      "args": ["mcp"]
    }
  }
}
```

- **Environments:** requests are sent with the environment you chose in the window. The AI tool sees its name and can't switch it.
- **Your sign-ins:** the AI tool can send a saved request with its sign-in, but Transfuse hides the values of headers and address parts that look like tokens or passwords. It doesn't hide secrets in a body, or ones the server repeats in its reply. The AI tool can't save a request that uses a variable whose name looks like a token or password.
- **Requests can change data.** A saved `DELETE` really deletes. Let your AI tool ask you before it sends.
- **Files:** the AI tool could still open `~/Transfuse` itself if you let it read your files.
- Requests that an AI tool saves show up in the window the next time you open the app. It never replaces a saved request.

## Good to know

- Files in `~/Transfuse` are plain text. A token in a header or an environment is stored as you typed it.
- An address without `http://` or `https://` uses `https`, or `http` for this Mac.
- A body without a `Content-Type` header is sent as JSON if it starts with `{` or `[`, and as plain text otherwise.
- Redirects are followed for GET, HEAD and POST. Other methods show the redirect.
- A reply can be up to 256 MB. Replies that aren't text aren't shown.
- A request body can be up to 9 MB.
- It has no OAuth, file uploads, sharing, sync or test scripts.

## How it is made

All of the app's own code is Blood. It relies on two things that are not:

- The system's `curl` program sends the requests. Blood's own TLS is early and unaudited, so it isn't used. The address, headers and body go to curl through a pipe, so they don't show in the list of running programs.
- Blood's `ui` package draws the window. Its lowest layer is Objective-C on the Mac and C on Windows and Linux.

## Build and test

You need Blood 0.0.25 and a Clang newer than Apple's version 16 ([anomalyco/blood#1926](https://github.com/anomalyco/blood/issues/1926)). Put it in `.toolchain/` or set `BLOOD_CC`.

```sh
tools/bundle.sh   # makes build/Transfuse.app
blood test
```

The live tests send real requests to a small server:

```sh
python3 tests/server.py &
TRANSFUSE_LIVE=1 blood test
```

To build for Windows and Linux, run the Platforms workflow on GitHub and download its files.

## License

Transfuse is open source under the [MIT License](LICENSE.md). Anyone can use, change, share and sell it, including companies of any size. Keep the copyright and license text with any copy.

If you want to send a change, please open an issue first.

## Notices

The downloads contain other people's work, listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Transfuse isn't connected to Postman or to the makers of Blood. Postman is a trademark of Postman, Inc.

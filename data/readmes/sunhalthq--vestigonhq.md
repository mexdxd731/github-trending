<p align="center"><img src="https://raw.githubusercontent.com/vestigonhq/vestigonhq/main/assets/vestigon-banner.png" alt="A steel key with MCP config, log and transcript files and AI provider logos circling it. The lines that hold a wallet key are lit in orange."></p>

<h3 align="center">Find the keys your agents left behind</h3>

<p align="center">Vestigon finds wallet keys in MCP configs, logs and chat transcripts on your computer, and stops an MCP server from changing its code behind your back.</p>

<p align="center"><a href="https://vestigon.xyz">vestigon.xyz</a> &nbsp; <a href="https://www.npmjs.com/package/vestigon">npm</a> &nbsp; <a href="https://x.com/vestigon">X</a></p>

<p align="center"><b>$VESTIGON on Robinhood Chain</b><br><a href="https://robinhoodchain.blockscout.com/token/0xC935a29AA6D7c7AB06E650930726D3Ed18307308"><code>0xC935a29AA6D7c7AB06E650930726D3Ed18307308</code></a></p>

---

Early build, version 0.1.2. macOS and Linux, Node 22 or newer. Reads the files of Claude Desktop, Claude Code and Cursor.

```sh
npm install -g vestigon

vestigon scan               # read-only, no network, never prints a key
vestigon scan --fix         # black out keys in logs, with an encrypted backup
vestigon scan --balances    # ask the chains what the exposed wallets hold
vestigon init --dry-run     # show which servers would be pinned and which keys moved
vestigon init               # do it, and check every Monday
vestigon uninstall          # put everything back
vestigon --help             # every command
```

If a key was exposed, move the funds yourself. Blacking it out does not make it safe again, and Vestigon never moves money.

## How it works
- **Redaction** overwrites the same bytes in the same file, at the same length. A client that is still writing loses nothing. The backup holds only the replaced pieces, encrypted with AES-256-GCM. Its key is in the system keychain, and backups are deleted after 7 days.
- **Configs** are edited one server entry at a time. Comments and layout elsewhere stay as they were. `uninstall` puts the original entries back.
- **Pinning** keeps the server and everything it depends on in `~/.vestigon/pkgs`. Install scripts never run. The copy is checked before every start.
- **New versions** are compared package by package and looked up in OSV. Nothing is accepted without `approve`.
- **Network** goes through `cli/net.mjs`, which refuses hosts that are not on its list. npm makes its own connections when it installs. `scan` sends nothing, and `--balances` sends wallet addresses to the RPC.

## Limits
- The code check is a coarse filter. In the sample set 4 of 5 harmful updates are caught. A new version that misuses a key it could already read, through a server it already used, is not caught.
- Keys in the system keychain are out of files and backups, but a program running as you can still ask for them.
- Servers that need an install script to work will not start from the pinned copy.
- Not covered: Python (uvx), Windows, token balances, and Cursor's chat database (reported, not read).
- JavaScript can't guarantee that a key is wiped from memory.

## Tested so far
44 tests run the real commands in a made-up home folder, with public test keys and a local package registry. Lookups on live chains and in the live OSV list were tried by hand.

[The live test](https://github.com/vestigonhq/vestigonhq/actions/workflows/live.yml) runs the whole path on fresh macOS and Linux machines: the real Claude Code, `@modelcontextprotocol/server-everything` from npm, the system keychain, and the weekly job started through launchd or systemd. It checks that the key leaves the config, that the server still gets it, that a newer version is held back, and that `uninstall` puts everything back. The script is `live/run.mjs`. Linux runs on every push. [macOS](https://github.com/vestigonhq/vestigonhq/actions/workflows/macos.yml) runs when the scanner changes.

Not tried yet: Claude Desktop and Cursor as running apps, and weeks of daily use.

```sh
npm install
npm test
npm run web    # the page, on http://127.0.0.1:5978
```

Independent project, not made or endorsed by any company named or shown here. Logos belong to their owners. MIT licence.

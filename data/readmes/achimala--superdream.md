<img src="branding/superdream/Mark.png" width="112" alt="A purple glass handheld with a moonlit screen">

# superdream

superdream is an iOS emulator that gives classic games modern graphics, starting with **Pokémon Emerald**. Your own ROM runs the game. Switch between the original screen and a 3D world with animated battles and touch menus.

<p>
  Built by <a href="https://x.com/anshuc">@anshuc</a>
  &nbsp;&nbsp;
  <a href="https://buymeacoffee.com/anshuc"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy me a coffee" width="160" align="middle"></a>
</p>

## Install on your iPhone

For now you’ll need iOS 18 or later and an Apple silicon Mac with Xcode 27.2, the Metal toolchain, Python 3.9+, CMake and XcodeGen.

1. Download the source from [GitHub](https://github.com/achimala/superdream) using **Code → Download ZIP** and unzip it. Open Terminal in the folder containing `setup` and run

   ```sh
   ./setup
   open ios/superdream.xcodeproj
   ```

2. In Xcode, select the **superdream** scheme. Under **Signing & Capabilities** for the app target, choose your team and a unique bundle identifier.
3. Connect your iPhone, select it in Xcode and press **Run**.

## Play Emerald

1. In Files on your iPhone, make sure your legally obtained [English Emerald ROM](ios/Tools/EMERALD-MODELS.md#supported-rom) is unzipped.
2. Tap **Import from Files** or **+** and choose the `.gba` file. Your ROM and saves stay on your device.
3. Leave the screen open. On unmetered Wi-Fi, superdream automatically downloads the matching graphics pack from GitHub when available. Tap **Play Enhanced** once it finishes.

**Play Classic** starts with the original graphics and stops the download. To try again, press and hold the cartridge and choose **Enhancements → Check GitHub**. [More ways to install and manage packs](ios/Console/DISTRIBUTION.md#graphics-packs).

Graphics updates download on unmetered Wi-Fi while you play and take effect on the next launch. Manage them in **Enhancements → Download settings**. For app updates, open **Settings** in the library. A badge appears when a new compatible release is available. Read the notes there and choose **Get Update** to open GitHub. Keep the app installed and use the same bundle identifier and signing team when rebuilding.

### Replace the placeholders

The public pack includes 3D scenery and animations, with placeholder Pokémon and trainers. It contains no Nintendo models. Personal models are optional.

To replace one Pokémon or many, press and hold the cartridge and choose **Enhancements → Import models**. Pick GLB files, a ZIP or a folder, or paste a link to a public GitHub repository. [Check the matches and preview your models](ios/Tools/EMERALD-MODELS.md), then install your pack or save it to Files.

Open **Enhancements → Compare models** to see the public and personal versions side by side. Some imported models keep a fixed pose.

Make your own models or choose ones you have permission to use. Third-party models are for personal play at your own risk.

## Other games and platforms

Classic plays Game Boy, Game Boy Color and Game Boy Advance games. You can [add new graphics to any GBA or GBC game](ios/Packages/README.md) by building support for it and a matching pack. I’ll add more over time. Anyone can [open a pull request](CONTRIBUTING.md) to share their own.

The app currently runs on iOS. I’m planning other platforms, and I’ve heard the requests for Android. [Tell me which platform you’d like next](https://github.com/achimala/superdream/issues/new/choose).

## Found a bug?

Emerald is still early. Expect bugs and unfinished areas. Please [file an issue](https://github.com/achimala/superdream/issues/new/choose) with what you did, what went wrong, your iPhone model, iOS version and whether you used Classic, public graphics or personal models. Leave ROMs, saves and personal packs out of reports.

For a new game, a port or another big change, please open an issue first so we can agree on a small first step. Focused fixes are welcome.

[Build help](ios/Console/DISTRIBUTION.md) · [Licenses](LICENSING.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Branding](TRADEMARKS.md)

## More options

To try an original game, run `./setup sample`. Copy both files to your iPhone. Import **Sunseed.gba**, then choose **Enhancements → Import from Files** and select **Garden.prismpack**. See [pack instructions](ios/Tools/PACKS.md) to make your own.

For a simulator, run `./setup simulator` instead of `./setup`. See [build help](ios/Console/DISTRIBUTION.md) for signing and troubleshooting.

<details>
<summary>Source checks and licensing</summary>

Run `python3 -B tools/check_source.py` to check the files against the [inventory](FILE_LICENSES.json). `REVISION` identifies the source snapshot. After reviewing changes, use `--refresh` to update existing digests. New files need an explicit license and source entry. Keep ROMs, saves, packs and signing credentials out of Git.

The platform uses the MIT license. Enhancements and dependencies can have their own terms. Read the [licenses](LICENSING.md), [branding guide](TRADEMARKS.md), [dependency notices](DEPENDENCY_NOTICES.md) and [rebuild instructions](DEPENDENCY_REBUILD.md) before redistributing a build.

</details>

# DroidDeck companion template

Make a bottom-screen companion for a PC game on DroidDeck's dual-screen handhelds (AYN Thor, Retroid Pocket Duo).

A companion package (`.ddcompanion`) is a zip that runs inside DroidDeck: a web page in the bottom screen's Companion panel, plus the files and launch changes the game-side mod needs. Players install it from DroidDeck's Packages list or import the file, turn it on for the game, and play. No separate app, no Steam launch options.

- **Format:** [`docs/development/bottom-screen-companion-api.md`](https://github.com/Droid-Deck/DroidDeck/blob/main/docs/development/bottom-screen-companion-api.md#companion-packages) in DroidDeck.
- **Published packages and how to list yours:** [Droid-Deck/DroidDeck-Companions](https://github.com/Droid-Deck/DroidDeck-Companions).

## Make one

1. Click **Use this template**, or copy [`template/`](template) to `packages/<your-id>/` and fill in `companion.json`.
2. Get the game talking. Most PC games have a mod loader (BepInEx, SMAPI, SKSE/F4SE, ASI loader, Lua mods) whose mods can open a TCP socket to `127.0.0.1`, or a built-in remote console or telemetry port. Send one line per message. If a dual-screen mod already exists for the game, point `link` at its port instead of writing one.
3. For a new mod, set `"token": true` on a listening link and send the value of the `DROIDDECK_COMPANION_TOKEN` environment variable as the first line, so other apps cannot talk to your page.
4. Write the page in `page/` with plain HTML, CSS and JavaScript. DroidDeck's WebView may be as old as Chromium 109, so skip newer web features.
5. Preview it in a desktop browser with sample lines: `python tools/preview.py packages/<your-id>`, then open http://127.0.0.1:8765/.
6. Try it on a device with DroidDeck's debugging tools on: `droiddeckctl companion push packages/<your-id> --app <steam appid>`. `chrome://inspect` shows the page's console.
7. Zip it (`python tools/pack.py packages/<your-id>`), attach the `.ddcompanion` to a tagged release, and send a pull request to [DroidDeck-Companions](https://github.com/Droid-Deck/DroidDeck-Companions/blob/main/CONTRIBUTING.md) to list it.

[`AGENTS.md`](AGENTS.md) has the same steps for coding agents, so "make a companion for <game>" works in Claude Code or Codex from this folder. For complete examples, read the packages in DroidDeck-Companions: Isaac Duo uses an existing mod over a listening link; Source Console uses a game's own console port with no mod at all; Stardew Dual Screen connects to an existing WebSocket mod and installs SMAPI and the mod from their releases; Thor Pip-Boy (Fallout 4) and Skyrim Dual Screen subscribe to script-extender plugins and tell the player which loader files are missing. Each of the last three has a `preview/mock_*.py` that plays the mod's side.

MIT licensed.

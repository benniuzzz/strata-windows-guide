# Maintaining the offline Windows guides

Edit the guide for the engine being updated.

| Guide | File | Upstream source |
| --- | --- | --- |
| Strata | [`index.html`](index.html) | [Niko1221/Strata](https://github.com/Niko1221/Strata) |
| Basalt | [`Basalt-offline-Windows-CLI.html`](Basalt-offline-Windows-CLI.html) | [jesdga95/basalt](https://github.com/jesdga95/basalt) |

## Shared recipe

- Fresh offline Windows 11 x64 install with 16 GB NVIDIA VRAM, 64 GB RAM, and CUDA 13. Serve Qwen3.8-Flash-Next locally, text only, one request at a time.
- Preserve the native 262,144-token context, int8 KV streaming, the requested zero VRAM reserve, and route tail skip off unless the user changes the recipe. Document any minimum reserve enforced by the engine.
- Keep the CSS and JavaScript embedded so each downloaded guide opens offline. Focus on files to prepare online, the transfer layout, and offline PowerShell commands or JSON edits.

## Strata

- Use the ISTA IQ3_S GGUF shards and stock DFlash2, with the MTP preparation option. Preserve `--kv int8`, `--kv-streaming on`, `--vram-reserve-mib 0`, and `STRATA_ROUTE_TAIL_SKIP` set to `"0"`.
- The guide covers Terminal 0.2.29 and Control 0.1.77. Its Windows CUDA 13 engine is 0.1.73 from the v0.2.25 release. Verify Terminal, Control, and Flash-Next engine releases independently. Link each archive to its own release checksums and verify the source commit for any Control hotfix.
- Check the local engine installer, Terminal packaging, `terminal/setup.py`, `terminal/strata_control/setup_config.py`, and the drafting preparation code. Verify the shard and helper pins, staging paths, bundled Python dependencies, and launch arguments.

## Basalt

- The v0.7.2 guide uses the Windows x64 ZIP and `Qwen3.8-FN-UD-IQ3_XXS.basalt` with embedded MTP. Confirm the Windows build's GPU target before listing downloads. This build requires Blackwell compute capability 12.0.
- Keep the offline Python x64 installer and wheelhouse directions aligned with the release's `requirements.txt` and the chosen Python version. Verify the CUDA runtime requirements, ZIP contents, and the model file's pinned Hugging Face revision, size, and SHA-256.
- Preserve config schema version 2, `"kv": "int8"`, `"kv-resident": 32768`, `"max-running": 1`, `"vision": "off"`, and `"route-tail-skip": false`. Basalt v0.7.2 applies a 256 MiB minimum Windows VRAM reserve even when the config requests zero.
- Check `.github/workflows/release.yml`, `tools/package_release.py`, `serve/config.py`, and the Flash-Next engine code under `src/models/qwen4exp/` for packaging or config changes.

## Updating for a release

1. Compare the new release with the version shown in the relevant guide. Use release notes to find changes, then verify the applicable behavior in tagged source and confirm the actual published assets, sizes, and hashes.
2. Update affected download links, file sizes, checksums, transfer paths, commands, config, version checks, and source references together. Keep source links pinned to the versions used in that guide.
3. Validate the HTML without external resources, check link and filename consistency, and parse the JSON. Check the PowerShell flags and config keys against the tagged parsers. Say which checks used source or simulated inputs and which ran on Windows hardware.

GitHub Pages deploys `main` from `/(root)`. After a published guide update, verify that its live page shows the expected version. [Pages settings](https://github.com/benniuzzz/strata-windows-guide/settings/pages) · [Strata guide](https://benniuzzz.github.io/strata-windows-guide/) · [Basalt guide](https://benniuzzz.github.io/strata-windows-guide/Basalt-offline-Windows-CLI.html)

# Maintaining the Strata offline Windows guide

Edit `index.html` when maintaining the guide in this repository. It is the standalone guide and the GitHub Pages entry point. Keep the CSS and JavaScript embedded so a downloaded copy opens offline. Keep the three sections focused on files to prepare online, the transfer layout, and offline PowerShell commands or JSON edits.

## Current recipe

- Fresh Windows 11 x64 install with 16 GB NVIDIA VRAM, 64 GB RAM, and CUDA 13.
- Qwen3.8-Flash-Next ISTA IQ3_S, stock DFlash2, and an optional MTP preparation path. The recipe is text only and serves one request at a time.
- Preserve the native 262,144-token context, `--kv int8`, `--kv-streaming on`, `--vram-reserve-mib 0`, and `STRATA_ROUTE_TAIL_SKIP` set to `"0"` unless the user changes the recipe.
- The imported guide covers Terminal 0.2.28 and Control 0.1.75.0. Its Windows CUDA 13 engine is 0.1.73 from the v0.2.25 release. The guide links the checksum file for each archive's own release.

## Updating for a release

1. Compare the new release with the version shown in the guide. Check actual GitHub release assets, sizes, and hashes. Terminal, Control, and the Flash-Next engine can ship on different releases. Follow the Windows x64 CUDA 13 Flash-Next package and verify the source commit for any Control hotfix.
2. Inspect the matching source in `Niko1221/Strata`. Check the local engine installer, `terminal/setup.py`, `terminal/strata_control/setup_config.py`, the drafting preparation code, and Terminal packaging. Verify the model shard and helper pins, file staging paths, bundled dependencies, and launch arguments. Use release notes to find changes and source to verify which ones apply to this recipe.
3. Update the download links, file sizes, checksum links, transfer tree, install command, version checks, and source references together wherever a release affects them. Keep the guide concise and the source links pinned to the versions used by the guide.
4. Check that all links and filenames agree, that the JSON is valid, and that the HTML loads without external resources. Check the PowerShell flags against the tagged parsers. Say which checks used source or simulated inputs and which ran on Windows hardware.

Use **Deploy from a branch** with `main` and `/(root)` as the GitHub Pages source. After a published update, verify that the live page shows the expected Strata version. [Pages settings](https://github.com/benniuzzz/strata-windows-guide/settings/pages) · [Live guide](https://benniuzzz.github.io/strata-windows-guide/)

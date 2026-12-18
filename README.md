# RSDK Modding Suite
An unofficial, single-page browser workspace that brings together web adaptations of **Maniac Editor**, **RetroED**, and **Mania Hex**. It is intended as a convenient, experimental hub for inspecting and editing Retro Engine (RSDK) game data directly in your browser—not as an official release or a replacement for the original desktop tools.

> **A candid disclaimer:** This is an unofficial, AI-assisted web port—yes, it is "AI slop". It may contain bugs or inaccurate behavior. Please go out of your way to use the original desktop applications whenever possible.

---

## Included Editors
Each tool opens directly inside the workspace and shares project-file updates where supported:

* **RetroED:** General-purpose Retro Engine asset and data editors.
* **Mania Hex:** Hex, palette, configuration, and related utilities.
* **Maniac Editor:** *Sonic Mania* scene and level editing.

## How It Works
1. **Open an editor** from the built-in navigation.
2. **Load your game files** and make your edits.
3. **Switch editors** seamlessly when working across different asset types.
4. **Test & Export:** Use the shared project and **Test in game** workflow to collect supported edits and prepare a datapack.

## Local-First Workflow & Limitations
* **Client-side processing:** Files are handled locally in your browser. You are responsible for keeping backups of your original game data and verifying exported files before using them.
* **Partial feature set:** Not every native feature is implemented. Some file formats and editing tools are incomplete, and cross-editor synchronization depends on the specific file type and editor bridge.

## Credits & Original Sources
Please support the original creators and use the authoritative desktop versions for broader feature coverage and stability:

* **Maniac Editor — Generations Edition:** Credit to CarJem and contributors, building on the work of OtherworldBob and the original Maniac Editor by koolkdev.
  * *Links:* Generations Edition Repository · Original Maniac Editor Repository *(add URLs)*
* **RetroED:** Credit to the RSDKModding team and contributors for RetroED v2, and to Rubberduckycooly for the earlier RetroED project.
  * *Links:* RetroED v2 Repository · Original RetroED Repository *(add URLs)*
* **Mania Hex:** Assembled from the supplied Mania Hex Web Port source. No separate upstream repository or original author attribution was included with that source *(feel free to open a PR or issue to add upstream credits)*.
* **Retro Engine / RSDK:** Created by Christian Whitehead and now associated with Evening Star. The browser player used by the **Test in game** workflow is RSDK Library (`Jdsle/RSDK`).

## Legal & Trademarks
All names, trademarks, and original program rights belong to their respective authors and maintainers. This combined browser suite is unofficial, is not endorsed by the original developers, and claims no ownership over their work.

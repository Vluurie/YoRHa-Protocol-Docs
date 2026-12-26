# 4. Patching and Exporting Archives

You never have to unpack or overwrite base archives to modify an existing room or script. YoRHa Protocol stores your edits inside your mod folder and merges them automatically, and can also bake everything into a standalone `.dat` archive when you are ready to ship.

## Patching an Existing Scene or Script

**Open the target list or script.** Switch to **Library** (or **Game** if the scene is already loaded) and open the action list or Ruby script you want to change.

**Make your edits.** Adjust fields in **Properties** or edit code in the Ruby editor.

**Pick your mod folder.** Select your target folder in the mod folder dropdown beside **Save** (or pick `+ New mod` to start a new folder).

![Steps toolbar with mod folder selector and overflow menu](images/04_patch_save_export.png)

**Save and hot reload.** Click **Save** to write only your changes into `<NieRAutomata folder>\nams\mods\<mod_folder>\`, keeping all base archives untouched.

> **Tip:** Saving automatically hot reloads anything currently mounted in memory so you see changes right away. Changes to an unloaded container take effect the next time that area or quest loads. You can also click **Hot reload** inside the `...` menu beside **Save** anytime to pull saved edits from disk.

**Undo or discard.** Press `Ctrl+Z` to undo an edit. Open the `...` menu beside **Save** and pick **Discard** whenever you want to drop unsaved drafts cleanly.

## Container Overlay Bundles

**Inspect saved overlays.** Open **Bundles** and switch the selector to **Container Overlay** whenever you want to see which overlays target which archives (such as `st1/r110.dat` or `my_quest__camp_patrol_list_*`).

![Container Overlay form targeting st1/r110.dat](images/04_bundles_overlay.png)

> **Note:** Clicking **Save** creates overlay entries automatically whenever you save lists or scripts inside a container. The list shows saved overlays across your installed mods with the selected entry highlighted in gold.

**Delete an overlay.** Select any saved overlay in that list, then open the `...` menu beside **Save bundle** and click **Delete**.

## Exporting a Standalone `.dat` File

**Open any entry in the target container.** Open an action list or container-bound Ruby script inside the archive you want to bake.

**Export immediately.** Open the `...` menu beside **Save** and click **Export .dat**.

**Check the output path.** Exporting runs without a save prompt and shows a confirmation such as `Exported r110.dat.` right in the toolbar. The baked archive writes to `<NieRAutomata folder>\nams\mods\<mod_folder>\data\<container_path>` (for example `nams\mods\my_patch\data\st1\r110.dat`) with all overlays and unsaved drafts baked in.

> **Note:** Exporting clears the cached in-memory overlay immediately so your live session reads straight from the newly exported `.dat`. Your editable overlay files stay on disk so you can keep iterating later.

**Share your mod.** For a patched base archive like `r110.dat`, shipping just that exported `data\` file works completely on its own. To share a brand-new custom quest mod like `my_quest` from Chapter 2, zip the entire `nams\mods\my_quest\` folder (including `mod.toml` along with `entities\` and `scripts\` plus any `data\` subfolder) without needing **Export .dat** unless you specifically want a single baked `.dat` file.

## Updating an Already Shipped `.dat` Mod

**Install the existing mod.** Place the shipped mod folder inside `<NieRAutomata folder>\nams\mods\<mod_folder>\` with its `mod.toml` and `data\<container_path>` layout intact.

> **Tip:** If an older archive has no `mod.toml` yet, create a mod folder with `+ New mod` first and drop `data\` inside it.

**Edit and test live.** Launch through NAMS. The mod's containers appear inside **Library** alongside built-in containers. Open the list or script you want to fix and test your edits with **Save** and **Hot reload**.

**Rebuild the updated `.dat`.** Once everything behaves right, open the `...` menu beside **Save** and click **Export .dat** to write the updated archive.

Continue to [Ruby Console and Debugging](05_ruby_console_and_debugging.md) to inspect live state and troubleshoot scripts.

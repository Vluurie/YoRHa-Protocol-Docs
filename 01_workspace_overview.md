# 1. Workspace Overview

## Opening the Script Editor

**Open the overlay.** Launch NieR:Automata through NAMS with the YoRHa Protocol plugin enabled. Press `F1` to open the overlay.

**Enter Editor Mode.** On your first launch the overlay starts in Gameplay Mode as a compact beige bar along the top edge of the screen. Click the unlock icon on that bar to enter full Editor Mode.

**Open Script Editor.** Click **SCRIPT EDITOR** in the top tab bar.

![Top bar with SCRIPT EDITOR tab highlighted](images/01_enter_script_editor.png)

> **Tip:** Inside Script Editor, click `< SCRIPT EDITOR` in the top left to return to whichever YoRHa Protocol tool you had open before. When a full-screen Ruby script tab (`<>`) hides the side panels, click any action list tab (`≡`) beside it (or close the Ruby tab) to return to the four-panel workspace.

## The Four Panels

The workspace splits into four resizable panels that stay in sync as you click around.

![Full Script Editor workspace](images/01_workspace_overview.png)

**Scripts (left).** Browse containers and switch between editor tools.

**Viewport (top center).** View the live 3D world along with draggable 3D transform gizmos and curve previews. Click **Status** beside **Viewport** to open a live bar for your current story chapter (called a phase) and player stats.

**Steps (bottom center).** View each action in the open list along with its live status on the right. The toolbar at the top of **Steps** holds your mod folder picker and the **Save** button.

**Properties (right).** Inspect and edit whatever is selected. Selecting an action displays its settings; selecting a group displays the conditions that control when that group turns on.

## Camera and Character Controls

**Pass input to your character.** While the overlay is open, your mouse and keyboard normally control the editor. Press `F9` or click the small D-pad icon in the bottom right corner of **Viewport** to walk around normally with the overlay still visible.

> **Note:** When the D-pad icon turns red, your inputs go straight to your character. Press `F9` again to return control to the editor.

**Toggle Freecam.** Press `F7` while the editor owns input (`F9` off) to fly around a scene freely.

**Fly and look.** Move with `WASD`. Hold `Space` to rise or `Shift` to lower. Hold the right mouse button inside **Viewport** to look around.

**Teleport and freeze.** Press `Q` to teleport your character to where the camera points. Press `F5` to freeze or resume the scene.

## The Scripts Sidebar

The top row of **Scripts** switches between five tools.

**Game.** Shows only containers currently loaded in memory and updates live as you move between areas.

**Library.** Lists every stored container on disk grouped by category so you can inspect or edit any scene without visiting it first.

**Replays.** Runs and inspects saved automated test sequences.

**Bundles.** Creates and manages standalone mod assets such as custom quests or startup scripts.

**Console.** Runs Ruby commands live when you type an expression and press `Enter`.

![Scripts sidebar on the Library tab](images/01_scripts_sidebar.png)

**Search and filter.** Type into the search bar at the top of **Library** to locate any container or script by name. Click the funnel button to filter the tree (for example to show only modified or active entries).

**Read the status dots.** Small colored dots on the right of each row show live state at a glance.

**Green dot.** Active with no conditions of its own.

**Light blue dot.** Active because its group conditions currently match (direct action lists inherit their parent group's dot color).

**Amber dot.** Loaded in memory, but waiting on an unmet condition.

**Hollow ring.** Inactive right now with no conditions of its own (either an outer group is off or it was disabled manually).

> **Tip:** See [Ruby Console and Debugging](05_ruby_console_and_debugging.md) for live diagnostics and state toggling.

## Creating New Content

**Open the creation menu.** On the **Library** tab, click `+` at the right end of the search bar.

![Creation menu opened from the plus button](images/01_create_menu.png)

**Create standalone bundles.** Use the upper section to jump into **Bundles** for standalone mod definitions (for example **New Map / Room...** opens the **Map / Grid** editor and **New Mod Script...** opens the **Script** editor).

**Add to a container.** Use the lower section to add new groups or lists and Ruby scripts inside whichever container you currently have selected.

> **Tip:** You can also right click any container or group in the tree to add child entries or delete custom ones you created.

## Drafts and Saving

**Watch the draft indicator.** Every change to a list or Ruby script starts as an unsaved draft in memory. Unsaved tabs show a dot, and the gold **Save** button displays your unsaved count.

**Save everything.** Click **Save** in **Steps** to write all unsaved drafts across the workspace into the selected mod folder and hot reload active containers live.

**Discard drafts.** If an experiment goes wrong, open the `...` menu beside **Save** and pick **Discard** to drop unsaved changes cleanly.

> **Note:** Actions labeled `Archive only` either belong to a container that is not loaded in memory yet (called mounted) or are newly added unsaved actions waiting for you to click **Save**. Once mounted and saved, those labels switch to live statuses like `CREATED` or `DONE`.

Continue to [Creating a Custom Quest](02_creating_a_custom_quest.md) to build your first playable quest.

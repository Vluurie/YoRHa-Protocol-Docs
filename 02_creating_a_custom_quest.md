# 2. Creating a Custom Quest

Before starting, load a save and stand inside Resistance Camp as 2B. New entities spawn right in front of your character, so standing in Resistance Camp lets you place everything visually on the spot.

This walkthrough builds a complete custom quest from start to finish. You talk to a friendly Amusement Park machine to accept the job. After defeating a hostile patrol wave that spawns for the active stage, you report back to collect your reward and complete the quest.

## Creating the Quest Bundle

![Step-by-step animation creating and mounting the camp_patrol Camp Patrol quest bundle](images/02_create_quest_bundle.gif)

**Start a new quest.** Open **Bundles** on the left. Keep the dropdown on **Quest** and click `+` to start a new entry.

**Create your mod folder.** Open **Mod folder** and choose `+ New mod`. Type `my_quest` and confirm.

> **Note:** NAMS creates `<NieRAutomata folder>\nams\mods\my_quest\` automatically so base archives stay untouched.

**Enter the identifier.** Under **Identifier**, type `camp_patrol`. Right below the field, the editor shows `quest/my_quest__camp_patrol.dat` so you can see the exact collision-free quest name NAMS generates from your mod folder and slug.

> **Tip:** You never need to guess a free hex number anymore. Because NAMS prefixes your slug with your mod folder (`my_quest__camp_patrol`), two different mods can both name a quest `camp_patrol` without clashing. Legacy hex IDs like `0x9a0` remain supported if you maintain an older mod.

**Set name and protagonists.** Enter `Camp Patrol` under **Name**. Click the protagonist chips to toggle whichever characters should be able to play it.

**Add a Quest Log summary.** Expand **DESCRIPTION** if it is collapsed and enter a short objective line for the Quest Log.

**Save the bundle.** Click **Save bundle**. NAMS writes `quest/my_quest__camp_patrol.dat` and registers four quest stage flags automatically.

> **Note:** By convention, `my_quest__camp_patrol/REQ` means available to accept and `my_quest__camp_patrol/RUN_1` runs the combat objective. `my_quest__camp_patrol/CLR` handles turn-in and `my_quest__camp_patrol/DONE` finishes the quest. Setting any stage clears the previous one automatically and triggers the quest banner.

**Mount when ready.** Click **Mount quest** beside **Save bundle** whenever you want to load the quest live.

> **Tip:** Unmounted actions display `Archive only` in **Steps**, though **Viewport** still shows live 3D previews as soon as you place an entity.

## Organizing a Quest with Stage Groups

Splitting a quest across dedicated groups keeps spawning and cleanup automatic as the player moves between stages.

![Step-by-step animation creating persistent and stage groups with Scene state tokens](images/02_create_stage_groups.gif)

**Locate your quest in Library.** Switch **Scripts** to **Library** and type `camp_patrol` in the search bar. Expand `my_quest__camp_patrol · Camp Patrol` under **Quests** to reveal the root `my_quest__camp_patrol` group.

> **Note:** Group edits save directly into your active mod folder (`my_quest`) as you make them.

**Create the two persistent groups.** Right click the root `my_quest__camp_patrol` group and pick **New group**. Name the first group `installation` (for the quest giver). Repeat on the root group to create a second group named `script` (for the Ruby script).

**Configure `installation` to clean up on completion.** Select `installation` in the tree so its settings open in **Properties**. Switch the dropdown under **Name** from **On while present** to **Off while present**.

**Add the `DONE` token.** Click **`+ Add token`** to open the token dialog. Pick **Scene state** as the condition type and enter `my_quest__camp_patrol/DONE` before clicking **Confirm**.

**Repeat on `script`.** Select `script` in the tree. Switch it to **Off while present** and add the exact same **Scene state** token `my_quest__camp_patrol/DONE`.

> **Tip:** Saved Scene state tokens display with the `@SceneState` prefix. Because **Off while present** keeps a group running as long as its state is not active, both groups stay alive throughout the quest and clean up automatically once `my_quest__camp_patrol/DONE` is set.

**Create the three stage groups.** Right click the root `my_quest__camp_patrol` group to add three child groups named `my_quest__camp_patrol/REQ` (for accepting) and `my_quest__camp_patrol/RUN_1` (for combat) plus `my_quest__camp_patrol/CLR` (for turn-in).

> **Note:** `my_quest__camp_patrol/DONE` does not need a group of its own because activating it turns off the earlier stages and persistent groups automatically.

**Attach each stage token.** Leave each stage group on **On while present**. Click **`+ Add token`** on each one to attach its matching **Scene state** token (for example `my_quest__camp_patrol/RUN_1` on `my_quest__camp_patrol/RUN_1`).

> **Tip:** Group names are labels for readability; the `@SceneState` token is what switches each group on or off. Once a quest is mounted, a small power icon beside each `@SceneState` row lets you toggle that state directly while testing.

**Add a nested `installation` group under `RUN_1`.** Right click `my_quest__camp_patrol/RUN_1` in the tree and create one child group named `installation`. Leave it with no condition tokens of its own so it automatically follows its parent stage.

![Multi-group quest tree for my_quest__camp_patrol with my_quest__camp_patrol/RUN_1 selected in Properties](images/02_quest_tree.png)

## Spawning the Quest Giver

![Step-by-step animation inserting Entity layout action and configuring scout_npc](images/02_spawn_quest_giver.gif)

**Create the list.** Right click the top-level `installation` group and pick **New list**. Name it `quest_giver`.

**Insert the action.** Click **`+ Insert action`** inside **Steps**. Filter for `Entity layout` and pick **Entity layout action** named `quest_giver_npc`.

> **Tip:** The action immediately spawns a live 3D preview right in front of 2B. If difficulty tabs appear, stay on **Normal**.

**Pick the friendly machine.** Switch **`layouts`** to `em0053`. Tick **Passive NPC (non-hostile)** so the machine stays friendly and talkable.

> **Note:** Ticking **Passive NPC (non-hostile)** sets the entity's `setFlag` bitmask to `0x80000`. Flag fields always display and accept hexadecimal values under **PARAMETERS**.

**Name the alias.** Expand **`PARAMETERS`** below `scale` and enter `scout_npc` under **`alias`**.

**Place the NPC.** Click **`3D`** on the position row if needed and drag the colored arrows in **Viewport** to place the machine cleanly in front of 2B.

> **Tip:** The three gizmo icons in the top left corner of **Viewport** switch between moving or rotating and scaling. Open `...` beside `3D` and click **Snap to player** anytime to pull the entity back beside 2B.

**Save the list.** Confirm the mod folder selector in **Steps** says `my_quest` and click **Save**.

**Copy the NPC reference.** Before leaving `quest_giver`, click `...` on the top right of the `SCOUT_NPC (EM0053)` card and pick **Copy reference**. You will bind it in the next section.

## Driving the Quest from One Ruby Script

**Create the script.** Right click the `script` group in **Library** and pick **New Ruby script**. Name it `camp_patrol_script`.

> **Note:** Creating a new Ruby script adds a list containing a **Script action** and opens its full-screen Ruby editor tab (`<> camp_patrol_script`).

**Open the Variables tab.** On the right side of the Ruby editor, click **`Variables`**.

![Variables tab inside the Ruby editor showing npc bound to scout_npc](images/02_script_variables.png)

**Bind your quest giver.** Click **`+ Bind variable`**. Because you copied `scout_npc`'s reference, the dialog pre-selects `scout_npc` as the target automatically. Type `npc` as the variable name and confirm.

> **Tip:** If you copied something else in the meantime, open the target dropdown to pick `scout_npc` or copy its reference from `quest_giver` again.

**Use inline code completion.** Click back into the Ruby code pane on the left. Typing a dot after `Nams.` (for NAMS helpers) or `this.` (the Script action itself) or `player().` (your active character) opens inline autocomplete with a scrollable pane explaining each method and its arguments.

![Inline Ruby autocomplete popup showing plain-English documentation and argument details](images/02_ruby_autocomplete.png)

> **Note:** Scene scripts always keep their outer `ScriptProxy` wrapper and trailing `Fiber.new()` line so their methods run as background routines waiting for events. You only edit the methods inside `class << proxy`.

**Paste the quest controller.** Replace the script body with this complete quest controller:

```ruby
proxy = ScriptProxy.new()
class << proxy
  def npc_ON_TALK_ev0()
    Nams.show_log("Machine Scout: Stray machines spotted near the camp gate. Clear them out!", 300.0)
    set_scene_state("my_quest__camp_patrol/RUN_1")
  end

  def this_btlEnd_a0()
    Nams.show_log("2B: Patrol machines neutralized. Returning to the Machine Scout.", 300.0)
  end

  def npc_ON_TALK_2_ev0()
    Nams.show_log("Machine Scout: Thank you! Take these supplies for your trouble.", 300.0)
    Nams.add_gold(1500)
    Nams.add_exp(250)
    Nams.add_item("item_rec_S", 2)
    set_scene_state("my_quest__camp_patrol/DONE")
  end

  def update()
    event_trigger("npc_ON_TALK/ev0", "npc", "ON_TALK", "my_quest__camp_patrol/REQ")
    event_trigger("this_btlEnd/a0", "this", "btlEnd")
    event_trigger("npc_ON_TALK_2/ev0", "npc", "ON_TALK", "my_quest__camp_patrol/CLR")
  end
end

Fiber.new() { proxy.update() }
```

**Save the script.** Click **Save** in the Ruby toolbar.

> **Note:** You do not need to click **Run** here. **Run** is only for testing quick snippets in **Console**.

**Understand `event_trigger`.** The first argument is a label whose `/` turns into `_` to find the method name (so `"npc_ON_TALK/ev0"` calls `npc_ON_TALK_ev0`). The second argument names who listens (`"npc"` for your bound NPC or `"this"` for the Script action). The third names the event (`"ON_TALK"` is the interact event on passive NPCs while `"btlEnd"` is a custom signal we will fire next). The optional fourth argument restricts the trigger to one scene state so talking to the same NPC accepts the quest in `REQ` and hands it in during `CLR`.

> **Tip:** In `Nams.show_log`, `300.0` is the display time in 60 FPS frames (about five seconds). Inside `npc_ON_TALK_2_ev0`, `"item_rec_S"` is the item ID for Small Recovery.

**Optional RPG dialogue boxes.** If you prefer full dialogue boxes instead of HUD log notifications, add a localized array between the final `end` of `class << proxy` and `Fiber.new() { proxy.update() }` (Japanese first and English second). Call `mess_ex(:M9D00_001)` inside any handler.

```ruby
M9D00_001 = [
  "キャンプ入口の近くに暴走機械がいます。片付けてもらえますか？",
  "Stray machines spotted near the camp gate. Can you clear them out?"
]
```

![Ruby script editor showing the localized English preview in the Messages pane](images/02_ruby_messages.png)

> **Tip:** You can also click `+` in the top right of the **Messages** pane to insert a new localized entry. The editor folds message arrays onto a collapsible **Messages** line while previewing the English text on the right.

**Return to the workspace.** Click the `≡ quest_giver` tab in the top bar (or close the Ruby tab) to jump back to the four-panel workspace.

## Adding Quest Map Markers

**Create the acceptance marker list.** Right click `my_quest__camp_patrol/REQ` in **Library** and pick **New list**. Name it `req_marker`.

**Insert the marker action.** Click **`+ Insert action`** and pick **Hap multi mark location action**. Name it `scout_req_marker` (action names are free labels for your own organization).

![Hap multi mark location action configured for my_quest__camp_patrol](images/02_quest_marker.png)

**Position the marker.** Open the `...` menu beside `3D` on the `position` row and click **Snap to player** (or turn on `3D` and drag the marker gizmo onto your quest giver).

**Link it to your quest.** Open the **`questId`** dropdown and select `my_quest__camp_patrol · Camp Patrol`. Leave **`radius`** at `0.00` for a pinpoint quest icon.

> **Tip:** If you want a different minimap icon style, expand **Raw fields** and set `markIdx` to `3` for an NPC marker or `4` for an objective zone.

**Save and repeat for turn-in.** Click **Save**. Repeat this exact list inside `my_quest__camp_patrol/CLR` (naming the list `clr_marker` and the action `scout_turnin_marker`) so the map marker automatically points back to your quest giver after combat.

## Building the Objective Stage

**Create the enemy wave list.** In **Library**, open the nested `installation` sub-group inside `my_quest__camp_patrol/RUN_1`. Right click it to create a list named `enemy_wave`.

**Insert an Enemy set action.** Click **`+ Insert action`** and pick **Enemy set action**. Name it `patrol_machines`.

> **Note:** Unlike a regular layout action, an **Enemy set action** tracks combat progress automatically. Its live state stays `BATTLE` while enemies are alive and switches to `DONE` with value `0` once every enemy is defeated.

![Enemy set action configured with two hostile em0053 patrol machines](images/02_quest_enemy_wave.png)

**Configure the first enemy.** Change the default entity card's **`layouts`** dropdown to `em0053`. Leave **Passive NPC (non-hostile)** unchecked so it fights (optionally expand **`PARAMETERS`** to set **`alias`** to `patrol_1`).

**Add a second enemy.** Click **`+ Add entity`** once to add a second card right in front of 2B. Switch that second card's **`layouts`** dropdown from `em0000` to `em0053` as well (with optional **`alias`** `patrol_2`).

**Position and save.** Click **`3D`** on each card to drag both enemies a few meters away from your quest giver. Click **Save**.

**Add the search zone marker.** In that same nested `installation` sub-group, create a list named `run1_marker` with a **Hap multi mark location action** positioned over the patrol spot. Pick `my_quest__camp_patrol · Camp Patrol` under **`questId`** and set **`radius`** to `20.00` (20 meters) to draw a search circle on the minimap. Click **Save**.

**Create the completion wiring list.** Right click `my_quest__camp_patrol/RUN_1` directly and create a list named `progress`.

**Insert the wait condition.** In **Steps**, insert a **Multi condition block** named `wait_wave_cleared` as Step 1.

**Insert the stage advance commands.** Insert a **Send commands** action named `advance_to_clr` as Step 2.

> **Note:** A condition block pauses every later step in the list until its condition passes, so `advance_to_clr` waits automatically until every enemy in `patrol_machines` is defeated.

![Progress list wiring Multi condition block to Send commands inside my_quest__camp_patrol/RUN_1](images/02_quest_progress_wiring.png)

**Configure Step 1 (`wait_wave_cleared`).** Select `wait_wave_cleared` and click **`+ Add condition`** in **Properties**. Pick `patrol_machines` under **Target** and type `DONE` under **State**. Pick **HAP state** under **Type** and keep **Comparison** on `=` with **Expected value** set to `0`.

**Configure Step 2 (`advance_to_clr`).** Select `advance_to_clr` in **Steps** and click **`+ Add command`** twice in **Properties** to add two `THEN` command cards.

![Send commands action wiring Action.signal and SceneStateSystem.set](images/02_quest_send_commands.png)

**Wire the first `THEN` card.** Pick `camp_patrol_script` under **Target** and `Action.signal` under **Method**. Type `btlEnd` (no quotes) under **Argument (Name)** to trigger `this_btlEnd_a0`.

**Wire the second `THEN` card.** Pick `@SceneState` under **Target** and `SceneStateSystem.set` under **Method**. Type `my_quest__camp_patrol/CLR` under **Argument (Name)** to switch the quest stage to turn-in.

**Save.** Click **Save** in **Steps**.

## Playing Through and Resetting Live

![Step-by-step animation mounting Camp Patrol and progressing from my_quest__camp_patrol/REQ through RUN_1 to DONE](images/02_playtest_quest.gif)

**Mount the quest.** Click **Save** if any unsaved counter remains. Open **Bundles** on `Camp Patrol` and click **Mount quest** (or **Reload quest** if already mounted).

**Start the quest.** Switch **Scripts** to **Console** and run `set_scene_state("my_quest__camp_patrol/REQ")`.

> **Tip:** See [Ruby Console and Debugging](05_ruby_console_and_debugging.md) for more live console helpers.

**Play the full loop.** Press `F1` to close the overlay (or `F9` to pass controls straight to 2B). Talk to `scout_npc` to accept the job and spawn the two hostile patrol machines.

**Complete and turn in.** Defeat both patrol machines to transition automatically into `my_quest__camp_patrol/CLR`. Talk to `scout_npc` once more to collect 1500 G along with 250 EXP plus two Small Recovery items and finish in `my_quest__camp_patrol/DONE`.

**Replay after edits.** Open `Camp Patrol` in **Bundles** and click **Reload quest** to reset every `my_quest__camp_patrol/` stage. Then run `set_scene_state("my_quest__camp_patrol/REQ")` in **Console** again.

## Auto-Mounting on Startup

To mount your quest automatically each session and initialize `REQ` on fresh saves, create a startup **Script** bundle.

![Startup Script bundle mounting my_quest__camp_patrol and setting initial REQ stage](images/02_bundles_script.png)

**Create the script bundle.** Open **Bundles** and switch the bundle dropdown to **Script**. Click `+` to start a new entry.

**Name it and activate it.** Set **Mod folder** to `my_quest` and **Identifier** to `mount_camp_patrol`. Tick **Active** and click **Save bundle**.

> **Note:** Unlike a scene **Script action**, a startup **Script** bundle runs once automatically when your session loads outside any quest container, so it does not use a `ScriptProxy` or `Fiber` wrapper. Any other mods installed in `nams\mods\` also appear in this list with your selected entry highlighted in gold.

**Open the full Ruby editor.** Click **`Open Ruby source`** to open `mount_camp_patrol` in the code editor (the small box on the bundle card only shows a short preview).

**Paste the startup code and save.** Replace the file contents with this snippet and click **Save**:

```ruby
quest_mount("my_quest__camp_patrol") unless quest_exists?("my_quest__camp_patrol")
if !scene_state?("my_quest__camp_patrol/REQ") && !scene_state?("my_quest__camp_patrol/RUN_1") && !scene_state?("my_quest__camp_patrol/CLR") && !scene_state?("my_quest__camp_patrol/DONE")
  set_scene_state("my_quest__camp_patrol/REQ")
end
```

> **Tip:** Checking `quest_exists?` avoids mounting the same quest twice. Checking all four stages ensures `REQ` is only set on fresh saves so an in-progress or completed quest is never reset.

## Optional Phase and Map Bundles

Larger mods that introduce custom story phases or custom teleport spawns can also use the **Phase** and **Map / Grid** editors inside **Bundles**.

![Phase bundle configured with custom subphases](images/02_bundles_phase.png)

**Phase bundles.** Register a custom phase identifier like `p9d0` along with named subphases so they appear automatically in phase dropdowns across the editor.

![Map and Grid bundle configured for Resistance Camp](images/02_bundles_map.png)

**Map / Grid bundles.** Pair a target phase with specific map grid tiles and a spawn coordinate. Click the pin icon beside `Z` to copy your character's current coordinates.

> **Tip:** Inspect any loaded room group's `Grid` token in **Properties** while standing in an area to see which grid IDs report `Active` around you.

## Deleting Custom Content

**Delete a bundle.** Select it in **Bundles** and pick **Delete** from the `...` menu beside **Save bundle**.

**Delete a group or list.** Right click any custom group or list inside a container in **Library** and choose **Delete**.

Continue to [Drawing Bezier and Route Curves](03_bezier_and_route_curves.md) to sketch movement paths from above the map.

# 5. Ruby Console and Debugging

When a quest fails to trigger or a script behaves unexpectedly, the Script Editor lets you inspect what is happening live without restarting.

## Checking Live State in Game View

**Open Game view.** Switch the left **Scripts** panel to **Game** to inspect every container currently loaded in memory.

![Live Game tab showing loaded groups with colored status dots](images/05_live_game_tab.png)

**Read the tree dots.** The colored dots on the right update automatically in real time.

**Green dot.** Loaded and active with no conditions of its own.

**Light blue dot.** Active because its group conditions currently match (direct action lists inherit their parent group's dot color).

**Amber dot (dimmed text).** Loaded, but held off by unmet group conditions.

**Hollow ring (dimmed text).** Inactive with no conditions of its own (either an outer group is turned off or it was disabled manually).

> **Note:** In **Library**, a dimmed row with no dot means that container is not loaded in memory right now.

**Read action step labels.** Opening a live list shows real-time status labels along the right edge of **Steps**.

**`CREATED`.** Initialized and waiting to run.

**`RUN`.** Executing right now.

**`DONE`.** Finished running.

**`Inactive`.** Its parent group is currently turned off.

**`Archive only`.** Either its container is not mounted in memory yet or the action is a newly added draft waiting for **Save**.

> **Tip:** Right click any live action or group (or open `...` in the top right of **Properties**) to toggle or reset it while testing.

## Checking Group Conditions

**Inspect a group's rules.** When an entire group refuses to run, select it in the tree to view its rules in **Properties**.

![Group condition inspector in Properties](images/05_group_conditions.png)

**Check the activation mode.** The dropdown beneath **Name** picks how the group reacts when its conditions match (such as **On while present** or **Off while present**).

**Check each token.** Below the dropdown sit the condition tokens. Click `+ Add token` whenever you want to require a specific location or story flag.

> **Note:** Tokens from different categories must all match together. Multiple tokens in the same category act as alternatives (matching any listed grid satisfies the grid rule).

**Verify live token status.** Live-tracked tokens immediately display green `Active` or dimmed `Inactive`.

> **Tip:** Live mounted `@SceneState` rows also show a small power icon on the right so you can toggle that scene state directly while debugging. If a token's status label stays blank, that container is not mounted yet or that scene state name has not been registered.

## Testing Commands in the Console

**Open Console.** Switch to **Console** in the left panel to run Ruby expressions straight against the live session.

> **Note:** The **Console** tab inside the Ruby script editor shares the exact same session and history.

![Interactive Ruby Console showing :nams help and live expressions](images/05_ruby_console.png)

**Run an expression.** Type Ruby code into the bottom bar and press `Enter`. Click the trash icon on the right (or type `:clear`) to clear the log.

> **Tip:** Clicking **Run** in the Ruby script editor toolbar sends your highlighted selection straight to **Console** (or runs the entire script buffer if nothing is selected).

**Discover helpers.** Type `:nams` to see quick helpers or `:help` for console commands.

**Inspect phase and position.** Run `Nams.phase` to print the current phase ID in hexadecimal (such as `0x200` for `p200`, while remaining an integer in Ruby). Run `Nams.player_pos` to print your current coordinates.

**Test quest stages live.** Run `scene_state?("my_quest__camp_patrol/REQ")` to check whether your Chapter 2 quest is ready to accept. Run `set_scene_state("my_quest__camp_patrol/RUN_1")` or `reset_scene_state("my_quest__camp_patrol/RUN_1")` to switch stages live.

**Mount or unmount quests directly.** Run `quest_mount("my_quest__camp_patrol")` or `quest_unmount("my_quest__camp_patrol")` straight from **Console**.

## Finding Ruby Errors

**Console and syntax errors.** Console errors print immediately in red inside the console log. Syntax mistakes in the Ruby editor highlight inline right below the problem line.

**Runtime errors.** Runtime errors from mounted scripts are written to `<NieRAutomata folder>\nams\logs\nams.log`. Fatal action-script errors also pop up an in-world Script Error dialog showing the failing call.

## Pausing with Breakpoints

**Drop a breakpoint.** Click in the left margin beside any line number in a Ruby script to place a red breakpoint dot. Click it again to remove it.

![Ruby script editor with a red breakpoint dot set on line 4](images/05_ruby_breakpoint.png)

**Inspect while paused.** When execution hits that line, the scene pauses automatically while the overlay stays responsive. The editor jumps straight to your script with the paused line highlighted.

**Resume execution.** Check live values in **Console** if needed, then click **Continue** on the right side of the top document tab bar (the same top bar holding `< SCRIPT EDITOR` and your open tabs).

> **Note:** Breakpoints pause and resume cleanly without step-by-step buttons. Placing a breakpoint on a blank line or comment displays a yellow notice at the bottom of the editor.

## Running Automated Replays

**Open Replays.** Switch **Scripts** to **Replays** to view saved progression test suites that automatically jump across chapters to verify scripted events after your changes.

![Replays tab listing automated test scenarios](images/05_replays_tab.png)

**Save before running.** Because replays take control and warp across areas, click **Save** on any open drafts first.

**Run one or a batch.** Click the play icon beside one replay to run it immediately. Check multiple entries to turn **Run all** into **Run selected** with your checked count (the `...` menu beside **Run all** selects or clears everything).

**Monitor or cancel.** Colored dots on the left and a progress bar inside an open replay track each step live. While a replay runs, the start button turns into a red **Stop** button so you can cancel immediately at any time.

Return to the [Documentation Index](README.md).

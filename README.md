# YoRHa Protocol Script Editor

The YoRHa Protocol Script Editor runs inside NAMS (the NieR:Automata mod loader). Use it to inspect how NieR:Automata scenes work and build your own content while playing.

## How Scenes Work

**Containers.** NieR:Automata drives quests and world events through a scripting system called HAP. Every area or quest lives inside a container archive.

**Groups.** Inside each container sit groups that turn their contents on or off based on conditions like your current location or story progress.

**Action lists.** Each group holds action lists. Each action list holds individual actions that run in the world.

**Blocking actions.** Actions inside one list start together at the same time unless a blocking action (such as a condition block) pauses later steps until its check passes.

**Scene states.** Global progress is tracked through named on/off flags called scene states (shown under the `@SceneState` category). Turning a scene state on or off lets you switch quest stages cleanly while keeping unrelated groups out of the way.

## Safe Editing

**Drafts.** Action list and script edits stay in memory as a draft until you click **Save**. Standalone mod asset forms (called bundles) use **Save bundle**. Group edits save directly to your mod folder as you make them.

> **Note:** Everything writes inside `<NieRAutomata folder>\nams\mods\<your_mod>\` so base archives stay untouched. You can discard unsaved list or script drafts at any time.

## Guides

**1. Overview.** Start with the [Workspace Overview](01_workspace_overview.md) to open the editor and learn your way around the panels.

**2. Custom Quests.** Follow [Creating a Custom Quest](02_creating_a_custom_quest.md) to build a complete multi-stage quest in Resistance Camp from acceptance through combat and reward turn-in.

**3. Movement Paths.** Read [Drawing Bezier and Route Curves](03_bezier_and_route_curves.md) to sketch movement paths from an overhead map view and make characters follow them.

**4. Patching and Exporting.** See [Patching and Exporting Archives](04_patching_and_exporting.md) when you want to edit an existing scene or package a standalone `.dat` file.

**5. Console and Debugging.** Turn to [Ruby Console and Debugging](05_ruby_console_and_debugging.md) when something does not trigger as expected or you want to test Ruby commands live.

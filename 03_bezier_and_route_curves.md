# 3. Drawing Bezier and Route Curves

You can draw movement paths directly over the map from an overhead view instead of typing 3D coordinates by hand.

## Bezier Curves vs. Routes

**Bezier curve action.** Creates a smooth curved spline with automatic corner rounding and optional closed loops.

**Route action.** Creates straight segments connecting one waypoint directly to the next.

> **Note:** Both actions open in the exact same top-down map drawer.

## Opening Top-Down Map View

**Insert a curve action.** Inside any action list, click `+ Insert action` and insert a **Bezier curve action** (or **Route action**).

**Name it.** Give it a clear **Name** if you plan to reference it from Ruby.

**Open the map drawer.** Click the gold **Draw on map** button in **Properties**.

![Bezier curve action in Properties with Draw on map highlighted](images/03_curve_draw_button.png)

The viewport camera swings straight overhead looking down over your area and displays a compact drawing bar in the top left corner.

## Placing Waypoints

**Click points on the map.** In **Click points** mode, left click on the map to place waypoints in order. The green dot marks the start while the orange dot marks the end. Arrowheads along the ribbon show travel direction.

![Top-Down Map View showing a ground-level curve in Resistance Camp alongside live node coordinates](images/03_curve_topdown_click.png)

**Adjust or remove nodes.** Drag any node to move it, or right click a node to remove it.

**Pan and zoom.** Hold the right mouse button and drag anywhere to pan the overhead camera. Scroll the mouse wheel to zoom in or out.

**Choose height mode.** Use the height toggle beside **Draw line** to switch between **Ground** and **Flat Y**.

> **Tip:** **Ground** drops each point slightly above whatever surface lies under your cursor, which works best in open terrain but can snap onto rooftops inside walled areas. **Flat Y** keeps every point on one clean floor level (starting at your character's current height for a new curve), making courtyard paths simple to lay out.

**Fine-tune handles.** Node coordinates update live in **Properties** as you draw. The small blue squares beside a Bezier curve preview its smooth tangent handles, which recalculate automatically when you drag a node or click **Smooth**.

> **Tip:** Expand **HANDLES** inside any node card to adjust a handle manually, or click `3D` on a node to tweak its height with the 3D gizmo.

## Closing a Loop

**Connect start and end.** Click **Closed** on the overhead toolbar to join the final waypoint smoothly back into the starting point for continuous patrol circuits.

![Closed patrol loop drawn at ground level in Resistance Camp](images/03_curve_closed_loop.png)

## Drawing Freehand

**Switch to freehand mode.** Click **Draw line** on the toolbar when you want to sketch an organic path in one motion.

![Freehand S-curve drawn in Draw line mode across Resistance Camp](images/03_curve_freehand.png)

**Trace the path.** Hold the left mouse button and trace across the map. Releasing the button replaces the current path with a clean simplified curve.

> **Tip:** Click the undo icon on the toolbar whenever you want to revert the stroke.

## Checking the Curve in 3D

**Exit overhead view.** Click **Done** or press `Escape` to return to your normal camera.

![Glowing 3D Bezier ribbon floating at waist height in Resistance Camp after exiting top-down view](images/03_curve_3d_preview.png)

**Inspect and save.** As long as the curve action stays selected, the glowing 3D ribbon remains visible right in front of you so you can check clearance at eye level. Click **Draw on map** again to adjust it, then click **Save** in **Steps**.

## Making an NPC or Camera Follow the Path

A **Bezier curve action** or **Route action** stores the path itself. Both work the exact same way from Ruby.

**Keep your path tab open.** Leave the list tab holding your curve open so it appears automatically in the searchable **Target** dropdown while binding.

**Copy the NPC reference.** Open the list that spawns your NPC. Click `...` on that NPC's entity card and pick **Copy reference** (the same way you copied `scout_npc` in Chapter 2).

**Open your Ruby script.** Open a Ruby script and click the **`Variables`** tab (or select the **Script action** in **Properties**).

> **Tip:** If you are continuing straight from Chapter 2, create a separate Ruby script or add the `move(...)` call inside `camp_patrol_script`'s `update()` instead of replacing your quest handlers.

**Bind the NPC.** Click **`+ Bind variable`** and name the variable `patrol_npc`. Confirm the pre-selected copied entity card.

**Bind the curve.** Click **`+ Bind variable`** a second time. Name it `patrol_curve` and pick your **Bezier curve action** (or **Route action**) straight from the **Target** dropdown.

**Call `move` inside `update()`.** Bound variables work like helper methods in Ruby, so call them with parentheses:

```ruby
proxy = ScriptProxy.new()
class << proxy
  def update()
    move(patrol_curve(), patrol_npc())
  end
end

Fiber.new() { proxy.update() }
```

> **Tip:** Calling `move` starts the NPC walking immediately while the rest of your script keeps running. Add `[:run]` as a third argument (`move(patrol_curve(), patrol_npc(), [:run])`) to make the NPC run. A closed loop patrols continuously while an open path stops at the end and sends `"ON_ROUTE_END"` to that NPC so you can react with `event_trigger`. Check a path's waypoint count with `patrol_curve().count_node`.

**No-code alternative (`Route move`).** If you prefer movement without Ruby code, insert a **Route move** action instead. Draw its route with **Draw on map** and pick your target entity before adjusting `speed` right in **Properties**.

> **Note:** `Route move`'s `speed` is measured in meters per 60 FPS frame (default `1.0`). Use small decimals like `0.05` for a gentle walk.

**Guided camera rails (`Path camera area`).** Insert a **Path camera area** action to guide the camera along a path as the player walks through a region.

**Size the activation zone.** Turn on `3D` on its `area` field to position and size the trigger volume.

**Draw optional rails.** Draw `playerPath` with **Draw on map** if you want to lock the player onto a side-view rail (leave empty for free 3D movement). Draw `route` only if you want the camera itself to glide along a separate rail (leave empty for a fixed viewing angle).

**Frame the camera.** Fill the three `X` `Y` `Z` boxes under `offset` (for example `0` with `4` and `-20` for four meters above and twenty meters to the side). Whenever the player enters that region, the camera switches automatically onto your setup and hands control back upon leaving.

Continue to [Patching and Exporting Archives](04_patching_and_exporting.md) to edit existing scenes and package `.dat` files.

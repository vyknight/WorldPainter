# WorldPainter roadmap

WorldPainter is a map-focused editor for Hearts of Iron IV. A mapmaker starts with a blank ocean, draws a world, and develops it into a playable map. The stages below describe development order. Mapmakers can revisit earlier decisions as they work.

## 1. Preview the default world in 3D

Build a standalone browser viewer that opens a local copy of the default HOI4 map layers on this laptop without a game installation. Start with elevation and water, then align terrain colors, rivers, and a toggleable province-boundary overlay. Support pan, orbit, and zoom. Have the viewer read map layers through one interface so later tools can supply edited layers directly.

**First milestone.** Load the default world, inspect a recognizable coastline, mountain range, and river mouth, and compare each with its source layers at the same coordinates. Record load time and frame time while orbiting on this laptop as a baseline for later stages.

## 2. Draw a world

Start on a blank ocean with land and water brushes, adjustable brush size, zoom, pan, undo, save, and reopen. Offer a vanilla-size canvas (5,632 × 2,048), a smaller practice canvas, and custom dimensions.

**First painting milestone.** A new user can draw two islands, join them with an isthmus, cut a channel, undo the cut, and reopen the saved world exactly as drawn without instructions.

## 3. Shape geography and movement

Sculpt elevation, draw rivers and lakes, and paint land and naval terrain. Paint accessibility independently across land and water. Use the same brush to reopen passes and channels.

Feed geography edits into the existing viewer. Switch from 2D painting to an angled view of the same location, orbit and zoom, and toggle accessibility shading. Give brush input priority and refresh affected terrain after a stroke. Benchmark painting on a full-size map with the preview enabled and disabled.

**Milestone.** Draw a mountain range with one pass and a frozen sea with one channel. Inspect the pass from an angle, then toggle accessibility to confirm that the painted opening aligns with the visible gap. Undo a stroke and verify both views agree.

## 4. Generate and edit provinces

Brush over land or sea, choose a target province size, and preview the boundaries. Accept, regenerate, or reroll the selection. Support manual splits, merges, and border locks. Province generation must respect painted accessibility boundaries.

**Milestone.** Generate small coastal provinces and larger inland provinces. Reroll the coast while preserving inland borders, the mountain pass, and the shipping channel.

## 5. Organize regions and export a playable map

Paint states and strategic regions, define straits and crossings, configure regional weather, and validate coverage and connectivity. Export a minimal test mod. The proposed implementation for inaccessible water blocks sea connections crossing the painted outline. Verify this behavior in-game.

**First playable milestone.** Load a custom world in HOI4. Check that a land unit can traverse the pass and that fleets and convoys can use the shipping channel while respecting the surrounding barrier.

## 6. Name and populate the world

Generate names and values, edit individual places, and paint values across selections. Place cities and victory points. Show which properties belong to provinces, states, or editor-only annotations.

**Milestone.** Give a coastal state a named port city, an inland objective, manpower, and resources. Splitting a province preserves the city's location and the state totals.

## 7. Build starting infrastructure

Place ports, supply hubs, and airfields. Draw railways through adjoining provinces and edit their levels. Add state infrastructure, industry, radar, anti-air, and forts.

**Milestone.** Connect a port to an inland hub by rail and place an airfield. Redraw a province under the railway. Preserve the route where possible and preview any segment needing repair.

## 8. Optionally add countries

Assign states to countries, choose capitals, and configure starting ownership and cores. Decide whether to build this stage after the map and infrastructure workflows are usable.

**Milestone.** Create two countries on the finished map and load the scenario.

## Editing decisions across stages

- Use the preview to check each stage as it lands. Inspect new coastlines after painting, update province borders after a reroll, and expose states, cities, and infrastructure as overlays. At the first playable milestone, compare the exported world with the preview on a machine running HOI4.

- Save coastlines, terrain, accessibility paint, and placed features independently of generated province IDs. Save accepted boundaries, including manual edits, alongside the generation settings and generator version.
- Use a common default world seed and a roll number per generation operation, starting at zero. Regenerating with identical inputs reproduces the layout. Rerolling previews another layout within the selection and lets the author return to a previous roll. Tie random choices to map coordinates so brush traversal order does not change the result.
- Protect locked borders and accepted neighbors by default. Keep placed features anchored to the map when boundaries move. Preview affected features and flag ambiguous repairs, such as a stranded port or broken rail segment. One undo restores the edit and its consequences together. Allow saving unfinished drafts.

## Far-future idea — generate a world from an image

Let a mapmaker upload an image and automatically generate an editable map from it. Keep the result available to the same geography and province tools as a hand-drawn world. Input formats and which features to infer are open design questions.

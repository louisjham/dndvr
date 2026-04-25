# Problem Summary
The Mixed Reality TTRPG engine fails to properly initialize the campaign when "Start The Keep on the Borderlands" is selected. This results in data resolution errors in `handleStartCampaign`, causing a silent failure (or hang) in the AI state machine. Additionally, there is a need for visual or on-screen console logging to improve remote debugging capabilities in the XR environment, as standard browser consoles are inaccessible while in a headset.

# Findings
1. **Missing `locations.json` File:** The new multi-file architecture in `index.html` attempts to load `./locations.json` via `fetchJSON` (line 300). However, this file is missing from the workspace. As a result, `locData` evaluates to `{}`, and `this.moduleData.module.locations` becomes an empty object.
2. **Silent Failure in Game Loop:** Because `locations` is empty, `startArea` becomes `undefined` when `handleStartCampaign` tries to load `['area_01']`. Consequently, `buildCurrentRoomContext()` fails to resolve the room data and sends `[CURRENT ROOM: area_01 — area data not found]` to the AI. This breaks the AI state machine and causes the apparent hang.
3. **Misnamed `npc.json` File:** `index.html` attempts to fetch `./npcs.json`, but the actual file in the workspace is named `npc.json`. This causes another silent 404, preventing NPC data from resolving.
4. **Lack of In-App Error Visibility:** Because WebXR sessions hide the browser console, these silent 404 network errors and data resolution issues are completely invisible to the user. The project needs an on-screen console overlay to surface `console.log`/`console.error` events directly in the DOM.

# Proposed Plan
1. **Fix Data Files:**
   - Extract the `"locations"` object from `keep_on_the_borderlands_master.json` and create the missing `locations.json` file.
   - Rename `npc.json` to `npcs.json` (or update `index.html` to fetch `./npc.json`) so the NPC data resolves correctly.
2. **Implement Visual Console Logging:**
   - Add a custom visual logger script to `index.html`. This will create a fixed DOM overlay (with high `z-index`) that intercepts `console.log`, `console.warn`, and `console.error` and prints them to the screen. This immediately satisfies the requirement for "on-screen console output" for remote debugging.
3. **Add Defensive Data Checks:**
   - Add explicit validation in `onInit` or `handleStartCampaign`. If critical data like `locations` fails to load, the engine should display a visual error message on the screen or in the XR UI rather than attempting to query the AI with empty context.

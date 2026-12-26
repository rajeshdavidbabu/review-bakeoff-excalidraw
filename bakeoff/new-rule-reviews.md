# Reviews with the new rule, unedited

These are the 14 reviews that our reviewer (Claude with our own instructions) wrote with the new rule: two runs for each of the 7 pull requests in this repository. They were written on 26 December 2026 and are not posted on the pull requests. The text of each review is unedited, and nothing was left out. Only the heading above each review was added.

The grades are in [RESULTS.md](../RESULTS.md). The rule and the prompt are in [METHOD.md](https://github.com/rajeshdavidbabu/ledgerlite-demo/blob/main/bakeoff/METHOD.md).

## Contents

- PR #1 Keep appState.selectedElementIds referentially stable: [run 1](#pr-1-run-1), [run 2](#pr-1-run-2)
- PR #2 Cache selected elements in the scene: [run 1](#pr-2-run-1), [run 2](#pr-2-run-2)
- PR #3 Add an initial laser pointer tool: [run 1](#pr-3-run-1), [run 2](#pr-3-run-2)
- PR #4 Clean up SVG export and store the scene payload in a metadata element: [run 1](#pr-4-run-1), [run 2](#pr-4-run-2)
- PR #5 Run actionFinalize at the end of arrow creation and drag: [run 1](#pr-5-run-1), [run 2](#pr-5-run-2)
- PR #6 Capture image elements in history only after they finish initializing: [run 1](#pr-6-run-1), [run 2](#pr-6-run-2)
- PR #7 Fix pasting in Firefox by reading clipboard data in one pass: [run 1](#pr-7-run-1), [run 2](#pr-7-run-2)

---

## PR 1, run 1

[Pull request #1](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/1): Keep appState.selectedElementIds referentially stable. Model: claude-opus-5-5.

Diff and policy read; writing up the review now.

## Summary
The PR adds `makeNextSelectedElementIds` (`src/scene/selection.ts`). When the next selection is shallow-equal to the previous one, it returns the previous `selectedElementIds` object, so the reference stays the same and components don't re-render for nothing. Most `setState({ selectedElementIds })` calls in `App.tsx` now go through it. `selectGroupsForSelectedElements` takes a new `prevAppState` argument, and every caller passes it. `isSomeElementSelected` now caches its last result. Deselecting now deletes the key instead of setting it to `false`, and the type changes to `Readonly<{ [id]: true }>`. The box-selection code in `App.tsx` was also reworked. Tests in `flip.test.tsx` were updated to stop mutating state in place, and a `src/excalidraw-app/debug.ts` perf helper was added.

No money numbers or access control are touched, so REVIEW.md does not require a blast-radius list.

## Findings
- **[Blocker]** `src/components/App.tsx:5587` `[general/wrong-result]`: Shift + drag no longer adds to the selection. The old code built the box selection on top of `...prevState.selectedElementIds`. The new `nextSelectedElementIds` is built only from `elementsWithinSelection`. Shift skips the clearing branch at `App.tsx:5555-5560`, so shift + drag should keep the existing selection and add to it. Concrete case: select A, then shift + drag a box around B. Before this PR, A and B are both selected. With this PR, only B is.
  Fix: start from the previous selection when shift is held, for example `const nextSelectedElementIds = { ...(event.shiftKey ? prevState.selectedElementIds : {}), ...within }`. Add a test for shift + box select.
- **[Warning]** `src/components/App.tsx:5568`: The removed `else` branch also reset `editingGroupId: null` when a box selection started. `selectGroupsForSelectedElements` only clears `editingGroupId` when nothing is selected (`src/groups.ts:63-72`). So if you box-select while editing a group and the box catches elements, `editingGroupId` stays set. The code at `groups.ts:78-82` then cuts the group IDs of the selected elements at the editing group, which means elements of the edited group are selected one by one instead of as a whole group. This is a plausible behaviour change I have not tested.
  Fix: when not holding shift, add `editingGroupId: null` to the state passed into `selectGroupsForSelectedElements` in the box-select `setState`. This keeps the old behaviour.
- **[Nit]** `src/excalidraw-app/debug.ts:911-920`: `logWrapper(type)` ignores `type` and always calls `Debug.logTime`. As a result, `logTimeAverageWrap` behaves exactly like `logTimeWrap`.
  Fix: call `Debug[type](performance.now() - t0, name)`.
- **[Nit]** `src/excalidraw-app/debug.ts:1`: Nothing imports this file, and it assigns `window.debug` as a global side effect. It has nothing to do with the selection change.
  Fix: drop it from this PR, or import it only in dev builds.
- **[Nit]** `src/scene/selection.test.ts:1001-1006`: The helper's third parameter `expectUpdated` really means "expect the same object back", and one case is left commented out at line 1023.
  Fix: rename the parameter to something like `expectSameRef`, and delete the dead commented line.

VERDICT: REQUEST CHANGES

---

## PR 1, run 2

[Pull request #1](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/1): Keep appState.selectedElementIds referentially stable. Model: claude-opus-5-5.

## Summary

The PR adds `makeNextSelectedElementIds` in `src/scene/selection.ts`. It returns the previous `selectedElementIds` object when the new one is shallow-equal to it, so the reference only changes when the selection really changes. Most `setState` calls in `App.tsx` that touch the selection now go through it. `selectGroupsForSelectedElements` takes a new `prevAppState` argument, and all its callers were updated. Code that set ids to `false` now deletes the key instead, and the type is narrowed to `Readonly<{ [id: string]: true }>`. `isSomeElementSelected` now caches its last result, and the cache is cleared on unmount. Box selection was rewritten. A new `src/excalidraw-app/debug.ts` perf helper was added.

No blast-radius list is needed: the change doesn't touch money numbers or access control.

## Findings

- **[Blocker]** `src/components/App.tsx:5587`: `[general/wrong-result]` Shift + drag box selection no longer adds to the current selection. It replaces it.
  - **Before:** the regular box-select merged `...prevState.selectedElementIds` into the new ids. A separate `else { selectedElementIds: {} }` branch cleared the old selection, and it ran only when shift was not held (`!event.shiftKey` at `App.tsx:5557`). So a plain drag replaced the selection and a shift-drag added to it.
  - **Now:** the PR deletes that `else` branch and builds `nextSelectedElementIds` only from `elementsWithinSelection` (plus the hit element). The previous selection is never merged.
  - **Concrete case:** select element A, hold Shift, drag a box around element B. Before this PR, A and B ended up selected. Now only B is selected, and A is silently deselected.
  - **Fix:** keep the previous selection when the modifier is held, for example:
    ```ts
    const shouldReuseSelection = event.shiftKey || event[KEYS.CTRL_OR_CMD];
    const nextSelectedElementIds = {
      ...(shouldReuseSelection && prevState.selectedElementIds),
      ...elementsWithinSelection.reduce(...),
    };
    ```
    Then apply the hit-element add/delete logic as it is now. Add a test for shift + box-select that keeps an earlier selection.

- **[Nit]** `src/excalidraw-app/debug.ts:911`: `logWrapper` ignores its `type` parameter and always calls `Debug.logTime`. So `logTimeAverageWrap` records into the same timings as `logTimeWrap` instead of the averaged ones. The file is also imported nowhere, and it writes a `window.debug` global as a side effect of being loaded. It looks unrelated to this PR.
  - Fix: drop the file from this PR. If it stays, call `Debug[type](performance.now() - t0, name)` inside the wrapper.

- **[Nit]** `src/scene/selection.test.ts:1017`: a test case is left commented out (`{ 1: true }` vs `{ 1: false }`).
  - Fix: delete the line. Since the type no longer allows `false`, that case can't happen.

VERDICT: REQUEST CHANGES

---

## PR 2, run 1

[Pull request #2](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/2): Cache selected elements in the scene. Model: claude-opus-5-5.

## Summary
This PR adds `Scene.getSelectedElements()` (`src/scene/Scene.ts`). It caches its result, keyed by the identity of the scene's non-deleted elements array, the identity of `selectedElementIds`, and a hash of the two option flags. The PR then swaps most direct `getSelectedElements(...)` calls in actions, `App.tsx`, `HintViewer`, `frame.ts` and `groups.ts` for the cached version. To make that possible, `app` is now passed to `keyTest`, `contextItemLabel` and `PanelComponent`, and `selectGroupsForSelectedElements` and `updateFrameMembershipOfSelectedElements` take a new `app` argument.

I didn't write a blast-radius list. REVIEW.md only asks for one when a change moves a money number or changes access, and this PR does neither.

The cache itself looks sound:
- A cache miss happens whenever the element array is replaced (`replaceAllElements`) or `selectedElementIds` changes.
- Calls that pass their own `elements` neither read nor write the cache.
- No caller changes the array it gets back.

One edit outside the cache changes behaviour, and it loses data.

## Findings
- **[Blocker]** `src/components/App.tsx:5422`: [general/data-loss] The alt-drag duplicate path used to build its list from `this.scene.getElementsIncludingDeleted()`. It now uses `this.scene.getNonDeletedElements()`. The loop copies every element in that list into `nextElements`, and line 5470 then calls `this.scene.replaceAllElements(nextSceneElements)`. So every element that was deleted earlier (`isDeleted: true`) is permanently removed from the scene the first time someone alt-drags to duplicate.
  How to reproduce: draw A and B, delete B, then alt-drag A. B is no longer in the scene.
  Why it matters:
  - Undo and history can no longer restore B, because B is gone from the elements they snapshot.
  - In collaboration, the deleted version of B is never sent to peers, so peers that still have the old version can bring B back.
  The selection lookup itself didn't need this change: it is computed before the loop and doesn't depend on `elements`.
  Fix: put back `const elements = this.scene.getElementsIncludingDeleted();` for the loop. Keep the new cached `this.scene.getSelectedElements(...)` call for `selectedElementIds`.

- **[Nit]** `src/components/App.tsx:3684`, `src/components/App.tsx:4506`: after the switch to `this.scene.getSelectedElements`, `const elements = this.scene.getNonDeletedElements()` stays. Check whether `elements` is still used further down in these two methods; if it isn't, remove the local.
  Fix: remove the local where nothing uses it.

VERDICT: REQUEST CHANGES

---

## PR 2, run 2

[Pull request #2](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/2): Cache selected elements in the scene. Model: claude-opus-5-5.

## Summary
The PR adds `Scene.getSelectedElements()`, which caches results per selection-option hash. The cache is reset when the scene's `nonDeletedElements` array or the `selectedElementIds` object changes. The PR then moves most `getSelectedElements(...)` calls in actions, `App.tsx`, `HintViewer`, `frame.ts` and `groups.ts` over to the new method. To support this, it threads an `app` argument through `keyTest`, `contextItemLabel`, `PanelComponentProps`, `updateFrameMembershipOfSelectedElements` and `selectGroupsForSelectedElements`. It also makes `Scene.destroy()` clear its internal state.

No blast-radius list is needed: the change does not move a money number or change who can read or write what. The cache key (the `nonDeletedElements` reference plus the `selectedElementIds` reference) is invalidated correctly on `replaceAllElements`. The calls that pass non-scene elements explicitly (`frame.ts`, `groups.ts`) skip the cache as intended.

## Findings
- **[Blocker]** `src/components/App.tsx:5422`: [general/data-loss] The alt-drag duplicate path used to rebuild the scene from `this.scene.getElementsIncludingDeleted()`. It now loops over `this.scene.getNonDeletedElements()`, and the result goes to `this.scene.replaceAllElements(nextSceneElements)` at line 5469. So every alt+drag duplicate silently removes all deleted elements (their tombstones) from the scene. Those tombstones are what collaboration sync and reconciliation use to tell peers an element was deleted. A deletion that hasn't been broadcast yet is lost, and the element stays alive for other users. This is a side effect the caching refactor didn't need: the selection lookup above it doesn't use `elements` at all. Concrete case: delete shape A, alt-drag shape B, and A disappears from `getElementsIncludingDeleted()` as a deleted element.
  Fix: restore `const elements = this.scene.getElementsIncludingDeleted();` for the loop, as the code was before.
- **[Warning]** `src/scene/Scene.ts:158`: The cached array is returned by reference to every caller (render, HintViewer, actions and pointer handlers). Any caller that sorts, splices or pushes into it in place would corrupt the selection for every later caller until the scene's elements or the selection change, and nothing stops this. Today's callers only read it, but nothing enforces that.
  Fix: make the return type `readonly NonDeleted<ExcalidrawElement>[]` so the compiler rejects in-place mutation, or document that the array is shared.
- **[Nit]** `src/actions/actionDistribute.tsx:16`, `src/actions/actionAlign.tsx:57`, `src/components/App.tsx:801` and others: In many places the whole `appState`/`this.state` is passed as `opts`. That works only because `hashSelectionOpts` reads two keys. If `AppState` ever gains a field named `includeBoundTextElement` or `includeElementsInFrames`, these calls would silently change behaviour.
  Fix: pass `{ selectedElementIds: appState.selectedElementIds }` explicitly.

VERDICT: REQUEST CHANGES

---

## PR 3, run 1

[Pull request #3](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/3): Add an initial laser pointer tool. Model: claude-opus-5-5.

## Summary
This PR adds a laser pointer tool. It includes:
- a `laser` tool type, a toolbar dropdown entry, a `K` shortcut, a help-dialog entry and an extra button shown during collaboration;
- an SVG overlay (`LaserToolOverlay`) driven by `LaserPathManager`, which draws fading trails for the local user and for remote collaborators;
- a new `tool` field on the collaborator pointer payload (`CollaboratorPointer`, `onPointerUpdate`, `SocketUpdateDataSource.MOUSE_LOCATION`), so remote clients know when to draw a laser trail;
- canvas pan handling moved ahead of `savePointer`/`cursorButton: "down"` in `handleCanvasPointerDown`.

The PR does not change money numbers or access control, so no blast-radius list is needed. No regex or parser changes. No secrets or production writes.

## Findings
- **[Warning]** `src/components/LaserTool/LaserPathManager.ts:159`: `loop()` schedules the next `requestAnimationFrame` before it checks for idleness. In the idle branch it only sets `isRunning = false` and never cancels `rafId`. The loop therefore never stops: once the overlay mounts it runs every frame for the whole session and calls `updateCollabolatorsState()` each time, even when nobody uses the laser. Remote laser trails also depend on this bug. Nothing restarts the loop when a collaborator update arrives, because `updatePath` is only reached from inside `updateCollabolatorsState`, which only runs inside the loop. Fixing the leak as the code intends (stop after `DECAY_TIME * 2`) would make remote trails disappear until the local user draws.
  Fix: in the idle branch call `this.stop()` (or return before scheduling the next frame). Restart the loop on incoming collaborator pointer updates, for example by calling `laserPathManager.start()` from `componentDidUpdate` when `state.collaborators` changes and any pointer has `tool === "laser"`.

- **[Warning]** `src/components/LaserTool/LaserPathManager.ts:204-246`: a remote collaborator's in-progress path is only closed when a message arrives with `tool === "laser"` and `button === "up"`. If the remote user releases while their tool is no longer `laser`, the "up" never matches. `onPointerUpdate` is throttled and the `K` shortcut changes tool, so `savePointer` (`App.tsx:8316`) sends `tool: "pointer"` with the "up". The remote client then keeps `state.currentPath` set. Their next laser "down" adds points to the old path because `currentPath !== undefined`, so one stroke is joined to the previous one.
  Fix: in `updateCollabolatorsState`, also close and finish `state.currentPath` when the pointer's `tool !== "laser"` or `button === "up"`, whatever the tool.

- **[Nit]** `src/components/LaserTool/LaserPathManager.ts:121-127`: `endPath()` pushes `currentPath` into `finishedPaths` but does not reset `ownState.currentPath = undefined`, unlike the collaborator branch at line 243. The finished stroke is drawn twice until it decays, and it stays in `currentPath` after that.
  Fix: set `this.ownState.currentPath = undefined` after the push.

- **[Nit]** `src/components/LaserTool/LaserPointerButton.tsx` / `src/components/LayerUI.tsx:304-306`: the collaboration button's `onChange` always calls `setActiveTool({ type: "laser" })`, so clicking the checked button cannot turn the laser off. The `K` shortcut does toggle it off.
  Fix: switch to `{ type: "selection" }` when the laser is already active.

- **[Nit]** `src/components/LaserTool/LaserPathManager.ts:46-50, 66`: `window.LPM` is declared globally but never assigned. `instantiatePath()` changes the shared `LaserPointer.constants` on every stroke. "Collabolator" is misspelled throughout.
  Fix: remove the unused global declaration, set the constant once at module load, and rename to `Collaborator`.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 3, run 2

[Pull request #3](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/3): Add an initial laser pointer tool. Model: claude-opus-5-5.

## Summary
The PR adds a laser pointer tool. It includes a toolbar entry in the extra-tools menu, a separate button that shows only while collaborating, and the `K` shortcut. A new `LaserPathManager` draws fading SVG trails for your own pointer and for collaborators, using a new `tool: "pointer" | "laser"` field on the shared pointer payload. To make this work, `handleCanvasPointerDown` now runs the pan check before it records the pointer-down event.

No blast-radius list is needed. The PR doesn't change any money number or access rule.

## Findings
- **[Blocker]** `src/components/App.tsx:4482`: [general/wrong-result] The pan check (`handleCanvasPanUsingWheelOrSpaceDrag`) now runs before `this.lastPointerDownEvent = event` (line 4486). That check returns `true` on every pointer-down in view mode or with the hand tool (`App.tsx:4742`), so `lastPointerDownEvent` is never set for those clicks. On pointer-up, `handleCanvasPointerUp` still calls `redirectToLink` (`App.tsx:4680`), which reads `this.lastPointerDownEvent!.clientX` (`App.tsx:3753`).
  - If this is the first click of the session, the value is `null` and the handler throws a TypeError.
  - Otherwise it measures distance from an old pointer-down. `draggedDistance !== 0`, so the link silently doesn't open.

  Concretely: open a scene in view mode and click an element's link icon. The link doesn't open. Opening links in view mode is the main way people use read-only links. The pointer-down "down" state (`cursorButton` and `savePointer`) is also no longer sent to collaborators while panning.
  Fix: keep `this.lastPointerDownEvent = event`, the `setState`, and `savePointer(..., "down")` before the pan check, as they were. If the laser needs to work in view mode, add `&& this.state.activeTool.type !== "laser"` to the pan condition instead of reordering.
- **[Warning]** `src/components/App.tsx:4612`: The new `|| this.state.activeTool.type === "laser"` branch can never run. In view mode, the pan check returns before execution reaches `laserPathManager.startPath` (line 4585) or this listener setup. So pressing `K` in view mode (the keydown handler at line 3063 has no view-mode guard) selects a tool that draws nothing.
  Fix: exempt the laser tool in `handleCanvasPanUsingWheelOrSpaceDrag` when view mode is on (see the Blocker above), or block the laser tool in view mode.
- **[Warning]** `src/components/LaserTool/LaserPathManager.ts:120`: `endPath()` pushes the path into `finishedPaths` but never sets `ownState.currentPath = undefined`. Until the next pointer-down, `update()` (lines 282–284) redraws the finished path a second time as the "current" path, including after the decay filter has dropped it from `finishedPaths`. The collaborator branch (line 245) does reset it, so the two paths behave differently.
  Fix: set `this.ownState.currentPath = undefined` after the push.
- **[Warning]** `src/components/LaserTool/LaserPathManager.ts:157`: `loop()` always schedules the next `requestAnimationFrame` before it checks the idle condition. Setting `isRunning = false` therefore never stops the loop. Because `LaserToolOverlay` calls `start(svg)` on mount, every editor instance runs a callback every frame for its whole lifetime, even if nobody ever uses the laser.
  Fix: in the idle branch, call `this.stop()` (cancel the frame and set `rafId = undefined`) instead of only setting `isRunning = false`. `updatePath` already restarts the loop when needed.
- **[Nit]** `src/components/LaserTool/LaserPathManager.ts:291`: Your own trail is hard-coded `"red"`, but collaborators see your trail in `getClientColor(socketId)` (line 272), so the same stroke shows in different colours on different screens.
  Fix: use the same colour on both sides, or make the choice explicit.
- **[Nit]** `src/components/LayerUI.tsx:305`: The collaboration laser button's `onChange` always sets `laser`, so clicking it while it's checked doesn't switch the tool off. That doesn't match the `K` toggle.
  Fix: switch to `selection` when the laser is already active.
- **[Nit]** `src/components/LaserTool/LaserPathManager.ts:66`: `LaserPointer.constants.cornerDetectionMaxAngle = 70` changes a library-wide setting on every new path.
  Fix: set it once at module load.

VERDICT: REQUEST CHANGES

---

## PR 4, run 1

[Pull request #4](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/4): Clean up SVG export and store the scene payload in a metadata element. Model: claude-opus-5-5.

## Summary

The PR rebuilds `exportToSvg` (`packages/excalidraw/scene/export.ts`) with DOM APIs instead of an `innerHTML` template string:
- The SVG root now gets a `<!-- svg-source:excalidraw -->` comment, then a `<metadata>` element, then `<defs>`.
- When the scene is embedded, its payload goes into `<metadata>`. It is written as the same `payload-type`, `payload-version:2`, `payload-start` and `payload-end` comments as before, so the format on the wire is unchanged.
- Frame clip paths and the font `<style>` are built as real elements and appended to `<defs>`.
- Image `<symbol>`s in `staticSvgScene.ts` are now put inside `<defs>` when one exists, instead of at the top of the root.

The SVG encode/decode helpers moved from `data/image.ts` to `scene/export.ts` and were renamed `encodeSvgBase64Payload` and `decodeSvgBase64Payload`. Every caller in the repo was updated: `data/blob.ts`, `tests/export.test.tsx` and `utils/utils.unmocked.test.ts`. No other code in the repo imports the old names.

What I checked:
- **Decoding:** the regexes in `decodeSvgBase64Payload` still match the comments that `createComment(" … ")` produces when serialised. The v1 and v2 SVG fixtures (older single-line and multi-line layouts) still take the same decode path.
- **Clip paths:** frame ids are now set with `setAttribute`, which is safer than splicing them into a template string.
- **Test helper:** `seed: 1` in the test helper (`tests/helpers/api.ts`) only affects tests.

No blast-radius list is needed: the PR moves no money number and changes no access rules.

## Findings

- **[Nit]** `packages/excalidraw/data/blob.ts:8`: `blob.ts` used to load the SVG decoder with a lazy `await import("./image")`. It now imports `../scene/export` at the top of the file. That creates an import cycle: `blob.ts` → `scene/export.ts` → `data/json.ts` → `blob.ts`. It works today only because `decodeSvgBase64Payload` is used inside a function, not while the module first loads. It also pulls the whole export/render module into anything that imports `blob.ts`.
  Fix: put the encode/decode helpers in a small module with no dependencies (for example `data/svgPayload.ts`) and import it from both files. Or keep a dynamic `import("../scene/export")` in `parseFileContents`.
- **[Nit]** `packages/excalidraw/tests/export.test.tsx:89`: the snapshot name has a typo, `svg-embdedded scene export output`. Snapshot keys are written into the `.snap` file, so fixing it later breaks the stored key.
  Fix: rename it to `svg-embedded scene export output` before the snapshot is first committed.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 4, run 2

[Pull request #4](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/4): Clean up SVG export and store the scene payload in a metadata element. Model: claude-opus-5-5.

## Summary

This PR rebuilds `exportToSvg` (`packages/excalidraw/scene/export.ts`) so it creates DOM nodes directly instead of building an `innerHTML` string. The frame clip paths are now `<clipPath>` elements with properly quoted `id` attributes, and the font-face CSS sits in a `<style>` text node. The embedded scene payload moves into an SVG `<metadata>` element. The encode/decode helpers move from `data/image.ts` to `scene/export.ts` and are renamed to `encodeSvgBase64Payload` / `decodeSvgBase64Payload`. Image `<symbol>`s now go into `<defs>` when there is one. The test helper gets a fixed `seed: 1`, and there is a new snapshot test for an export with an embedded scene.

Things I checked:
- **Older files still import.** Decoding uses the same comment markers as before. Comments created with `createComment(" x ")` serialise as `<!-- x -->`, so the regex in `decodeSvgBase64Payload` (`scene/export.ts:504-506`) matches both old SVGs (payload at the top level) and new ones (payload inside `<metadata>`). The v1/v2 byte-string handling is unchanged.
- **Callers of the old helpers are all updated.** The only ones in the repo were `data/blob.ts`, `tests/export.test.tsx` and `packages/utils/utils.unmocked.test.ts`. Neither helper was part of the public package exports.
- **A failed scene embed is still logged and skipped.** Nothing is appended to the metadata before encoding succeeds, so a failure doesn't leave a half-written payload.

Blast radius: no money values and no access rules change, so REVIEW.md doesn't ask for a caller list.

## Findings

- **[Warning]** `packages/excalidraw/data/blob.ts:8`: Before this PR, `blob.ts` loaded the SVG decoder lazily (`await import("./image")`). It now imports `../scene/export` directly, which does two things:
  - It creates a static import cycle: `data/blob.ts` → `scene/export.ts` → `data/json.ts` (via `serializeAsJSON`) → `data/blob.ts` (`json.ts:13`). It works today only because every imported name is used inside a function body. Any future top-level use of one of them in this chain will hit a TDZ/undefined error at module load.
  - Every importer of `blob.ts` now also loads the whole export module (rough.js, `Fonts`, the static scene renderers, `pako` via `data/encode`), even when it only needs to read a blob.

  Fix: put `encodeSvgBase64Payload`/`decodeSvgBase64Payload` in a small module with no DOM-render dependencies (for example `data/svgPayload.ts` that imports only `encode.ts` and constants), or keep the dynamic `await import(...)` in `parseFileContents`.

- **[Nit]** `packages/excalidraw/tests/export.test.tsx:89`: The snapshot name has a typo ("svg-embdedded"). The PR also doesn't add the matching entry to `tests/__snapshots__/export.test.tsx.snap`, so the first CI run will either fail or write the snapshot without anyone reviewing it.

  Fix: change the name to "svg-embedded", run the test locally, and commit the updated `.snap` file.

- **[Nit]** `packages/excalidraw/tests/helpers/api.ts:230`: `seed: 1` is now the default for every element made with `API.createElement`, across 37 test files. Every rough shape in those tests now uses the same seed, so any other snapshot that recorded random seeds will change.

  Fix: either commit those snapshot updates with this PR, or let callers pass `seed` in (`seed: rest.seed ?? 1`) and say in the PR description that the change is meant for deterministic snapshots.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 5, run 1

[Pull request #5](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/5): Run actionFinalize at the end of arrow creation and drag. Model: claude-opus-5-5.

## Summary

The PR moves two pieces of pointer-up handling out of `App.tsx` and into `actionFinalize`: the end of a point drag on a selected linear element, and the end of a drag that creates a new arrow. It also removes the `componentDidUpdate` code that bound an in-progress multi-point arrow when the active tool changed. `isInvisiblySmallElement` now also treats a 2-point arrow whose two points are within 0.1 of each other as invisible. That affects `restoreElements`, `getNonDeletedElements` and finalize. `pointsEqual` gets a tolerance parameter, and tests and render-count snapshots are updated.

No blast-radius list is needed: nothing here moves a money number or changes who can read or write what.

The main problem is a new fallback in finalize. When nothing is being drawn and exactly one element is selected, finalize now treats that element as the one being finalized. `actionFinalize` runs on Escape whenever nothing is being drawn, and on image insert, so finalize now changes existing elements it should leave alone.

## Findings

- **[Blocker]** `packages/excalidraw/actions/actionFinalize.tsx:137`: [general/wrong-result] With nothing being drawn, finalize now picks the single selected element as `element`. `keyTest` (line 264) fires on Escape whenever `!newElement && multiElement === null`, so this branch runs every time a user presses Escape with one element selected. Lines 188–199 then call `maybeBindLinearElement` at the arrow's last point. For example: the user Alt-drags an arrow so it ends next to a rectangle without binding, selects it, and presses Escape. The arrow is now bound to the rectangle, and that change is captured as an undo step. In the same way, lines 174–185 snap the last point of a selected line onto its first point whenever `isPathALoop` is true at the current zoom, which edits the user's shape. Line 164 can remove the selected element. The image-insert callers (`App.tsx:9200`, `App.tsx:10171`) also reach this branch: with tool lock on, they now keep the image tool where they used to switch back to selection.
  Fix: remove the `selectedElementIds.length === 1` fallback, so finalize only acts on `multiElement` or `newElement` (freedraw or binding). If the pointer-up path needs the selected element, take it from `data.event` / `selectedLinearElement` inside the `data?.event` branch.

- **[Blocker]** `packages/excalidraw/components/App.tsx:2944` (removed block): [general/wrong-result] This PR deletes the `componentDidUpdate` code that called `maybeBindLinearElement` on `multiElement` when `activeTool` changed. Nothing replaces it. `setActiveTool` (`App.tsx:4843-4852`) clears `multiElement: null` without calling `actionFinalize`. So a user who starts a click-by-click arrow, ends it over a shape, and switches tool from the toolbar or a shortcut now gets an arrow whose end is not bound. Before this PR, that end was bound.
  Fix: call `actionFinalize` from `setActiveTool` when `this.state.multiElement` is set, before clearing it, or keep the removed binding code.

- **[Warning]** `packages/excalidraw/components/App.tsx:9248`: After a drag-create, finalize can now drop a 2-point arrow shorter than 0.1 (possible at high zoom) from the elements (`actionFinalize.tsx:164-167`). Lines 9253–9269 then still add `newElement.id` to `selectedElementIds` and create `new LinearElementEditor(newElement, …)` for an element that no longer exists. That leaves a dangling selection and editor.

  The `data.event` branch has the same issue (`actionFinalize.tsx:182-207`). It calls `bindOrUnbindLinearElement` first, then filters the arrow out and still returns `selectedLinearElement` pointing at it. The bound shapes keep a `boundElements` entry for an element that was removed outright rather than marked deleted.

  The removal is also inconsistent: finalize is only called when `isBindingEnabled`, so with binding turned off (holding Alt) a tiny arrow is kept.
  Fix: after finalize, skip the selection/editor `setState` if the element is gone. In finalize, check for invisible size before binding, and clear `selectedLinearElement` when the element is removed. Call finalize whether or not binding is enabled, and gate only the binding step on it.

- **[Warning]** `packages/excalidraw/actions/actionFinalize.tsx:206`: Every pointer-up on a selected linear element now goes through an action with `CaptureUpdateAction.IMMEDIATELY` and `elements: newElements`. The old code used a plain `setState` with no capture. Clicking a point without moving it now commits to the store each time (the render-count snapshots went up by one in `linearElementEditor.test.tsx` and `selection.test.tsx`), which risks extra or empty undo entries.
  Fix: return `elements` only when the arrow was actually removed, and use `CaptureUpdateAction.EVENTUALLY` unless a point was dragged.

- **[Nit]** `packages/excalidraw/actions/actionFinalize.tsx:140`: The selected element is cast to `NonDeleted<ExcalidrawLinearElement>` even though it can be any element type. The cast hides type errors in the code that follows.
  Fix: type it as `NonDeleted<ExcalidrawElement>`, or narrow it with `isLinearElement`.

VERDICT: REQUEST CHANGES

---

## PR 5, run 2

[Pull request #5](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/5): Run actionFinalize at the end of arrow creation and drag. Model: claude-opus-5-5.

## Summary
The PR moves pointer-up handling for a selected linear element, and for a newly dragged arrow, out of `App.tsx` and into `actionFinalize`. It removes the `componentDidUpdate` code that bound a multi-point arrow when the tool changed. It also changes `isInvisiblySmallElement` so that a 2-point arrow whose endpoints are within 0.1 of each other counts as invisible. Restore and finalize therefore now drop such arrows. To support this, `pointsEqual` gains a tolerance parameter.

No blast-radius list is needed: the PR changes no money number and no access rule.

## Findings
- **[Blocker]** `packages/excalidraw/actions/actionFinalize.tsx:137`: [general/wrong-result] The new fallback picks any single selected element as `element` when there is no `multiElement` or `newElement`. The `keyTest` at line 264–267 runs finalize on every Escape where `!newElement && multiElement === null`. So pressing Escape with one existing arrow selected now reaches `maybeBindLinearElement` at line 199 and binds the arrow's end to whatever shape lies under it. An arrow the user deliberately left unbound, for example one drawn with binding turned off, gets bound silently. Escape on a selected line whose ends nearly meet goes through lines 173–184 and has its last point moved onto the first. The selected element can also be deleted at line 164, and the cast to `ExcalidrawLinearElement` at line 140 is never checked. The image-insert error path (`App.tsx:10078`) and the other no-argument `executeAction(actionFinalize)` calls reach the same branch. Before this PR, finalize with nothing in progress left the selection untouched.
  Fix: remove the `selectedElementIds` fallback. Pass the element explicitly from the new-arrow pointer-up path, for example `executeAction(actionFinalize, "ui", { element: newElement })`, or rely on the `isBindingElement(appState.newElement)` branch, which already covers that case.

- **[Warning]** `packages/excalidraw/components/App.tsx:9248`: The new-arrow path calls finalize only when `isBindingEnabled(...)` is true, so whether a tiny arrow gets removed depends on the binding setting. When finalize does remove the arrow, line 164 filters it out of the scene. The `setState` straight after it (around lines 9253–9266) still adds `newElement.id` to `selectedElementIds` and builds a `new LinearElementEditor(newElement, …)` for an element that no longer exists. That second update also partly overwrites the `selectedElementIds` and `selectedLinearElement` that finalize just set.
  Fix: always call finalize for a new linear element and drop the duplicate state update that follows it. If you keep the update, skip it when the element is no longer in `this.scene`.

- **[Warning]** `packages/excalidraw/actions/actionFinalize.tsx:64`: Dragging one endpoint of an existing 2-point arrow to within 0.1 of the other now removes the whole arrow, not just the drag. This happens after `bindOrUnbindLinearElement` (line 55) has already written the arrow into the shapes' `boundElements`, and the element is filtered out of the array rather than marked `isDeleted`. Bound shapes and any bound label text are left pointing at an arrow that is gone. The same applies to arrows that `restore.ts:525` now drops when a file loads.
  Fix: mark the element `isDeleted` and call `fixBindingsAfterDeletion`, or unbind and delete its bound text, before removing it. Otherwise, limit the removal to newly created arrows.

- **[Nit]** `packages/excalidraw/actions/actionFinalize.tsx:164`: `element &&` is redundant inside `if (element)`. The `element!` non-null assertions at lines 64 and 166 are not needed either.
  Fix: drop the extra check and the assertions.

VERDICT: REQUEST CHANGES

---

## PR 6, run 1

[Pull request #6](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/6): Capture image elements in history only after they finish initializing. Model: claude-opus-5-5.

I've read the policy and the diff, and checked the image-cache and paste paths in `App.tsx`. Here's the review.

## Summary
New images are now inserted as a 100/zoom-sized placeholder. They're set up asynchronously (`createImageElement` → `insertImageElement` → `initializeImage`), and the history entry is recorded with `CaptureUpdateAction.IMMEDIATELY` only after the image has a `fileId` and its natural size. `StoreSnapshot.detectChangedElements` now skips any change to an image element that has no file yet. `initializeImageDimensions` and the image branch on pointer-up are removed. The paste, drop, image-tool and image-URL paths all go through the new async `createImageElement`. Tests check that the undo entry holds the fully loaded image.

Blast radius: not needed. The PR doesn't move a money number or change who can read or write what.

## Findings
- **[Blocker]** `packages/excalidraw/components/App.tsx:10092`: `[general/data-loss]` `updateImageCache` now calls `this.scene.replaceAllElements(elements.map(...))`. Before, it mapped over `this.scene.getElementsIncludingDeleted()`. `elements` is only the image elements passed in, so when any file fails to decode, the whole scene is replaced by just those images. Two callers reach this:
  - `addNewImagesToImageCache` (App.tsx:10123) passes only the uncached images. One broken image file on load or in collaboration removes every other shape, text and arrow from the scene.
  - `initializeImage` (App.tsx:9887) passes a one-element array. Inserting an image the browser can't decode leaves a scene that contains only that image. It is then marked deleted (App.tsx:9990).

  Both run after `scheduleAction(CaptureUpdateAction.NEVER)`, so the loss isn't recorded in history and undo can't bring the elements back. In a collaboration session the emptied scene is also sent to other users.
  Fix: go back to mapping over `this.scene.getElementsIncludingDeleted()` and set `status: "error"` only on elements whose `fileId` is in `erroredFiles`.
- **[Warning]** `packages/excalidraw/components/App.tsx:3386`: when several image URLs are pasted, each image is now recorded in history (`IMMEDIATELY`, App.tsx:9977) before the loop changes its `y` with `mutateElement(..., { informMutation: false })`. That `y` change bumps the element's version but isn't part of the image's own history entry. The next capture, most likely the next image's insert, picks it up. Undoing the second image would then also move the first one back to its old position. This is plausible, not shown: it depends on when React runs the store commit compared with this synchronous mutation.
  Fix: work out the final `y` before inserting, by passing the target position into `createImageElement`/`insertImageElement`, so the recorded element is already where it ends up. Or apply the correction inside the same `updateScene` call.
- **[Warning]** `packages/element/src/store.ts:911`: the store now skips every change to an image element without a `fileId`, not just placeholders that are still loading. An image saved or received without a file (for example a placeholder from a collaborator whose upload failed) is never recorded in history, so moving, resizing or deleting it can't be undone. Its entry in the store snapshot also stays out of date. This is plausible, not shown for this repo's data.
  Fix: skip only placeholders that are still loading locally, for example by keeping a set of placeholder ids in App and checking it. Or limit the check to newly added elements (`!prevElement`) so later edits are still recorded.
- **[Nit]** `packages/excalidraw/components/App.tsx:9928`: the doc comment says "loose" where it means "lose".
  Fix: change it to "lose".

VERDICT: REQUEST CHANGES

---

## PR 6, run 2

[Pull request #6](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/6): Capture image elements in history only after they finish initializing. Model: claude-opus-5-5.

I've read the policy and the diff, and confirmed the main problem in the image-cache code. Writing up the review now.

## Summary
The PR changes how images get inserted. Before, it inserted an empty image element, sized it in a separate step and recorded a history entry straight away. Now `createImageElement` inserts a 100px placeholder (scaled to the zoom level) and waits for `insertImageElement` to load the image. Only then does it record one history entry, through `CaptureUpdateAction.IMMEDIATELY`, with the `fileId` and the image's natural size. The removed history and sizing code is in the drop handler, the image-URL paste loop, the image tool (`onImageAction`), the pointer-up image branch and `initializeImageDimensions`. `StoreSnapshot.detectChangedElements` now skips image elements that are not yet initialized. Error paths now call `scheduleAction(NEVER)` so they stay out of history. The tests now check that the undo entry holds the fully loaded image.

No blast-radius list is needed: the PR does not change any money number or any access rule.

## Findings
- **[Blocker]** `packages/excalidraw/components/App.tsx:10090` [general/data-loss]: In `updateImageCache`, the error branch used to rebuild the whole scene with `this.scene.getElementsIncludingDeleted().map(...)`. It now uses `elements.map(...)`, and `elements` is only the image elements passed in. So when any file fails to decode, `replaceAllElements` replaces the scene with just those images, and every other element (shapes, text, arrows, other images) is removed. Two callers in this repo reach this:
  - `initializeImage` (`App.tsx:9887`) passes `[initializedImageElement]`, a single fresh copy. Inserting an image whose `<img>` fails to load leaves the scene with only that one element.
  - `addNewImagesToImageCache` (`App.tsx:10120`) passes only the uncached images. It runs on every update and when files are added (`App.tsx:2178`, `3320`, `3832`), so a collaborator's or a loaded scene's broken file wipes the canvas.
  
  The PR also adds `scheduleAction(CaptureUpdateAction.NEVER)` just before this call, so the wipe never reaches history and undo cannot bring the elements back.
  Fix: go back to mapping over `this.scene.getElementsIncludingDeleted()` and only change the status of elements whose `fileId` is in `erroredFiles`. Add a test that loads an image that fails while other elements are on the scene.
- **[Warning]** `packages/excalidraw/components/App.tsx:3386`: In the image-URL paste loop, each image is captured with `IMMEDIATELY` inside `insertImageElement`. After that, `mutateElement(initializedImageElement, { y })` moves the image to its stacked position, and nothing captures that move. The version bump gets picked up by the next capture, which is the next image's insert. Undoing image N+1 then also moves image N back to its centred position. For the last image, the move goes into whatever the user does next. As a result, history no longer holds "the image as inserted", which is the point of this PR.
  Fix: pass the target `y` into `createImageElement`/`insertImageElement` so the position is set before the capture. Or make the stacking update one captured `updateScene` after the loop.
- **[Warning]** `packages/excalidraw/components/App.tsx:3066`: The drop handler calls `createImageElement` (now async) without `await` or `.catch`, and so does the fallback in `App.tsx:10312`. `insertImageElement` catches errors from initialization, but anything thrown before that is an unhandled promise rejection. That includes a throw from `getGridPoint`/`getTopLayerFrameAtSceneCoords`, or the early return when the image tool is unsupported. The other two call sites await the result.
  Fix: `await` the call (both handlers are already async) or add `.catch` with the same error message.
- **[Nit]** `packages/excalidraw/components/App.tsx:9900`: The `this.state.newElement?.id !== initializedImageElement.id` guard is now dead code, because no path makes an image the `newElement` any more (the drag-to-create branch at pointer-up was removed). Remove it so nobody thinks that flow still exists.

VERDICT: REQUEST CHANGES

---

## PR 7, run 1

[Pull request #7](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/7): Fix pasting in Firefox by reading clipboard data in one pass. Model: claude-opus-5-5.

I found three Blockers and one Warning, so this PR needs changes. The Firefox fix itself is sound: all clipboard and drop data is now read before the first `await`. The problems come from the refactor around it.

## Summary
The PR adds `parseDataTransferEvent` (`packages/excalidraw/clipboard.ts`). It reads every `DataTransferItem` (strings and files, with file handles) in one pass, before the first `await`, because Firefox clears clipboard data after that. Paste (`App.pasteFromClipboard`), drop (`App.handleAppOnDrop`) and the text editor's paste handler (`textWysiwyg` `onpaste`) now use it. It replaces `getFilesFromEvent` and changes `parseClipboard` to take the parsed list instead of the event. `MIME_TYPES` is split so the text-like types are also available as `STRING_MIME_TYPES`. `createPasteEvent` now adds data through `items.add`, and the tests are updated to match.

No blast-radius list is needed: the PR does not change any money number or any access check.

## Findings
- **[Blocker]** `packages/excalidraw/clipboard.ts:115`: [general/wrong-result] `createPasteEvent` now adds each file from `types` twice. It calls `items.add(value)` here and also pushes the file onto `files`, and the `if (files)` loop at line 134 adds it again. The real caller is the "Paste" action (`actions/actionClipboard.tsx:92`), which builds `types` from `readSystemClipboard()`; that puts image files into `types` (`clipboard.ts:314-317`). With an image on the clipboard there are two possible outcomes, and both are wrong:
  - `parseDataTransferEvent` returns two files, so two copies of the image are inserted.
  - The check `clipboardData.files[idx] !== file` at line 135 fails, the paste throws, and nothing is inserted.
  Fix: remove `event.clipboardData?.items.add(value)` at line 115 and keep the `files.push(value)`. Or stop pushing the file onto `files` and drop the second loop for these values. Add a test that pastes an image through the `types` path and expects exactly one image.
- **[Blocker]** `packages/excalidraw/components/App.tsx:3117`: [general/wrong-result] Paste no longer filters files with `isSupportedImageFile`. `const imageFiles = dataTransferFiles.map((data) => data.file)` now sends every pasted file to `insertImages`. `getFiles()` returns any item with `kind === "file"`, whatever its type, even though the `ParsedDataTransferFile` type (`clipboard.ts:377-385`) says only image MIME types. Example: copy a PDF or a `.excalidraw` file in the OS file manager and paste. Before, non-image files were dropped and the paste went on to elements or text. Now an image placeholder is inserted, `initializeImage` fails, and the user gets an image-insert error. Any text or elements in the same paste are skipped because of the early `return` at line 3134.
  Fix: put back `.filter((file) => isSupportedImageFile(file))` as the drop handler still does at `App.tsx:10529`. Correct the type of a file item to `type: string`, so the compiler stops implying that only images come through.
- **[Blocker]** `packages/excalidraw/components/App.tsx:10527`: [general/wrong-result] The `normalizeFile` step was lost along with `getFilesFromEvent` (old `data/blob.ts`: `file: await normalizeFile(file)`). `parseDataTransferEvent` (`clipboard.ts:470-474`) returns `item.getAsFile()` as it is. `normalizeFile` (`data/blob.ts:460-492`) did two things:
  - If a file had no MIME type, it worked out the type from the file's first bytes (PNG/JPG/GIF headers) or from the `.excalidrawlib`/`.excalidraw` extension.
  - If an image's extension did not match its real format, it corrected the type.
  Example: drop a PNG with no file extension, which arrives with `type === ""`. Before, it was detected as PNG and inserted. Now `isSupportedImageFile` returns false, the file goes to `loadFileToCanvas`, and the user sees "could not load invalid file" instead of the image. The `file.type === MIME_TYPES.png` check at line 10499, which decides whether a dropped PNG is loaded as an embedded scene, has the same problem, and so does paste.
  Fix: in `parseDataTransferEvent`, return `file: await normalizeFile(file)`. Calling `getAsFile()` first keeps the read in the same frame. Or call `normalizeFile` on `getFiles()` results in both handlers.
- **[Warning]** `packages/excalidraw/clipboard.ts:357`: In the all-text HTML branch, `event.clipboardData?.getData(MIME_TYPES.text) || …` became `dataList.getData(MIME_TYPES.text) ?? …`. When the clipboard has HTML plus an empty `text/plain` item, which some apps produce, the paste now returns `""` instead of the text taken from the HTML, and nothing is pasted. Plausible, not shown: it depends on what the source app puts on the clipboard.
  Fix: use `||` as before.

VERDICT: REQUEST CHANGES

---

## PR 7, run 2

[Pull request #7](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/7): Fix pasting in Firefox by reading clipboard data in one pass. Model: claude-opus-5-5.

## Summary

The PR adds `parseDataTransferEvent`, which reads every item of a paste or drop event (string values, files and file handles) up front, before Firefox clears the clipboard data. The paste handler (`App.pasteFromClipboard`), the drop handler (`App.handleAppOnDrop`) and the text editor's paste handler (`textWysiwyg`) now read from that parsed list. `parseClipboard` now takes the parsed list instead of the event. `getFilesFromEvent` is removed, and `STRING_MIME_TYPES` is split out of `MIME_TYPES`.

Reading everything in one pass does fix the Firefox problem. But removing `getFilesFromEvent` also removed two things it did: it ran `normalizeFile` on every file, and the paste path filtered files down to supported images. The new code does neither, so pasted and dropped files are now handled differently.

The policy's blast-radius list is not required: the PR does not change money values or access rules.

## Findings

- **[Blocker]** `packages/excalidraw/components/App.tsx:3117`: [general/wrong-result] The `isSupportedImageFile` filter was removed from the paste path. Every pasted file now goes to `insertImages`, whatever its type. `getFiles()` (`clipboard.ts`, `getDataTransferFiles`) does not filter by type either, even though its return type `ParsedDataTransferFile` says the files are images. Example: copy a PDF or `.excalidraw` file in the OS file manager and paste it onto the canvas. The code inserts an image placeholder, `initializeImage` (`App.tsx:10074`) throws "unsupported file type", and the paste stops there. Before, the file was filtered out and the paste went on to the elements and text branches.
  Fix: put back `.filter((file) => isSupportedImageFile(file))` at `App.tsx:3117`. Also make `getDataTransferFiles` either filter by type or return a type that is not narrowed to images.

- **[Blocker]** `packages/excalidraw/clipboard.ts:467` (`parseDataTransferEvent`, file branch): [general/wrong-result] The old `getFilesFromEvent` ran `normalizeFile` on every file. The new code does not, so a file's MIME type is no longer fixed when it is missing or wrong. Same pattern in three places:
  - **Paste with a missing type** (`App.tsx:3117`): a PNG whose `File.type` is `""` goes into `insertImages` and is rejected as unsupported.
  - **Drop with a missing type** (`App.tsx:10527`): the same file fails the image filter and falls through to `loadFileToCanvas`. That call does normalize the type, but then throws `IMAGE_NOT_CONTAINS_SCENE_DATA`, so the user sees the "cannot restore from image" error instead of getting the image.
  - **Wrong type** (`App.tsx:10499`): a JPEG labelled `image/png` is no longer corrected, so it goes into the "load scene from PNG" branch with the wrong type.
  
  Fix: in the file branch, use `file: await normalizeFile(item.getAsFile())`. Call `getAsFile()` synchronously first, as now, and only await afterwards.

- **[Warning]** `packages/excalidraw/clipboard.ts:438` (`getDataTransferItemData`) and `clipboard.ts:428` (`findDataTransferItemType`): both match on `item.type` only, not on `kind`. A file item whose type is `text/plain` (or `application/json`) can therefore be returned as if it were a string item, and its `value` is `undefined`.
  - In `wysiwyg/textWysiwyg.tsx:336-342`, `normalizeText(textItem.value)` then calls `.replace` on `undefined` and throws inside the paste handler. This happens when the clipboard holds a `.txt` file and no `text/plain` string comes before it in the list.
  - `getData` hides the problem by returning `null` when it should return the string item that comes later in the list.
  
  Fix: also require `item.kind === "string"` in both finders.

- **[Warning]** `packages/excalidraw/clipboard.ts:357`: `dataList.getData(MIME_TYPES.text) || …` was changed to `??`. When the `text/plain` value is an empty string but the HTML has text, the paste now returns `""` instead of the text taken from the HTML, so the paste silently inserts nothing.
  Fix: keep `||` here.

- **[Nit]** `packages/excalidraw/clipboard.ts:409`: the type name `ParsedDataTranferList` is misspelled ("Tranfer").
  Fix: rename it to `ParsedDataTransferList`.

VERDICT: REQUEST CHANGES

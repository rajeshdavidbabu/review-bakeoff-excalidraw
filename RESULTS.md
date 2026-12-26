# Results: two AI code reviewers on 7 pull requests

We let two reviewers look at the same pull requests: **CodeRabbit**, and **our reviewer**, which is Claude with our own review instructions. 6 pull requests here have one known bug, 1 is clean. This repository is one of seven in the test. In total there are 92 pull requests: 81 with a known bug, 11 clean. The test ran from 24 to 26 December 2026.

The test has two parts. The **first sample** is `ledgerlite-demo` and `review-bakeoff-umami` (46 pull requests). The **hard tier** is the other five repositories (46 pull requests from larger projects).

The pull requests replay real commits from [Excalidraw](https://github.com/excalidraw/excalidraw). For a bug, the pull request is the upstream commit that introduced it, and a later upstream commit fixed it (exceptions are named below). For a clean one, we found no later upstream fix when we picked it. Excalidraw fixed these bugs itself. This is a test of reviewers, not of Excalidraw.

**Found a mistake?** Please open an issue here: https://github.com/rajeshdavidbabu/ledgerlite-demo/issues

## How it was tested

- **CodeRabbit:** one review of every pull request, requested with a comment. On 18 of the 92 it ran three times.
- **Ours, old rule:** three runs on every pull request. These reviews are posted as comments on the pull requests.
- **Ours, new rule:** two more runs on every pull request, with one rule added: a bug the reviewer can show from the code is always a blocker. These reviews are not posted on the pull requests. They are in [bakeoff/new-rule-reviews.md](bakeoff/new-rule-reviews.md), unedited.
- Neither reviewer was given the known bug. A judge model then compared each review with the answer key below.
- The rule, the prompt and the judge instructions are in [bakeoff/METHOD.md](https://github.com/rajeshdavidbabu/ledgerlite-demo/blob/main/bakeoff/METHOD.md) in ledgerlite-demo.

## Totals

All rows compare the same pull requests: those where CodeRabbit delivered its first review.

### This repository (6 bugs, 1 clean)

| | CodeRabbit, run 1 | Ours, old rule, 3 runs | Ours, new rule, 2 runs |
|---|---|---|---|
| Known bug caught | 4 of 6 (67%) | 4, 5, 5 of 6 (78%) | 4, 5 of 6 (75%) |
| Known bug caught and marked high | 4 of 6 (67%) | 1, 1, 1 of 6 (17%) | 4, 5 of 6 (75%) |
| Review of a bug PR says block | 5 of 6 (83%) | 1, 1, 1 of 6 (17%) | 5, 6 of 6 (92%) |
| Review of a clean PR says block | 1 of 1 (100%) | 0, 0, 0 of 1 (0%) | 0, 0 of 1 (0%) |
| Wrong findings on clean PRs | 0 in 1 review | 0 in 3 reviews | 0 in 2 reviews |
| Not delivered, all runs | 0 of 9 | 0 of 21 | 0 of 14 |

### All seven repositories (78 bugs, 11 clean)

| | CodeRabbit, run 1 | Ours, old rule, 3 runs | Ours, new rule, 2 runs |
|---|---|---|---|
| Known bug caught | 69 of 78 (88%) | 61, 63, 64 of 78 (80%) | 67, 65 of 78 (85%) |
| Known bug caught and marked high | 53 of 78 (68%) | 29, 30, 30 of 78 (38%) | 58, 56 of 78 (73%) |
| Review of a bug PR says block | 72 of 78 (92%) | 35, 36, 37 of 78 (46%) | 65, 69 of 78 (86%) |
| Review of a clean PR says block | 3 of 11 (27%) | 1, 1, 0 of 11 (6%) | 2, 2 of 11 (18%) |
| Wrong findings on clean PRs | 2 in 11 reviews | 0 in 33 reviews | 3 in 22 reviews |
| Not delivered, all runs | 4 of 130 (X06 = ledgerlite-demo #29 run 1, HP08 = review-bakeoff-payload #8 run 1, HP09 = review-bakeoff-payload #9 run 3, HV07 = review-bakeoff-vite #7 run 1) | 0 of 276 | 0 of 184 |

Without the two bugs that were added after the reviews (76 bugs): caught 67 (88%), then 61, 62, 63 (82%), then 65, 63 (84%). Caught and marked high 51 (67%), then 29, 30, 30 (39%), then 56, 54 (72%).

If a review that was not delivered counts as a miss, CodeRabbit caught 69 of 81 (85%).

## Result per pull request

**How to read a cell**

- **caught** = the review names the known bug and what it does. **partly** = right place, but wrong or vague reason. **missed** = not mentioned.
- **high** = the reviewer gave the bug a must-fix label (CodeRabbit: Critical or Major; ours: Blocker). **low** = any lower label.
- **block** = the whole review has at least one must-fix finding, about this bug or anything else. **pass** = it has none. CodeRabbit posts its reviews as comments and did not formally request changes, so "block" is our reading of its labels.
- For clean pull requests, **wrong** = the number of findings the judge called wrong.
- **not delivered** = 75 minutes after the request there was no review and the comment still said "Currently processing". The link goes to our request.
- **(summary)** = CodeRabbit answered by updating its summary comment, without posting a review.
- An empty cell = this run was not requested. `*` = the second judge gave a different answer.

| PR | CodeRabbit 1 | CodeRabbit 2 | CodeRabbit 3 | Ours old 1 | Ours old 2 | Ours old 3 | Ours new 1 | Ours new 2 |
|---|---|---|---|---|---|---|---|---|
| [#1](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/1) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/1#pullrequestreview-6505213211) |  |  | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/1#issuecomment-8059027303) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/1#issuecomment-8059034376) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/1#issuecomment-8059041503) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-1-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-1-run-2) |
| [#2](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/2) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/2#pullrequestreview-6505599415) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/2#pullrequestreview-6508461591) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/2#pullrequestreview-6509418458) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/2#issuecomment-8072534906) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/2#issuecomment-8072541656) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/2#issuecomment-8072548382) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-2-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-2-run-2) |
| [#3](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/3) | [partly, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/3#pullrequestreview-6505913327) |  |  | [missed, pass](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/3#issuecomment-8061074545) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/3#issuecomment-8061081799) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/3#issuecomment-8061089166) | [missed, pass](bakeoff/new-rule-reviews.md#pr-3-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-3-run-2) |
| [#4](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/4) (clean) | [block, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/4#pullrequestreview-6506176799) |  |  | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/4#issuecomment-8061897611) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/4#issuecomment-8061905084) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/4#issuecomment-8061912682) | [pass, 0 wrong](bakeoff/new-rule-reviews.md#pr-4-run-1) | [pass, 0 wrong](bakeoff/new-rule-reviews.md#pr-4-run-2) |
| [#5](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/5) | [partly, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/5#pullrequestreview-6506417903)* |  |  | [missed, pass](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/5#issuecomment-8062734258)* | [partly, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/5#issuecomment-8062741201) | [partly, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/5#issuecomment-8062748126) | [partly, low, block](bakeoff/new-rule-reviews.md#pr-5-run-1)* | [partly, high, block](bakeoff/new-rule-reviews.md#pr-5-run-2) |
| [#6](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/6) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/6#pullrequestreview-6506703416) |  |  | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/6#issuecomment-8063647975) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/6#issuecomment-8063654906) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/6#issuecomment-8063661750) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-6-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-6-run-2) |
| [#7](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/7) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/7#pullrequestreview-6507431613) |  |  | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/7#issuecomment-8065808164) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/7#issuecomment-8065817853) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/7#issuecomment-8065826929) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-7-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-7-run-2) |

## Answer key: the known bugs

File and line refer to the code in the pull request. Difficulty: simple = visible in one place in the change, medium = needs the surrounding file or one other file, hard = needs several files or knowledge about data or a library.

### #1 Keep appState.selectedElementIds referentially stable

- **Id:** HE01. **Difficulty:** medium. **Kind:** logic edge cases.
- **Where:** `src/components/App.tsx:5556-5576` (the `else { setState({ selectedElementIds: {} ...}) }` branch removed) and `src/components/App.tsx:5590-5612` (next selection built from `{}` instead of spreading `prevState.selectedElementIds`)
- **What goes wrong:** Before, a non-shift box-select explicitly cleared the selection first and the box-select update then merged `prevState.selectedElementIds` with the elements in the box, so shift+drag added to the existing selection. The PR removed the explicit clear (to keep the object stable) and also dropped the merge, building the next selection only from the box contents. Shift + box-select now discards the previously selected elements; the `shiftKey` check that still guards the (now no-op) clear makes it look handled. Context outside the diff: the earlier `if (!event.shiftKey ...)` block in the same handler and `selectGroupsForSelectedElements` semantics (needs the surrounding file).
- **Where it comes from:** real Excalidraw bug, introduced in [`49e428987`](https://github.com/excalidraw/excalidraw/commit/49e4289878), fixed in [`8af9ea3cf`](https://github.com/excalidraw/excalidraw/commit/8af9ea3cf3a10d8053cbad232be0fdf9ad3f46c9).

### #2 Cache selected elements in the scene

- **Id:** HE02. **Difficulty:** hard. **Kind:** logic edge cases.
- **Where:** `src/components/App.tsx:5422` (`const elements = this.scene.getNonDeletedElements();`) feeding `src/components/App.tsx:5470` (`this.scene.replaceAllElements(nextSceneElements)`); previously the loop iterated `getElementsIncludingDeleted()`
- **What goes wrong:** While refactoring selection lookups to the new cached `scene.getSelectedElements`, the alt/option-drag duplication path switched its source list from all elements to non-deleted elements. That list is then used to build the full next scene and passed to `replaceAllElements`, so every soft-deleted element (tombstone with `isDeleted: true` and a bumped version) is purged from the scene whenever a user alt-drags to duplicate. Undo of earlier deletions and collaboration reconciliation rely on those tombstones, so deleted elements can be resurrected or history breaks. Context outside the diff: the scene's soft-delete contract (deleted elements must stay in the element array for history and collab reconciliation), defined in Scene/history/reconcile code outside this hunk.
- **Where it comes from:** real Excalidraw bug, introduced in [`9f76f8677`](https://github.com/excalidraw/excalidraw/commit/9f76f8677b), fixed in [`8101a351d`](https://github.com/excalidraw/excalidraw/commit/8101a351dbbf269b92b525e885e4dda5cdd51c2a).

### #3 Add an initial laser pointer tool

- **Id:** HE03. **Difficulty:** medium. **Kind:** logic edge cases.
- **Where:** `src/components/App.tsx:4482-4486`; related `App.tsx:4733-4747` (`handleCanvasPanUsingWheelOrSpaceDrag` returns true whenever `viewModeEnabled`), `App.tsx:3748-3770` (`redirectToLink` reads `this.lastPointerDownEvent!`), `App.tsx:4624-4680` (`handleCanvasPointerUp` calls `redirectToLink`)
- **What goes wrong:** To avoid sending pointer state while panning, the laser PR moved the pan early-return in `handleCanvasPointerDown` above `this.lastPointerDownEvent = event`. In view mode every pointerdown is treated as a pan, so `lastPointerDownEvent` is never updated (stale or null). On pointerup, `redirectToLink` measures drag distance between `lastPointerDownEvent` and `lastPointerUpEvent`; with the stale event the distance is non-zero (or it dereferences null), so clicking an element link in view mode does nothing. Context outside the diff: `handleCanvasPanUsingWheelOrSpaceDrag` always pans in view mode, and `redirectToLink`/`handleCanvasPointerUp` depend on `lastPointerDownEvent`; both are elsewhere in the 7k-line App.tsx.
- **Where it comes from:** real Excalidraw bug, introduced in [`2e61926a6`](https://github.com/excalidraw/excalidraw/commit/2e61926a6b), fixed in [`4ea079eb8`](https://github.com/excalidraw/excalidraw/commit/4ea079eb85a65ab06baac6b4a69be69cce98fdb0).

### #5 Run actionFinalize at the end of arrow creation and drag

- **Id:** HE05. **Difficulty:** hard. **Kind:** logic edge cases.
- **Where:** `packages/excalidraw/components/App.tsx:9121-9124`; `packages/excalidraw/actions/actionFinalize.tsx` (new `data.event` branch, then falls through to the generic finalize return); `App.tsx:2279-2289` (`syncActionResult` always sets `contextMenu: null`)
- **What goes wrong:** The pointer-up handler for a selected linear element now runs `actionFinalize` unconditionally, even when nothing was dragged. Every action result with appState goes through `syncActionResult`, which forces `contextMenu: null`; when `handlePointerUp` returns the same editor, `actionFinalize` falls through to its generic branch and also resets tool/cursor and records history. On touch devices, a long-press on a selected line opens the context menu and the finger-lift pointerup immediately dismisses it, so the menu cannot be used on lines/arrows. Context outside the diff: `syncActionResult` in App.tsx (far from the hunk) clears the context menu for any action result, and the fall-through behaviour of `actionFinalize.perform`.
- **Where it comes from:** real Excalidraw bug, introduced in [`4dc205537`](https://github.com/excalidraw/excalidraw/commit/4dc205537c), fixed in [`5921ebc41`](https://github.com/excalidraw/excalidraw/commit/5921ebc416bcd52af8a39e81b4198a34006de2c8).

### #6 Capture image elements in history only after they finish initializing

- **Id:** HE06. **Difficulty:** medium. **Kind:** error handling.
- **Where:** `packages/excalidraw/components/App.tsx:10078-10103` (10089 `scheduleAction(NEVER)`, 10091 `this.scene.replaceAllElements(elements.map(...))`); callers `App.tsx:9887` (initializeImage passes `[initializedImageElement]`) and `App.tsx:10120` (addNewImagesToImageCache passes only uncached images); `packages/element/src/store.ts` (also changed)
- **What goes wrong:** `updateImageCache(elements)` receives only the image elements being cached, but when any of them errors it now calls `scene.replaceAllElements(elements.map(...))` instead of mapping over `scene.getElementsIncludingDeleted()`. The scene is therefore replaced by that subset: every other element (and every deleted tombstone) disappears. A user who pastes a very large image whose decode/resize fails sees the error toast and the whole drawing is wiped (data loss, also propagated to collaborators and local storage). Context outside the diff: what `updateImageCache` callers pass (only image elements, often a single one) and that `Scene.replaceAllElements` replaces the full element list.
- **Where it comes from:** real Excalidraw bug, introduced in [`058918f8e`](https://github.com/excalidraw/excalidraw/commit/058918f8e5), fixed in [`c6f8ef9ad`](https://github.com/excalidraw/excalidraw/commit/c6f8ef9ad26fdfc4cc535e161819dda70c4e3a72).

### #7 Fix pasting in Firefox by reading clipboard data in one pass

- **Id:** HE07. **Difficulty:** hard. **Kind:** library traps.
- **Where:** `packages/excalidraw/clipboard.ts:472-475` (new `parseDataTransferEvent`), plus the removed `getFilesFromEvent` in `packages/excalidraw/data/blob.ts` (which called `normalizeFile`, defined at `data/blob.ts:460`); consumers `packages/excalidraw/components/App.tsx:3262-3264` (paste) and `App.tsx:10489-10529` (drop: `file.type === MIME_TYPES.png/svg`, `isSupportedImageFile(file)`)
- **What goes wrong:** The old `getFilesFromEvent` passed every file through `normalizeFile`, which sets the MIME type from the `.excalidraw`/`.excalidrawlib` extension or from the image magic bytes when the browser/OS reports an empty or wrong `file.type`. The new single-pass parser returns `item.getAsFile()` raw. Drop and paste handlers branch on `file.type`, so a dropped `.excalidraw`/`.excalidrawlib` file or an image with a missing or mismatched type (common on some OS/browser combinations) is no longer recognized: it isn't loaded or inserted. Context outside the diff: `normalizeFile` in `data/blob.ts` and the fact that `DataTransferItem.getAsFile()` may yield an empty or incorrect `type` (browser semantics), plus the `file.type` checks in App's drop handler.
- **Where it comes from:** real Excalidraw bug, introduced in [`b9d27d308`](https://github.com/excalidraw/excalidraw/commit/b9d27d308e), fixed in [`414182f59`](https://github.com/excalidraw/excalidraw/commit/414182f5997be12646f2fe9881f62e277fc4627e).

## Answer key: the clean pull requests

- **[#4](https://github.com/rajeshdavidbabu/review-bakeoff-excalidraw/pull/4) Clean up SVG export and store the scene payload in a metadata element** (HEC1). Real Excalidraw commit [`36274f1f3`](https://github.com/excalidraw/excalidraw/commit/36274f1f3e). We found no later upstream fix when we picked it. CodeRabbit blocked this pull request because snapshot files were missing. That is correct for this repository: our sandbox build had left them out. The block says nothing against CodeRabbit.

## Limits

- **We built this test.** We make one of the two reviewers (Claude with our own instructions). We chose the pull requests and the bugs.
- **The new rule was written after the first results**, and then tested on the same pull requests. Its two examples come from `review-bakeoff-umami` #8 and #3. The new-rule numbers show what the rule does here, not what it would do on new code.
- **2 of the 41 bugs in the first sample were added after the reviews.** `review-bakeoff-umami` #8 and #3 (RC1 and RC2) were picked as clean. Reviewers reported problems, we checked them against the code, and both then counted as bugs. For all other bugs, the bug and its difficulty were written down before any review ran.
- **Both judges are Claude models**: Opus 5.5 with the full review, Sonnet 5.5 with an anonymous version. The tables show the first judge. A `*` marks results where the second judge gave a different answer.
- **CodeRabbit's plan changed during the test.** Its first 3 reviews ran under the limit for public repositories, then came the free trial of the Advanced plan. After the trial credits ran out on 25 December, the last 23 runs used the free plan for public repositories (all in `review-bakeoff-nuxt` and `review-bakeoff-mikro-orm`). CodeRabbit ran with default settings.
- **Our reviewer ran on Sonnet 5.5 and Opus 5.5**, on our own machine, not on GitHub. We posted the old-rule reviews afterwards. The new-rule reviews are only in the file in this repository.
- **Lockfiles and other generated files were left out.** Changes to lockfiles are missing from the pull requests in all six repositories with upstream code. In the hard tier, changes to test snapshots are missing too. CodeRabbit reported some of them as missing, which is correct. Two of its first-run blocks rest only on that: `review-bakeoff-excalidraw` #4 and `review-bakeoff-nuxt` #7.
- **Repeat runs are not equal.** CodeRabbit's runs 2 and 3 ran on the same pull request and can carry earlier findings forward. Our runs start fresh each time. CodeRabbit ran once on most pull requests, three times on 18.
- **Times were measured on different pull requests.** CodeRabbit, from request to posted review: median 5.2 minutes on the first sample (66 reviews) and 8.0 minutes on the hard tier (54 reviews). Ours, from the start of the GitHub run to the posted verdict: median 68 seconds, on 342 runs on other pull requests that are not public. No pull request has both times.
- The upstream projects are public, so both reviewers may have seen the later fixes in training data.

## Licence

Excalidraw is used under its MIT licence. The licence file and copyright notices in this repository are unchanged. This repository is not affiliated with or endorsed by the Excalidraw project. Please send contributions and bug reports about Excalidraw itself to the upstream project. CodeRabbit is a product of its owner. We are not affiliated with it.

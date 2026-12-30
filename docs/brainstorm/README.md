# Brainstorm

## Vision: explore and design a measured room

**Proposal for Aditya and the ARVR team.** Help people design a home in an empty or furnished room. Measure the room and its openings, save an editable room model, and use it for camera-free planning or live AR. The modes below are the vision and experiments, not capabilities already established.

### Two complementary modes

**Camera-free 3D planning.** After measuring the room, aim to use one or two whole-room photos and the known room dimensions to estimate the size and placement of existing furniture, without measuring each object separately. Represent the real sofa, bed and other furniture as approximate, editable 3D objects within the room. Explore and design from a Sims-like perspective, adding or moving furniture with controls or an AI request such as "add a corner table". An empty room uses the same planning model without existing furniture.

**Live AR design.** With the camera active, observe real furniture afresh and estimate its occupied space. A user could ask what kind of center table would fit near the sofa, or ask for a brown center table there. The app can suggest or place a virtual table; the real sofa should act as an obstacle so the table stops at a confirmed boundary rather than passing through it. Align a saved room to the live session only when restoring a layout, and recheck movable furniture.

**Uncertainty and fallback.** One or two photos are a goal to test, not a proven guarantee: hidden sides, occlusion and ambiguous scale may require more views or manual corrections. Show uncertain or unseen regions as unknown, not free space. Let users correct room geometry and estimated furniture or mark obstacles manually. Warn or pause when tracking or detection is unreliable; AI suggestions remain advisory until validated.

**Validation.** Test both modes in empty and furnished rooms. Compare room and furniture estimates with measurements withheld from calibration; compare one, two and multiple views. Include hidden and moved furniture, missed obstacles, false fits and false blocks, plus tracking, latency and heat on target phones. Keep the manual baseline and the staged test gates below.

### What the app can tell us today

- The [depth decision](https://github.com/AdityaHegde712/ARVR/blob/3d6c0bc83757264d2006d43793b25cf75095797c/.agent-tasks/DECISIONS.md#L14-L18) selects on-device keyframe inference and defers desktop or cloud reconstruction. [ARCore Depth is disabled](https://github.com/AdityaHegde712/ARVR/blob/3d6c0bc83757264d2006d43793b25cf75095797c/app/src/main/java/com/arvr/app/ar/ARSceneHost.kt#L244). Camera tracking is a separate capability.
- The app [checks virtual footprints and projects a point into a clearance mask](https://github.com/AdityaHegde712/ARVR/blob/3d6c0bc83757264d2006d43793b25cf75095797c/app/src/main/java/com/arvr/app/ar/ARSceneHost.kt#L438-L465). The mask uses [relative depth gradients](https://github.com/AdityaHegde712/ARVR/blob/3d6c0bc83757264d2006d43793b25cf75095797c/app/src/main/java/com/arvr/app/ar/KeyframeDepth.kt#L6). This evidence does not establish a persistent metric map of real furniture.
- The floor estimate [subtracts a fixed camera height](https://github.com/AdityaHegde712/ARVR/blob/3d6c0bc83757264d2006d43793b25cf75095797c/app/src/main/java/com/arvr/app/ar/ARSceneHost.kt#L566-L567) of [1 metre](https://github.com/AdityaHegde712/ARVR/blob/3d6c0bc83757264d2006d43793b25cf75095797c/app/src/main/java/com/arvr/app/ar/ARSceneHost.kt#L631). Vary phone height in tests before trusting placement.
- [Issue #5](https://github.com/AdityaHegde712/ARVR/issues/5) concerns virtual overlap and a grid. [PR #8](https://github.com/AdityaHegde712/ARVR/pull/8) reports pending phone validation. The cause of the [camera freeze](https://github.com/AdityaHegde712/ARVR/issues/4) remains open.

### Suggested implementation order

1. **Establish a phone baseline.** Repeat cold and warm scans on target phones with ML on and off. Record first usable frame, tracking interruptions, frame gaps and thermal state. Investigate freezes with traces. Keep manual dimension entry available if capture stalls.
2. **Make one room navigable.** Start with a rectangular room and one doorway. Confirm the floor, mark corners in order, capture openings and enter wall lengths and ceiling height. Let the user correct a top-down outline before generating walls and a walkthrough. Save measured geometry and mark unseen regions unknown. Reopen it without a camera.
3. **Test movement against confirmed obstacles.** Let the user mark a table footprint and height range. Check the whole path of a scaled, rotating item between drag samples. Stop at the last clear pose for a confirmed intersection. Explain uncertain clearances and ask for another view.
4. **Evaluate automatic detection.** Compare the manual baseline with calibrated single frames, then multiple views aligned using camera poses. Keep automatic suggestions advisory until fresh observations reliably distinguish occupied space from clear space. Pause on tracking loss. Invalidate old observations after movement or relocalization.
5. **Restore saved layouts only if needed.** Restart from three viewpoints, including a symmetric view. Check alignment against a separate landmark and recheck movable furniture. Fall back to the current session if either check fails.

### Pilot checks and stop conditions

| Question | Proposed check | When to fall back |
| --- | --- | --- |
| Is the walkthrough credible? | Repeat five captures. Compare a withheld doorway with tape measurements and return to the first corner. Try 3 cm doorway error and 5 cm closure error as provisional limits. | Ask for corrections if either limit is exceeded. These limits cannot justify a 2 cm fit decision. |
| Does a sofa fit? | Test gaps 2, 5 and 10 cm wider and narrower than the item. Include thin legs, overhangs, glass, mirrors, dark surfaces, fast turns, dim light and a moved chair. | Warn or pause if the error bound spans the gap, observations conflict or tracking fails. Missing depth never proves free space. |
| Does it hold up on a phone? | Count false fits among blocked trials, false blocks among clear trials and warnings or pauses among all trials. Report counts, drift, tail latency and heat over 15 minutes. | Keep warnings if stale data blocks movement, difficult objects appear clear or heat degrades response. Five repeats can expose failures but cannot certify reliability. |

**First decision for Aditya and Mir:** agree on the smallest gap the app should judge, the cost of a false fit versus a false block, and which phones to support. Start with the measured doorway pilot. Use its errors to decide whether automatic blocking is worth pursuing.

## Technical appendix

### Which depth experiment is worth doing?

The project records raw [0,1] input and normalization inside the graph. The [upstream Python pipeline](https://github.com/DepthAnything/Depth-Anything-V2/blob/main/depth_anything_v2/dpt.py) applies normalization itself. These can both be correct for different exports. The reported visual comparisons and benchmark scores were not independently reproduced here.

- Identify the exact TFLite export by hash and conversion record. Inspect its input range, embedded operations, output convention and runtime precision. Applying normalization twice could distort results.
- Hold precision fixed while comparing preprocessing on the same authorized inputs. Then hold preprocessing fixed while comparing FP32 and FP16. Check several known distances and evaluate on separate points and rooms.
- Add more views only if they reduce missed obstacles without unacceptable false blocks, drift or delay. Consider fine-tuning only after documenting repeatable errors on held-out rooms and agreeing on a phone resource budget.

### Where the discussion changed the proposal

**Kimi** proposed overlapping views, measured anchors and a confidence map. **Claude** pointed out that an anchor used to calibrate a room cannot independently verify it. A door is a useful reference only after measuring it. **Codex** recommended starting with editable geometry and testing depth against measurements withheld from calibration.

Kimi favored a shared coordinate system. A live session can instead use its own floor and origin. Align it to a saved room only when restoring a layout in the camera view. Even a perfect alignment cannot tell us whether someone moved the table.


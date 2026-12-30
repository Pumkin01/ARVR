# Review: Virtual Room plan

**For Aditya.** This compares your [Virtual Room plan](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md) (commit `9684af4`) with the [Brainstorm README](https://github.com/Pumkin01/ARVR/blob/0dc471db9b1d74cff156abe965b30ebd38d2278e/docs/brainstorm/README.md) (commit `0dc471d`).

**Verdict:** the safety principles are strong, and the camera-free prototype is worth building. We suggest not treating the plan as locked yet. Three things need fixing first: the test gate, the data contract and what happens to live AR.

**How this was reviewed:** Claude, Codex and Kimi each read both documents in full and reviewed them separately. Nobody ran builds, device tests or model benchmarks. The plan credits earlier rounds to Claude and GPT models, so Kimi is the only reviewer from a model family that did not help write it.

## Decisions we need from you

1. Is live AR deferred or cut? What would restart it?
2. What is the smallest gap the app should judge, and on which phones?
3. Can someone build a room by hand, with no photos and no server?
4. How many surveyed rooms can we realistically test? What may the app claim before then?
5. Can research on automatic furniture detection (A2) start before A1 is certified?
6. Is PR #8 parked? If so, how does its scan crash fix reach `main`?
7. Who owns photo capture, upload and the camera freeze noted in issue #4?

## Fix before locking

### 1. The test gate is not workable as written

*Raised by all three reviewers.*

- To claim a false-fit rate below 1%, §3.6 asks for at least 299 independent `CLEAR` trials per photo count ([L397](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L397)). At the minimum 20% yield for two photos ([L390](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L390)), that would take about 1,495 eligible trials.
- The final summary keeps "0 observed false fits" but drops the sample size ([L452](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L452)). Ten rooms could appear to pass.
- A2, which adds furniture boxes automatically, waits for A1 to pass this gate ([L452](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L452)). Estimating existing furniture is central to the README's planning mode ([L9](https://github.com/Pumkin01/ARVR/blob/0dc471db9b1d74cff156abe965b30ebd38d2278e/docs/brainstorm/README.md?plain=1#L9)).

**Suggestion:** use separate gates for draft quality, manual fit, automatic detection and release claims. Let A2 research start once A1 drafts are useful, but keep the strict gate for any `CLEAR` result.

### 2. The schema cannot hold the evidence the plan requires

*Raised by Claude and Codex.*

- The §2.2 schema has one verification length and flat floor polygons ([L147–193](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L147-L193)).
- Round 3 requires evidence by height ([L352–356](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L352-L356)), at least two withheld spans and, where height matters, a vertical check ([L362](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L362)).
- No revised schema was written, so "zero unresolved contradictions" ([L431](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L431)) does not hold yet.

**Suggestion:** publish the revised schema, the `RoomProposal` contract and shared test fixtures before PR-A1. Include how a hand-measured room earns `CLEAR`.

### 3. Live AR has no path back

*Raised by all three reviewers.*

- The README describes camera-free planning and live AR as complementary modes ([L7–11](https://github.com/Pumkin01/ARVR/blob/0dc471db9b1d74cff156abe965b30ebd38d2278e/docs/brainstorm/README.md?plain=1#L7-L11)).
- The plan freezes `ar/` ([L442](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L442)). Live obstacle detection and restoring a saved room in AR appear in neither the schedule nor the non-goals ([L454–456](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L454-L456)).

**Suggestion:** list both as deferred, with a clear condition for restarting them.

## Other gaps

| Gap | Plan | README | Raised by |
| --- | --- | --- | --- |
| Phone testing covers frame time, but not the 15-minute heat test or the camera freeze. | [L130](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L130), [L384–399](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L384-L399) | [L22](https://github.com/Pumkin01/ARVR/blob/0dc471db9b1d74cff156abe965b30ebd38d2278e/docs/brainstorm/README.md?plain=1#L22), [L26](https://github.com/Pumkin01/ARVR/blob/0dc471db9b1d74cff156abe965b30ebd38d2278e/docs/brainstorm/README.md?plain=1#L26), [L38](https://github.com/Pumkin01/ARVR/blob/0dc471db9b1d74cff156abe965b30ebd38d2278e/docs/brainstorm/README.md?plain=1#L38) | All three |
| The smallest gap is never decided. The 50 mm margin sets it only by implication. | [L364](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L364) | [L36](https://github.com/Pumkin01/ARVR/blob/0dc471db9b1d74cff156abe965b30ebd38d2278e/docs/brainstorm/README.md?plain=1#L36), [L40](https://github.com/Pumkin01/ARVR/blob/0dc471db9b1d74cff156abe965b30ebd38d2278e/docs/brainstorm/README.md?plain=1#L40) | All three |
| Photos alone are promised to give an editable draft, but registration can fail and the server can be offline. Manual entry should be a real fallback. | [L97](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L97), [L435](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L435) | [L26](https://github.com/Pumkin01/ARVR/blob/0dc471db9b1d74cff156abe965b30ebd38d2278e/docs/brainstorm/README.md?plain=1#L26) | Claude, Codex |
| The benchmark uses `data/my_room/`, but `data/` is gitignored, so Mir cannot reproduce it. | [L447](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L447) | – | Claude, Codex |
| The 50% overlap rule limits two photos to about 1.5 camera views, and five to about 3. Much of the room may never be seen. | [L380](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L380) | [L13](https://github.com/Pumkin01/ARVR/blob/0dc471db9b1d74cff156abe965b30ebd38d2278e/docs/brainstorm/README.md?plain=1#L13) | Claude |
| The 50 mm clearance seems to rule out `CLEAR` for a sofa placed against a wall. | [L364](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L364), [L374](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L374) | – | Claude |
| Recording camera pose with photos needs ARCore work, but `ar/` is frozen except for crash fixes. No step or owner covers capture. | [L104](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L104), [L225](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L225), [L442](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L442) | – | Claude |
| The README measures the room first, then tries one or two photos. The plan starts from two to five photos and has no single-photo test. | [L434](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L434) | [L9](https://github.com/Pumkin01/ARVR/blob/0dc471db9b1d74cff156abe965b30ebd38d2278e/docs/brainstorm/README.md?plain=1#L9), [L15](https://github.com/Pumkin01/ARVR/blob/0dc471db9b1d74cff156abe965b30ebd38d2278e/docs/brainstorm/README.md?plain=1#L15) | Claude, Codex |
| A 5 × 4 × 2.5 m room contains 6.25 million 20 mm cells. No storage or memory limit is set. | [L352](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L352) | – | Codex |
| The README's depth-model preprocessing and precision comparisons have no successor. | – | [L46–50](https://github.com/Pumkin01/ARVR/blob/0dc471db9b1d74cff156abe965b30ebd38d2278e/docs/brainstorm/README.md?plain=1#L46-L50) | Codex |
| Nobody has tested whether users will tape two spans plus a height. | [L362](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L362) | – | Kimi |
| Nothing checks early on that catalogue sizes match the real products. | [L376](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L376), [L395](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L395) | – | Kimi |

## Quick cleanups

- Mark §1 as superseded. It still shows the first schema and "6–12 photos" ([L26–59](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L26-L59)).
- Delete Final §4 ([L458–459](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L458-L459)). `.gitignore` already allows the plan file.
- Make PR #8's status consistent. `DECISIONS.md` #7 says it is parked, while the plan's first step is to test it, then merge or park it ([L446](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L446)).
- On our side, the README still says desktop and cloud reconstruction is deferred ([L19](https://github.com/Pumkin01/ARVR/blob/0dc471db9b1d74cff156abe965b30ebd38d2278e/docs/brainstorm/README.md?plain=1#L19)). `DECISIONS.md` #7 has replaced that, so the README needs an update.

## Where the reviewers disagreed

- **Live AR:** Kimi ranked this first and said it was dropped without a decision record. Codex saw a deliberate scope choice. `DECISIONS.md` #7 does record the freeze, but not a way back.
- **Starting A2:** Codex wants research to begin before certification. Kimi praised the staged gate. The suggestion in section 1 keeps both: early research, strict claims.
- **Fit with the README:** Kimi said the plan follows the README's safety stance. Codex said it changes the product priorities. Both hold: the safety stance carried over, but the scope did not.

## Still untested

- Whether the reconstruction models fit in the roughly 5.2 GiB of free GPU memory ([L275](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L275)).
- Every accuracy threshold. The plan itself says these are proposals ([L386](https://github.com/AdityaHegde712/ARVR/blob/9684af4ba2783601a108baa33d599410e011e2af/.agent-tasks/VIRTUAL_ROOM_PLAN.md?plain=1#L386)).
- Licence terms. The model pages list [MapAnything](https://huggingface.co/facebook/map-anything-apache) as Apache 2.0 and [VGGT-1B-Commercial](https://huggingface.co/facebook/VGGT-1B-Commercial) as gated under its own licence. No reviewer read the full terms.

## What the plan gets right

- Unseen space stays unknown, and false blocks are preferred to false fits.
- The measurement that sets the scale cannot also verify it.
- Movement is checked along the whole path, not only at the end.
- Manual edits are protected, and privacy rules apply before any upload.
- The claims we checked against the code were almost all accurate, including the camera and ARCore gates, the 0.35 m overlap circle and the 2.19 m sofa.

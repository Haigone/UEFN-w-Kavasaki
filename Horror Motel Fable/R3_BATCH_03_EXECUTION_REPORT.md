# R3 BATCH 03 — EXECUTION REPORT (part 1: tasks that need no human player)

Date: 2026-11-23. Build: UEFN 43.10, project MotelHorrorFable, map MotelHorrorFable. Base revision: `e748864` (batch 02). Executor: Claude, through the UEFN MCP only (no external scripts or tools).

Previous batch: [R3_BATCH_02_EXECUTION_REPORT.md](R3_BATCH_02_EXECUTION_REPORT.md). Batch 03 plan: section 11 of that report.

## 1. Summary

| Task | Result |
|---|---|
| QA-B03-03 re-run scripted ESCAPE and NEW GUEST after the batch 02 hooks | **COMPLETED** — ESCAPE PASS (run 11). NEW GUEST first FAILED step T20a (run 12), which exposed **R3-DEF-001**; fixed (R3-DEC-025) and passed (runs 13 and 15). THE TRUTH re-run as regression: PASS (run 14). 0 Verse runtime errors in all runs |
| PERF-B03-01 server frame time and UObject count | **PARTIAL** — strong evidence that the 33.4 ms server frame is a fixed 30 Hz tick, not load; island memory 16.8 MB of 300 MB. Empty-template baseline still NOT RUN |
| QA-B03-01 human solo play-through | NOT RUN — needs a human player |
| QA-B03-02 2P/4P, disconnect/rejoin | NOT RUN — needs more clients |
| R3-DEC-026 THE GUEST navigation choice (owner: "choose the best gameplay") | **DECIDED** — hybrid Guest built and tested (runs 17–21); navmesh fragmented for the only allowed agent, so THE GUEST stays on the authored route; hybrid kept off behind `GuestNavHybrid`; run 22 THE TRUTH PASS. See [R3_PROP_001_NPC_NAVIGATION_PROPOSAL.md](R3_PROP_001_NPC_NAVIGATION_PROPOSAL.md) §8 |
| R3-PROP-001 Phase 1 (owner-approved, run in this project) | **PARTIAL** — UEFN nav override + bounds pass validation; NPC navigates the ground floor (5/12 legs incl. a 40 m walk); the 1.2 m R2.3 stair flights are too narrow for the UEFN agent, so floor-to-floor FAIL; level restored to the waypoint baseline, run 16 regression PASS. See [R3_PROP_001_NPC_NAVIGATION_PROPOSAL.md](R3_PROP_001_NPC_NAVIGATION_PROPOSAL.md) §7 |
| R3-PROP-001 NPC navigation proposal | **COMPLETED (proposal)** — new test: the engine nav config is also refused by validation (18 disallowed references); installed templates checked; two-phase plan awaiting owner decision. See [R3_PROP_001_NPC_NAVIGATION_PROPOSAL.md](R3_PROP_001_NPC_NAVIGATION_PROPOSAL.md) |
| ART-B03-01, AUD-B03-01, LD-B03-01 | Not started; unchanged blockers (section 6) |

## 2. Defect found: R3-DEF-001 — THE NEW GUEST committed without a separate confirmation

**Spec:** [ENDING_DESIGN_SPEC.md](ENDING_DESIGN_SPEC.md) §THE NEW GUEST says "present invitation; if every connected eligible player explicitly accepts, commit". [ENDING_IMPLEMENTATION_SPEC.md](ENDING_IMPLEMENTATION_SPEC.md): "The resolver presents the invitation and requires unanimous explicit affirmative confirmation". A decline must not commit it.

**Observed (run 12, `evidence/B03/B03_run12_NEWGUEST_T20a_FAIL.log`):** the first press of `ACCEPT THE ROOM` showed the invitation *and* cast the vote in the same call. In solo the quorum was then met at once and `ending=3` was set before the player had seen the invitation or could press `LEAVE THE KEY`. T20a printed `expect ending=0` and got `ending=3`.

**Batch 01 correction:** the same wrong value is in `evidence/GATE_E_selftest_run4_NEW_GUEST_verse_output.log` (T20a `ending=3`). [R3_BATCH_01_EXECUTION_REPORT.md](R3_BATCH_01_EXECUTION_REPORT.md) row "4 | THE NEW GUEST | decline with LEAVE THE KEY keeps ending=0" was recorded as PASS by mistake. The test pressed ACCEPT before DECLINE, so the decline could never be tested. That historical row is kept and corrected here; it is not deleted.

**Fix (R3-DEC-025):** `motel_player.InviteSeen`. The first `ACCEPT THE ROOM` press only shows the approved invitation text (it already ends with `ACCEPT THE ROOM / LEAVE THE KEY`). A second press is the explicit acceptance and casts the vote. `LEAVE THE KEY` clears the player's vote and `InviteSeen`; `ClearVotes()` clears `InviteSeen` for everyone. No new UI string was added (UI_STRING_TABLE stays at 100 rows). ESCAPE and THE TRUTH paths are unchanged.

**Self-test change:** T20a now checks "invitation shown, not accepted" (ending 0); T20b checks the decline (ending 0); T20c checks the invitation shown again (ending 0); T20d accepts (ending 3). The stale J01 text "docs 9" now says "docs 8 because the script skips the Room 04 transcript" (8 was already the expected value in batch 02).

Files: `uefn_source/verse/motel_game_manager.verse` (CastVote, ClearVotes, motel_player, SelfTestRun).

## 3. Scripted regression runs (play-in-client, 1 client, SelfTest on)

| Run | Ending | Result | Evidence |
|---|---|---|---|
| 11 | ESCAPE (SelfTestEnding 1) | PASS — T00–T20, F01–F08, J01–J02, L01–L03; `ENDING COMMITTED: ESCAPE (Ending=1)` | [evidence/B03/B03_run11_ESCAPE.log](evidence/B03/B03_run11_ESCAPE.log) |
| 12 | NEW GUEST (3), old code | **FAIL at T20a** (R3-DEF-001); the ending itself committed | [evidence/B03/B03_run12_NEWGUEST_T20a_FAIL.log](evidence/B03/B03_run12_NEWGUEST_T20a_FAIL.log) |
| 13 | NEW GUEST (3), fix + extra toast | PASS — T20a/b/c ending 0, T20d ending 3; `ENDING COMMITTED: THE NEW GUEST (Ending=3)` | [evidence/B03/B03_run13_NEWGUEST_fixed.log](evidence/B03/B03_run13_NEWGUEST_fixed.log) |
| 14 | THE TRUTH (2), fixed code | PASS — T20 ending 2, T21 audit 1; `ENDING COMMITTED: THE TRUTH (Ending=2)` | [evidence/B03/B03_run14_TRUTH.log](evidence/B03/B03_run14_TRUTH.log) |
| 15 | NEW GUEST (3), final committed code (extra toast removed) | PASS — T20a/b/c ending 0, T20d ending 3; `ENDING COMMITTED: THE NEW GUEST (Ending=3)`; 0 runtime errors | [evidence/B03/B03_run15_NEWGUEST_final.log](evidence/B03/B03_run15_NEWGUEST_final.log) |

Verse build after every change: 0 errors, the same 13 deprecation warnings as batch 02. Client log during run 11: only Fortnite start-up messages (hotfix parsing, GfeSDK, Razer Chroma, locker config); none from the project.

What these runs prove: the logic and runtime API path of all three endings on the current build. What they do not prove: walking, collision, readability, timing or fairness for a human, or any multiplayer rule. Those stay NOT RUN (QA-B03-01/02).

Code versions: run 11 used the batch 02 code (before R3-DEF-001 was fixed); runs 13 and 14 used the fix plus a temporary toast; run 15 is the exact committed source. ESCAPE was not re-run on the final source. The fix touches only the NEW GUEST/decline branches of `CastVote` and the reset in `ClearVotes`, and the ESCAPE commit path does not call either, so the risk is low but it is not measured. After the runs, `SelfTest` was set back to false and `SelfTestEnding` to 2, and the project was saved.

## 4. Performance — PERF-B03-01 (PARTIAL)

Spatial Profiler during run 14, server source acquired and sampled for the whole run. Raw data: [evidence/B03/B03_spatial_profiler.json](evidence/B03/B03_spatial_profiler.json).

| Metric (server) | Median | Min | Max | Samples | Budget |
|---|---:|---:|---:|---:|---:|
| Frame time | 33 395 µs | 33 344 µs | 251 409 µs (match restart) | 3475 | 16 667 µs |
| UObjects | 1 718 957 | 1 707 781 | 1 719 986 | 3475 | 1 800 000 |
| Memory | 6.24 GB | 6.19 GB | 6.25 GB | 3475 | 7.68 GB |
| Actors | 1511 | 824 (restart) | 1511 | 3475 | 10 000 |

Findings:
1. **Server frame time is a fixed tick, not load.** In a 45 s window during gameplay (self-test, THE GUEST chase, VFX, audio), 1315 samples sat between 33 344 and 33 420 µs, a spread of 76 µs, at about 29.2 samples per second. Batch 02 gave the same result (33 395–33 414 µs over 1256 samples). A CPU-bound server varies with load. A constant 1/30 s per frame is the signature of a 30 Hz capped server tick. The single 251 ms sample matches the match restart (actor count dropped to 824 at the same time). The profiler offers no server game-thread metric that would separate work time from idle time.
2. **The island's own memory is small.** The editor's memory calculation for this push: `peak=16766537 threshold=314572800`, i.e. 16.8 MB of the 300 MB island budget (5.3 %) (`UnrealEditorFortnite.log`, 2026-11-23 10:06:43).
3. **The UObject count (95 %) is mostly the Fortnite server itself.** The server loads 4185 built-in game-feature plugins; the island adds 1511 actors. This is an inference: without an empty-template baseline the split is not measured.
4. **Client numbers from this session are not valid.** The client window was in the background and hidden, and Fortnite then caps its frame rate (median 33.3 ms, GPU 3.9 ms). The batch 02 foreground figures (8.3 ms frame, 2.1 ms GPU) remain the client reference.

Still NOT RUN: an empty UEFN template island on the same machine for the server baseline (needs a second project, i.e. closing this one); a client memory snapshot; console/mobile targets. Status: **PARTIAL**. Server frame time is no longer treated as a defect, but it is not signed off until the baseline exists.

## 5. Decisions

| ID | Decision | Rationale |
|---|---|---|
| R3-DEC-026 | THE GUEST ships on the authored-waypoint route; the hybrid NPC-driven chase stays in code with `GuestNavHybrid=false` | Runs 17–21: with the only UEFN-allowed agent (42 cm radius) the R2.3 navmesh is fragmented (stair, balconies, doorways); navigated movement paused, crawled or deadlocked, while the route is continuous on both floors. No geometry change |
| R3-DEC-025 | THE NEW GUEST uses two steps per player: the first ACCEPT press shows the invitation, the second accepts; LEAVE THE KEY resets both | ENDING_DESIGN_SPEC / ENDING_IMPLEMENTATION_SPEC require the invitation to be presented before an explicit affirmative confirmation, and a decline must not commit. Uses only the approved invitation text; no new strings, no story change |

## 6. Blockers (unchanged unless noted)

| ID | Status |
|---|---|
| R3-BLK-001 THE GUEST final mesh/rig/animations | BLOCKED — external production per [GUEST_PRODUCTION_PACKAGE_R3.md](GUEST_PRODUCTION_PACKAGE_R3.md) |
| R3-BLK-002 Audio (phone ring, VO, desk bell, foley) | PARTIAL — needs owner-sourced or original recordings |
| R3-BLK-004 2P/4P, disconnect/rejoin | NOT RUN — one client only |
| R3-BLK-005 Human walk-through, legibility, fairness | NOT RUN |
| R3-BLK-008 Performance | PARTIAL — server tick explained (section 4), baseline missing |
| R3-BLK-010 NPC navigation | CLOSED by decision R3-DEC-026 — supported UEFN navigation works but is fragmented in R2.3; authored-waypoint Guest kept ([R3_PROP_001_NPC_NAVIGATION_PROPOSAL.md](R3_PROP_001_NPC_NAVIGATION_PROPOSAL.md) §8) |

## 7. Next dependency-ready tasks

1. QA-B03-01 / QA-B03-02 — need a human player and extra clients (owner or testers). When a tester runs NEW GUEST, check that the invitation is readable before the second press.
2. PERF-B03-01 baseline — empty template island on the same machine; done when the editor can be switched to a second project without risk to this one.
3. R3-PROP-001 — proposal written; Phase 1 (separate throw-away test project) starts only on owner decision PROP-001-D1.
4. ART-B03-01 / AUD-B03-01 — need external source files.

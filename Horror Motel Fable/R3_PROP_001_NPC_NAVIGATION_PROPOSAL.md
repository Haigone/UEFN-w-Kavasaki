# R3-PROP-001 — NPC NAVIGATION FOR THE GUEST (owner proposal)

Status: **PHASE 1 RUN (2026-11-23) — owner approved Phase 1 and directed it to run in this same project, not a new one. Result: PARTIAL. See §7.** The level was returned to the waypoint baseline afterwards.
Date: 2026-11-23. Build: UEFN 43.10. Project: MotelHorrorFable (map `MotelHorrorFable`). Blocker: R3-BLK-010.
Authority: [CLAUDE_CANONICAL_EXECUTION_BRIEF_R3.md](CLAUDE_CANONICAL_EXECUTION_BRIEF_R3.md) §4 GATE D/F and §6 ("NPC navigation failure: authored waypoint patrol…"), [CLAUDE_AUTONOMOUS_EXECUTION_ADDENDUM_R1.md](CLAUDE_AUTONOMOUS_EXECUTION_ADDENDUM_R1.md) §3 (owner approval needed for changes to approved structure and for anything irreversible), [MONSTER_AI_BEHAVIOUR_SPEC.md](MONSTER_AI_BEHAVIOUR_SPEC.md), [UEFN_FEATURE_COMPATIBILITY_MATRIX_R1.md](UEFN_FEATURE_COMPATIBILITY_MATRIX_R1.md).

## 1. Problem

THE GUEST is a prop that Verse moves along 25 authored waypoints (R3-DEC-006/015). The spec fallback allows this, and the game is playable with it. It cannot path around players, choose its own route, or use the NPC Spawner perception/behaviour. A real NPC needs a navigation mesh, and this map has none.

## 2. Evidence (what was tested)

| # | Test | Result | Evidence |
|---|---|---|---|
| 1 | NPC Spawner + Verse `NavigateTo` over 12 legs (ground, stair, balconies) with the map as created | Spawns; every leg `Unreachable` in < 0.1 s | `evidence/GATE_D_npc_navigation_proof_verse_output.log` (batch 01) |
| 2 | World Settings → `AthenaNavSystemConfig` (Fortnite) | Editor generates `FortNavMesh` / `FortNavigationGraph`; UEFN validation refuses them; reverted | Batch 01 report R3-DEC-015 |
| 3 | World Settings → `NavigationSystemModuleConfig` (engine) + `NavMeshBoundsVolume` over the site (batch 03) | Editor generated 18 navigation-data actors of 17 Fortnite classes (`AthenaNavMesh*`, `J*NavMesh`, `FortNavMesh` ×2, `FortNavigationGraph`, height-map data, `BCMultiNavFlying`). Validation refused **18 class references**: those 17 classes plus `NavMeshBoundsVolume` itself; also refused overrides of `AgentRadius`/`AgentHeight`. Reverted (§2.1) | [evidence/B03/B03_navtest_validation.log](evidence/B03/B03_navtest_validation.log) |
| 4 | Navigation config of the level templates installed with UEFN 43.10 (read-only load) | `/ValkyrieFortnite/Maps/EditorTemplates/Blank` and `/Simple`: **`NullNavSysConfig`** (same as this map). `/CR_Legacy/.../FlatGrid_Island_105x105`: `AthenaNavSystemConfig`. `/CR_Legacy/Playgrounds/.../Temperate_Island_60x60_Empty` and `/CR_Legacy/.../Hubs/Hub_Empty_P`: `NavigationSystemModuleConfig` | this report |
| 5 | Nav Modifier and AI Patrol Path devices (batch 02) | Exist, but do nothing without a nav system | Batch 02 report B02-07 |

**Conclusion:** within this project, the editor tools cannot enable navigation that passes validation. Every route the editor offers creates actors that the UEFN asset-reference policy forbids. The one unexplored route: the legacy Creative island templates ship with a nav configuration already set. It is **unverified** whether a project created from one of them (a) passes validation, because the template's own nav setup may be accepted where a user-added one is not, and (b) gives the NPC Spawner a working runtime navmesh over custom geometry built on top.

### 2.1 Reversal of test 3

Launching a session saves the level first, so reloading from disk did not undo the test. I reverted it by hand: deleted the generated nav actors (none existed before the test; nothing tagged `R3_*` was touched), set `NullNavSysConfig` again, and set `NpcNavProof` back to false. Result: 655 actors (same tag counts as batch 02: 236 greybox, 169 props, 160 devices, 51 dressing, 2 furnish, 2 exterior), 0 nav actors. The next push **passed validation** and reached matchmaking. Saved.

## 3. Options

### Option A — keep the waypoint Guest permanently
- **Cost/risk:** none; this is the current build. The brief §6 fallback allows it.
- **Limits:** the Guest cannot react to player position beyond its scripted chase steps. It passes through props if a route node is badly placed, so routes stay hand-checked (R3-DEC-024). No NPC Spawner perception.
- **Release impact:** GATE D records navigation as "fallback, not systemic chase", and the store description must not promise one.

### Option B — two-phase test, then migration (recommended path to a real NPC)

**Phase 1 — throw-away navigation proof (no change to this project).**
1. Close the current UEFN session cleanly, saving first. Create a new UEFN project from a legacy island template with navigation; first candidate `Temperate_Island_60x60_Empty` (engine nav config, small and empty), second `FlatGrid_Island_105x105`.
2. In that test project only: build a test box from the same greybox tools, with one 0.9 m door, one straight stair matching STAIR_PLAN_R2 (rise/run), a 1.2 m balcony strip and a 2.6 m-tall agent target.
3. Place an NPC Spawner and run the same Verse `NavigateTo` legs as the batch 01 proof.
4. Push and record validation, the reached/unreachable result per leg, and any agent-size limits. The Guest is 2.6 m, and the default agents may not fit a 2.1 m door head, so record the actual agent sizes offered.
5. Deliver a short report. Delete nothing in MotelHorrorFable.

Acceptance for Phase 1: validation PASS **and** at least the door and stair legs `Reached`. If not, the route is closed and Option A becomes final.

**Phase 2 — migration (only if Phase 1 passes and the owner approves again).**
1. In a new project from the proven template, rebuild the R2.3 geometry from the repository CSVs with `tools/uefn/build_greybox.py`, which uses the same coordinates. No R2.3 dimension changes. Clear any template terrain that intersects the site footprint; site datum Z = 386 is kept by offsetting the build if needed.
2. Re-place props, dressing, devices and audio/VFX with the existing tools (`place_props.py`, `place_devices.py`, `audio_map.py`, `vfx_map.py`), copy the Verse source, re-wire (148 bindings), and set island settings as recorded in the batch 01 report.
3. Re-run every batch 01–03 check: door zones, button reach, walls, overlaps, stair, the three scripted endings, validation and the profiler. Then swap the waypoint Guest for the NPC behind a flag (`NpcNavProof` already exists) and keep the waypoint Guest as runtime fallback.
4. MotelHorrorFable stays untouched as the rollback project until the owner accepts the migrated one.

**What changes for the owner in Phase 2:**
- It is a different UEFN project with a new project ID, so the island code and link do not carry over.
- The sky and backdrop come from the template, and the lighting/fog island settings are re-applied.
- The R2.3 geometry is rebuilt at the same coordinates, not redesigned. It must still be re-accepted in the editor (GATE C) because it is a new build.

**Effort:** Phase 1 is about one working session. Phase 2 is about one to two batches, mostly re-running checks, because placement is scripted.
**Risks:**
- The template's nav may also be refused, which ends the route at Phase 1 at no cost.
- The navmesh may not cover thin balconies or the stair at the Guest's 2.6 m height.
- Template content may need cleaning.
- Phase 2 may surface placement drift; the scripted checks would catch it.

### Option C — wait for Epic support
Watch UEFN release notes for a supported way to enable navigation on Blank/Simple maps, then repeat test 1. This costs nothing but has no date, and it does not block the rest of the work.

## 4. Recommendation

1. **Approve Phase 1 of Option B now.** It only creates a separate test project and leaves the current game untouched.
2. Keep Option A as the shipping baseline until Phase 1 and Phase 2 both pass.
3. Decide Phase 2 separately, after the Phase 1 report.

## 5. Decision requested (owner)

| ID | Question | Options |
|---|---|---|
| PROP-001-D1 | May the executor close the current UEFN session and create a separate test project from a legacy island template for the navigation proof? | Approve Phase 1 / Keep waypoint Guest (Option A final) / Wait (Option C) |
| PROP-001-D2 | (Only after Phase 1 PASS) Migrate the game into a new project built from that template, with a new island code, rebuilding R2.3 at the same coordinates? | Approve / Reject |

## 6. Sintesi per il proprietario (IT)

- **Situazione:** nel progetto attuale non si può attivare la navigazione dell'NPC. Ho provato tutte le strade che l'editor offre, l'ultima oggi, e UEFN le rifiuta tutte alla convalida (18 riferimenti non consentiti). Ho annullato la prova e il progetto convalida di nuovo.
- **L'unica strada rimasta:** i modelli di isola "legacy" di UEFN (per esempio Temperate 60×60 e FlatGrid 105×105) nascono con la navigazione già configurata. Non so ancora se superano la convalida e se l'NPC riesce davvero a camminare su porte e scale.
- **Proposta:** prima una prova in un progetto separato e usa-e-getta (Fase 1), senza toccare il gioco attuale. Solo se riesce, una seconda decisione per spostare il gioco in un nuovo progetto (Fase 2). Lo spostamento cambia il codice dell'isola ma mantiene la geometria R2.3 alle stesse coordinate.
- **Senza approvazione:** THE GUEST resta sul percorso a tappe, come previsto dalla specifica.

## 7. Phase 1 result (2026-11-23, same project)

**Owner direction:** "fallo nello stesso progetto senza crearne un altro". Phase 1 therefore ran in `MotelHorrorFable` on the real R2.3 geometry, not in a throw-away project. Every added actor was tagged `R3_NAVTEST` and removed afterwards.

### 7.1 Supported route found

UEFN 43.10 ships its own navigation classes, which pass validation where the engine/Athena ones do not:

| Piece | Class | Role |
|---|---|---|
| Nav config override (actor) | `/Script/FortniteAI.UEFNNavSystemConfigOverride` | Turns navigation on for the level without touching the world settings' `NullNavSysConfig` |
| Nav bounds | `/Script/FortniteAI.UEFNNavMeshBoundsVolume` | Area to build (test: 100 × 100 × 16 m over the site) |
| Generated data | `/Script/FortniteAI.UEFNNavMesh_Medium` (agent `UEFNMedium`: radius 42 cm, height 150 cm, max step 64 cm, max slope 44.5°, cells 38/24/19 cm, runtime generation DYNAMIC) | Navmesh |
| Optional flag | `FortWorldSettings.bUseAutomaticUGCNavigation` | Was tried on top; no visible difference in the results |

Validation: **PASS** with these actors (no disallowed references), unlike tests 2–3 in §2.

### 7.2 NPC proof (NPC Spawner + Verse `NavigateTo`), runtime

Raw log: [evidence/B03/B03_PROP001_phase1_npc_navigation.log](evidence/B03/B03_PROP001_phase1_npc_navigation.log).

| Run | Setup | Reached |
|---|---|---|
| 1 | override + bounds, proof waits 2 s after spawn | 0/12 (all `Unreachable` in 0.03 s) |
| 2 | + proof waits 30 s before spawn | 0/12 |
| 3 | + `bUseAutomaticUGCNavigation` | 0/12 |
| 4 | + 15 s after spawn and two 3 m legs | **2/14**, both 3 m legs reached; repeated identically in run 5 |
| 6 | + the five scripted doors opened, NPC teleported out of U-SERVICE to the stair foot, 10 s wait | **5/12 + 2/2 near legs** |
| 7 | same as 6 (match restarted) | 5/12 + 2/2, identical leg by leg: repeatable |

Regression after the reversal: scripted THE TRUTH run 16 PASS (T00–T21, `ENDING COMMITTED: THE TRUTH`), 0 Verse runtime errors, validation PASS ([evidence/B03/B03_run16_TRUTH_after_navtest_revert.log](evidence/B03/B03_run16_TRUTH_after_navtest_revert.log)).

Why runs 1–5 failed on long legs: the `GUEST NPC SPAWNER` stands inside **U-SERVICE** (design ≈ 42.5, 55.5), the sealed room with no door (GEO-A18). Nothing outside it is reachable from there, which is correct. Tiles also need time to build around the NPC after it spawns.

Run 6 per leg:

| Leg | Result |
|---|---|
| near 3 m S / N (inside U-SERVICE) | Reached / Reached |
| stair foot | Reached |
| landing (+1.8 m) | Reported Reached, but the NPC stayed at ground height (Z 463): it stopped below the landing, not on it |
| upper landing, north balcony, east balcony N, east balcony S, west balcony S, back to stair top | **Unreachable** |
| back to ground | Reached |
| reception | Reached |
| storage | Unreachable (route blocked; cause not isolated) |
| east corridor | **Reached after a 17.6 s walk across the ground floor** |

### 7.3 Why the stair fails (editor diagnosis)

- Navmesh projection on every step and on the landing of STAIR-01: **none**. It starts only at east-flight step 8 and the nosing, which is the upper floor edge.
- Each flight is 1.20 m wide between the rail and the central divider (R2.3 STAIR_PLAN_R2), about 1.26 m clear. The `UEFNMedium` agent erodes 42 cm from each side, which leaves about 42 cm. At the 38 cm cell size used for this area that is about one cell, and it is discarded.
- Step rise (18 cm) and slope (33°) are well inside the agent limits (64 cm, 44.5°), so the problem is width, not height.
- The bounds volume exposes no resolution setting. The UEFN **Nav Modifier** device offers only BLOCK / AVOID, so the finer 19–24 cm cells cannot be forced on the stair.

### 7.4 Conclusion

| Gate D item | Result |
|---|---|
| Supported navigation in this project | **PASS** (UEFN override + bounds; validation PASS) |
| Ground-floor NPC navigation | **PASS** (5 legs incl. a 40 m walk) |
| Upper-floor navmesh exists | PASS (projections at Z ≈ 748) |
| Stair traversal (floor to floor) | **FAIL** — 1.2 m flights too narrow for the only UEFN agent |
| Visible character for THE GUEST | still BLOCKED (spawner uses the default Fortnite character; R3-BLK-001) |

A fully navigating Guest on both floors is **not** possible with the approved R2.3 stair. Paths forward, all for the owner:

1. **Hybrid Guest (no geometry change):** NPC navigation on each floor; floor changes are scripted while the Guest is out of every player's sight (the brief forbids teleporting a visible NPC). Still needs the custom character (ART-B03-01), so the waypoint Guest stays until then.
2. **R2.4 stair proposal:** widen each flight to at least 1.60–1.70 m clear, or replace the dog-leg with a single wider flight. This changes approved structure and needs a separate owner approval.
3. **Keep the waypoint Guest** (current baseline). The ground-floor result is still useful later for patrol/investigate behaviour.

### 7.5 Reversal and state after the test

- The level was restored by hand after run 6. Removed: `R3 NAVTEST config override`, `R3 NAVTEST bounds`, `UEFNNavMesh_Medium-UEFNMedium`, `R3 NAVTEST stair nav modifier`.
- `bUseAutomaticUGCNavigation` = false, `NpcNavProof` = false, world settings still `NullNavSysConfig`; 655 level actors.
- No external actor file references the test classes; island settings unchanged (02:00, 40 %, fog 20 % black).
- The improved proof routine (spawn wait, U-SERVICE near legs, door opening, move to stair foot) stays in Verse and only runs with `NpcNavProof`.

### 7.6 Incident during Phase 1

While trying to bring the editor window to the front, `open_application` started a **second** UEFN instance. While closing it, I clicked the MotelHorrorFable tile by mistake (the window had moved), cancelled that load, and then closed with its X a window that turned out to be the **original** editor (`QUIT_EDITOR`, clean exit, nothing unsaved: everything had been saved just before). The second instance exited by itself. UEFN was restarted on MotelHorrorFable, and the level was verified identical (655 actors, same tag counts, flags). One leftover nav actor file from §2 test 3 (`UEFNNavMesh_Medium`, which was not loaded in the level) was deleted by the next save.

## 8. Owner direction and decision R3-DEC-026 (2026-11-23)

Owner direction: "scegli tu la migliore per ottenere il gameplay più bello possibile" (choose the option that gives the best gameplay). Option 2 (R2.4 wider stair) was not taken: it changes approved R2.3 structure, and runs 17–21 show that a wider stair alone would not be enough (see below). Option 1 (hybrid Guest) was built and tested in this project; option 3 (authored-waypoint Guest) was then kept on evidence.

### 8.1 What was built

`motel_game_manager.verse`, R3-DEC-026, behind `@editable GuestNavHybrid` (default **false**):
- `GuestSpawner` spawns one NPC 20 s after the match starts. The NPC is hidden (`fort_character.Hide()`) and invulnerable (`SetVulnerability(false)`).
- The visible `GuestProp` follows the NPC every 0.15 s (`MoveTo`). Only the hidden NPC is ever teleported, which keeps the rule that a visible Guest is never teleported.
- Final version (v4): patrol stays on the authored route. A chase on the ground floor syncs the NPC to the Guest and re-targets the player once a second with `NavigateTo`. Two failed or no-progress steps hand the chase back to the authored route for 6 s.
- Self-test additions (`SelfTestGuestNav`, QA only): N01 counters, N02 patrol soak with the tester hidden, and N03 navigated chase from 6–11 m.

### 8.2 Runs 17–21 (UEFN nav override + 100 × 100 × 16 m bounds added for the runs; [evidence/B03/B03_run17-21_hybrid_guest_evaluation.log](evidence/B03/B03_run17-21_hybrid_guest_evaluation.log))

| Run | Version | Observation |
|---|---|---|
| 17 | v1: navigation on both floors, `NavigateTo` re-issued every 0.6 s | THE TRUTH PASS; navigation never progressed (3 syncs, 3 fallbacks) |
| 18 | v1 + soak | **Deadlock**: Guest stood still for 90+ s at the stair-top landing (node 44, off the navmesh); fixed by counting "no progress" as stuck |
| 19 | v2 | Upper balconies: every attempt moved one cell (≈38 cm) and stopped, 14 fallbacks in 105 s; west ground corridor the same. THE TRUTH PASS |
| 20 | v3: ground floor only, patrol legs run to the node | Navigation `Blocked`; the Guest crawled about 6 m in 15 s, visibly worse than the route |
| 21 | v4: route patrol + navigated ground-floor chase | THE TRUTH PASS; patrol smooth; N03 chase: 12 navigated steps, the NPC milled around for about 12 s at a corridor corner, then the route chase captured after 40 s |

Agent check: the UEFN override supports only agent 15 `UEFNMedium` (radius 42 cm, height 150 cm). The smaller agents in `AthenaNavSystem` (`Husk` 34 cm, `JSmall` 16 cm) belong to the Fortnite nav-data classes that UEFN validation refuses (section 7, test 3).

0 Verse runtime errors in runs 17–21.

### 8.3 Decision R3-DEC-026

**THE GUEST ships on the authored-waypoint route (option 3); the hybrid stays in the code, switched off.** Reason: in R2.3 the navmesh for the only allowed agent is fragmented. The 1.2 m stair flights, the upper balconies and the doorways (including U-SERVICE and storage) are too narrow, so a navigated Guest pauses, crawls or mills around. That breaks the threat. The authored route gives a continuous patrol on both floors with visible stair climbs. Widening only the stair (R2.4) would not fix the balconies or doorways, so it is not proposed.

Known limit kept: the route chase moves straight toward a player within 4 m and can pass through thin walls. This needs a human fairness check (QA-B03-01).

### 8.4 State after the evaluation

- Nav override, bounds and generated `UEFNNavMesh_Medium` removed; world settings still `NullNavSysConfig`; 655 level actors.
- `GuestNavHybrid` = false, `SelfTestGuestNav` = false, `NpcNavProof` = false, `SelfTest` = false, `SelfTestEnding` = 2; level saved.
- Run 22 (exact committed source, hybrid off): THE TRUTH PASS (T00–T21, `ENDING COMMITTED: THE TRUTH`), 0 runtime errors ([evidence/B03/B03_run22_TRUTH_final_waypoint_guest.log](evidence/B03/B03_run22_TRUTH_final_waypoint_guest.log)). Verse build: 0 errors.
- The hybrid code path is tested only in the runs above (v4 in run 21). Enable it only together with the nav actors, and re-test.
- To reach the session state I used two desktop screenshots (no clicks), because `StartSession`/`PushChanges` timed out over MCP. Everything else ran through the UEFN MCP.

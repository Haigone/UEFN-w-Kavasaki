# R3-PROP-001 — NPC NAVIGATION FOR THE GUEST (owner proposal)

Status: **PROPOSED — awaiting owner decision.** Nothing in this file is implemented beyond the evidence tests in §2.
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

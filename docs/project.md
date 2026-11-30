# GFL2 Simulation — Permanent Project Continuity Record

**Document:** `docs/project.md` — the project continuity record (a navigator + state snapshot for
this project). It **summarizes and points to** the documents that own each subject (§1.5) and does
not replace them.
**Established:** 2026-10-09.
**Supersedes:** the external session handout (`GFL2 Simulation — Session Handoff`), which was
created to bootstrap a session with no access to the prior conversation. That handout is kept
OUTSIDE the project directory and is not part of the repository. (It supersedes the *handout* only —
not any document in §1.5.)

**Structure of this document:** §1 tells a new session how to start and who owns what. §2 is the
refreshable state snapshot. §3–§5 are the durable architecture, decisions and subsystem inventory.
§6 is the numerical evidence record. §7 is the change history. §8–§10 are the live backlog, open
questions and the single next action.

**Authority order (unchanged by this document):** the **repository** is the authority for code
state; **`docs/research.md` + `docs/validation-checklist.md`** are the authority for in-game
evidence and validation status. This document is a navigator and a record, not a third authority.
Where it disagrees with the code, the code wins — and this document should then be corrected.

---

## 1. READ THIS FIRST

### 1.1 Purpose

This file exists so a new session can **orient quickly** — it is the single starting point and a
navigator, not a substitute for the documents that own each detail. It records what is built, what
is decided, what is proven, what remains open, and what to do next, and **points to the file that
owns each topic** (§1.5) rather than restating it.

**This document is an ADDITIONAL requirement on top of the project's existing responsibilities, not
a replacement for any of them.** Maintaining it does **not** discharge any other obligation:

- The mandatory workflow (§3.5) still applies in full — including **Test**, **In-Game Validation**,
  and **Implement**. Never skip a workflow step because this document was updated.
- The **owning documents** must still be updated whenever their subject changes (§1.5). Updating
  this file does **not** satisfy the requirement to update them, and it must not be used in their
  place.
- Established code-quality, regression-testing, Git, and shared-mechanism practices still apply.

### 1.2 Session-start instructions (copyable)

> Read `docs/project.md` completely before starting work. Then **verify the actual repository
> state** — run the build/tests and check git (§2.2) — **before relying on the §2 snapshot** in this
> document. The snapshot is dated and will go stale between updates.
>
> **The repository and the current test results are authoritative.** If this document and the code
> disagree, the code wins — treat the document as wrong and correct it (§1.4).
>
> Inspect the relevant implementation and evidence before changing anything.
>
> Respect the established architecture, formulas and decisions in §3–§4. Do not reopen settled
> questions (§4) or re-run validation that a shared mechanism already covers (§6).
>
> When the user supplies in-game numbers, **calculate the expected result immediately** and
> compare it to the observed value before writing any code or documentation.
>
> **Never invent game mechanics or claim evidence that does not exist, and never promote an
> inference to a confirmed fact** — label the evidence class (§6 legend). `Not Tested` is a
> legitimate state (see §3.6).
>
> Make focused changes and preserve existing test coverage — never weaken or delete a test to
> accommodate new behavior.
>
> Update `docs/project.md` as part of completing meaningful work (§1.4) — not as a separate
> afterthought — and **end each task by reporting whether it was updated and which sections
> changed** (or why no update was needed).
>
> **Maintaining `docs/project.md` is ADDITIONAL to your existing duties, not a replacement.** Keep
> following the full workflow (§3.5) and keep updating the documents that own each subject (§1.5).
> Updating this file never substitutes for them.
>
> Ask for clarification only when a necessary decision cannot be resolved from the repository,
> the source material, or the established project decisions in this file.
>
> **Never commit without the user's explicit authorization.** One commit at a time, and never push
> until told.

### 1.3 Environment

- **Toolchain:** this machine's shell may not have `node`/`npm` on the default `PATH`. Prefix:
  `$env:PATH = "$env:LOCALAPPDATA\gfl2-sim\node;$env:PATH"` (portable Node). Use `npm.cmd`.
- PowerShell here has **no `&&`/`||`** — chain with `;`.
- Never write files with `Get-Content`/`Set-Content`/`Out-File`/`>` (ANSI mojibake). Use the file
  tools; they preserve encoding and BOM.
- **Exact commands:**
  ```powershell
  # Engine (repo root)
  npm.cmd run build          # tsc -p tsconfig.json -> dist/
  npm.cmd run test           # build + node --test "dist/test/*.test.js"
  node dist/test/<file>.test.js   # single test file
  npm.cmd run sim            # build + node dist/cli.js

  # UI (from ui/)
  npm.cmd run typecheck      # tsc --noEmit (node + web configs)
  npm.cmd run test           # tsc -p tsconfig.test.json -> dist-test, then node --test
  npm.cmd run build          # electron-vite build
  npm.cmd run dev            # electron-vite dev
  ```
- **Commit/push protocol:** `git diff --check` must be clean. LF→CRLF warnings on `git add` are
  normal. Push with `git -c http.sslBackend=openssl push origin main`, then verify
  `git rev-parse HEAD` equals `git ls-remote origin refs/heads/main`.

### 1.4 Maintenance contract (Phase 3)

Every future session MUST maintain this document. When a session starts, read this file
**completely** before doing anything else (§1.2), then verify the repository state.

**When an update is required.** Update `docs/project.md` **as part of the task that caused the
change** — never postponed to "later" or left to be reconstructed from chat history. An update is
required whenever work changes any of:

- behavior or architecture;
- a formula or a numeric rule;
- game data (`src/data/**`) or data shapes (`src/model/types.ts`);
- validation evidence or a claim's evidence class (§6);
- tests (added, changed, or removed) or their results;
- implementation status of any subsystem (§5);
- a decision that was previously open now being settled (§4), or a settled decision being reversed;
- limitations or open questions (§9);
- the backlog or the next action (§8, §10).

An explicit trigger list is better than a vague "meaningful work": **if any line above changed,
this document changed.** If genuinely none did (e.g. a read-only investigation, or a change
confined to a subsystem that no section describes), no update is needed — see the end-of-task
report below.

**Rules (every session):**

1. Read the relevant existing sections before starting.
2. Follow the established workflow (§3.5).
3. Preserve previous decisions and evidence unless new evidence contradicts them.
4. Update the §2 snapshot when relevant work changes the state (branch/HEAD/working tree, and
   re-run the build/tests rather than copying old numbers). **Do NOT open a commit solely to
   refresh this document after every commit** — refresh the snapshot at the **start of the next
   task** or when **wrapping up meaningful work**. A short in-sync lag between a commit and the
   next snapshot refresh is expected and is not an error; the repository (§1.2) remains
   authoritative throughout.
5. Record significant implementation changes, decisions, test results and validation evidence **at
   summary level, pointing to the owning document (§1.5) for the detail**.
6. Update subsystem status (§5) and the backlog (§8) so they reflect the actual outcome.
7. Record unresolved questions (§9) rather than silently making assumptions.
8. **Record commit hashes only after commits actually exist.** Never claim a change was committed
   when it was not. If work is uncommitted, say so explicitly.
9. Re-read the document for contradictions and stale statements after updating it.
10. Verify the final document accurately describes the repository and the work performed.

**Evidence discipline (§3.6, §6).** Every recorded claim must carry its evidence class: confirmed
in-game observation `[GAME]`, source/tooltip evidence `[SOURCE]`, automated test `[TEST]`,
mathematical check `[MATH]`, shared-mechanism validation `[SHARED]`, inference `[INFER]`, or
unresolved `[UNKNOWN]` (§6 legend). **Never promote an inference to a confirmed fact.** If a claim's
class is unclear, record the weaker (more conservative) class and note why it is unclear.

**Concise and current — update in place, do not append duplicates.** Revise the existing section
that describes the thing that changed. Do **not** add a second copy of a fact, a second history
entry for the same work, or a "new" section that restates an existing one. Preserve decision
history that is still useful (why a decision was made, what was ruled out) — but a superseded
statement should be **corrected or replaced in place**, with a short note that it changed, not left
standing beside its replacement. The document must not grow without bound: it is a current record
plus the decision history that still helps, not a transcript.

**Summarize and point; do not duplicate the owning documents (§1.5).** Record the outcome, the
decision, and **where the detail lives** — link to `docs/research.md`, `docs/validation-checklist.md`,
`docs/architecture.md`, the schemas, the code, or the tests rather than copying their content here.
Keeping a full specification or test record here duplicates an owner and creates two sources that
will drift apart. The owning document must still be updated whenever its subject changes; updating
this file is never a substitute for that.

**End-of-task report.** At the end of every task, report **whether `docs/project.md` was updated
and exactly which sections changed**. If no update was needed, say so and briefly why (which
trigger lines above did not fire). This keeps the document's upkeep visible instead of silent.

### 1.5 Documentation ownership map — this file does NOT own these details

`docs/project.md` is a **navigator and continuity record**. The documents below **own** their
subjects: when their subject changes, update **them** (as well as this file's summary/pointer).
Do **not** treat this file as their replacement, and do **not** copy their content here.

| Document | Owns |
|---|---|
| `docs/research.md` | **Authority** for mechanics and in-game evidence; the uncertainty register (U-IDs) and the in-game test plan |
| `docs/validation-checklist.md` | **Authority** for validation status, the three validation states, the source hierarchy, and the claim-level evidence tables |
| `docs/validation-plan.md` | **The ORDER of in-game validation** — the post-MVP validation slices, their setups, and the engine's predicted numbers. The *states* stay in `docs/validation-checklist.md` |
| `docs/in-game-client-driving.md` | **How to read and operate the live game client** — capture/input capability, the coordinate-finding method, the verified navigation path, and what is still unproven |
| `docs/architecture.md` | Layers, module breakdown, damage pipeline, turn loop, APL record, attachment architecture |
| `docs/schemas.md` | Data schemas / shapes |
| `docs/grid.md` | Grid and positioning rules |
| `docs/tiles.md` | **Elemental tiles — design + slice plan** (PLAN ONLY; the tile *rules* live in `docs/research.md` §3.23) |
| `ui/docs/ui.md` | UI architecture, panels, IPC, deferred UI scope |
| `ui/docs/assets.md` | Asset infrastructure, path contract, ownership rules, supplied-file inventory |
| `src/data/**` + `src/engine/**` | The authoritative behavior itself (code is the source of truth for code state) |
| `src/test/**`, `ui/test/**` | The executable evidence for the claims this file summarizes |

**Division of labor:** this file records *what changed, what is decided, what is open, and where to
look*; the owning document records *the detail of its subject*. A change that alters a mechanic's
evidence goes in `docs/research.md` / `docs/validation-checklist.md` **and** is summarized here; a
new formula derivation goes in the owning design document **and** is summarized here. Never the
summary alone.

---

## 2. Current Project State

**Snapshot verified:** 2026-10-09 (this session, refreshed at the V3-setup wrap-up). Treat as a dated snapshot — re-verify per §1.2.

| Item | Value |
|---|---|
| Branch | `main` |
| HEAD | `f63e552ff5c47cdcdeb2db0ef7aba202f880367a` |
| `origin/main` | `f63e552ff5c47cdcdeb2db0ef7aba202f880367a` (in sync) |
| Working tree | V3 clause-4 validation in progress (uncommitted — see §7.1 item 44) |
| Untracked | `.reasonix/` (host-managed session artifacts — **never stage**) |
| Engine build | `npm run build` → exit 0 |
| Engine tests | **984 pass · 0 fail · 0 skipped** across **116 test files** |
| UI typecheck | exit 0 |
| UI tests | **286 pass · 0 fail** |
| UI build | exit 0 |
| `git diff --check` | clean |

### 2.1 Known discrepancies

- **Test-count inflation from a dirty `dist/` (RESOLVED, earlier session — kept as a recurring trap
  to watch for).** The original handout recorded "97 files · 673 pass". That figure came from a
  `dist/` containing **two stale compiled artifacts with no sources** — `dist/test/dbg-fk3.test.js`
  and `dist/test/dbg-v2.test.js` (the latter literally `test("debug v2", …)`). They are gitignored,
  untracked, and disappear on a clean rebuild. At that time `src/` held **95** `.test.ts` and a clean
  rebuild ran **95 files / 671 tests** (the correct figure then, not 673). The counts have since
  grown; **the current figures are in the §2 table above** and are verified by comparing `src/**/*.test.ts`
  against `dist/test/*.test.js` (they must be equal — a mismatch means a stale or orphan artifact).
- **`docs/architecture.md`, `ui/docs/ui.md` and `ui/docs/assets.md`** were corrected in commit
  `8d8ef61` (see §7) — the snapshot above reflects the corrected versions.

### 2.2 Re-verification procedure

```powershell
git rev-parse HEAD; git status --porcelain
git ls-remote origin refs/heads/main
$env:PATH = "$env:LOCALAPPDATA\gfl2-sim\node;$env:PATH"
npm.cmd run build; npm.cmd run test
cd ui; npm.cmd run typecheck; npm.cmd run test; npm.cmd run build
```

If a test count differs from §2, suspect a dirty `dist/` first: `Remove-Item -Recurse -Force dist`
then re-run.

---

## 3. Architecture and Engineering Rules

### 3.1 What this project is

A **data-driven combat simulator / DPS calculator** for *Girls' Frontline 2: Exilium*. The
current MVP target is **Qiongjiu vs a stationary training dummy** (always No Cover). The
simulation is deterministic and seeded: same inputs + same seed ⇒ identical results.

### 3.2 Layers

Per `docs/architecture.md` §2:

```
model   src/model/types.ts, src/model/runtime.ts, src/model/grid.ts  — typed data shapes only, no logic
data    src/data/*.ts                                                — game data as typed constants
engine  src/engine/*.ts                                              — resolution + simulation, data-driven
facade  src/simulate.ts, src/cli.ts                                  — scenario in, results out
ui      ui/src/**                                                    — Electron + React debug client
tests   src/test/*.test.ts (engine), ui/test/*.test.ts (UI)
```

**Data flow:** `CharacterDef` / `WeaponDef` / `StatusDef` / … (data) →
`createState(scenario, registry, warnings)` resolves every permanent stat source and equipment
into `UnitState` → `simulate()` runs the deterministic round loop → `SimulationResult` (totals,
`byCharacter`, `bySource`, `log`, `warnings`).

### 3.3 Important source directories and files

| Path | Role |
|---|---|
| `src/model/types.ts` | All data shapes (the largest surface — ~80 KB). The type unions are the behavior catalog. |
| `src/model/runtime.ts` | `LogEvent`, `SimulationResult`, `ResolvedConfig` |
| `src/model/grid.ts` | Grid config types |
| `src/engine/state.ts` | `createState`, `computePanel`, `makeDoll`, gating contracts (**~54 KB**) |
| `src/engine/simulation.ts` | The round loop, `dealDamageHit`, support attacks (**~70 KB**) |
| `src/engine/damage.ts` | `rollHit` — the ONLY damage code path |
| `src/engine/statuses.ts` | Generic status engine (`applyStatus`, `tickStatuses`, `cleanseDispellable`) |
| `src/engine/stability.ts` | Stability damage, break/Expose, recovery |
| `src/engine/remolder.ts` | Pattern Remolder resolution (`resolveRemolderUnit`/`resolveRemolderTeam`) |
| `src/engine/apex.ts` | Apex Chassis resolution + consumption |
| `src/engine/attachment-sets.ts` | Attachment-set gate evaluation + dealt bonus |
| `src/engine/cooldowns.ts`, `resources.ts`, `rng.ts`, `grid.ts`, `stats.ts` | Cooldowns, Confectance, seeded RNG, grid geometry, `finalStat` |
| `src/data/registry.ts` | The single addition point for a character |
| `docs/research.md` | **Authority** for mechanics + in-game evidence (~161 KB) |
| `docs/validation-checklist.md` | **Authority** for validation status + evidence states (~84 KB) |
| `docs/schemas.md`, `docs/grid.md`, `docs/architecture.md` | Design record |
| `docs/dolls/<charId>.md` | **Per-doll source record** — authoritative source transcription for one doll (established with `docs/dolls/vector.md`, 2026) |
| `ui/docs/ui.md`, `ui/docs/assets.md` | UI architecture + asset infrastructure |

### 3.4 Architectural invariants

1. **Data-driven combat.** Character behavior lives in game data. The engine interprets effects
   generically — there are **zero character-id conditionals in `src/engine/`** (verified: no
   `id === "…"` checks). Adding a character is a data file + **one entry** in
   `src/data/registry.ts`.
2. **Engine ⊥ UI.** The engine is a pure library (`state in → actions → state out`). The renderer
   must not import or execute `src/engine/*`; it goes through a narrow typed `window.sim` IPC
   bridge, with the Electron main process owning the session.
3. **ONE panel path.** `computePanel` (`src/engine/state.ts`) + `finalStat`
   (`src/engine/stats.ts`):
   ```
   Final Stat = ceil((Initial + Flat) × (1 + Stat%))
   ```
   **Every** flat source (character base, weapon, Dispatch, Remolder flat, Neural Helix, Affinity
   flat, attachments, Cooking Stats) sums into ONE flat bucket **before** the percentage multiply.
   There is no second stat system.
4. **ONE damage path.** `rollHit` (`src/engine/damage.ts`) is the only damage code path;
   `dealDamageHit` (`src/engine/simulation.ts`) is its only caller for attacks.
5. **ONE additive DMG% bucket.** All damage-increase modifiers are **additive within the same
   bucket** (`addDealt`). There is no separate bucket for any of them.
6. **Explicit state and determinism.** One injected seeded RNG is the only randomness source.
7. **Config over constants.** Any value research could not confirm is a scenario/config key with a
   documented default, never a magic constant in engine code.
8. **Accuracy-first.** Features are added only when they can be validated. Out-of-scope mechanics
   are not modeled (see §9).

### 3.5 Mandatory workflow

**Evidence → Document → Test → In-Game Validation → Implement → Commit.**

This applies to **every** task, in full. The `Document` step covers **both** the owning documents
(§1.5 — e.g. `docs/research.md`, `docs/validation-checklist.md`, `docs/architecture.md`) **and** the
continuity summary in this file; it is never satisfied by one alone. Where a step genuinely does not
apply (for example, in-game validation for a documentation-only change), say so explicitly instead
of silently skipping it. Maintaining `docs/project.md` is an **additional** requirement (§1.1) — it
never replaces this workflow, the owning documents, or any existing project practice.

### 3.6 Validation states (exactly three)

Per `docs/validation-checklist.md` "Project-wide validation standard":

- **`Validated`** — directly tested in-game under controlled conditions. Tooltips, code,
  plausibility, or a passing unit test do **NOT** make something Validated.
- **`Mathematically Proven`** — uniquely established by already-validated mechanics + authoritative
  data + a reproducible derivation that **excludes plausible alternatives**. Must reference its
  derivation. If two models predict the same number, it stays `Not Tested`.
- **`Not Tested`** — everything else. **A legitimate state, not a failure.**

**Source hierarchy (6 levels, adopted 2026):** 1 direct user-provided in-game evidence ·
2 direct in-game testing · 3 mathematically derived conclusions · 4 repository implementation ·
5 secondary/community sources · 6 assumptions. **The absence of a gameplay test does NOT invalidate
an explicit source fact.**

**Rank-inheritance rule:** generic behavior established for one rank is inherited by other ranks
unless the source explicitly differs, the effect structure differs, a rank-specific value needs
its own validation, or contradictory evidence exists. Do not re-test identical generic behavior
per rank.

### 3.7 The damage formula (authoritative)

```
Damage = base DMG × defense coefficient × (1 + DMG%) × CDMG × (1 + weakness)
         × (1 − stability and cover DMG reduction) × (1 − final DMG reduction)
```

In engine terms (`docs/architecture.md` §6, `docs/research.md` §3.1):

```
raw        = finalATK × skill.multiplier
mitigated  = raw × finalATK/(finalATK + finalDEF)     ≡ ATK/(1+DEF/ATK)
bonus      = 1 + Σ additive bonuses                    (ONE bracket)
phase      = 1.0 always                                (NO elemental counter wheel — corrected 2026)
weakness   = 1 + 0.10 × (# exploited weaknesses)       (additive across weaknesses; separate factor)
reduction  = (1 − stabilityReduction) × (1 − damageReduction)   (stabilityReduction is Cover-deferred → 1.0)
crit       = rng.roll(effCritRate) ? (1 + effCritDmg) : 1.0     (crit applies to the UNROUNDED product)
final      = ceil( mitigated × bonus × phase × weakness × reduction × crit )
fixed      = ceil(absolute fixed component)            (post-chain, own ceil — never scaled by the chain)
total      = normalChainFinal + fixed
```

**Damage-modifier rule (authoritative):** all damage-increase modifiers are **additive within the
same DMG% bucket** — including No-Cover damage, Support Action damage increases, Out-of-Turn
Damage, Attachment Set bonuses, Common Key secondary effects, Apex secondary effects, and
Remolder dealt bonuses. There is no separate bucket for these.

**Stat-bucket rule:** flat sources are added BEFORE the percentage multiply; `Boost (%)`-style
stats enter the percentage buckets. One formula, no parallel stat systems.

**Crit (U1/U19, validated in-game):** multiplier = `1 + Crit DMG`, linear (×1.20 at 120%, ×1.235
at 123.5%), applied to unrounded damage before the final ceil. Effective Crit Rate caps at 100%;
overflow is discarded unless a character's own passive converts it (ratio 1:1 confirmed).

**Fixed damage (U21, validated in-game):** post-chain with its own ceil; bypasses DEF, crit,
the additive bracket, phase, weakness, and ordinary damage reduction. Final DMG Reduction and
Fixed DMG Buff **DO** apply to it:
`fixed = ceil(scaling × (1 + Σ applier Fixed DMG Buffs) × (1 − Σ holder Final DMG Reduction))`.

### 3.8 Shared mechanisms to REUSE (do not build parallels)

| Mechanism | Where | Note |
|---|---|---|
| ONE panel path | `computePanel` (`src/engine/state.ts` ~l.194) | all flat sources → one bucket, before percentages |
| Damage pipeline | `dealDamageHit` (`simulation.ts`), `rollHit` (`damage.ts`) | the ONLY damage path |
| Additive DMG% bucket | `addDealt` inside `dealDamageHit` | every damage-increase modifier is additive here |
| Status system | `src/engine/statuses.ts` | generic; data-driven effects |
| Effect provenance | `LogEvent.appliedSources` / `effectSources` / `effectSourceRefs`; `abilitySourceLabel` / `passiveSourceLabel` | labels must derive from data, never literals |
| Remolder resolution | `resolveRemolderUnit` / `resolveRemolderTeam` (`src/engine/remolder.ts`) | UI preview reuses this |
| Apex resolution | `src/engine/apex.ts` | account-wide, scenario-level |
| Attachment sets | `src/engine/attachment-sets.ts` | `attachmentSetGatesMatch`, `attachmentSetDealtBonus` |

### 3.9 Gating contracts (permanent stat sources)

Two explicit, tested boundaries control whether permanent sources apply:

- **`applyDispatchStats: false`** — marks a member a **controlled math fixture**. It excludes ALL
  permanent global/character sources (Dispatch, Remolder flats, Neural Helix, Affinity flat,
  Cooking Stats). Test-only; production scenarios never set it.
- **`overridesAuthoritative: true`** (Debug Mode) — makes each supplied `baseStatOverrides` stat
  **authoritative**, suppressing other permanent sources **on that stat only**. Set only at the
  Debug→scenario boundary.

### 3.10 Testing conventions

- `node:test` + `node:assert/strict`. Engine tests live in `src/test/*.test.ts`; UI tests in
  `ui/test/*.test.ts`.
- **Expected numbers come only from in-game observation or confirmed formulas** — never invented.
  Where a value is UNKNOWN, tests assert the **config slot is honored**, not an invented number.
- Validation tests mirror `docs/research.md` §4/§5 as a fixture table, and document the
  arithmetic in comments (inputs → expected → observed).
- Determinism is asserted (same inputs ⇒ identical log).
- There are **no TODO/FIXME/HACK/XXX markers** in `src/` or `ui/src/`, and **no `try/catch` in the
  engine** (no swallowed errors, no error-masking `??` defaults).

---

## 4. Established Decisions and Confirmed Mechanics

Settled decisions are recorded here so future sessions do not reopen them. "Settled" means the
project owner decided, or evidence resolved it — it does not always mean `Validated` (§3.6).

### 4.1 Project-wide decisions

| # | Decision | Basis |
|---|---|---|
| D1 | **TypeScript on Node ≥ 22** is the implementation language/runtime. | Settled (`docs/architecture.md` §11 item 1); `package.json` `engines`, `tsc` build |
| D2 | **Qiongjiu is the primary implemented/validation character.** | Settled (`docs/architecture.md` §11 item 2); `src/data/qiongjiu.ts`, `registry.ts` |
| D3 | **User-defined fixed rotation** is the sim mode; auto-battle APL replication is OUT of MVP scope. | Settled (`docs/architecture.md` §11 item 3); `pickAction` in `simulation.ts`. There is **no `apl` module** — the APL section is historical design only. |
| D4 | **No Cover in the MVP** — the target is always No Cover; cover reductions and the stability-cover 60% reduction are recorded but never modeled. | `docs/architecture.md` §1.7, `validation-checklist.md` §2 |
| D5 | **Stability + Exposed are mandatory mechanics.** | same |
| D6 | **No elemental counter wheel exists** (corrected 2026). `phaseMultiplier` is structurally present but always 1.0. | `docs/research.md` §3.4 |
| D7 | **Engine contains no character-id conditionals.** | verified in `src/engine/` |
| D8 | **Max-stat attachments only**; no rolls/ranges/rarity modeled. | `docs/research.md` §3.19 |
| D9 | **Exactly ONE active Attachment Set per character** — sets cannot coexist or stack. | §3.19; selection is loadout-level, never inferred from stats |
| D10 | **Weapons are reusable definitions**, equipped via `ScenarioTeamMember.weaponId` (1 slot); not embedded in `CharacterDef`. | `src/data/weapons.ts` header |
| D11 | **Common Keys are reusable registry definitions** (not embedded per character); 3 slots max; only slot #0 is hardcoded, the rest are player-chosen. | `src/data/common-keys.ts` |
| D12 | **Apex Chassis is scenario-level (account-wide)** — one chassis serves the whole team; up to 2 components, at most one per type. | `src/engine/apex.ts` |
| D13 | **Apex scope is limited to the Apex Chassis** — the rest of Heavy Ordnance Corps is NOT modeled. | user-directed scope |
| D14 | **All-Element Boost is recorded but INERT** — it only acts through the unmodeled RES system. | `src/engine/apex.ts` |
| D15 | **Awakening/alignment uses the Lv9 representation** for the in-game Lv6 unlock state. | `types.ts` `AffinityLevelStats` doc |
| D16 | **`scene`/`Pass` is not a feature**; `roundOrder` must be a full permutation. | `Scenario.roundOrder` doc |
| D17 | **The 7 complex Attachment Sets stay INERT** until their gates become engine-evaluable; each is its own evidence step. | `docs/research.md` §4 U22 |
| D18 | **Do not re-run validation** already covered by a shared mechanism (P1 attachment folding, the additive DMG% bucket, the element-boost family). | `validation-checklist.md` §"anti-patterns"/precedent |
| D19 | **A status's element CLASSIFICATION is a new `StatusDef.element` field, deliberately SEPARATE from `phase`.** `phase` is the validated "Phase-attribute **debuff**" marker consumed by the Phase Strike gate; overloading it for Burn **buffs** (Blazing Assault II) would make an ATK buff satisfy that gate. `element` is populated **only where the source states it**. | `docs/research.md` §3.29; user decision 2026-10-10 |
| D20 | **Count-by-classification counts the status ITSELF** ("every Burn buff" / "each Burn debuff" state no exception). Accelerant alone ⇒ +5%; Smolder alone ⇒ +3%. An "other than itself" rule would have been an invented assumption. | `docs/research.md` §3.29; user decision 2026-10-10 (numeric outcome **Not Tested**) |

### 4.2 Settled mechanics (resolved unknowns)

All U-IDs are from `docs/research.md` §4. Statuses below are the resolved ones:

| U | Resolution |
|---|---|
| U1 | Crit multiplier = Crit DMG stat (×1.20 at 120%), applied to unrounded damage. **Resolved (in-game).** |
| U2 | Glancing (擦伤) — **REMOVED** (beta artifact). Not a live mechanic. |
| U3 | **No universal Exposed/Broken damage multiplier exists.** `exposedDamageMult` removed from the engine. |
| U4 | Exposed window = fixed 2-turn recovery (broken through N/N+1, restored at START N+2). Non-configurable. |
| U5 | Boss-specific stability-conditional passives: −80% taken while stability > 0 → ×0.20. Generic, data-driven via `DummyConfig.passives`. |
| U6 | Stability recovery = exactly 2 turns after break, restored to max. (`STABILITY_RECOVERY_DELAY = 2`) |
| U7 | Normal timed buffs tick at the **recipient's action end**; self-applied buffs tick at the end of the same casting action. |
| U8 | Same-tier reapply **refreshes duration, does not stack**. |
| U9 | Confectance: battle start **3**, max **6**, +1 per damage event, ultimate cost 3. |
| U10 | **No generic Confectance damage bonus** — DISPROVEN. Confectance is a pure resource. |
| U11 | Cooldown: CD-N waits N full turns after the cast turn (`nextOwnTurnEnd`). |
| U14 | Target DEF is per-target data; current tested boss displays **5,001**. No universal boss DEF. |
| U15 | Weakness: matched-count rule (1 → ×1.10, 2 → ×1.20, additive); partial-match confirmed; Phase weakness = ×1.10; weakness stability damage = base + 2 × #exploited. |
| U17 | "Resonance" phase extension — **REMOVED** (premise invalid; tied to the nonexistent counter wheel). |
| U19 | CDMG linearity confirmed; Crit Rate caps at 100%, overflow converts 1:1 only via a character passive. |
| U20 | Weakness factor is **additive across weaknesses** (`1 + 0.10 × count`); multiplicative ×1.21 ruled out. |
| U21 | Fixed Damage is post-chain with its own ceil; Final DMG Reduction + Fixed DMG Buff apply; ordinary reduction/weakness/additive bracket bypassed. DEF-scaling (Winter's Wrath) and damage-dealt-scaling (Negative Charge) validated. |
| U22 | Attachment structure/config/set model/stats confirmed; 8 sets implemented + validated; 7 inert. |

**Still open:** U12 (auto-battle AI — out of scope), U13 (live level cap data), U16 (element DoTs
for unverified elements), U18 ("Nixie/交换机" term — needs user clarification, not code), and the
Apex secondary-effect scaling question (§9.1).

---

## 5. System Inventory

Status legend: **Impl** = implemented; **Ev** = best available evidence level per §3.6;
**Val** = in-game validation state. Only systems that exist in the repository are listed — no
scope is invented or expanded.

### 5.1 Core engine

| System | Files | Impl | Ev / Val | Notes |
|---|---|---|---|---|
| Damage pipeline + buckets | `engine/simulation.ts`, `engine/damage.ts` | yes | **Validated** (in-game, reproduced) | the only damage path |
| Defense term | `engine/damage.ts` | yes | **Validated** | `ATK/(1+DEF/ATK)`; boss DEF 5,001 data |
| Crit (rate/cap/overflow, CDMG linear) | `engine/simulation.ts`, `damage.ts` | yes | **Validated** (U19) | `1 + critDmg`, unrounded, 100% CR cap |
| Weakness exploit | `damage.ts`, `state.ts` | yes | **Validated** | `1 + 0.10 × n`, +2 stab each |
| Fixed damage | `damage.ts`, `statuses.ts` | yes | **Validated** | post-chain, own ceil |
| Stability / break / Exposed / recovery | `engine/stability.ts` | yes | **Validated** (timing) | 2-turn recovery |
| Status system (durations, stacks, replace/block, cleanse) | `engine/statuses.ts` | yes | **Validated** (multiple) | generic; 30 status ids in `data/statuses.ts` |
| Cooldowns | `engine/cooldowns.ts` | yes | **Validated** (U11) | `nextOwnTurnEnd` |
| Confectance | `engine/resources.ts` | yes | **Validated** (U9) | start 3 / max 6; **extra-slot pool is SEPARATE** (never raises the cap) |
| Turn-start Confectance drain (+ extra slots) | `simulation.ts`, `resources.ts`, `statuses.ts`, `model/types.ts` | yes | **[GAME]** (mechanic, user-provided 2026-10-09) + `[TEST]` (8 tests) | generic `turn_start_confectance_drain`; a second extra-slot pool; round-scoped ATK% folded into the existing in-combat ATK% bucket. **NOT in-game validated.** |
| Extra Command (extra main actions) | `model/types.ts`, `data/statuses.ts`, `simulation.ts` | yes | **[GAME]** (semantics, user-provided 2026-10-09) + `[TEST]` (6 tests) | generic `extra_action` status effect + the `extra_command` status + an action loop (`actionBudget`); no move in an extra action; tick once per unit-turn. **NOT in-game validated.** |
| Apathetic Resistance (Crit DMG buff) | `model/types.ts`, `engine/statuses.ts`, `engine/simulation.ts`, `data/statuses.ts` | yes | **[SOURCE]** (values) + `[TEST]` (7 tests) | `critDmg` added to the `stat_modifier` stat union; read through the ONE `statModifier` path into the confirmed `1 + Crit DMG` multiplier; crit stats stay continuous. **NOT in-game validated.** |
| Per-element damage gate (`whenElement`) | `model/types.ts`, `engine/statuses.ts` | yes | `[TEST]` (9 tests) | an OR-list (`null` = phase-less) on `damage_modifier`, honored on DEALT + TAKEN and both modes, so it is never silently ignored. Same semantics as the attachment-set / Remolder element gates. **Engine vocabulary, not a game mechanic.** |
| Start-of-action status tick (`ownActionStart`) | `model/types.ts`, `engine/statuses.ts`, `engine/simulation.ts` | yes | **[GAME]** (ordering, user-provided 2026-10-09) + `[TEST]` (8 tests) | a THIRD `tickAt` point: turn starts → effect fires → the unit acts. Fired for team units AND the dummy's pass-turn (target-side debuffs). `tickStatuses` generalized to match the declared point directly. **NOT in-game validated.** |
| All-allies status targeting (`all_allies`) | `model/types.ts`, `engine/simulation.ts` | yes | **[GAME]** (semantics, user-provided 2026-10-09) + `[TEST]` (7 tests) | a third `StatusApplySpec.target`: every member of the allied team (`state.units`) INCLUDING the caster; the dummy is never included. Applied in `applySkillStatuses` AND the `beforeSupportStatuses` path. Reporting stays once-per-spec. **NOT in-game validated.** |
| Count-by-classification scaling (`perMatching`) | `model/types.ts`, `engine/statuses.ts`, `data/statuses.ts` | yes | **[SOURCE]** (clause wording) + **[GAME]** (self-counting decision, user-provided 2026-10-10) + `[TEST]` (14 tests) | `damage_modifier.perMatching` multiplies `value` by the count of statuses matching `StatusDef.element` + `category` on the unit each site already scans (dealt ⇒ holder, taken ⇒ target). **Per status, never per stack**; honored on both scopes and both modes. New `StatusDef.element` ("element affiliation") is deliberately SEPARATE from `phase`, populated only for `overburn` + `blazing_assault_ii`. **Engine vocabulary, not a game mechanic.** The self-counting numeric outcome is **NOT in-game validated.** |
| Enemy-status support trigger (`onEnemyStatusApplied`) | `model/types.ts`, `engine/simulation.ts` | yes | **[SOURCE]** (FK6 wording) + **[GAME]** (timing + self-trigger decisions, user-provided 2026-10-10) + `[TEST]` (10 tests) | a SECOND `support_attack.trigger` (a separate union member, so `statusId` is required at compile time): fires when an enemy NEWLY gains that status (a refresh does not). Fires at the existing post-action point, reuses the per-round quota for "once per turn", needs NO damage, and fires **even when the holder itself inflicted it** — the ally-hit rule keeps its own "another unit acted" restriction. **Engine vocabulary, not a game mechanic.** NOT in-game validated. |
| Skill denial / "Command Prohibition" (`deny_skills`) | `model/types.ts`, `engine/simulation.ts` | yes | **[SOURCE]** (Overheat wording) + **[GAME]** (scope + immunity law, user-provided 2026-10-10) + `[TEST]` (12 tests) | a status denies ACTIVE skills and the ULTIMATE; BASIC is never denied (no soft-lock). `slotAvailable` consults `skillDenied`. **The immunity is an ENGINE LAW:** denial never applies to a non-doll unit or an `isBoss` unit — enforced in the gate, not per-status, so future statuses cannot bypass it. **Deliberately inert on every current enemy** (the simulator only fights bosses/dummies, which never pick actions). NOT in-game validated. |
| Area/radius targeting (`ally_area` + `AreaShape`) | `model/grid.ts`, `model/types.ts`, `engine/grid.ts`, `engine/simulation.ts` | yes | **[SOURCE]** (area clauses) + **[GAME]** (no-grid honest-error rule, user-provided 2026-10-10) + `[TEST]` (18 tests) | `target: "ally_area"` + `allyArea { shape, radius }`: the PLACED allies inside an area around the actor. Two shapes — `manhattan` (diamond) and `square` (Chebyshev 3×3) — because the game genuinely uses both; **which one an effect uses follows its wording (numeric ⇒ diamond, `NxN` ⇒ square), resolved 2026 from the game's own range-map targeting diagrams** (`docs/research.md` §3.32); strict state Not Tested pending our own in-game check. No grid ⇒ honest error. Recipient resolution is ONE shared helper across both status paths. |
| Determinism / seeded RNG | `engine/rng.ts` | yes | engine guarantee | `determinism.test.ts` |
| Effect provenance | `simulation.ts`, `state.ts`, `model/runtime.ts` | yes | **Validated** | `effectSources` + `effectSourceRefs` |
| Grid / positioning (core) | `engine/grid.ts`, `docs/grid.md` | yes (core) | **Validated** (core rules only) | height interaction Not Tested |
| Elemental tiles (PARTIAL) | `engine/tiles.ts`, `engine/grid.ts`, `data/tile-effects.ts`, `data/statuses.ts`, `model/grid.ts`, `docs/tiles.md` | partial | **[SOURCE]** — rules are a community guide; the feature's EXISTENCE on global is confirmed (level 1) | **T1–T6, T8 trigger (b), T9 tile-gated effects, T10 runtime weakness and T11 (3 statuses) are built.** Storage, unit-on-tile query, generation, lifecycle clock (wired), upgrade + Polyphase Fusion, versioning, the end-of-action trigger + tile-effect DATA table, the "while on a tile" query with both gate shapes (FK5 + immunity — mechanism only; Vector's values await B4), and **tiles applying their own elements as weakness at hit time**. **Not built:** triggers (a)/(c) and T12; **6 tile-effect statuses blocked on missing mechanics**. 4 non-Burn fusion pairs' EFFECT TEXT is a gap. `docs/research.md` §3.23 |
| Turn loop / round order | `engine/simulation.ts` | yes | engine guarantee | `roundOrder` full permutation |

### 5.2 Character, stats and permanent sources

| System | Files | Impl | Ev / Val | Notes |
|---|---|---|---|---|
| Qiongjiu kit (skills, keys, passive) | `data/qiongjiu.ts` | yes | **Validated** (multiple) | base HP 1893/ATK 802/DEF 528/Stab 9/CR 20%/CDMG +20% |
| Common Keys (player-chosen stats) | `data/common-keys.ts`, `engine/state.ts` | yes + UI | **Validated** | 3 slots; slot #0 fixed |
| Golden Melody (weapon) | `data/weapons.ts` | yes | **Validated** (charging/imprint/trait) | calibration changes ONLY the Effect |
| Neural Helix | `data/neural-helix.ts` | yes | **Validated** | universal `NEURAL_HELIX_GLOBAL_PCT = 0.12` + per-character |
| Affinity (own + foreign) | `data/qiongjiu.ts`, `engine/state.ts` | yes | **Validated** | own key levels exact only; foreign = +3% |
| Affinity-Level flat/pct stats | `types.ts`, `engine/state.ts` | yes | **Validated** | Lv5 none; Lv9 +5% |
| Dispatch stat buffs | `data/dispatch.ts` | yes | **Validated** | by class; Sentinel +231/+519/+222 |
| Pattern Remolder (engine) | `data/remolder.ts`, `engine/remolder.ts` | yes | **Validated** (requirements/effects) | Unity grants, set bonuses |
| Pattern Remolder (UI) | `ui/.../SetupScreen.tsx` | yes | E2E-verified | engine-computed preview |
| Permanent Cooking Stats | `data/cooking-stats.ts` | yes + UI | **VALIDATED — user's authority** | 15 ATK / 15 DEF / 30 HP; off by default |
| Base-stat overrides / Debug Mode | `engine/state.ts`, UI | yes | contract-tested | authoritative overrides |

### 5.3 Equipment and damage modifiers

| System | Files | Impl | Ev / Val | Notes |
|---|---|---|---|---|
| Attachments (stats + sets) | `data/attachments.ts`, `engine/attachment-sets.ts` | yes + UI | **Validated** (P1 full loadout; Burn Boost 2457) | max-stat only; 4 slots |
| Attachment Sets — 8 consumed | `data/attachment-sets.ts`, `engine/attachment-sets.ts` | yes | mixed (see §5.4) | Phase Strike, Freeze/Burn/Hydro/Corrosion Boost, Physical Boost, Tactical Calculus, Close Assault |
| Attachment Sets — 7 INERT | same | data only | **Not Tested** | gates not engine-evaluable |
| Apex Chassis | `data/apex-components.ts`, `engine/apex.ts` | yes + UI | **Guide-confirmed** + partial | 1 component recorded; scaling question open (§9.1) |
| Phase/elements + weakness matching | `damage.ts`, `attachment-sets.ts` | yes | **Validated** | 5 phase elements; no counter wheel |
| Ammo Weakness Upgrade | `state.ts`, `simulation.ts` | yes | **Validated** | separate from generic weakness |

### 5.4 The 8 implemented attachment sets (validation detail)

**Max stat values (RESOLVED 2026):** Attack **+72** · Attack Boost (%) **+11.4%** · Health **+162** ·
Health Boost (%) **+11.4%** · Defense **+48** · Defense Boost (%) **+11.4%** · Crit Rate **+15%** ·
Crit Damage (%) **+15%**. **MAX-STAT attachments only** — intermediate values are not modeled.

**Structure:** 4 slots (Muzzle / Sight / Foregrip / Underbarrel), each at most ONE user-configurable
configuration; an empty slot = no stats. **Per-slot max selected stats: Muzzle 4 / others 3.** Stats
must be unique within an attachment. **Muzzle is the only slot that can use Crit Damage.**

| Set | Value | Evidence |
|---|---|---|
| Burn Boost | +20%, element gate | **hard-checked in-game (2457)** |
| Freeze / Hydro / Corrosion Boost | +20%, element gate | shared mechanism (Burn Boost is the family's hard check) |
| Physical Boost | +20%, phase-less | shared mechanism |
| Close Assault | +12% unconditional / +24% melee → +36% melee | **developer-considered validated** (no in-game number) |
| Tactical Calculus | +25% | **resolved by in-game tooltip** (Support Attacks / Interceptions / Counterattacks / out-of-turn passive attacks); engine MVP consumes the **Support-Action path only** |
| Phase Strike | +15% vs a target carrying a status whose `StatusDef.phase` is non-null | **Validated** (control 1529 / test 2369) — only `overburn` → Burn is populated |

**7 inert sets** (their attachment-only gates are NOT engine-evaluable → `attachmentSetGatesMatch`
returns false, never unconditional): **Summon Boost** (`physicalSummonOnBattlefield`) · **Double
Strategy** (`targetNearCover`) · **Phase Resonance** (`phaseWeaknessCount` + Phase Boost undefined) ·
**Emergency Repair** (`allyFullHeal`) · **Ally Support** (`defenseSkill` + Area Defense II undefined) ·
**Shielded Recovery** (`hasShield`) · **Ultimate Pursuit** (Ultimate effect/stack infra).

**The deliberate validation decision (do not relitigate):** validate the **shared
stat-folding/aggregation mechanism** rather than demand a separate in-game screenshot for every
stat (P1 full loadout established it). Likewise no further per-element set tests — Burn Boost is
the family's hard check.

### 5.5 Facade, UI and distribution

| System | Files | Impl | Notes |
|---|---|---|---|
| Simulation API facade | `src/simulate.ts` | yes | `simulateScenario(scenario, registry)` |
| CLI | `src/cli.ts` | yes | `gfl2sim simulate <scenario.json> [--log]` |
| Desktop UI (Electron + React) | `ui/src/**` | yes | presentation client; one window; three debug panels (Grid, Combat Log, Rotation) |
| UI session / IPC | `ui/src/main/session.ts` | yes | narrow typed IPC; main owns the session |
| Asset infrastructure | `ui/src/shared/assets.ts`, `ui/.../AssetThumb.tsx` | yes | **33 known entities, 32 supplied files**; all but `qiongjiu_support` |
| Launcher / Node bootstrap | `ui/Launch Simulator.bat`, `ui/ensure-node.ps1` | yes | testers need no manual Node install |

**Wired asset categories:** `elements/` (7), `ammo/` (5), `remolder-categories/` (4), plus
character/skill/key/weapon assets consumed by the Setup screen. Manifest docs live in
`ui/docs/assets.md`.

### 5.6 Registry contents

| Kind | Entries |
|---|---|
| Characters | `qiongjiu`, `basic_attack_dummy` |
| Weapons | `jinshizou` (Golden Melody) |
| Common Keys | `qiongjiu_common_strategic_negotiation` (Strategic Negotiation) |
| Apex Components | `apex_firepower_reconstruction_iii` |
| Fixed Keys (Qiongjiu) | `fk1_concentration`, `fk2_efficient_planning`, `fk3_targeted_training`, `fk4_point_of_vulnerability`, `fk5_necessary_adjustments`, `fk6_steadiness` |
| Expansion Key | `qiongjiu_exp_ruined_gem` (Ruined Gem) |
| Affinity Key | `qiongjiu_affinity_warm_as_jade` (Warm as Jade) |
| Qiongjiu abilities | `qiongjiu_basic` (Fuse), `qiongjiu_common_rail`, `qiongjiu_guide_to_victory`, `qiongjiu_pressing_momentum`, `qiongjiu_support`, `qiongjiu_steady_plan` (passive) |

**This table describes the REGISTRY AS IMPLEMENTED.** Vector is **not** in it — her source record
exists (`docs/dolls/vector.md`) but no `CharacterDef`, registry entry, status, or weapon data has
been created. Do not read the per-doll doc as registry presence.

### 5.7 Per-doll source records (documented, NOT implemented)

| Doll | Record | Status |
|---|---|---|
| Vector | `src/data/vector.ts`, `docs/dolls/vector.md` | **REGISTERED (B4, 2026)** | kit, Fortification map, 9 keys, Remolder flats, signature weapon transcribed; **base stats `Validated`** (`[GAME]`: HP 1819 / ATK 748 / DEF 569 / Stab 10 / CR 20% / CDMG 120% / Move 6); **authoritative status/effect inventory in §7.1** (10 effects referenced, **7 exist / 3 missing**). **Wired:** identity/stats, Remolder flats, Basic (complete), the three skills' DAMAGE halves, the Ultimate's Extra Command + Blazing Assault II (V2) + Apathetic Resistance (V6), the passive's clauses 1/4/5, FK2 and FK5. **Recorded-only with reasons:** skill-level tile generation, skill Confectance gain, ability-sourced percent-of-ATK fixed damage, multi-enemy targeting, the 3 undefined statuses (Smolder/Overheat Combustion/Accelerant), Emergency Support, large-target, and the 3 non-fixed keys + signature weapon. **Her damage reads LOW vs the real game — nothing is approximated.** Behaviour is **Not Tested** |

---

## 6. Evidence and Validation Record

Evidence classes used below (the legend for §1.4's evidence rule; distinct from the validation
states in §3.6):

- **[GAME]** — directly observed in-game (the strongest class).
- **[SOURCE]** — authoritative source/tooltip/screenshot (an authoritative input, NOT a
  validation state).
- **[TEST]** — verified by automated tests.
- **[MATH]** — mathematically derived / unique derivation.
- **[SHARED]** — validated through an already-validated shared mechanism.
- **[INFER]** — inferred (must be labeled).
- **[UNKNOWN]** — unresolved.

### 6.1 Qiongjiu permanent stat folding / panel ATK

**Inputs** [GAME] — in-game character sheet: HP **1893** · ATK **802** · DEF **528** ·
Stability **9** · Crit Rate **20%** · Crit DMG **+20%** (`critDmg 0.2`; multiplier = `1 + critDmg`).

Class sentinel → Dispatch flat ATK **+231** / HP **+519** / DEF **+222** [GAME].
`remolderFlat`: ATK **245** / HP **679** / DEF **224**. `neuralHelixStats`: ATK **196** / HP **333** /
DEF **92**, plus `atkPct` 10% and the universal **+12%**.
Affinity Lv.5 flat: ATK **115** / HP **292** / DEF **108** (cumulative Lv.1–5).

**Derivation** [TEST]/[MATH] (engine 1966 — asserted by test):

```
flat   = 802 + 22 + 231 + 245 + 196 + 115 = 1611     (the 22 is the +22 flat-ATK test weapon)
ATK%   = 10% (NH) + 12% (universal) = 22%
ceil(1611 × 1.22) = ceil(1965.42) = 1966  ✓
```

### 6.2 Full four-slot attachment loadout (P1) — IN-GAME VALIDATED

**Setup** [GAME]: Qiongjiu V6 · Affinity Lv.5 · test weapon **+22** flat ATK · all four slots.

| Slot | Stats |
|---|---|
| Muzzle | Attack +72 · Crit Rate +15% · Crit Damage +15% · Attack Boost +11.4% |
| Sight | Attack +72 · Crit Rate +15% · Attack Boost +11.4% |
| Foregrip | Attack +72 · Crit Rate +15% · Attack Boost +11.4% |
| Underbarrel | Attack +72 · Crit Rate +15% · Attack Boost +11.4% |

**Observed panel** [GAME]: ATK **3182.72** · DEF **1314.88** · HP **4161.92** · Stability **9.00** ·
Crit Rate **80.00%** · Crit DMG **135.00%**.

**Engine** [TEST]:

```
flat = 1611 + 72×4 = 1899
ATK% = 22% + 11.4%×4 = 67.6%
ceil(1899 × 1.676) = ceil(3182.724) = 3183   (engine integer; observed display 3182.72) ✓
critRate = 20% + 15%×4 = 80% ✓ ; critDmg = 20% + 15% = 35% → displayed 135% ✓
3183 − 1966 = +1217 panel ATK from the loadout ✓
```

**Proves:** 4 coexisting slots, multi-stat slots, cross-slot aggregation, flat+% folding,
Crit Rate/Crit DMG aggregation, and folding with ALL permanent systems.
**Does NOT prove:** HP/HP%/DEF/DEF% individually (covered by the shared mechanism) and
**does NOT validate Burn Boost damage** (separate 2457 test). Pinned by
`src/test/attachment-full-loadout-validation.test.ts`.

### 6.3 Burn Boost — IN-GAME VALIDATED (the family's only hard check)

`ATK 2898 · DEF 5000 · Burn weakness ×1.10 · Common Rail Lv.2 150% ATK · No-Cover +20% · Burn Boost +20%`

```
2898 × 1.5 × (2898/(2898+5000)) × 1.40 × 1.10
= 2898 × 1.5 × 0.36694… × 1.40 × 1.10 = 2456.36 → ceil = 2457   (observed 2457) ✓
```

Proves Burn Boost's +20% is **additive in the DMG% bucket alongside No-Cover**. The
Freeze/Hydro/Corrosion/Physical Boost family shares the identical mechanism → **[SHARED]**;
no further per-element tests planned.

### 6.4 Phase Strike — IN-GAME VALIDATED (control + test)

`ATK 2388 · DEF 5000 · Burn weakness +10% · Common Rail Lv.2 150% (Burn) · No-Cover +20%`

- **Control (Burn WEAKNESS but NO Burn debuff):**
  `2388 × 1.5 × (2388/7388) × 1.20 × 1.10 = 1528.29 → 1529` — Phase Strike did **NOT** apply ✓
- **Test (target carries `overburn` + Damage Up II), crit:**
  bucket `1.20 No-Cover + 0.20 DU2 + 0.15 Phase Strike = 1.55`; crit ×1.20
  `2388 × 1.5 × (2388/7388) × 1.55 × 1.20 × 1.10 = 2369.0 → 2369` ✓

Proves: Burn weakness alone does NOT trigger Phase Strike; an **active Burn debuff DOES**; the
+15% is **additive** in the existing bucket.

### 6.5 Other pinned in-game numbers (each reproduced exactly) [GAME]

| Case | Arithmetic | Result |
|---|---|---|
| Strategic Negotiation +7% out-of-turn | `ATK 2082 · 90% · DEF 5000 · bucket 0.20+0.20+0.17 = 1.57` → `550.8686 × 1.57` | **865** |
| Ruined Gem (Support → Burn, +15% vs Overburn) | `ATK 2000 · 90% · DEF 5000 · bucket 0.20+0.20+0.10+0.15 = 1.65 · Burn ×1.10` | **934** |
| Support Boost II +30% | `514.2857 × 2.00` | **1029** |
| Support Boost II no-Exposed contrast | — | **978** |
| FK5 Common Rail + Burn weakness | `ATK 2000 → Blazing Assault II +15% → 2300 · 150% · DEF 5000 · 1.20 No-Cover · Burn ×1.10` | **1435** |
| Overburn (3 ticks) | applier-ATK 10% each, `198 + 198 + 198` | **594** |
| Ammo Weakness Upgrade | Qiongjiu Basic non-crit progression + Burn+Ammo Phase control | 616/636/665/704 · 1191×3, 1470 crit |
| Support Boost I | one buff instance, two support-scoped effects | **883** / **538** |
| Guide to Victory Lv1 | `ATK 1962/1967/1985 · 110% · DEF 5000 · 1.20 · Burn ×1.10` | **803 / 807 / 820** |
| Crit validation (basic) | `ATK 1958 · 80% · DEF 5000 · 1.20` → normal/crit | **529 / 635** |
| Crit ordering control | ATK 1956 discriminates `ceil(529×1.2)=635` vs observed | **634** |
| CDMG linearity | ATK 1958, CDMG 123.5% | **654** |
| Weakness (Burn) | `ATK 1958 · 150% · 1.20 · Burn ×1.10` → normal / crit | **1091 / 1310** |
| Two weaknesses | Burn + Medium ammo → ×1.20 (multiplicative ×1.21 → 1201 ruled out) | **1191** |
| Fixed damage final-DMG chain | `1931×0.10×0.40 → 78`; `3471×0.10×1.10×0.40 → 153` | **78 / 153** |
| DEF-scaling fixed (Winter's Wrath Lv.1) | `ceil(source DEF 1489 × 0.50)` | **745** |
| Damage-dealt-scaling fixed (Negative Charge) | `ceil(383×0.30)=115`, `ceil(666×0.30)=200` | **115 / 200** |

### 6.6 Apex Chassis — recorded component + open question

**Recorded component** [SOURCE] (the only one with data): "Elevation — Firepower Reconstruction",
**Tier III** → Attack Boost +2.5% · Health Boost +2.5% · Defense Boost +2.5% · All-Element Boost +75,
plus secondary *"Firepower Reconstruction III"* (Lv.1): *"Damage dealt by AR Dolls is increased by
5%. If an attack exploits a weakness, damage dealt is increased by 7%."*

**Enhancement** [SOURCE]: Tier III ranges 2.5%→3.0% (+0.1% per enhancement) and 75→100 (+5);
Tier IV ranges 2.5%→3.5% (+0.2%) and 150→200 (+10). Both are exactly
`Enhance 1 + 5 × increment`, confirming **Enhance 1–6**. Observed [GAME] at Enhance 1 → **5% / 7%**.

**[UNKNOWN] — see §9.1:** the guide gives the secondary-effect values as **ranges**
(`{5-6.5}%` / `{7-12}%`) over "Tier III and IV forms {Enhance 1 – Enhance 6}". Reading **(a)** the
range spans Enhance 1–6 (values scale); **(b)** it spans drop variance (values fixed). The engine
implements **(b)** — fixed, does NOT scale — while the always-on stats DO scale. **This is a KNOWN
GAP pinned by a documented test** (`apex-chassis.test.ts`, "the recorded secondary-effect values do
NOT scale with enhancement"), not a validated rule.

### 6.7 Evidence that is deliberately NOT claimed

- **HP/HP%/DEF/DEF% attachment stats** — no individual screenshot; **[SHARED]** via the validated
  bucket/folding mechanism. No redundant per-stat screenshots required.
- **Per-element boost sets other than Burn** — **[SHARED]**; no further tests planned.
- **The 7 inert sets' mechanics** — **[UNKNOWN]**; must NOT be invented.
- **Support Action range = 8 tiles** — **[INFER]** explicit MVP modeling decision, NOT in-game
  validated; `range: 8` is declarative data with no engine consumer.
- **Grid height (High Ground → Ground = Exposed)** — implemented from confirmed rules but
  **[UNKNOWN]**/Not Tested in-game; do not claim as validated.
- **Apex secondary clauses in combat** — the *mechanism* is **[SHARED]**; a full combat
  re-derivation is NOT required.

---

## 7. Change History

Chronological record of meaningful completed work. Commit hashes are recorded **only where a
commit actually exists**.

### 7.1 This session (2026-10-09)

**Session scope:** new session bootstrapped from the external handout; orientation/audit; a
documentation-drift cleanup; establishment of this document; hardening its maintenance contract;
making explicit that this document is additional to — never a replacement for — the existing
workflow and owning documents. Later: Vector's source record, the tile subsystem (T1–T11), B4's
registration, the V1 panel validation, and the V3 setup (item 44).

| # | Work | Files | Verification | Commit |
|---|---|---|---|---|
| 1 | **Orientation audit** (no repository changes). Re-verified the handout against the repo: git state, engine build/tests, UI typecheck/tests/build, zero character-id conditionals, registry contents, no TODO markers, no engine `try/catch`. Found that the handout's "97 files · 673 pass" was inflated by two stale `dist/` artifacts (real: 95 files / 671 tests). | — | all suites green | — (read-only) |
| 2 | **Documentation-drift cleanup.** Corrected stale status labels and superseded-design claims after verifying each against the implementation. | `docs/architecture.md`, `ui/docs/assets.md`, `ui/docs/ui.md` | `git diff --check` clean; engine 671 pass; UI 286 pass; typecheck 0 | `8d8ef61` (pushed) |
| 3 | **Establish `docs/project.md`** (this document) — the permanent continuity record, its structure, and its maintenance contract. | `docs/project.md` | see §2 re-run; `git diff --check` | `98c4fab` (pushed) |
| 4 | **Harden the maintenance contract.** Added an explicit update-trigger list, the anti-duplication ("update in place") rule, the evidence-discipline rule, the end-of-task report requirement, and sharpened the "repository is authoritative if this document is stale" statement (§1.2/§1.4). Refreshed the §2 snapshot to the current HEAD and closed backlog item B2. | `docs/project.md` | `git diff --check` clean; no source/test change | `0670d2b` (pushed) |
| 5 | **Scope clarification: additional, not replacement.** Made explicit that maintaining this document is an ADDITIONAL requirement on top of existing duties — the full workflow (§3.5) and the owning documents still apply. Added §1.5 (documentation ownership map: which file owns which subject) and the `Document`-step clarification in §3.5; strengthened §1.1, §1.2 and §1.4 (rule 5 + a "summarize and point, do not duplicate" clause). No requirement removed or weakened. | `docs/project.md` | `git diff --check` clean; no source/test change; docs-only | `0670d2b` (pushed) |
| 6 | **Snapshot refresh** — corrected the three self-referential statements left stale by committing items 4–5 (§2 working-tree row, §7.1 commit columns, §10 open state) and recorded the no-per-commit-refresh policy in §1.4. | `docs/project.md` | `git diff --check` clean; docs-only | `ca21212` (pushed) |
| 7 | **Vector source record (documentation only).** Read Qiongjiu's `CharacterDef` to map the data schema, then transcribed Vector's kit from `dandegate.net/dolls/vector` into a new per-doll record. Verified each factual claim against the repo (status list, grid config, cooldown model, Confectance cap, `AffinityKeyDef`/`WeaponDef`/`imprint` shapes) and marked every gap as `[UNKNOWN]`/not-implemented rather than assuming. Downloaded 23 CDN assets and placed 19 into the asset tree (18 character + 1 weapon; **placed, not wired**). **Base stats then supplied by the user** (`[GAME]`: HP 1819 / ATK 748 / DEF 569 / Stab 10 / CR 20% / CDMG 120% / Move 6) and recorded — the one data blocker, resolved; the general fact "base Crit Rate is 20% for ALL characters" was recorded in its **owning** document `docs/research.md` §3.8. **Confectance >6 — RESOLVED [GAME]:** the user's earlier "might be a system allowing >6" hypothesis was then fully explained (2026-10-09): at **Fortification V5** Vector gains **2 Confectance slots SEPARATE from her normal 6**, and those extras are what her passive Lv.3 clause counts (+10%/+20% ATK). **U9's cap of 6 is unchanged** — the normal gauge never overflows; the engine must **not** raise `confectanceMax`. Recorded in `docs/dolls/vector.md` §4.5/§7 and `docs/research.md` §3.12. | `docs/dolls/vector.md` (new), `docs/research.md` §3.8 + §3.12, `ui/src/renderer/public/assets/characters/vector/**` (18), `ui/src/renderer/public/assets/weapons/banshees-whisper/**` (1), `docs/project.md` | claims verified by direct repo inspection; **no code/tests changed**; in-game validation **N/A** (docs-only) | `637bec5` (pushed) |
| 8 | **Elemental tiles (Burn family) documented (V3 prep).** Read the dandegate community guide "Elemental Tile Transformation" and recorded **Burn-related tiles only** in the mechanics doc: the Tile Upgrade / Polyphase Fusion layer, the base Burn tile (**Incineration → Flashover II → III**), and every Burn-containing fusion (**Scalding Vapors**, **Venomfire**, **Smoldering Suspire**, and the CN-only **Crackling Flare**) with their Lv2/Lv3 deltas. **Effect names independently resolved** from `dandegate.net/effects/<uuid>` records (10 uuids → names; only **Overburn** exists in this repo). Source is a **community guide (hierarchy level 5)**, labelled `[SOURCE]` / `Not Tested`; non-Burn tiles deliberately out of scope. **Nothing implemented.** | `docs/research.md` §3.23 (new), `docs/dolls/vector.md` (G1 cross-ref), `docs/project.md` | **no code/tests changed**; docs-only; in-game validation **N/A** | `629743e` (pushed) |
| 9 | **V2 — turn-start Confectance drain engine capability (IMPLEMENTED + TESTED).** Added the generic `turn_start_confectance_drain` `PassiveEffect` (`atkPct`, `extraSlots`, `perExtraSlotAtkPct`), a SECOND `extraConfectance` pool that `gainConfectance` fills from gains beyond `confectanceMax`, `drainAllConfectance`, and a turn-start trigger granting a round-scoped `UnitState.roundAtkPct` folded into the **existing** in-combat ATK% bucket (`statModifier`). **`confectanceMax` (U9 = 6) is UNCHANGED** — verified by a guard test. Semantics confirmed with the user: overflow fills the extras; clause 5 is additive on clause 4 → **+10/+20/+30% for 0/1/2 filled extras**; the drain consumes both pools. **No character ids anywhere.** | `src/model/types.ts`, `src/engine/resources.ts`, `src/engine/state.ts`, `src/engine/statuses.ts`, `src/engine/simulation.ts`, `src/test/confectance-drain.test.ts` (new), `docs/research.md` §3.12, `docs/dolls/vector.md`, `docs/project.md` | engine **679 pass / 0 fail** (+8 new); UI typecheck/tests/build green; **CLI output byte-identical** on `examples/qiongjiu-dummy.json` (no regression for existing characters); `git diff --check` clean | `437cee2` (pushed) |
| 10 | **V4 — status/effect inventory documented (evidence only).** Resolved **all 10** effect IDs Vector's kit references against the site's own effect records (`dandegate.net/effects/<uuid>`, `effectDetails` incl. every upgrade variant) and recorded the authoritative inventory in `docs/dolls/vector.md` **§7.1**: **2 exist** (`overburn`, `blazing_assault_ii`) / **8 missing**, each with its definition, tags, and upgrade variants. Classified the gaps: 6 reusable vocabulary additions, 3 genuinely new mechanics (one — extra actions — **out of MVP scope**), and the V3-coupled tile clauses. **Two record corrections recorded:** `Overheat Combustion` is a distinct Burn-debuff effect (resolves the V3-era ambiguity) and `Overheat` is a *third* distinct effect = **skill denial**. Design decision recorded with the user: add a **proper `whenElement`** gate to `damage_modifier` (not reuse `stack_tier_modifier`). **No code changed.** | `docs/dolls/vector.md` §7.1 + §7/G2 + §10, `docs/research.md` §3.23.6 (cross-ref), `docs/project.md` | **docs only — no code/tests changed**; `git diff --check` clean; in-game validation **N/A** | `cb2d0e1` (pushed) |
| 11 | **V4 slice 1 — Extra Command (IMPLEMENTED + TESTED).** Added the generic `extra_action` `StatusEffect` kind + the `extra_command` status (`category: "state"`) + an **action loop** in the turn loop driven by the previously-vestigial `UnitState.actionBudget`. Semantics confirmed with the user: the holder acts again in the same unit-turn (e.g. Ultimate → Skill 1/2 or Basic), **cannot move** during the extra action, **one extra action per stack**; the end-of-action tick runs **once**, after all actions. Data-driven — no character or skill ids. | `src/model/types.ts`, `src/data/statuses.ts`, `src/engine/simulation.ts`, `src/test/extra-command.test.ts` (new), `docs/research.md` §3.24 (new), `docs/dolls/vector.md`, `docs/validation-checklist.md`, `docs/project.md` | engine **685 pass / 0 fail** (+6 new); UI typecheck/tests/build green; **CLI output byte-identical**; `git diff --check` clean | `cb2d0e1` (pushed) |
| 12 | **V4 slice 2 — Apathetic Resistance (IMPLEMENTED + TESTED).** Added **`critDmg`** to the `stat_modifier` stat union, kept it **continuous** in `statModifier`, and routed `actor.critDmg` through that ONE path at the crit resolution site — so a Crit-DMG status enters the **confirmed** `1 + Crit DMG` multiplier (U1/U19) with no parallel crit path. Added the `apathetic_resistance` status (Crit DMG **+25%**, 2 turns, `purgeable: false` — the source states "cannot be cleansed"). Duration follows the in-game-**VALIDATED** U7 self-applied tick rule (inherited, not re-derived). | `src/model/types.ts`, `src/engine/statuses.ts`, `src/engine/simulation.ts`, `src/data/statuses.ts`, `src/test/apathetic-resistance.test.ts` (new), `docs/research.md` §3.10 + §3.25 (new), `docs/dolls/vector.md`, `docs/project.md` | engine **692 pass / 0 fail** (+7 new); UI typecheck/tests/build green; **CLI output byte-identical**; `git diff --check` clean; scratch probe file removed | `95717b0` (pushed) |
| 13 | **V4 slice 3 — per-element gate `whenElement` (IMPLEMENTED + TESTED).** Added the optional `whenElement?: (Element \| null)[]` field to the `damage_modifier` union member and consumed it in **three** places (`additiveDealtBonus`, `additiveTakenBonus`, `multiplicativeTakenMods`) so a declared gate is **never silently ignored** regardless of scope or mode. Semantics are the SAME OR-list as the existing attachment-set / Remolder element gates; `null` matches a phase-less hit. Motivated by Accelerant (Burn dmg *dealt* +10%) and Overheat Combustion V1 (Burn dmg *taken* +30%) — **neither status is implemented by this**; it supplies their element gate only. | `src/model/types.ts`, `src/engine/statuses.ts`, `src/test/element-gate.test.ts` (new), `docs/research.md` §3.26 (new), `docs/dolls/vector.md`, `docs/project.md` | engine **701 pass / 0 fail** (+9 new); UI typecheck/tests/build green; **CLI output byte-identical**; `git diff --check` clean | `5e3911a` (pushed) |
| 14 | **V4 slice 4 — start-of-action status tick `ownActionStart` (IMPLEMENTED + TESTED).** Added `"ownActionStart"` as a THIRD `tickAt` value (StatusDef + StatusOverride) and generalized `tickStatuses` to match the declared point directly (so a status fires at exactly ONE point). New handler `applyStartOfActionStatusEffects` (status-sourced fixed damage; `heal` deliberately excluded — it is an action-END effect). Fired at the holder's turn start **before movement and the action**, for team units AND the dummy's pass-turn (so target-side debuffs like Overheat Combustion tick). Ordering confirmed with the user: turn starts → effect → the unit acts. | `src/model/types.ts`, `src/engine/statuses.ts`, `src/engine/simulation.ts`, `src/test/start-of-action-tick.test.ts` (new), `docs/research.md` §3.27 (new) + U7 row, `docs/dolls/vector.md`, `docs/project.md` | engine **709 pass / 0 fail** (+8 new); UI typecheck/tests/build green; **CLI output byte-identical**; `git diff --check` clean | `b041e08` (pushed) |
| 15 | **V4 slice 5 — all-allies status targeting `all_allies` (IMPLEMENTED + TESTED).** Added `"all_allies"` as a third `StatusApplySpec.target`: **every member of the allied team (`state.units`), INCLUDING the acting unit**; the enemy/dummy is never included. `applySkillStatuses` resolves a recipient LIST per spec, and the `beforeSupportStatuses` path uses the SAME rule (that path previously ignored `spec.target` entirely — a latent silent-ignore, now fixed with the existing Qiongjiu V4 spec's behaviour preserved). **Reporting stays ONCE PER SPEC** — the log arrays carry no unit attribution, so the fan-out must not list an id once per recipient; two specs applying the same id still report twice (the established SB II at-max semantics). | `src/model/types.ts`, `src/engine/simulation.ts`, `src/test/all-allies-targeting.test.ts` (new), `docs/research.md` §3.28 (new), `docs/dolls/vector.md`, `docs/project.md` | engine **716 pass / 0 fail** (+7 new); UI typecheck/tests/build green; **CLI output byte-identical**; `git diff --check` clean. **Two existing tests initially failed** (my first dedupe collapsed two same-id specs) — fixed by reporting once per spec; suite green after | `45ed287` (pushed) |
| 16 | **V4 slice 6 — count-by-classification scaling `perMatching` (IMPLEMENTED + TESTED).** Investigated the user's hypothesis that this already existed: **half true** — `StatusDef.phase` exists but is a *boolean any-match* consumed by ONE gate (Phase Strike), and **nothing counts statuses** (no count vocabulary, no `statuses.filter().length` scaling; `stack_tier_modifier` counts *stacks of one status*, a different thing). Added the generic `damage_modifier.perMatching?: { element; category }` + the `countMatchingStatuses` helper, honored on **both scopes and both modes** (incl. multiplicative, so it is never silently ignored). **Counted PER STATUS, never per stack**; the count is over the unit each site already scans (dealt ⇒ holder's statuses; taken ⇒ target's). **Self-counting: the status counts ITSELF** (literal reading of "every Burn buff"/"each Burn debuff", which state no exception — user decision; Accelerant alone ⇒ +5%, Smolder alone ⇒ +3%; numeric outcome **Not Tested**). Classification data: new `StatusDef.element` ("element affiliation"), deliberately **SEPARATE from `phase`** so an ATK buff cannot satisfy the Phase Strike gate; populated **only where the source states it** — `overburn` (Burn/Debuff) and `blazing_assault_ii` (Attack/Buff/Burn), both from Vector's inventory Tags column. Motivated by Smolder V4 / Accelerant V6 — **neither status is implemented by this**; it supplies their scaling only. | `src/model/types.ts`, `src/engine/statuses.ts`, `src/data/statuses.ts`, `src/test/count-by-classification.test.ts` (new), `docs/research.md` §3.29 (new), `docs/dolls/vector.md`, `docs/project.md` | engine **730 pass / 0 fail** (+14 new); UI typecheck/tests/build green; **CLI output byte-identical** (14,581 / 7 actions); `git diff --check` clean. **One new test initially failed** — my own assertion bug (I expected `+6%` for "2 stacks × 0 matches", but 0 matches ⇒ 0 is correct); fixed the test, and it forced the self-counting question to be settled explicitly rather than assumed | `b0ccf7c` (pushed) |
| 17 | **V4 slice 7 — enemy-status support trigger `onEnemyStatusApplied` (IMPLEMENTED + TESTED).** Added a SECOND `support_attack.trigger` value as a **separate union member**, so `statusId` is REQUIRED at compile time (a missing status can never be a silently inert trigger). It fires when an enemy **NEWLY GAINS** the declared status — detected by snapshotting every enemy's carried status ids before the action and diffing after, so a **refresh is not an infliction**. Semantics confirmed with the user: it fires at the **existing post-action point** (reusing the quota / no-chaining / logging flow wholesale), and it fires **regardless of who inflicted the status, INCLUDING the holder itself** (the "another unit acted" rule belongs to `onAllySingleTargetHit` only); FK6's *"once per turn"* is the existing **per-round quota** (`perRoundMax: 1`), no new counter. The ally-hit rule's `finalDamage > 0` fidelity is **NOT inherited** (its own precondition), so a 0-damage debuff application still fires this trigger; and the acting unit is still excluded from the ally-hit rule (asserted by a control test). **Corrected a real doc drift:** `docs/research.md` §3.14 claimed an *"event-bus: `onAllySingleTargetHit`, `onDebuffApplied`, `onUnitAttacked`, etc."* — **no such bus exists**, and those two triggers were never implemented. | `src/model/types.ts`, `src/engine/simulation.ts`, `src/test/enemy-status-trigger.test.ts` (new), `docs/research.md` §3.30 (new) + §3.14 (drift corrected), `docs/dolls/vector.md` (§7.1 #8, gap table, FK6, G6), `docs/project.md` | engine **740 pass / 0 fail** (+10 new); UI typecheck/tests/build green; **CLI output byte-identical** (14,581 / 7 actions); `git diff --check` clean; independently probed (8 checks incl. refresh-no-refire, self-infliction, and the ally-hit control). **Two of my own test-fixture bugs found and fixed** (wrong expected damage — I wrongly applied Qiongjiu's No-Cover bonus to a fixture with no such passive; and a mistyped option name) — the engine was correct both times | uncommitted (§10) |
| 18 | **V4 slice 8 — skill denial / "Command Prohibition" (IMPLEMENTED + TESTED).** Added the `StatusEffect` member `{ kind: "deny_skills" }` and wired `slotAvailable` (the single action-selection gate `pickAction` walks) to the new exported predicate `skillDenied`. Semantics confirmed with the user: **ACTIVE skills + the ULTIMATE are denied; the BASIC attack never is** (so a denied unit can never be soft-locked). **The immunity is an ENGINE LAW, not a data flag — the user's explicit requirement:** denial NEVER applies to a non-doll unit (`kind !== "doll"`) or to an `isBoss` unit, enforced INSIDE `skillDenied` so no future status can bypass it by omitting a field. Rationale: the simulator only fights bosses/dummies, and in-fiction Command Prohibition does not work on bosses. **Accepted, documented consequence:** denial is INERT on every current enemy (the immunity law, plus enemies never pick actions at all — the dummy takes a pass-turn), so the mechanic has real behaviour only when the status lands on a DOLL. | `src/model/types.ts`, `src/engine/simulation.ts`, `src/test/skill-denial.test.ts` (new), `docs/research.md` §3.31 (new), `docs/dolls/vector.md` (§7.1 #5 + gap table), `docs/project.md` | engine **752 pass / 0 fail** (+12 new); UI typecheck/tests/build green; **CLI output byte-identical** (14,581 / 7 actions); `git diff --check` clean; independently probed (immunity matrix + read-only). **Three of my own fixture bugs found and fixed** — a registry that resolved synthetic statuses against production data, and twice wrong expectations about WHICH action the denial lands before; the engine was correct every time | uncommitted (§10) |
| 19 | **V4 slice 9 — area/radius targeting (IMPLEMENTED + TESTED).** Investigated the grid first (the user's request): it already provides placements keyed by `unitId` (so a doll resolves to its tile), Manhattan distance, and tile keys — but **no radius/area enumeration existed** (`withinRadius\|unitsWithin\|…` ⇒ zero hits), and `damageCategory: "aoe"` is descriptive only (its own doc says target SELECTION "is NOT modeled"). Added the **`AreaShape`** vocabulary (`"manhattan"` diamond / `"square"` Chebyshev block) + pure **`areaTiles`** / **`allyIdsInArea`** / **`chebyshev`**, and **`StatusApplySpec.target: "ally_area"`** + paired `allyArea`. **The shape ambiguity is the point:** the source says both *"within a 1-tile area"* and *"area is increased to 3×3"*, which may be **two different metrics** — so BOTH are expressible and the per-effect choice is DATA, **Not Tested**; the engine asserts neither. No-grid ⇒ **honest error** (user decision), never a silent approximation. Refactored recipient resolution into ONE shared helper used by both status paths (they previously duplicated the `all_allies` rule by hand — a third mode would have been a divergence point). **Found and recorded a previously-untracked gap:** Overburn's own *"allies within 1 tile"* clause is **not implemented** and was recorded as a gap **nowhere** — now on the record. | `src/model/grid.ts`, `src/model/types.ts`, `src/engine/grid.ts`, `src/engine/simulation.ts`, `src/test/area-targeting.test.ts` (new), `docs/research.md` §3.32 (new), `docs/grid.md`, `docs/dolls/vector.md`, `docs/project.md` | engine **770 pass / 0 fail** (+18 new); UI typecheck/tests/build green; **CLI output byte-identical** (14,581 / 7 actions); `git diff --check` clean; independently probed (ASCII-rendered diamond vs square, closed-form counts, placement resolution). **One of my fixture bugs again** (allies not registered in the synthetic registry) — engine correct | uncommitted (§10) — **shape question RESOLVED in slice 11** |
| 20 | **V4 slice 10 — holder-side area targeting: SCOPED AND DEFERRED (documentation only; no code).** Investigated Overburn's *"allies within 1 tile"* clause as planned — and found it is **NOT the small wiring job it was described as**. Two corrections, both recorded: (1) **it is a DIFFERENT AXIS** — the clause is **HOLDER-side** (Overburn sits on an ENEMY, so "the holder and allies within 1 tile" means that enemy's neighbours), whereas slice 9's `ally_area` is **CASTER-side** (`state.units`); **slice 9's docs implied it supplied this vocabulary — that was wrong and is corrected** in `research.md` §3.32. (2) **It is unbuildable and unverifiable in the MVP** — the only enemy is a single dummy with no neighbours, and `grid.enemyUnits[].hp` is **declared but never read** (FK4 line hits only LOG `finalDamage`; they never apply HP damage nor `accumulateDamage`), so there is no enemy-side damage sink and a correct implementation would be indistinguishable from doing nothing. User decision: **record accurately and DEFER the build**, and accept the single-dummy enemy model as a **deliberate MVP boundary, not a defect** — no speculative infrastructure (the same call as Apex/WIP and FK6's applier-less gate). Added `research.md` **§3.33** (the deferred gap, with what it would require), and `vector.md` **G14/G15** (the two gaps this uncovered, incl. the decorative `enemyUnits` HP). **No code changed.** | `docs/research.md` §3.32 (corrected) + §3.33 (new), `docs/dolls/vector.md` (§7.1 #1/#3, gap table, G14/G15, remaining work), `docs/project.md` | **docs only — no code/tests changed**; in-game validation **N/A**; `git diff --check` clean | uncommitted (§10) |
| 21 | **V4 slice 11 — area SHAPE question RESOLVED (evidence-driven; docs + comments only, no behaviour change).** The user pointed at `dandegate.net/dolls/vector` ("the area/tiles are present here"). Found the site's **`/api/range-maps` endpoint**, which serves the game's own **range-map targeting sprites** — the diagrams the game displays when aiming. Downloaded and visually inspected them: **`Range 1, Area 3x3` and `Range 3x3, Area 3x3` are 3×3 SQUARE blocks (corners filled); `Self, Area 9x9` is a square block; while `Area 1/3/6/7` at various ranges are DIAMONDS.** So the mapping is **numeric areas ⇒ `manhattan` (diamond); `NxN` areas ⇒ `square` (Chebyshev)** — which also finally explains V1's *"area **is increased to** 3×3"* (5 tiles → 9 tiles, a real increase; under the old "all Manhattan" reading the phrase was incoherent). **Provenance is the community database (hierarchy level 5)**, so the strict project state stays **Not Tested** pending our own in-game confirmation — recorded as a documented default with direct UI evidence, NOT as Validated. Also confirmed `ally_area` still has **no consumer** (every Vector area clause is holder-side). | `docs/research.md` §3.32 (Evidence block + unknowns), `docs/grid.md`, `docs/dolls/vector.md`, `src/model/grid.ts` + `src/engine/grid.ts` + `src/test/area-targeting.test.ts` (comment/accuracy only), `docs/project.md` | **no behaviour change** — engine **770 pass / 0 fail**; CLI byte-identical; `git diff --check` clean | uncommitted (§10) |
| 22 | **V4 slice 12 — FK4 secondary damage counted in totals (BUG FIX) + `enemyUnits` declared props.** Investigating the `enemyUnits` HP question surfaced **two** gaps, not one. **(a) A real reporting bug:** FK4's secondary (line) damage was computed and logged but **never accumulated**, so `totals.damage`/`byCharacter`/`bySource` **silently under-reported every FK4 line hit** (measured: 0/1/2 line enemies ⇒ totals stuck at 1003 while logged secondaries were 0/427/854). **No test caught it** — FK4 tests asserted per-event `finalDamage` but never `totals`. Fixed by returning the secondary total from `guideLineSecondaryHits` and folding each hit into `state.accum` — deliberately **without an extra action** (same cast = 1 action) and under the **same source bucket** as the primary. Verified: 0→1003, 1→1430, 2→1857; actions stay 1; `bySource.active` = 609+854. **Mutation-checked** — the two new regression tests FAIL without the fix and pass with it. **(b) `enemyUnits` are props, not combatants** (user decision): the never-read `hp`/`stability`/`weaknessTags` fields were **removed** from `GridConfig.enemyUnits` (and the UI mirror), and the stale doc comment corrected (they DO carry statuses). Making them real combatants stays deferred — the same blocker as G14. | `src/engine/simulation.ts`, `src/model/grid.ts`, `ui/src/shared/engine-types.ts`, `src/test/fk4-point-of-vulnerability.test.ts`, `src/test/remolder-bulwark.test.ts`, `docs/research.md` §3.34 (new), `docs/validation-checklist.md` row 42, `docs/dolls/vector.md` (G15), `docs/project.md` | engine **772 pass / 0 fail** (+2 new); UI typecheck/tests (286)/build green; **CLI output byte-identical** (14,581 / 7 actions — no grid ⇒ no FK4 line); `git diff --check` clean; mutation check confirms the tests pin the bug | uncommitted (§10) |
| 23 | **Tiles T1/M1 — tile identity + storage (IMPLEMENTED + TESTED).** First slice of the tile system, from the plan in the new **`docs/tiles.md`** (gap inventory M1–M12, 12 slices T1–T12). Delivered **storage and identity ONLY**: the `TileEffect` type + `GridState.tiles: Map<string, TileEffect>`, initialised empty — no generation, upgrade, fusion, triggers or duration ticking (those are T3+). Sited on the **runtime** `GridState`, not `GridConfig` (which holds STATIC terrain), keyed by the existing `tileKey`, type in `model/grid.ts`. **Three decisions (user, 2026-10-10):** (1) **full model** (not Vector-minimal); (2) **TWO duration values** — `initialRounds` (2) for the FIRST tile created at a position and `resetRounds` (3) for every SUBSEQUENT addition there; **at the time this was recorded as a source conflict, but the project owner CLARIFIED it in item 24 as a RULE — two values for two different events** (see item 24); (3) **`elements` as a LIST** — forced by *"fusion tiles are not overwritten by a third element"*, so "last element wins" cannot express it. Verified no UI change is needed (the UI mirrors only `GridConfigView`, never `GridState`). Tests include a **scope guard asserting no tile-rule functions exist yet**. | `src/model/grid.ts`, `src/engine/grid.ts`, `src/test/tiles.test.ts` (new), `docs/tiles.md` (new: plan + §10 record), `docs/research.md` §3.23.6, `docs/grid.md`, `docs/project.md` §1.5 | engine **783 pass / 0 fail** (+11 new); 106 src == 106 dist; UI typecheck/tests (286)/build green; **CLI output byte-identical** (14,581 / 7 actions); `git diff --check` clean | `c2d66ad` (pushed) |
| 24 | **Tile duration RULE clarified — the "conflict" was not a conflict (docs/model/tests; no behaviour change).** The project owner supplied the authoritative rule: **the FIRST tile created at a position uses its initial generation duration (2 turns); whenever ANOTHER tile effect is added at that SAME position the tile upgrades one level (up to Level 3) and its duration RESETS to 3 turns; further additions at Level 3 do NOT level it but STILL reset its duration to 3.** So the two figures are **two values for two different EVENTS**, not competing readings — which is exactly why `TileEffect` keeps them as two fields and why they must never be collapsed. **No model change was needed** (the two fields were already right); this slice corrected the *documentation*, which had wrongly called it an unresolved source conflict, and strengthened the tests to pin the RULE. | `src/model/grid.ts` (`TileEffect` doc), `src/test/tiles.test.ts` (+1 test, wording), `docs/research.md` §3.23.1 (rule) + §3.23.6, `docs/tiles.md` (§5, §6, §7, §10), `docs/project.md` | engine **784 pass / 0 fail** (+1 new); UI typecheck/tests (286)/build green; **CLI output byte-identical** (14,581 / 7 actions); `git diff --check` clean | `4c63337` (pushed) |
| 25 | **Tiles T2/M2 — the unit-on-tile query (IMPLEMENTED + TESTED; pure).** Second tile slice, from `docs/tiles.md` (gap M2). Adds the query every tile trigger/gate needs — "who is standing here" — covering all THREE occupant kinds in ONE API, because they live in three places: allies in `placements`/`allyTiles` (1×1), grid enemies in `enemyUnits[].coord` (1×1 line props), and the **boss/dummy in NEITHER** (`boss.center` + footprint) — so a `placements`-only lookup MISSES the dummy, and the dummy is the only enemy the MVP is observable against. New: `TileOccupant` (`{kind:"ally"\|"enemy"\|"boss"}`; identity only, no position; the boss has **no id**, since `BossPlacement` has none) + `occupantsOnTiles` (the primitive), `occupantsAtTile`, `occupantsInArea` (reuses `areaTiles`), `tilesOccupiedBy` (the reverse). **Choices:** (1) **footprint-aware** — the boss reports on EVERY footprint tile, matching `enemyTiles`; (2) **occupancy ≠ range origin** — occupancy spans the footprint while the range origin stays the **center** tile (`unitDistance`), kept explicitly apart; (3) `occupantsAtTile` returns an **array** so a malformed config (overlapping `enemyUnits`, which `buildGrid` does not reject) reports the truth instead of hiding an occupant behind an **invented precedence** — **no `buildGrid` validation was added** (T2 is a query slice). Whether a tile *effect* treats a non-center footprint tile as "standing" is **T8/T9's** question, flagged there, not decided here. | `src/model/grid.ts` (`TileOccupant`), `src/engine/grid.ts` (4 pure queries), `src/test/tile-occupancy.test.ts` (new, 18), `docs/tiles.md` (§4, §6, §10), `docs/grid.md` (new Occupancy section + corrected the stale "no per-tile effect storage" claim), `docs/project.md` | engine **802 pass / 0 fail** (+18 new); 107 src == 107 dist; UI typecheck/tests (286)/build green; **CLI output byte-identical** (14,581 / 7 actions); **mutation check** (boss treated as center-only) failed exactly 3 footprint tests, then reverted; `git diff --check` clean | `1799d32` (pushed) |
| 26 | **Tiles T3/M3 — tile generation + area targeting (IMPLEMENTED + TESTED).** Third tile slice. **First it resolved §7 decision 5** — the gate on all tile BEHAVIOUR: the guide said the feature was CN-only, so modelling it risked a G14-style deferral. **The project owner confirmed (2026, direct in-game evidence — source hierarchy LEVEL 1) that the tile feature IS live in global**, so T3+ is real implementation. (It confirms the feature EXISTS; every rule VALUE stays `[SOURCE]`/Not Tested, and the CN naming question — decision 4 — is untouched.) Delivered in a **NEW module `src/engine/tiles.ts`**, deliberately the tile counterpart of `stability.ts`: `model/grid.ts` owns the `TileEffect` value type, `engine/grid.ts` owns state + pure geometry, `engine/tiles.ts` owns the rules that CHANGE that state. Adds `TILE_INITIAL_ROUNDS = 2` / `TILE_RESET_ROUNDS = 3` / `TILE_BASE_LEVEL = 1`, `TileGenerationSpec`, and `generateTiles(state, spec)` → creates a tile on every in-bounds tile of the area, seeding the initial duration, and **returns the tiles it created**. **Choices:** (1) **a new module, not `grid.ts`** — `grid.ts`'s exports are pure, generation MUTATES `state.tiles`, and `stability.ts`/`cooldowns.ts`/`resources.ts` already set that pattern (side benefit: T1's `grid.js` scope guard stays green and meaningful); (2) **areas reuse `AreaShape`/`areaTiles` unchanged** — the shape stays DATA (numeric ⇒ diamond, `NxN` ⇒ square), so the [SOURCE] provenance is not laundered into an engine assumption; (3) **initial duration only** — generation writes `initialRounds` (2) and stores `resetRounds` (3) untouched for T5/T7; (4) **an occupied tile is left UNTOUCHED** — the *"another tile effect added → upgrade + reset"* clause is the **upgrade** slice (T5), so T3's "untouched" is the slice boundary made testable (**T5 will replace that expectation**); (5) **NO terrain filter** (no invention) — generation lands on blocked tiles and the boss footprint alike, and whether it *should* skip impassable terrain is unstated → new §7 **decision 6**, Not Tested; (6) **empty `elements` throws** (a tile's element set IS its identity; matches `buildGrid`'s validate-and-throw), and the element array is **copied** so a tile cannot alias a caller's array; (7) **`version` defaults to `"allied"`** (the only reachable version) but is overridable so T6 needs no signature change. | `src/engine/tiles.ts` (new), `src/test/tile-generation.test.ts` (new, 18), `docs/tiles.md` (§2 Risk 1, §3 retitle, §4, §6, §7 decisions 5/6, §10), `docs/research.md` §3.23 (CN-only → confirmed live on global), `docs/project.md` | engine **820 pass / 0 fail** (+18 new); 108 src == 108 dist; UI typecheck/tests (286)/build green; **CLI output byte-identical** (14,581 / 7 actions); **mutation check** (seed `resetRounds` as a new tile's duration; drop the occupied-tile guard) failed exactly the duration + boundary tests, then reverted; `git diff --check` clean | `c95f298` (pushed) |
| 27 | **Tiles T4/M4 — the lifecycle (IMPLEMENTED + TESTED).** Fourth tile slice: the tile's duration CLOCK. Adds `resetTileDuration(effect)` — sets `durationLeft` to the tile's OWN `resetRounds` (3), the duration half of the layer's *"resets to 3 rounds"* and, at **Lv3**, the entire *"only refreshes duration"* case — and `tickTiles(state): string[]` — the end-of-round clock that decrements every tile, removes those reaching 0, and returns the **keys that expired**. **The slice boundary is the point:** (1) **T4 owns TIME, T5 owns LEVELLING** — the clause is *"upgrades one level AND its duration resets"*, so `resetTileDuration` ships the time half ALONE for T5 to compose with a level bump, which also keeps T4 entirely free of the element-matching question (*"the SAME element"* levels a tile) that belongs to T5's evidence; (2) **no `applyEffects` callback** — `tickTiles` never decides WHO a tile affects (that is T8's *"remain on the area after ending their action"* and T9's *"while on a tile"*), and adding a callback now would invent a signature for a rule that is not yet established (T8 can take occupants at its own call site via `occupantsAtTile`, T2); (3) **round-scoped clock** (like `endOfRoundStability`), not holder-action-scoped — a tile is terrain with its own clock; (4) **copy-then-delete** so a future `applyEffects` cannot corrupt iteration. **NOT wired into the turn loop — deliberately:** ticks/expiry are unobservable until a tile can DO something (T8), so wiring it now would add unexercisable code. T3's scope guard was **ADVANCED deliberately** (`tickTiles` moved from "must not exist" to positively asserted by T4) rather than loosened. | `src/engine/tiles.ts` (`resetTileDuration`, `tickTiles`), `src/test/tile-lifecycle.test.ts` (new, 16), `src/test/tile-generation.test.ts` (scope guard advanced), `docs/tiles.md` (§4, §6, §10), `docs/project.md` | engine **836 pass / 0 fail** (+16 new); 109 src == 109 dist; UI typecheck/tests (286)/build green; **CLI output byte-identical** (14,581 / 7 actions); **mutation checks** (off-by-one expiry → 8 failures; hard-coded reset value ignoring the stored field → 1 failure) then reverted; `git diff --check` clean | `8236e55` (pushed — combined with item 28) |
| 28 | **Tiles T5/M5+M7 — Tile Upgrade + Polyphase Fusion (IMPLEMENTED + TESTED).** Fifth tile slice, **and a merge**: the project owner directed fusion be **pulled into T5** rather than left for T7, since the upgrade and fusion rules share one core (*"generate onto the same tile"*) and one call site — splitting them meant writing the addition rule twice. **M7/T7 is absorbed.** **The slice also re-found evidence the repo had missed:** re-reading the source turned up the guide's **"Polyphase Fusion List"** and a **replacement-protection clause**, so `research.md` §3.23 was corrected — **8 fusible pairs, not 4** (the four Burn pairs plus `Corrosion+Hydro`, `Electric+Hydro`, `Electric+Corrosion`, `Freeze+Hydro`; the previous "7 of 10, missing Corrosion+Freeze/Electric+Freeze" note undercounted), the two genuinely non-fusible pairs are **Electric+Freeze** and **Corrosion+Freeze**, and the four non-Burn pairs' **effect text is now a recorded GAP** (pair membership is authoritative; effects untranscribed because nothing yet needs them). Adds `FUSIBLE_PAIRS` + `isFusiblePair` (data from the guide's list), `TILE_MAX_LEVEL`, `TileAdditionOutcome`/`TileAdditionResult`, and `applyTileAddition` — **the rule, in evaluation order**: (1) **shared element → LEVEL UP** (cap 3; at Lv3 only the clock refreshes; **also how a fusion tile levels**, since *"either of the original fused elements can be used"* — one branch covers both); (2) **fusion tile → PROTECTED** (*"won't be overwritten if there is an attempt to generate a third element"*); (3) **fusible pair → FUSION** carrying BOTH elements and **PRESERVING the level** (*"the resulting fusion tile will start at the existing tile's upgrade level"* — neither reset nor +1); (4) **disjoint + non-fusible → upgraded ⇒ PROTECTED, base ⇒ REPLACED**. Every mutation resets the duration via T4's `resetTileDuration` (composed, not re-implemented) and records `generatedBy`/`version`. `generateTiles` now returns `TileAdditionResult[]` and routes occupied positions through the rule. **Choices:** one core function with two rule paths; fusion preserving the level deliberately; replacement's **Lv1 + duration 3 is the one INFERENCE** (§7 **decision 7** — the guide implies replacement but states no level); deterministic element order; and `generateTiles`' contract change **supersedes T3's "occupied tile untouched" boundary** (that test was rewritten to pin the new contract; **nothing else was weakened**). | `src/engine/tiles.ts`, `src/test/tile-upgrade.test.ts` (new, 28), `src/test/tile-generation.test.ts` (superseded boundary rewritten for the new return type), `docs/tiles.md` (§4 M5/M7, §6 T5/T7 merge + order, §7 decisions 1/6/7/8, §10), `docs/research.md` (§3.23 scope, §3.23.1 protection rule, §3.23.4 COMPLETE pair list, §3.23.6 corrections), `docs/project.md` | engine **864 pass / 0 fail** (+28 new); 110 src == 110 dist; UI typecheck/tests (286)/build green; **CLI output byte-identical** (14,581 / 7 actions); **mutation checks** (fusion resetting the level → 6 failures; protecting every tile rather than only upgraded ones → 4 failures) then reverted; `git diff --check` clean | `8236e55` (pushed — combined with item 27) |
| 29 | **Tiles T6/M6 — versioning (IMPLEMENTED + TESTED).** Sixth tile slice: which SIDE a tile's effects land on (*"These correspond to the source that created the tile"* / *"set by whichever unit last generated"*). T5 already implemented the UPDATE semantics (every mutating addition re-stamps `version`), so T6 supplies the **vocabulary** + **how a version is determined**. Delivered: the named **`TileVersion`** type + **`TILE_VERSIONS`** in `model/grid.ts` (one vocabulary — no more inline unions in `TileEffect`/`TileGenerationSpec`), and **`tileVersionFor(grid, generatorId)`** + the private **`resolveVersion`** in `engine/tiles.ts`. **OWNER DECISION 9:** the version is **DERIVED FROM THE GENERATOR'S SIDE** — reading the engine's existing structural split (`grid.placements` → `"allied"`, `grid.enemyUnits` → `"enemy"`) — **KEEPING the explicit `spec.version` override**. An `affiliation` field on `UnitState` was deliberately NOT added: the engine has none, and inventing one to serve tiles would be mechanics invention. The override exists because the source allows a **terrain effect** to create tiles — a generator that is not a placed unit and cannot be derived (this is also what makes `"neutral"` reachable). **Unknown id derives NOTHING** (caller falls back to `"allied"`), which is exactly T3–T5's behaviour, so **T6 changes no existing outcome**. The **boss has no id** and is not derivable. **Scope:** T6 determines the LABEL; what a version DOES (*"Enemy versions swap which units are targeted; neutral versions apply all effects"*) is applying debuffs — T8/T9. `"enemy"` is modeled but unreachable in play (no enemy generator). **NOTE:** `docs/project.md` was CORRUPTED mid-task by an accidental `Get-Content`/`Set-Content` ANSI round-trip (369 lines of mojibake); it was restored from HEAD and every edit re-applied with the proper file tools, verified clean (0 mojibake). Recorded because the same class of error is a known project hazard. | `src/model/grid.ts` (`TileVersion`, `TILE_VERSIONS`, field types), `src/engine/tiles.ts` (`tileVersionFor`, `resolveVersion`, `applyTileAddition` now takes `state`), `src/test/tile-versioning.test.ts` (new, 16), `src/test/tile-upgrade.test.ts` (scope guard advanced), `docs/tiles.md` (§4 M6, §6 T6, §7 decision 9, §10), `docs/project.md` | engine **880 pass / 0 fail** (+16 new); 111 src == 111 dist; UI typecheck/tests (286)/build green; **CLI output byte-identical** (14,581 / 7 actions); **mutation checks** (dropping the enemy branch → 7 failures; ignoring the override → 3 failures) then reverted; `git diff --check` clean | `8a8d1c2` (pushed — combined with item 30) |
| 30 | **Tiles T8/M8 — trigger (b): the end-of-action tile trigger, the tile-effect DATA table, and the loop wiring (IMPLEMENTED + TESTED).** Seventh tile slice. **Scope was reduced by evidence, not convenience:** the three triggers were to ship together, but T8 *applies statuses* and **9 of the 10 named tile-effect statuses do not exist** (`overburn` is the only one) while `applyStatus` **THROWS** on an unknown id — so a literal all-three slice would have required inventing the nine undefined statuses, which the rules forbid. **OWNER DECISION 10:** mechanism + **trigger (b)** — *"applies … to units that REMAIN ON THE AREA AFTER ENDING THEIR ACTION"* — **data-driven, populated with Overburn only**; triggers **(a)** (on-generation damage) and **(c)** (every-3-Burn-hits counter) are **recorded gaps**; for (c) the counter lives **per-UNIT on the unit's own state** (not a per-tile map — *"every 3 times THEY take Burn damage"* is about the unit). Delivered: **NEW `src/data/tile-effects.ts`** — the tile-effect DATA table keyed by element set (order-insensitive) + level, listing `applies` (statuses that EXIST) plus **`pendingStatusIds`** (the source's other named statuses — Conflagration/Combustion/Combustion II — recorded as explicit, machine-visible gaps rather than silently dropped); an unrecorded (element set, level) returns `undefined` ⇒ **apply nothing** (the state of every fusion and non-Burn tile). In `engine/tiles.ts`: **`tileAppliesToUnit(version, targetIsAlly)`** (T6's deferred *"what a version DOES"*: allied→enemies, enemy→allies, neutral→everyone), **`tileEffectSource`** (provenance derived from element set + level, never a CN name) and **`applyTileEffectsOnActionEnd`** (reuses T2's footprint-aware occupancy; one application per distinct tile effect). **WIRING:** the trigger fires in `endOfOwnTurn` and **`tickTiles` is now wired into `endOfRound`** (T4's clock, which shipped unwired because it was unobservable). **A FAILING END-TO-END TEST FOUND A REAL GAP:** fixed damage is *"X% of the APPLIER's ATK"* and the engine's fixed-damage path returns early with **no applier** — so an unattributed tile applied Overburn that dealt NO damage. The applier is now the tile's **generator** (`effect.generatedBy`), resolved only when that id names a real allied unit; otherwise the status still applies but its applier-ATK damage is **inert** (**no ATK is invented**). **A MUTATION CHECK EXPOSED THAT THE WIRING WAS UNOBSERVABLE** (commenting out the trigger broke no test — nothing could put a tile on the grid mid-simulation, since no skill generates tiles yet): per the owner, **`GridConfig.initialTiles`** was added as a scripted, deterministic **scenario affordance mirroring the existing `moves`** — explicitly NOT a game mechanic — so an end-to-end test now runs a REAL simulation whose dummy stands on a seeded Burn tile; the same mutation now FAILS. (`TILE_INITIAL_ROUNDS`/`TILE_RESET_ROUNDS` moved to `model/grid.ts`, re-exported by `engine/tiles.ts`, to avoid a `grid → tiles` import cycle.) **NOT built:** triggers (a)/(c), the 9 undefined statuses (T11), every fusion tile's applied set, and *"applies Burn weakness"* (T10). | `src/data/tile-effects.ts` (new), `src/engine/tiles.ts`, `src/engine/grid.ts` (`initialTiles` seeding + constants), `src/model/grid.ts` (duration constants + `initialTiles` type), `src/engine/simulation.ts` (trigger + `tickTiles` wiring), `src/test/tile-triggers.test.ts` (new, 23), `src/test/tile-versioning.test.ts` (scope guard advanced), `docs/tiles.md` (§4 M8, §6 T8, §7 decisions 10/11, §10), `docs/research.md` §3.23.6, `docs/project.md` | engine **903 pass / 0 fail** (+23 new); 112 src == 112 dist; UI typecheck/tests (286)/build green; **CLI output byte-identical** (14,581 / 7 actions); **mutation checks** (trigger wiring removed → 1 failure, the end-to-end test — the check that previously passed SILENTLY; neutral targeting neutered → 2 failures) then reverted; `git diff --check` clean | `8a8d1c2` (pushed — combined with item 29) |
| 31 | **Tiles T11/M11 — the missing tile-effect statuses (3 DEFINED, 6 BLOCKED). PARTIALLY DONE 2026.** **The predicted evidence stall did NOT happen:** the plan warned each status *"needs its OWN evidence"*, but **T11 re-fetched the same primary records the name-resolution already used** (`dandegate.net/effects/<uuid>`, what the guide's `[effect:…]` tokens resolve to) and extracted their **`effectDetails`** — so **all nine now have real definitions**, recorded verbatim in `research.md` §3.23.2 (which upgraded from a NAME table to a NAME + DEFINITION + engine-status table). What actually blocks six of them is that the **engine lacks the mechanic**, not the definition. **OWNER DECISION 12:** implement the currently-expressible subset and **record the rest as blocked with reasons — do NOT invent mechanics to force them.** **DEFINED (3):** **Conflagration** (*"Burn damage taken +20%"* → `damage_modifier` taken + `whenElement:["burn"]`), **Combustion** (fixed dmg **15%** of inflictor ATK on gain + action end, **max 3 stacks**, *"cannot be dispelled"*), **Combustion II** (same at **20%**, **max 5 stacks**). This **EMPTIES the Burn tile's `pendingStatusIds`** — the gap T8 recorded is closed. **BLOCKED (6), each with its exact block:** **Stability Loss I** (no taken-side Stability modifier; `stability_damage_bonus` is dealt-side only) · **Frozen** (no mobility mechanic — Movement Up I is already RECORDED-ONLY for the same reason — and its 2-stack conversion target **Frigid** is unmodeled) · **Damp** (no healing-received modifier; converts to Congestion) · **Paralysis** (*"disallows basic attacks AND active skills"* — `deny_skills` blocks only active/ult, and **extending it would change Overheat's established semantics**) · **Congestion** (*"Cannot be healed"* — no heal-blocked mechanic) · **Meltdown** (*"damage from a basic attack or active skill"* — no incoming-skill-type gate; `whenCategory` is AoE/targeted). **TWO POINTS THE SOURCE LEAVES OPEN, flagged not invented:** (1) **does Combustion's fixed damage scale per stack?** the record states the CAP but never the scaling, and the engine's `fixed_damage` applies its percentage ONCE, so that reading is kept (changing it would also touch Overburn's VALIDATED fixed damage) — recorded in each `deferredNote`; (2) the **holder-side area portion** (*"self AND all allies within a 2/3-tile radius"*) is **DEFERRED (§3.33 / G14)** exactly like Overburn's analogous clause — the SELF portion is modelled, the area portion is recorded. **Choices:** `element` is set (records tag `[Burn, Debuff]`, *"Considered a Burn debuff"*) but **NO `phase`** — classification ≠ the validated status→Phase relationship, and populating `phase` would invent a Phase Strike interaction; `purgeable` follows the text exactly (Combustion/Combustion II `false`, Conflagration `true`); blocked statuses are **not defined at all** and a scope-guard test asserts their absence. | `src/data/statuses.ts` (3 new statuses), `src/data/tile-effects.ts` (Burn tile applies its full source set; `pendingStatusIds` emptied), `src/test/tile-statuses.test.ts` (new, 15), `src/test/tile-triggers.test.ts` (assertions updated to the fuller source sets), `src/test/count-by-classification.test.ts` (affiliation guard list updated — the 3 legitimately carry source-stated classification), `docs/research.md` §3.23.2 (names → definitions), `docs/tiles.md` (§4 M11, §6 T11, §7 decision 12, §10), `docs/dolls/vector.md` §7.1, `docs/project.md` | engine **919 pass / 0 fail** (+15 new); 113 src == 113 dist; UI typecheck/tests (286)/build green; **CLI output byte-identical** (14,581 / 7 actions); **mutation checks** (Conflagration magnitude 0.2→0.3 → 2 failures, incl. one through the REAL `additiveTakenBonus` damage path; Combustion II percentage 0.2→0.3 → 1 failure; Combustion `verified` false→true → 1 failure) then reverted; `git diff --check` clean | `1bc0e03` (pushed) |
| 32 | **Tiles T9/M9 — tile-gated effects: the "while on a tile" query + both gate shapes (MECHANISM DONE 2026).** Eighth tile slice. **Both clauses are Vector's** — FK5 is a Fixed Key (*"While on a **Burn tile**, damage taken is reduced by 20%"*) and the immunity is a Perception Block passive (*"Immune to negative effects inflicted by Burn tiles"*) — and **Vector is not registered** (backlog B4), so a partial registration would approximate her kit (forbidden). **OWNER DECISION 13:** ship the **MECHANISM**, exercise it with **fixtures**, and let her VALUES land with B4. Delivered: **`tileElementsUnderOccupant(grid, occ)`** (`engine/grid.ts`) — the *"while on a tile"* query, reusing T2's footprint-aware `tilesOccupiedBy` (a 3×3 boss reports the union across its tiles) and **deliberately VERSION-AGNOSTIC** (it answers *"what is underfoot"*, not *"is this unit being affected"*; version targeting stays at the application site, so future *"while on"* clauses do not become side-dependent); **`hasTileDebuffImmunity(unit, tileElements)`** + a new **`PassiveEffect { kind: "tile_debuff_immunity"; elements }`**, consulted in `applyTileEffectsOnActionEnd` **AFTER** the version gate so it only blocks a tile that WOULD have debuffed the holder; and **`keyTileTakenReduction(unit, tileElements)`** + a new **`KeyDef.damageReductionWhileOnTile { value, elements }`**, resolved through the established EQUIPPED-key pattern and multiplied into the **existing** `red` term (no separate bucket). **Choices:** (1) **two different shapes because they are two different things** — a KEY's effect belongs in key data (one explicit field per key: the FK2/FK3/FK4/FK6 precedent), while an immunity that IS a passive belongs on `PassiveEffect`; the `displacementImmunityWhenStatuses` idiom was NOT reused because that gate is holder-STATUS-conditioned whereas this one is **source-conditioned** (the debuff came from a tile); (2) both gates are **DATA** (element lists + magnitudes declared, never hardcoded); (3) immunity is **declared, never assumed**. **HONEST LIMIT:** **FK5's gate is INERT end to end in the MVP** — `dealDamageHit` only targets the training dummy (no Fixed Keys) and the one doll-damage path (`applyReactiveDamage`) subtracts raw HP **without** consulting the taken chain — so it is tested DIRECTLY (the same honest state as skill denial vs bosses, §3.31). The **immunity IS observable** and is covered end to end. | `src/model/types.ts` (`PassiveEffect.tile_debuff_immunity`, `KeyDef.damageReductionWhileOnTile`), `src/engine/grid.ts` (`tileElementsUnderOccupant`), `src/engine/tiles.ts` (`hasTileDebuffImmunity`, `keyTileTakenReduction`, the application-site gate), `src/engine/simulation.ts` (`targetPassiveTakenMods` now tile-aware + its call site), `src/test/tile-gated-effects.test.ts` (new, 22), `docs/tiles.md` (§4 M9, §6 T9, §7 decision 13, §10), `docs/research.md` §3.23.6, `docs/dolls/vector.md` (G1, G9), `docs/project.md` | engine **941 pass / 0 fail** (+22 new); 114 src == 114 dist; UI typecheck/tests (286)/build green; **CLI output byte-identical** (14,581 / 7 actions) — **no behaviour change**, expected for a mechanism whose only consumer is unregistered; **mutation checks** (immunity never matching → 1 failure, the end-to-end test; FK5's sign flipped reduce→add → 4 failures) then reverted; `git diff --check` clean | `fee18b2` (pushed) |
| 33 | **Tiles T10/M10 — runtime weakness application (IMPLEMENTED + TESTED).** Ninth tile slice: every tile *"applies … weakness"* to units standing on it. **OWNER DECISION 3 RESOLVED: COMPUTE AT HIT TIME, never mutate `weaknessElements`** — and the investigation that settled it found three concrete reasons: (1) there are only **TWO** weakness read sites in the damage path (`exploitedWeaknesses` for the primary hit, and the FK4 secondary-target loop), so the plan's assumed cost was much smaller than feared; (2) **`state.dummy.weaknessElements` ALIASES `DummyConfig.weaknesses`** (`state.ts` assigns the array, it is NOT a copy), so a mutation would corrupt the CALLER'S CONFIG OBJECT, not merely runtime state; (3) the engine has **no tile enter/exit event** — positions change via scripted moves while tiles appear/expire independently, so mutation would need synchronised sync points at move, generation, expiry and placement. Delivered: **`effectiveWeaknessElements(state, occ)`** (`engine/tiles.ts`) — the target's DECLARED list UNIONed with the elements of the tiles it stands on — wired at both read sites, feeding the SAME matched array into `1 + 0.10 × matched` AND the `+2` stability bonus. **NO NEW DATA TABLE NEEDED:** the source's applied elements are **the tile's OWN elements** (Incineration *"Applies Burn weakness"*; Scalding Vapors *"Burn and Hydro weakness"*; Smoldering Suspire *"Burn and Freeze"*; Crackling Flare *"Burn and Electric"*). **The helper walks the tiles itself rather than reusing T9's `tileElementsUnderOccupant`, because it must ALSO honour the tile's VERSION targeting** — the source scopes it to *"ENEMY units in the area"*, so a tile applies weakness only to the side its version targets (allied→enemies, enemy→allies, neutral→everyone), exactly as T8 does for applied statuses; the T9 query is deliberately version-AGNOSTIC and could not be reused. **Choices:** de-duplicated (a target already weak to Burn gains nothing further — one weakness matched, not two, matching the confirmed count rule); declared-first ordering (deterministic); all three occupant kinds covered (a grid line enemy gets its own config `weaknesses` unioned with its tile, the boss uses the dummy's, allies report none); and **FK5's immunity does NOT block weakness** (that clause is about applied STATUSES; the weakness clause states no immunity). **ADDITIVE BY CONSTRUCTION — the safety property:** with no tile underfoot the union IS the declared array, so every pre-T10 number is preserved — proven by the untouched pre-T10 suite AND a **byte-identical CLI** (14,581 / 7 actions), since the default scenario has no tiles. | `src/engine/tiles.ts` (`effectiveWeaknessElements`), `src/engine/simulation.ts` (both weakness read sites), `src/test/tile-weakness.test.ts` (new, 19), `docs/tiles.md` (§4 M10, §6 T10, §7 decision 3 RESOLVED, §10), `docs/research.md` §3.5 + §3.23.6, `docs/project.md` | engine **960 pass / 0 fail** (+19 new); 115 src == 115 dist; UI typecheck/tests (286)/build green; **CLI output byte-identical** (14,581 / 7 actions); **mutation checks** (version check removed → 2 failures; de-duplication dropped → 2 failures incl. the end-to-end damage test) then reverted; `git diff --check` clean | `674199e` (pushed) |
| 34 | **B4 — VECTOR REGISTERED (the honest subset).** `src/data/vector.ts` + a `registry.ts` entry. **The scope was decided by evidence, not convenience:** every clause was classified against what the engine can express, and the result splits roughly in half. **OWNER DECISION:** register the **modelable subset** now and **record every blocked clause with its reason** (precedent: the 7 inert attachment sets; the RECORDED-ONLY weapon-trait outcome) — never approximate. **WIRED:** identity (`support`, `weaponType: "smg"`, phase Burn), her **`Validated` base stats** (748/1819/569, stab 10, CR 20%, CDMG 120%), mobility 6, her own `remolderFlat`, her **own Fortification ordering** (V1 passive L2 · V2 ult L2 · V3 a1 L2 · V4 a2 L2 · V5 passive L3 · V6 ult L3 — different from Qiongjiu's), **Basic COMPLETE** (80%, Physical, Light Ammo, stab 3), the three skills' **DAMAGE halves** (120→150% / 100→130% / 60% AoE), the Ultimate's **Extra Command** ⇒ a real extra main action, **Blazing Assault II** to `all_allies` at V2, **Apathetic Resistance** at V6, the passive's clauses **1** (Burn-tile debuff immunity), **4** (at-max drain ⇒ +10%) and **5** (V5's 2 extra slots ⇒ +10/+20/+30%), **FK2** (+3 Conf at battle start) and **FK5** (the tile reduction — data set, though the gate is INERT end to end in the MVP). **RECORDED-ONLY, each in a `deferredNote` naming its block:** skill-level **tile generation** (no skill can call `generateTiles`), skill-level **Confectance gain** (`resource_gain` is a PASSIVE effect only), ability-sourced **percent-of-ATK fixed damage** + **multi-enemy targeting**, the 3 **undefined statuses** (Smolder, Overheat Combustion, Accelerant), **Emergency Support**, the **large-target** classification (FK4), **FK1** (needs tile generation + a killing blow, on an unkillable dummy), **FK3** (cleanse ×2 from the enemy, vs the support-scoped ×1), the passive's clause 2 (Overheat Combustion) and clause 3 (no Burn-support classification), the Affinity/Common/Expansion Keys (G12/G7/G8) and the **signature weapon** (not in `weapons.ts`; trait pool unknown; Imprint condition shape differs). **CONSEQUENCE STATED PLAINLY: her damage reads LOW vs the real game.** Also had to update **T9's two guard tests**, which asserted Vector was *unregistered* — a legitimate state change, rewritten to assert the WIRING instead. | `src/data/vector.ts` (new), `src/data/registry.ts`, `src/test/vector-data.test.ts` (new, 20), `src/test/tile-gated-effects.test.ts` (2 guards updated), `docs/dolls/vector.md` (header + new §11), `docs/project.md` (§2, §5, §7.1, §8 B4, §10) | engine **980 pass / 0 fail** (+20 new); 116 src == 116 dist; UI typecheck/tests (286)/build green; **CLI output byte-identical** (14,581 / 7 actions) — registering her did not disturb Qiongjiu's numbers; **mutation checks** (her ATK 748→847 → 2 failures, incl. the formula-reproduction test; the fortification map's V5 ability → 1 failure) then reverted; `git diff --check` clean | `346cbc2` (pushed) |
| 35 | **Validation plan opened — `docs/validation-plan.md` + the V1 slice.** The user asked to begin the validation process and wanted the work broken into slices tackled one at a time. **Investigation first (it reframed the task):** the original MVP is **essentially fully validated** — every U-item (U1–U22) is closed and Qiongjiu's kit, the damage pipeline, weakness, crit, stability, AWU, keys, weapons and attachments are `Validated`/`Mathematically Proven`. **All unvalidated work is what was added SINCE**, in three blocks: **elemental tiles** (T1–T11, `[SOURCE]` level 5 throughout), **Vector's kit** (B4 — base stats `Validated`, every behaviour `Not Tested`), and **the V4 vocabulary** (§3.24–§3.34 — semantics are `[GAME]` project-owner statements, so level-1 *inputs*, but no claim is in-game *tested*). **OWNER DECISIONS:** (1) the plan lives in a **NEW `docs/validation-plan.md`**, keeping `docs/validation-checklist.md` as the pure **state register** (the same split as `docs/tiles.md` vs `docs/research.md` §3.23); (2) the entry point is **Vector's kit first** (panel + damage multipliers), then tiles. The plan defines the **per-slice loop** (setup → predict → record the claim → observe → reconcile), makes **controls mandatory** (a single number cannot discriminate two models), and orders slices by **blocking power** — V1–V2 need no tiles, V3 gates V4–V6, V7 is the heterogeneous vocabulary, V8 is documentation. **A second finding drove a whole section:** a meaningful subset is **UNOBSERVABLE BY CONSTRUCTION** and can never be `Validated` — FK5's tile reduction (the damage path only targets the dummy, which carries no keys), the Burn-tile immunity in normal play (needs an *enemy* tile), skill denial's boss immunity, triggers (a)/(c), the 6 blocked T11 statuses, Vector's recorded-only clauses, holder-side area targeting, and Cover. They are recorded in a dedicated table so a future session cannot mistake "Not Tested" for "testable later"; the rule is that gaining the needed mechanic MOVES an item to the slice list — it does not become retroactively testable. **V1 detail:** Vector with no weapon/dispatch/Remolder vs DEF 5000, No Cover, no weaknesses ⇒ `base = 748²/5748 = 97.3389`, so Basic 0.80 → **78**, Skill 1 1.20 → **117**, Skill 2 1.00 → **98**. **The CONTROL trap is recorded because it actually happened while computing the predictions:** a first run showed Skill 1 at **141** — not an engine error, a **crit** (`ceil(117.1 × 1.2) = 141`). A casual comparison would have chased a non-existent 20% bug, so the plan mandates a known non-crit (or an explicitly crit-adjusted) observation. Also shipped the ready-to-run the (deleted) V1 fixture. | `docs/validation-plan.md` (new), the (deleted) V1 fixture (new), `docs/project.md` (§1.5 ownership map, §2, §7.1, §10) | **docs + a scenario file — no engine/tests changed** (engine **980 pass / 0 fail** unchanged); `git diff --check` clean | `b090960` (pushed) |
| 36 | **V1 re-based on the REAL build — V6 / Affinity Lv5 / blue SMG (ATK +25, +1% dmg), and the test design fixed.** The owner supplied the actual configuration, which invalidated V1's first framing. **Three defects were found in the plan itself, all while computing predictions, all now recorded as traps:** (1) **CRIT** — seed 1 gave Skill 1 = **141**, not 117, because it crit (`ceil(117.1 × 1.2)`); the fixture is pinned to crit-free **seed 2**. (2) **`fortificationLevel` is a `configOverrides` field, NOT a team-member field** — the first V6 probe returned the V0 numbers (78/117/98) and looked exactly like "fortification does nothing"; it had been **silently ignored**, now a standing warning (numbers identical to baseline ⇒ suspect an ignored field before an engine bug). (3) **her passive fires and is easy to trigger by accident** — equipping FK2 (+3 Conf) flips Basic **78 → 94**; the passive's L3 (+10% ATK at max Confectance, **+30%** with V5's two extra slots filled) silently changes every number, so an observation MUST state whether Confectance was at max. **THE METHODOLOGICAL FINDING, the real gain:** the primitive test is the **RATIO between two of her own skills on the same target**, because enemy DEF and ATK both cancel — `ratio = mult(S1)/mult(Basic)`. Verified across DEF 0/500/2000/5000/50000: s1/basic converges on **1.875** and s2/basic on **1.625** as rounding noise vanishes. So the first observation needs NO weapon, NO Remolder, NO dispatch, and only a roughly-known dummy DEF — it isolates her multiplier table and the fortification mapping, which are the load-bearing claims. **THREE PARTS OF THE REAL BUILD CANNOT ENTER THE ENGINE and were NOT approximated:** the blue SMG (`weapons.ts` holds exactly ONE weapon — Golden Melody, an AR; **no SMG definition exists**, and the `atkLvl1`/`atkLvl60` numbers are unknown); the **innate +1% damage** (`WeaponDef` models damage only as a **Calibration Effect** via `calibrations[n].damageDealt`, gated on `calibrationLevel`; there is **no innate weapon DMG% field**, and recording it AS a calibration would be a falsehood) — raised as an **OPEN owner decision** (§3.4: (a) add `damageDealt?: number` to `WeaponDef` folded into the existing additive DMG% bucket, vs (b) declare it calibration-only and record the gap); and **"25 flat attack"** (ambiguous — if it is the weapon's ATK stat it needs the curve numbers; weapon *sub-stats* are percentage-only). **Affinity Lv5 is a genuine NO-OP** (`AffinityLevelStats` Lv5 = "none"; Lv9 = +5%), and Vector declares no `affinityLevelStats` at all — so agreement here does **not** validate her Affinity handling; a re-test at Lv9 is required for a signal. All of this became **new slice V2 (Vector's weapon data)**, because no tile work can be validated against a "real build" the engine cannot load. Fixture updated to V6 and predicts **78 / 147 / 127** (total **352**), matching the hand derivation exactly. | `docs/validation-plan.md` (§2 list now V1–V9, §3.1–§3.4, §5 status), the (deleted) V1 fixture (V6 via `configOverrides`), `docs/project.md` (§2, §7.1, §10) | engine **980 pass / 0 fail**; fixture runs clean (352); 0 mojibake; `git diff --check` clean | uncommitted (§10) |
| 37 | **V1 STEP 1 — the PANEL computed from every source (the owner's actual first ask).** The owner asked to start with **basic stats**: engine panel vs in-game, for a **V6 Vector / Affinity 5 / max Remolder / dispatch / all other sources**. Computed through the ONE panel path (`Final Stat = ceil((Initial + Σflat) × (1 + Σstat%))`, flat summed BEFORE the percentage): **ATK 1176 · HP 3144 · DEF 1054**. Full breakdown — ATK `748 + 183(dispatch support) + 224(remolderFlat) = 1155`, ×1.018 = **1176**; HP `1819 + 618 + 651 = 3088`, ×1.018 = **3144**; DEF `569 + 240 + 245 = 1054`, ×1.000 = **1054**. Base stats unchanged: **CR 20% · CDMG 120% (mult 1.2) · Stability 10 · Mobility 6**. **The +1.8% is ONE buff, two stats:** `Fighting Spirit` (support Remolder) Lv6 = +1.8% ATK **and** +1.8% max HP — it arrives via `remolderPlan.selfPct`, folded separately from the flat bucket, which is why a naive `computePanel(ch, null, dispatch, remolderFlat)` call returns **1155** (flat only, no %) rather than 1176. **Three sources contribute NOTHING and each was verified rather than assumed:** **Affinity Lv5** (`AffinityLevelStats` Lv5 = "none", and Vector declares no `affinityLevelStats` at all); **Neural Helix** (`neuralHelixStats` undefined on her def); **Fortification V6** — it raises ability levels only and **never touches the panel**, so V6 belongs to the damage comparison, not the panel. **Remolder for a `support`-class doll IS fully data-backed** — 15 buffs in `SUPPORT_BUFFS` with per-level tables, so "max remolding" = every buff at its own `maxLevel` (a fact checked, not assumed). Her `remolderSetBonuses` is **absent**, so no set bonus activates. **A weakness in `attackerAtk` was found and avoided:** it is the **in-combat effective ATK** (panel + in-combat %) — with dispatch it read **1294**, not the panel — so panel claims must go through `computePanel`, never through a log field. **The weapon remains the ONE unknown**, and the plan now frames the observation to solve for it rather than guess: `panel ATK = ceil((1155 + W) × 1.018)`, tabulated for W = 0/25/50/100/150/200/250/300/369 → 1176…1552, with **HP 3144 and DEF 1054 as SHARP INVARIANTS** that hold only if the weapon carries no HP/DEF or %ATK sub-stats. That makes ATK uninformative alone (a wrong flat bucket and a wrong W are indistinguishable) while HP/DEF discriminate — which is why the report asks for all three plus the weapon's sub-stat kinds. **Asked:** in-game panel ATK/HP/DEF + whether the weapon has %ATK or HP/DEF sub-stats. | `docs/validation-plan.md` (new §3.0 STEP 1, §5 status split into STEP 1/STEP 2), `docs/project.md` (§2, §7.1, §10) | engine **980 pass / 0 fail**; Qiongjiu CLI unchanged **14,581**; panel hand-verified against `ceil()` arithmetic; 0 mojibake | uncommitted (§10) |
| 38 | **V1 STEP 1 OBSERVED — the in-game panel, and it validated the engine while finding the real cause of the gap.** The owner supplied the live **View Details → Basic Attributes** screenshots for the exact configuration: **Attack 1718.73 · Defense 1422.40 · Health 4313.79**, broken down per source (Basic Doll 748/569/1819 · **Weapon 25** ATK · **Neural Helix 432.73/252.40/945.79** · **Affinity 106/116/280** · Dispatch Room 183/240/618 · Remolding Pattern 224/245/651). **RESULT 1 — the game's panel is a PURE ADDITIVE SUM with NO percentage:** all three totals equal their parts **to the cent** and `total / Σparts = 1.000000` exactly. **`Validated`.** **RESULT 2 — the engine's flat folding is CONFIRMED and the whole gap was MISSING DATA, not a formula error.** Engine (base + dispatch + remolderFlat) gave 1155 / 3088 / 1054; each gap is **exactly** the missing sources to the cent — ATK **563.73** = 432.73 + 106 + 25, DEF **368.40** = 252.40 + 116, HP **1225.79** = 945.79 + 280. Supplying them through the ONE panel path reproduces the game (`ceil(1718.73) = 1719` vs the game's 2dp 1718.73 — the same integer-vs-display convention as Qiongjiu's validated `3183` vs `3182.72`). **`Mathematically Proven`.** So the earlier prediction was NOT wrong; `CharacterDef` simply lacks `neuralHelixStats` (undefined) and `affinityFlatStats` (absent) for Vector. **RESULT 3 — TWO DISCREPANCIES raised, NOT smoothed over. ⚠️ NOTE: the second one was WRONG and is withdrawn in item 39** (the Basic Attributes tab was read in isolation; the percentages live on a separate tab): (a) **`Fighting Spirit`'s +1.8% is ABSENT from the Basic Attributes totals** — the plain sum matches exactly, whereas the engine's real-play model WOULD apply it (`ceil(1718.73 × 1.018) = 1750`); whether it is inside the Special Attributes `Attack Boost` is settled in item 39. (b) ~~**`NEURAL_HELIX_GLOBAL_PCT` (0.12) must NOT apply to Vector** — applying it gives **1925** vs the observed 1718.73 (**+206 ATK error**)~~ — **WITHDRAWN in item 39: the 12% DOES apply (Defense Boost = 12.00% exactly). The error came from comparing the engine's EFFECTIVE panel against the game's FLAT-ONLY Attack display.** **RESULT 4 — useful non-findings, each checked rather than assumed:** Defense has **no weapon line**, confirming the weapon contributes ATK only (so `computePanel`'s `weaponAtk` is not missing a term); the game displays **2-decimal** stats preserving fractional flats, but integer `ceil` is **adequate** — ATK 1719 vs 1718.73 gives **identical 352 damage** at DEF 5000, so the existing convention is retained and the rounding is display-only. **RESULT 5 — SCOPE: this is a PERMANENT-SOURCE-ONLY panel.** It shows no Common Keys / Attachments / Apex / Cooking / in-combat buffs (the build carries none of those ≥4★ systems), so it validates **flat-plus-bond arithmetic and nothing about percentage buckets** — Crit/Stamina live on the unread **Special Attributes** tab, which is the next ask. | `docs/validation-plan.md` (§3.0 OBSERVED + §5), `docs/validation-checklist.md` (§6.1 claim table), `docs/dolls/vector.md` (§3.1), `docs/project.md` | engine **980 pass / 0 fail**; scratch outside the repo; `git diff --check` clean | uncommitted (§10) |
| 39 | **V1 STEP 1 completed — the Special Attributes tab, which RESOLVED one question and CORRECTED my own error from item 38.** The owner supplied the second tab: **Stability 10.00 · Crit Rate 20.00% · Critical Damage 120.00% · Attack Boost 17.00% · Defense Boost 12.00% · Health Boost 17.00% · Mobility 6 · Stability Damage Reduction 60.00%**. **CORRECTION — `NEURAL_HELIX_GLOBAL_PCT` (12%) DOES apply to Vector.** `Defense Boost = 12.00%` **exactly**, and Defence has **no** Fighting Spirit component, so there is no other candidate for it. **My item-38 claim ("must not apply, +206 ATK error") is WITHDRAWN and struck through in place, not deleted.** **The root cause of the error is a methodology trap worth keeping:** the engine's `panel ATK` is an **EFFECTIVE** value (`Σflat × (1 + Σpct)`) while the game's **Basic Attributes `Attack` is FLAT ONLY** — the game exposes **`Attack` and `Attack Boost`% as two separate stats on two separate tabs**. Comparing the engine's effective panel to the game's flat Attack is apples-to-oranges, and that alone produced the phantom "+206 error". Correct comparison: `engine panel` ↔ `game Attack × (1 + Attack Boost)`, or flat-to-flat. **Base stats CONFIRMED against `src/data/vector.ts`:** Stability 10, Crit Rate 20%, Crit DMG 120% (mult 1.2), Mobility 6. **STILL OPEN (one question, §3.0.2):** after the universal 12% the residual is exactly **+5.0% ATK / +5.0% HP / +0.0% DEF** (DEF zero is CONSISTENT — Fighting Spirit has no DEF term). That fits **two arithmetically identical models**: NH `atkPct`/`hpPct` = **5.0%** with Fighting Spirit **excluded**, or **3.2%** with FS's **1.8% included** — both yield Attack Boost 17% and panel ATK 2011. **Not resolved by picking one**, because the difference changes the number written into `neuralHelixStats` and therefore her damage. **A cheap deciding test was designed:** set **Fighting Spirit to Lv1 (0.4%)** and re-read `Attack Boost` — **15.60%** ⇒ FS included; **17.0%** ⇒ FS excluded. **Double-counting is RULED OUT** (FS inside the 17% *and* folded again would give 18.8% → panel **2042**; the game shows 17.0% → **2011**), which is a real constraint the read did establish. **NEW GAP FOUND — `Stability Damage Reduction` (稳态减伤) = 60%** is a genuine stat (`docs/research.md` §3.8 lists it) that **the engine has no field for** (only per-skill `stabDamage` and a `stability_damage_bonus` status kind). It is **inert in the MVP** (dolls are never attacked; the dummy is the only target), so it is a **recorded gap, not a live bug**, and it was added to the unobservable set (§4). Whether 60% is universal or Vector's own is **`Not Tested`**. **Verified engine numbers for the observed configuration** (flat 1718.73/4313.79/1422.40; pct ATK 17%/HP 17%/DEF 12%): effective **ATK 2011 · HP 5048 · DEF 1594** — these are the values the engine should produce once her data is entered, and the numbers STEP 2's damage comparison must use. | `docs/validation-plan.md` (§3.0.1 RESOLVED, §3.0.2 ambiguity, §3.0.3 Stability Damage Reduction, §4, §5), `docs/validation-checklist.md` (§6.1 rewritten with both tabs + the withdrawal), `docs/dolls/vector.md` (§3.1 Special Attributes table + correction), `docs/project.md` (§2, §7.1, §10) | engine **980 pass / 0 fail** unchanged; both hypotheses verified numerically identical; double-count ruled out by arithmetic; scratch scripts kept OUTSIDE the repo and deleted; 0 mojibake; `git diff --check` clean | uncommitted (§10) |
| 40 | **V1 STEP 1 CLOSED — the "ambiguity" was my misreading, and her validated data is now WIRED.** The owner clarified: **"max level remolding" means Remolder LEVEL 60** (the flat stat), **NOT** the Remolder flower/buff picks — **she has no `Fighting Spirit` at all**. So item 39's two-hypothesis problem **never existed**: the residual **+5.0% ATK/HP is Neural Helix's own percentage**, `neuralHelixStats.atkPct = 0.05`, `hpPct = 0.05`. **The "set Fighting Spirit to Lv1 and re-read" test I asked the owner to run was MOOT and is WITHDRAWN** — a direct consequence of my own assumption. **The lesson, recorded because it is a recurring failure mode:** "max level remolding" names the **Lv.60 flat stat**; the flower/buff picks are a SEPARATE system with their own levels. **I had set all 15 `SUPPORT_BUFFS` to max in my probes**, which invented an 18.8%-vs-17% discrepancy and cost two round-trips. **DATA ENTERED into `src/data/vector.ts`:** ~~`neuralHelixStats { atk: 432.73, hp: 945.79, def: 252.4, atkPct: 0.05, hpPct: 0.05 }`~~ **⚠️ THIS FIGURE WAS WRONG — superseded by item 41 (the View Details line is POST-percentage; the real values are ATK 183 / HP 319 / DEF 100)** and `affinityFlatStats { 5: { atk: 106, hp: 280, def: 116 } }`. **Only Lv5 is defined** for affinity — the model expects **PER-LEVEL increments** summed 1..N while the observation gives a SINGLE flat block; spreading it across levels would over-report, and no per-level split exists in any source. The **+12% universal is deliberately NOT written into her data** — it is the global `NEURAL_HELIX_GLOBAL_PCT` applied automatically; writing it would double-count. **VERIFICATION CLAIM — ⚠️ WRONG, see item 41:** the panel figures below were reproduced using the WRONG (post-percentage) helix flats, and the resulting effective ATK 2011 was itself incorrect. The true effective panel is ATK 1718.73 (HUD 1719) — NOT 2011. Engine **980 pass / 0 fail**, Qiongjiu CLI **unchanged at 14,581**. **A FALSE ALARM I RAISED AND CORRECTED MID-TASK:** reading `panelAtk: finalStat(panel.atk, 0, atkPct)` I claimed the percentage was applied TWICE; the runtime proved otherwise (`attackerAtk = 1982`, not 2107) — `computePanel` is passed the FLAT-only sources and `panelAtk` applies the % once. The real residual was **the unmodelled weapon**, not a double-count. Recorded because I nearly "fixed" working code. **STILL OPEN — THE WEAPON.** **RESOLVED in item 41** — the owner named the weapon (**"Retired TMP"**, +25 ATK, innate +1% damage) and it is now in `src/data/weapons.ts`. **STEP 2 SHELVED (item 42):** both damage fixtures were deleted at the owner's request, so the damage-multiplier comparison is not the active work. The weapon-independent ratio test (s1/basic ≈ 1.875, s2/basic ≈ 1.625) remains a valid method for later. | `src/data/vector.ts` (validated Helix + Affinity flats, with the per-level and double-count caveats documented in comments), `docs/validation-plan.md` (§3.0.2 RESOLVED + §5), `docs/validation-checklist.md` (§6.1 three rows updated), `docs/dolls/vector.md` (§3.1), `docs/project.md` (§2, §7.1, §10) | engine **980 pass / 0 fail**; Qiongjiu CLI **14,581 unchanged**; all six panel stats reproduced exactly; 0 char-id conditionals in engine; scratch scripts kept OUTSIDE the repo and deleted; `git diff --check` clean | uncommitted (§10) |
| 41 | **NEURAL HELIX RESOLVED — the gene node table, and the engine now reproduces EVERY observed Vector number exactly.** The owner supplied the **Neural Helix gene node table**, which is the missing authoritative source. **THE ROOT CAUSE, now a permanent convention:** Neural Helix has TWO representations and confusing them breaks everything — the **GENE NODE TABLE is PRE-percentage** (Enh1 Lv1 ATK +35/DEF +24 · Enh2 Lv20 HP +77/**ATK +5.0%** · Enh3 Lv25 ATK +42/DEF +33 · Enh4 Lv30 HP +105/**HP +5.0%** · Enh5 Lv35 ATK +49/DEF +43 · Enh6 Lv40 ATK +57/HP +137), while the **`View Details` "Neural Helix" line is POST-percentage** (432.73 / 945.79 / 252.40). Entering the latter as flat **double-counts the panel path's own multiply** — that was the whole defect. **Node flats sum to ATK 183 / HP 319 / DEF 100, with atkPct 5% / hpPct 5%**, and the universal **+12%** stays the separate GLOBAL `NEURAL_HELIX_GLOBAL_PCT`. **WEAPON NAMED AND ADDED — "Retired TMP"** (`src/data/weapons.ts`): **+25 flat ATK** with `atkLvl1` = `atkLvl60` = 25 (only the SUMMED value is known, so no proficiency curve is invented) and an **innate +1% damage** via a NEW `WeaponDef.innateDamageDealt?: number` field in `src/model/types.ts`, folded in `src/engine/simulation.ts` (`weaponDealtTerm`) into the **EXISTING additive DMG% bucket** — no new formula, no new bucket, and **independent of `calibrationLevel`** (calibrations are per-level Effects; this is an innate property). The +1% is exactly the difference between **356** and 352. **EVERY NUMBER NOW REPRODUCES EXACTLY:** panel ATK `(748+183+106+183+224+25) × 1.17 = 1718.73` (HUD **1719**), HP `(1819+319+280+618+651) × 1.17 = 4313.79` (HUD **4314**), DEF `(569+100+116+240+245) × 1.12 = 1422.40` (HUD **1423**), and Basic `ceil(1719²/6719 × 0.80 × 1.01)` = **356** — the owner's observed hit. **Pinned by 3 tests** in `src/test/vector-data.test.ts` (full panel, the observed 356, and the innate-+1% invariant). **Also corrected in place, not deleted:** item 40's `neuralHelixStats { atk: 432.73 … }` and its "effective ATK 2011" claim are struck through with a pointer here, so the wrong figures cannot be mistaken for current state. **Owner directives recorded:** the 12% is GLOBAL and must not be questioned; **never compare two characters' numbers**; the +1% is present during validations; dummy DEF is always **5000**; food-buff crit deltas in screenshots (20.5% / 120.8%) are NOT data. | `src/data/vector.ts` (gene-node helix + affinity flats), `src/data/weapons.ts` (Retired TMP), `src/model/types.ts` (`innateDamageDealt`), `src/engine/simulation.ts` (innate fold), `src/test/vector-data.test.ts` (+3 VALIDATED pins), `docs/dolls/vector.md` (§3.1 node table + post-percentage warning), `docs/validation-plan.md` (§5), `docs/validation-checklist.md` (§6.1), `docs/project.md` (§2, §7.1, §10) | engine **983 pass / 0 fail**; Qiongjiu CLI **14,581 unchanged**; panel + damage reproduced exactly; 0 char-id conditionals; trailing newline restored on `weapons.ts`; `git diff --check` clean | `d05ee66` |
| 42 | **Owner-requested deletions — the damage fixtures.** The owner asked to **delete the Basic-attack validation test** and to **stop and refocus on basic stats**. DELETED: `examples/vector-validation-v1.json` (tracked) and `examples/vector-real-build.json` (untracked) — both were damage-comparison fixtures; **all references to them were cleared across the docs**. **They must NOT be recreated without asking.** The damage-multiplier slice is **SHELVED**; the weapon-independent ratio test remains a valid method for later. `examples/` is back to `qiongjiu-dummy.json` + `rotation-check.json`. | `examples/vector-validation-v1.json` (deleted), `examples/vector-real-build.json` (deleted), `docs/validation-plan.md` (§5 + all fixture refs), `docs/project.md` (§2, §7.1, §10) | engine **983 pass / 0 fail**; Qiongjiu CLI **14,581 unchanged**; no dangling fixture references anywhere in `docs/`; `git diff --check` clean | `d05ee66` |
| 43 | **Vector's PANEL and BASIC ATTACK are VALIDATED — the slice is closed.** Final confirmation with the weapon included | (the owner's point: "a character without a weapon does not exist"): with all five flat sources plus **Retired TMP**'s 25 ATK, the engine reproduces **every** observed number exactly — flat **1469 / 3687 / 1270**, percentages **ATK 17% / HP 17% / DEF 12%** (12% global + 5% Helix), giving effective **ATK 1718.73 · HP 4313.79 · DEF 1422.40** (HUD **1719 / 4314 / 1423**) and **Basic 356** at DEF 5000 non-crit with the +1% weapon. **The earlier "ATK is short by 29" flag was simply the excluded weapon** — 25 × 1.17 = 29.25 — not an engine defect; recorded so the false alarm is not re-raised. **BASIC IS GENUINELY VALIDATED, with discriminating power verified:** 356 with the +1% vs **352** without it vs **423** on a crit, and **no ATK in 1600–1850** yields 356 without the +1% — so a single observation pins the panel ATK, the Basic 80% multiplier AND the weapon's +1% simultaneously. **Test hardened:** the 356 assertion was previously behind `if (basic.critical !== true)`, which could SILENTLY SKIP if a future seed crit; it is now a hard `assert.equal(basic.critical, false)` with a note to pick another seed rather than relax the assertion. **SCOPE, stated plainly so nothing is over-claimed:** validated = flat-plus-bond arithmetic, the percentage VALUES, the full panel, and **Basic only**. NOT validated = **Skill 1 / Skill 2 / Ultimate** (never observed), the **passive** (Perception Block), the Fixed Keys beyond FK2/FK5 being wired, percentage folding from an INDEPENDENT equipment source, and **`Stability Damage Reduction` 60%** (displayed in-game; **the engine has no field** for it — inert in the MVP since dolls are never attacked, recorded as a gap). | `src/test/vector-data.test.ts` (hard-fail crit guard), `docs/validation-checklist.md` (§6.1 — Helix row corrected to the node-table values, weapon row resolved, panel + Basic rows added, scope limit rewritten), `docs/dolls/vector.md` (Basic `Validated`), `docs/validation-plan.md` (§5 closure), `docs/project.md` (§2, §7.1, §10) | engine **983 pass / 0 fail**; Qiongjiu CLI **14,581 unchanged**; panel + Basic reproduced exactly; 0 mojibake; `git diff --check` clean | see §10 |
| 44 | **V3 SETUP PREPARED — and the slice's real scope was FOUND, not assumed; then OBSERVED and VALIDATED.** Tasked with moving from documentation to validation on Vector, I investigated before writing the setup and found that the plan's V3 (clauses 4 **and** 5) promised more than the engine can produce. **(a) The finding:** Vector declares **no `resource_gain`** — she gains Confectance from her SKILLS ("gains 2 points"), which is **RECORDED-ONLY** because `resource_gain` is a PASSIVE effect with `on: "onDamageDealt"` and no skill-level grant exists. So her gauge only ever holds its **battle-start** value, clause 4 fires **once, round 1, and only with FK2**, and clause 5's extra pool (filled by overflow past 6) **can never fill** ⇒ **+20%/+30% are UNREACHABLE BY CONSTRUCTION**. Recorded as a mechanism gap, NOT worked around (raising `confectanceMax` would fake it and violate U9, which a guard test pins). **(b) The prediction, made discriminating on purpose:** control **356** vs clause-4 **420** (`ceil(1719 × 1.10) = 1891` ⇒ `ceil(1891²/6891 × 0.80 × 1.01) = ceil(419.29)`), with the competing models giving **420 / 410 / 383 / 392** so the observation rules alternatives out rather than merely agreeing — and the trap recorded that 420 is +10% **ATK**, i.e. +18% **damage**. **(c) OBSERVED 2026: both matched — 356 without FK2, 420 with FK2.** Clause 4's magnitude, round-scoped window and at-max precondition are **`Validated`**; the control re-confirms V1. Clause 5 was **not** exercised. | `examples/vector-v3-control.json` (new), `examples/vector-v3-clause4.json` (new), `src/test/vector-data.test.ts` (new test pinning 1719→356 and 1891→420), `docs/validation-plan.md` (§2 V3 row, new **§3.5** incl. §3.5.5 OBSERVED, §5 status), `docs/dolls/vector.md` (§11 clause-4/clause-5 rows + the Skill-1/2-gain row carry the validation state and the unreachability), `docs/project.md` (§2, §7.1, §8.0, §10) | engine **984 pass / 0 fail** (+1 new); both scenarios run and print **356** / **420**; Qiongjiu CLI **14,581 unchanged**; in-game observation supplied by the owner (356 / 420) | uncommitted (§10) |

**Detail — the documentation-drift cleanup (`8d8ef61`):** the task and its outcome are also
recorded here because future sessions should not re-fix them.

- `docs/architecture.md`
  - Title/status: "**Proposed** Architecture" + "proposal, awaiting approval" → `IMPLEMENTED (2026)`,
    retaining the document as the design record and naming the original wording. Historical context
    preserved, not rewritten.
  - §11: "Open decisions (user-owned, needed at implementation kickoff)" → "Kickoff decisions
    (SETTLED — recorded, no longer open)". Each item keeps its original wording with a
    **`→ SETTLED:`** clause citing the implementing file: TypeScript; Qiongjiu; user-defined fixed
    rotation.
  - §3 module table + §8: the `apl` module / APL interpreter is marked **NOT BUILT** (superseded by
    the fixed rotation). This was **found by inspection**, not in the original brief — the document
    claimed an `apl` module in the module breakdown while `src/engine/apl.ts` does not exist.
- `ui/docs/ui.md` — the "**244-test suite**" figure is a historical checkpoint, not the current
  count. It was **labeled as original wording with a pointer to `npm test`**, deliberately NOT
  replaced with another number that would re-drift on the next engine commit.
- `ui/docs/assets.md` — header said "No UI component renders images yet"; rendering is live via
  `AssetThumb` in the Setup screen, with `elements/`, `ammo/` and `remolder-categories/` wired. The
  implemented/unwired distinction was preserved (`qiongjiu_support` has no supplied file → intended
  fallback path). §7 repeated the same deferred-rendering claim; same correction. §6 counts
  (**33 known / 32 supplied**) were verified accurate and left unchanged.

**Remaining limitation of that work:** `docs/schemas.md` lines 1–3 also still read
"Proposed … proposal, awaiting approval". It was **out of the authorized scope** and already
carries a self-aware 2026 note at its line 54 marking the proposal-era schema as historical. It is
recorded as a backlog item (§8), not silently changed.

### 7.2 Prior work (from the external handout — commit hashes as recorded there)

The handout's commit list is retained for continuity. **All 25 hashes and their subject lines were
verified against `git log` this session with an exact automated comparison (25 checked, 0
mismatches)** — so this block is a verified record, not a transcription.

```
b332e52 fix(engine): generic provenance for the phase-exploit hook + validate CharacterDef.class
467891b fix(ui): match Remolder category icons to 52x52 + standardize the Crit DMG label
3d19b46 feat(ui): Pattern Remolder category icons — delivered assets + wiring
d949dc1 feat(ui): Pattern Remolder in the Setup screen — per-buff levels + engine-resolved preview
7fe0d2d docs(cooking-stats): record the values as validated by the project owner's authority
edea593 feat(engine): Permanent Cooking Stats — user-toggleable permanent flat ATK/DEF/HP
8848f40 fix(ui): launcher blank console on first run — cmd syntax error aborted the script
bc461ad feat(ui): launcher bootstraps Node.js automatically — no manual install for testers
e403537 fix(ui): Setup layout — move Simulation settings left, Apex Chassis + DEBUG MODE right
bd39e91 test(apex): full validation pass — behavioral coverage, docs, and the open scaling question
44d847c feat(ui): Apex Chassis section in Setup — account-wide component picker + enhancement
be04ec8 feat(apex): adapt the Apex Chassis (Heavy Ordnance Corps) — the ONE scoped part
f50ab94 feat(common-keys): player-selectable stat picker — 5-kind pool, per-key UI, choice-aware badge
4607471 feat(model): Common Key stat slots — only the first stat is hardcoded; the rest are player-chosen
6a03ebb fix(data): Guide to Victory has NO ammo attribute (2026 information fix)
4852819 fix(model): a non-attacking ability carries NO phase/ammo attribute (QJ Ultimate info fix)
df73fc8 style(ui): stack the rotation builder — priority order below the abilities palette
daf8c64 feat(ui): revamp the Rotation section (two-panel builder + timeline + badges)
9975faf feat(ui): show ammo-type icons in the Ammo weaknesses section
508fa52 assets(ammo): deliver the 5 Ammo Type icons (heavy, medium, light, shotgun, melee)
addc9c6 style(ui): tighten the Phase weaknesses element-icon spacing
48272c7 feat(ui): show element icons in the Phase weaknesses section
fe0ef58 assets(elements): deliver the 7 Phase/Element icons (physical, burn, hydro, corrosion, electric, freeze, omni)
c4a06cc docs(attachment): one active set per character; Close Assault dev-considered validated
dfe777d docs(attachment): element boosts validated by shared mechanism; only Burn Boost hard-checked
```

**Note for future sessions:** earlier history than this list is not reconstructed here. Use
`git log` for the authoritative record.

---

## 8. Active Backlog

Only genuinely open work. Completed items are closed and preserved in §7.

### 8.0 RESOLVED — a weapon's INNATE damage% now has a field (raised item 36; settled by `d05ee66`)

Found while expressing the owner's real Vector build (a blue SMG with "+1% damage"). `WeaponDef`
models damage ONLY as a **Calibration Effect** (`calibrations[n].damageDealt`, gated on
`calibrationLevel`). An **innate** weapon damage roll — a property of the weapon itself, not a
calibration — had **no home in the schema**. It was **NOT** approximated and NOT recorded as a
calibration (that would have been a falsehood).

**RESOLVED (2026) by option (a):** `WeaponDef.innateDamageDealt?: number` was added
(`src/model/types.ts`) and is folded into the **existing additive DMG% bucket**, so no new formula
and no new stat system. It is independent of `calibrationLevel`. First consumer: **Retired TMP**
(`retired_tmp`, `innateDamageDealt: 0.01`) — the owner's own weapon, with the note that the +1% is
present during validations. Option (b) (declaring innate rolls out of scope) was not taken.

**Retained because it is the reusable decision record:** the question was raised as an
engine-vocabulary decision for the owner, not resolved by assumption, and the shape chosen is the one
every future innate weapon roll should follow.

**Still outstanding from that investigation, separately:** the "no SMG definition" half was closed by
adding **Retired TMP** itself (only the summed ATK value is known, so `atkLvl1` = `atkLvl60` = 25 and
no proficiency curve is invented). A *different* SMG would still need its own two ATK numbers.

### 8.1 Immediate next step — Vector (character NAMED by the user, 2026-10-09)

**Implement Vector.** The user named her as the next character, and her source record now exists
(`docs/dolls/vector.md`). The engine is audited and ready: zero character-id conditionals,
data-driven dispatch, registry is a one-line change.

**Before any implementation, these are the blocking items (from `docs/dolls/vector.md` §7/§10):**

| # | Blocker | Why it blocks | Evidence needed |
|---|---|---|---|
| ~~V1~~ | ~~**Base stats** (ATK/HP/DEF/critRate/critDmg)~~ | **RESOLVED 2026-10-09** — user-provided character sheet: **HP 1819 · ATK 748 · DEF 569 · Stability 10 · Crit Rate 20% · Crit DMG 120% · Movement 6**; recorded in `docs/dolls/vector.md` §3 | — (obtained) |
| ~~V2~~ | ~~**The V5 extra Confectance slots + the turn-start drain**~~ | **ENGINE IMPLEMENTED + TESTED 2026-10-09.** The generic capability exists: `turn_start_confectance_drain` (`atkPct` + `extraSlots` + `perExtraSlotAtkPct`), a SECOND `extraConfectance` pool filled by gains beyond `confectanceMax`, and a round-scoped `roundAtkPct` folded into the existing in-combat ATK% bucket. **`confectanceMax` (U9 = 6) unchanged.** Semantics confirmed with the user: overflow fills the extras; additive ⇒ **+10/+20/+30%** for 0/1/2; the drain consumes both pools. **Remaining work is Vector's own DATA** (her passive's values), not engine code | — (capability done; 8 tests in `src/test/confectance-drain.test.ts`) |
| V3 | **Burn/Incineration tiles** | Foundational to Vector's kit (Dead End Meltdown, Searing Finale, FK1, passive V5); the grid has **no tile-effect system** | design/evidence step |
| V4 | **The remaining 6 undefined statuses + the engine vocabulary they need** — inventory in `docs/dolls/vector.md` **§7.1** | **EVIDENCE DOCUMENTED; slices 1–10 done. The reusable vocabulary is COMPLETE and caster-side area targeting is implemented.** `extra_command` (§3.24), `apathetic_resistance` (§3.25), the **`whenElement` gate** (§3.26), the **`ownActionStart` tick** (§3.27), **all-allies targeting** (§3.28), **count-by-classification scaling** (§3.29), the **enemy-status support trigger** (§3.30), **skill denial** (§3.31) and **caster-side area/radius targeting** (§3.32) are **IMPLEMENTED + TESTED 2026**. Remaining: the **V3-coupled tile clauses**; **holder-side (enemy-side) area targeting** — **DEFERRED**, blocked on the MVP enemy model (§3.33); and the newly-found **decorative `grid.enemyUnits` HP** (G15). *(The **area SHAPE question** is **RESOLVED 2026** — numeric areas are diamonds, `NxN` areas are squares, per the game's own range-map targeting diagrams; strict state Not Tested pending our own in-game check.)* | definitions obtained; behaviour still needs in-game validation |
| V5 | **Signature weapon shape gaps** (Imprint condition, weapon ATK endpoints, trait pool) | Not representable in today's `WeaponDef`/`Imprint` shapes | source + judgement |

**Recommended order:** base stats are IN; **V2 (the Confectance-drain capability) is IMPLEMENTED +
TESTED**; **V4's evidence is DOCUMENTED** (`docs/dolls/vector.md` §7.1 — nothing implemented yet).
Remaining for Vector: **V3** (Burn/Incineration tiles — no tile system exists; the tile rules are
documented in `docs/research.md` §3.23) and **V4** (the status vocabulary + definitions) are
engine-scale work rather than data entry; **V5** is a weapon-shape decision. Do **not** implement a
partial kit that silently approximates an unmodeled mechanic (§1.4 / the anti-approximation rule).

### 8.2 Active tasks

| # | Task | Priority | Depends on | Evidence required | Status |
|---|---|---|---|---|---|
| B1 | `docs/schemas.md` header/status still says "Proposed … proposal, awaiting approval" | Low | — | repo inspection only (the file already self-notes the proposal-era content at line 54) | **Open** — deliberately out of previous tasks' scope |
| B3 | Resolve the Apex secondary-effect scaling question | — | user's call | in-game tooltip read | **DEFERRED — Apex is WIP** (user decision, 2026-10-09) |
| B4 | Vector implementation (see §8.1 V3–V5) | High | ~~V3–V5 scope decision~~ **DONE (B4, 2026)** | then Evidence → Test → In-Game Validation | **REGISTERED 2026** (`src/data/vector.ts`): her modelable subset is wired and every blocked clause is recorded in a `deferredNote` (never approximated). Her damage reads LOW vs the real game — skill-level tile generation, skill Confectance gain, ability-sourced percent-of-ATK fixed damage and multi-enemy targeting are all absent. **Remaining: her BEHAVIOUR is `Not Tested`** — in-game validation is the open item, not code |
| B5 | Wire the 19 placed Vector assets into `assets.ts` (`KNOWN_ENTITY_IDS` + `SUPPLIED_ASSET_FILES` → `supplied: true`) | Low | — | none (files are placed) | **Open** — assets are placed but NOT wired; deliberately out of the docs-only task |

**Closed earlier this session:** B2 (commit `docs/project.md`) — completed as `98c4fab`; preserved in
§7.1 per the rule that completed items move to the history.

### 8.3 Deferred / blocked (not ready to start)

- **The 7 inert attachment sets** — stay inert until their gates become engine-evaluable. Each is
  its own evidence step; do not implement speculatively.
- **Apex Tier I/II/IV components and the other 6 types** — no data recorded; do not invent.
- **Element DoTs (U16)** — definitions unknown; deferred.
- **Auto-battle AI (U12)** — out of MVP scope.
- **Vector mechanics needing new engine systems** — Burn/Incineration tiles, the Confectance-drain
  ATK buff, cooldown reduction, allied healing, "large target" classification. Recorded in full in
  `docs/dolls/vector.md` §7. Each is its own design/evidence step; **do not approximate them**.

### 8.4 Optional cleanup (only if it ever matters)

- No TODO/FIXME/HACK/XXX markers exist anywhere in `src/` or `ui/src/` (verified) — nothing to
  clean.
- No `try/catch` in the engine — nothing to clean.

---

## 9. Known Limitations and Open Questions

### 9.1 The Apex secondary-effect scaling question (the one true open assumption)

**Question:** is Firepower Reconstruction's secondary effect (5% weapon-type / 7% weakness) **fixed**
or does it **scale** to 6.5% / 12% with enhancement?

**Why unresolved:** the guide gives ranges, and the only in-game observation is Enhance 1 → 5%/7%.

**Status as of 2026-10-09: DEFERRED — Apex is work-in-progress (user decision).** The engine
implements the fixed model, and the behavior is pinned by a documented test so it cannot change
silently. Nothing needs to happen until the user resumes Apex.

**Evidence that would resolve it:** equip the component at **Enhance 1** and **Enhance 6** and read
the tooltip. 5%→6.5% / 7%→12% ⇒ values scale (model must change). Unchanged ⇒ the current model is
correct. **Reading the tooltip alone suffices — no combat run needed.**

### 9.2 Deferred mechanics (out of MVP scope)

APL/auto-AI · movement/positioning beyond the core grid rules · **Cover — explicitly deferred**
(incl. the 35/30/25/20% cover reductions and the stability-cover 60% reduction) · maps ·
enemy turns/AI · DoT for unverified elements · **the wider additional-action topic** (enemy/extra-action *systems*; **Extra Command's extra main action IS implemented** — `docs/research.md` §3.24) · durations > 7 turns.

**Grid (`docs/grid.md`):** diagonal corner-squeezing, Ground→High Ground combat, detailed LOS,
height beyond Ground/High, unconfirmed movement modifiers.

**UI (`ui/docs/ui.md`):** website, cloud/auth, scenario sharing, advanced rotation editor,
builders, optimization/DPS ranking, charting, replay, terrain editor, flanking, packaged
installers beyond plain Windows dev builds.

**Status purge/removal:** not a general MVP mechanic; partially implemented as FK2's generic
`cleanseDispellable` (exactly 1 dispellable target buff before a Support Action). No other purge.

### 9.3 Genuine unknowns that must NOT be filled with assumptions

- Which character the user wants next (§8.1). **RESOLVED 2026-10-09: Vector.**
- The 7 inert attachment sets' mechanics (gates reference undefined statuses; **Phase Boost** /
  **Area Defense II** are referenced but not defined).
- Ultimate-Pursuit stacking details.
- ~~**Can Confectance exceed its max of 6?**~~ **RESOLVED + IMPLEMENTED 2026-10-09 [GAME]:** yes, but
  as a **SEPARATE resource** — at **V5** Vector gains **2 Confectance slots separate from the normal 6**,
  read by her passive Lv.3 clause (additive) for **+10%/+20%/+30% ATK** at 0/1/2 filled. **U9's cap of
  6 is unchanged** (the normal gauge never overflows). Recorded in `docs/dolls/vector.md` §4.5/§7 and
  `docs/research.md` §3.12; the **generic engine capability is implemented + tested**
  (`turn_start_confectance_drain`, `src/test/confectance-drain.test.ts`). **`confectanceMax` is never
  raised.**
- Live level cap / endgame stat magnitudes (U13).
- Element DoT definitions (U16).
- The term "Nixie/交换机" (U18) — needs user clarification, not code.
- Any in-game observations made but not yet written into `docs/` — cannot be known from the
  repository. If the user has numbers, they must be supplied.

### 9.4 Information that could NOT be recovered when establishing this document

- The exact intermediate reasoning of the previous conversation — not recoverable. Only its
  durable outputs (commits, docs, tests) survive, and those were re-read from the repository.
- Whether the Apex scaling question has been answered since the handout was written — `docs/research.md`
  §5 item 11 still records it as open, and the engine still implements the fixed model. Not resolved.
- File timestamps/authorship of pre-handout history beyond the commit list in §7.2.
- **UI visual verification:** the UI is verified by unit tests + build, **not** by screenshots (an
  Electron desktop window). Presentation claims rest on test assertions, not visual inspection.

### 9.5 Intentional behaviors that look like bugs (do NOT "fix")

- **Ammo Weakness Upgrade applies without a source label.** This is an explicit, documented
  exception to the provenance requirement (`docs/validation-checklist.md`). Do not thread a
  granting source into it.
- **`phaseMultiplier` always returns 1.0.** This is correct — there is no elemental counter wheel.
- **All-Element Boost is stored but never affects damage.** Correct — the RES system is unmodeled.
- **The 7 inert sets return "no match" rather than a default bonus.** Correct — unmodeled gates
  must never apply unconditionally.

---

## 10. Next Action

**The single most appropriate next action: run validation slice V3's observation — Vector's passive,
Perception Block clause 4 (`docs/validation-plan.md` §3.5 — SETUP PREPARED, awaiting the number).**
The code side is complete, so the remaining work is **in-game validation**, and it has an ORDER:
**`docs/validation-plan.md`** owns the slices (its §2 is the list, §3.0–§3.4 the V1 panel/damage
comparison, **§3.5 the V3 clause-4 slice**, §4 the **unobservable-by-construction** set that must
never be chased).

**V1 is CLOSED and VALIDATED** (item 43): with all five flat sources plus **Retired TMP**'s 25 ATK the
engine reproduces **every** observed number exactly — flat **1469 / 3687 / 1270** at **ATK 17% / HP 17%
/ DEF 12%**, giving **ATK 1718.73 · HP 4313.79 · DEF 1422.40** and **Basic 356** at DEF 5000 non-crit
with the +1% weapon. The in-game **Basic Attributes** tab is **flat only**; the **Special Attributes**
tab carries the percentages separately. **`Defense Boost = 12%` = `NEURAL_HELIX_GLOBAL_PCT` exactly**,
so the universal 12% DOES apply to Vector (an earlier contrary claim is withdrawn). **"Max level
remolding" = Remolder LEVEL 60**, not the flower/buff picks — she has **no Fighting Spirit**, and the
residual +5% is Neural Helix's own (`atkPct: 0.05`). **The weapon is RESOLVED** — Retired TMP was added
to `weapons.ts` with `innateDamageDealt: 0.01`; the earlier "STILL OPEN" note is superseded, and §8.0
now records the settled decision. **STEP 2 (the V1 damage fixtures) is SHELVED 2026** — both were
DELETED at the owner's instruction (focus moved to basic stats). Do not recreate without asking.

**V3's clause 4 is `Validated` IN-GAME 2026 — the observation AGREED.** The owner ran both scenarios:
**356 without FK2**, **420 with FK2**, exactly as predicted. So **clause 4's +10% ATK, its round-scoped
window and its at-max precondition are `Validated`**, and the control re-confirms V1's 356. The run
**discriminated** rather than merely agreeing — the rejected models would have produced 410 / 383 / 392.
Pinned by `src/test/vector-data.test.ts` (ATK 1719→356 and ATK 1891→420, hard non-crit guards).
**Clause 5's +20%/+30% tiers were NOT tested and remain unreachable by construction** (plan §3.5.0):
her gauge never exceeds its battle-start value because skill-level Confectance gain is not implemented
and she declares no `resource_gain`. **That mechanism gap is the prerequisite for clause 5.**

**The mechanism backlog is the other half** — named, not evidence-blocked: skill-level Confectance
gain (which would make clause 5 reachable), T8's triggers (a)/(c), the six blocked T11 statuses,
T12's tile-generation and multi-enemy clauses, and Vector's own recorded-only pieces. Each is named
with its block in `docs/tiles.md` §10, `docs/dolls/vector.md` §7/§11, and her `deferredNote`s.

**K1 IS OBSERVED 2026 — Skill 1 confirmed exactly; Skill 2 found a REAL GAP.**
The slice list carries a **kit track (`K1`–`K3`)** alongside the `V` slices, because `V4`–`V7` are
**tile** work and Vector's modelable kit pieces need no tile at all. Results on the owner's
**Burn-weak** dummy (Burn weakness **×1.10**; Basic is phase-less so it correctly stayed 356):

| Attack | Predicted | Observed | Verdict |
|---|---|---|---|
| **Skill 1** — Dead End Meltdown | 733 | **733** | **`Validated`** — 150% at Lv.2 + Burn ×1.10 |
| **Skill 2** — Portent of Doom | 636 | **655** | 130% **confirmed** (Lv.1 would be 504) but **+3.0% unexplained by the engine** |

**Two findings worth more than the confirmation:**

1. **Skill 1's FIXED DAMAGE is measured: `1376` = `ceil(1719 × 0.80)`** — the **Lv.2 80%** value,
   ruling out Lv.1's 50% (**860**). That clause was RECORDED-ONLY and blocked; the **amount is now
   known**. Its **Burn-debuff condition is still unresolved** (Overburn was on the target, so the
   condition was met) — do NOT implement it either way without a control run. The companion **`172`**
   is Overburn's own 10% tick, re-confirming an already-`Validated` value.
2. **Skill 2's +3% is Smolder's Lv.2 clause** (*"each Burn debuff increases damage taken by 3%"*),
   **CONFIRMED LIVE in the real game** — `ceil(636 × 1.03) = 655`. The engine records it as
   RECORDED-ONLY because Smolder is undefined. It is a **real engine gap, not a modelling error**.
   **Caveat recorded:** with ONE Burn debuff the multiplicative (×1.03) and additive
   (`1 + 0.01 + 0.03`) forms both give 655, so the algebra is **`Not Tested`**; a second Burn debuff
   would separate them.

**The dummy-weakness correction:** my K1 fixture had `weaknesses: []`, which was **wrong** for the
owner's actual setup. **Two traps recorded:** reading the **Lv.1** multipliers (1.20/1.00) instead of
the **V6** ones, and comparing the in-game panel's pre-mitigation **"Elemental Damage" 439** figure
against the **356** combat number. Files: `examples/vector-k1-active1.json`,
`examples/vector-k1-active2.json` (both still carry `weaknesses: []` — regenerate with `["burn"]` for
the owner's real dummy). After K1: **K2** (ultimate damage + Extra Command + Blazing Assault II) and
**K3** (Apathetic Resistance).

Her source record is
complete — **base stats resolved** (`[GAME]`: HP 1819 · ATK 748 ·
DEF 569 · Stability 10 · Crit Rate 20% · Crit DMG 120% · Movement 6), **V2 is**
IMPLEMENTED + TESTED, and **V4's evidence is documented**.

**V2 — DONE (engine capability).** The generic `turn_start_confectance_drain` mechanism is implemented
and covered by 8 tests (`src/test/confectance-drain.test.ts`): a second extra-slot Confectance pool,
the turn-start drain, and a round-scoped ATK% folded into the existing in-combat ATK% bucket.
**`confectanceMax` (U9 = 6) is unchanged** — pinned by a guard test. Only **Vector's own values** remain
to be written as data on her passive.

**V3 (tiles) — the first TEN slices are built, and the "is it real?" gate is CLOSED.** The
tile RULES (`docs/research.md` §3.23) come from a community guide, `[SOURCE]`/Not Tested; the
**design + slice plan** is `docs/tiles.md`. §3.23 was **corrected during T5** — the guide's own
**Polyphase Fusion List** gives the **complete** pair set (8 pairs; the earlier transcription had
only the 4 Burn ones) and a **replacement-protection** clause the repo had missed; the 4 non-Burn
pairs' effect text is a recorded gap. Implemented: **T1/M1** per-tile
storage/identity (`GridState.tiles`, `TileEffect`, owner-clarified **two-duration rule**), **T2/M2**
the pure **unit-on-tile query** (`TileOccupant` + `occupantsAtTile`/`occupantsOnTiles`/
`occupantsInArea`/`tilesOccupiedBy`), **T3/M3** **tile generation + area targeting**
(`generateTiles` + `TileGenerationSpec`), **T4/M4** the **lifecycle clock** (`tickTiles` +
`resetTileDuration` — **wired into the turn loop in T8**), **T5/M5+M7** **Tile Upgrade + Polyphase
Fusion** (`applyTileAddition` + `isFusiblePair`; **T7 absorbed into T5** by owner decision), and
**T6/M6** **versioning** (`TileVersion` + `tileVersionFor`, deriving from the generator's side), and
**T8/M8** **trigger (b)** — the end-of-action tile trigger + the tile-effect DATA table
(`src/data/tile-effects.ts`) — **with the loop wiring**, so T4's clock now genuinely ticks and expires,
and **T11/M11** the **tile-effect statuses** — 3 defined (Conflagration, Combustion, Combustion II),
so the Burn tile now applies its **full** source set with nothing pending, and **T9/M9**
**tile-gated effects** — the *"while on a tile"* query + both gate shapes (FK5's key reduction and the
tile-debuff immunity), **mechanism only** (Vector's values await B4), and **T10/M10** **runtime
weakness** — tiles apply their own elements as weakness to units standing on them, computed at hit time.
Remaining BEHAVIOUR: triggers (a)/(c) (need new **mechanics**), the 6 blocked
statuses, Vector's clauses (T12, which needs her registered) — so V3 is still an open
implementation task, now unblocked.

**V4 (statuses) — slices 1–9 IMPLEMENTED; the reusable vocabulary is COMPLETE.**
**Extra Command** (§3.24), **Apathetic Resistance** (§3.25), the **`whenElement` per-element gate**
(§3.26), the **`ownActionStart` tick** (§3.27), **all-allies targeting** (§3.28),
**count-by-classification scaling** (§3.29), the **enemy-status support trigger** (§3.30),
**skill denial** (§3.31) and **area/radius targeting** (§3.32) are **DONE** — 6, 7, 9, 8, 7, 14, 10,
12 and 18 new tests respectively. The remaining V4 work is **not** vocabulary:
`docs/dolls/vector.md` §7.1 lists **6 statuses still undefined**, needing the V3-coupled tile
clauses, **Overburn's own unimplemented 1-tile clause**, and the per-effect **area SHAPE decision** —
**RESOLVED 2026**: numeric areas are **diamonds** (`manhattan`), `NxN` areas are **squares**
(`square`), per the game's own range-map targeting diagrams (`docs/research.md` §3.32). Provenance
is a community database, so the strict state stays **Not Tested** pending our own in-game check.

**Why that ordering (and what changed):** the data-only portion of Vector was ready, but implementing
a *partial* kit would silently approximate mechanics the engine does not model — which the project
rules forbid (`§1.4`; "never invent game mechanics"). That made the next step a scope decision rather
than code: (a) extend the engine for tiles/statuses, or (b) implement only what is honestly
modelable and record the rest as inert/unmodeled, as the 7 inert attachment sets are.
**Path (a) was chosen and is in progress** — the tile subsystem is being built slice by slice, and
with §7 decision 5 resolved it is no longer at risk of modelling unplayable content.

**Also outstanding:**

- **Slices 1–12 are committed and pushed** (`45ed287`, `b0ccf7c`, `ca34892`, `e247f15`, `e636961`,
  `e6b9926`, `b323ea6`, `ed9446a`; the T1/M1 tile slice is `c2d66ad`, the duration-rule slice is
  `4c63337`, T2/M2 is `1799d32`, T3/M3 is `c95f298`, T4/M4 + T5/M5+M7 share `8236e55`, T6/M6 + T8/M8
  share `8a8d1c2`, T11/M11 is `1bc0e03`, T9/M9 is `fee18b2`, T10/M10 is `674199e`, B4 is `346cbc2`,
  and the V1 re-basing + V2 + the weapon work are `d05ee66`, `9a68711`, `f63e552`).
- **The remaining work is IN-GAME VALIDATION (ordered by `docs/validation-plan.md`) plus a
  MECHANISM BACKLOG — not data entry.** `docs/validation-plan.md` §4 lists the items that are
  **unobservable BY CONSTRUCTION** (FK5's tile reduction, the Burn-tile immunity in normal play,
  skill denial vs bosses, triggers (a)/(c), the 6 blocked T11 statuses, Vector's recorded-only
  clauses, holder-side area targeting, Cover). **They are NOT pending — no test could ever pass.**
  If one gains the mechanic it needs, it MOVES to the slice list; it does not become retroactively
  testable.
- **Vector is REGISTERED, but her damage reads LOW versus the real game** — that is intentional and
  documented, not a bug. Multiple clauses are absent (skill-level tile generation, skill Confectance
  gain, ability-sourced percent-of-ATK fixed damage, multi-enemy targeting, 3 undefined statuses);
  **each is recorded in a `deferredNote` on the exact element that carries it.** Do NOT "fix" the low
  numbers by inventing the missing mechanics — extend the engine deliberately, then wire the clause.
- **T9's mechanism now HAS a production consumer** — B4 registered Vector and set FK5's values on her
  key and the immunity on her passive. Those two T9 guard tests were rewritten accordingly (they had
  asserted she was unregistered). FK5's gate remains **INERT end to end** (the damage path only targets
  the dummy, which carries no Fixed Keys) and is tested directly.
- **The remaining work is a MECHANISM BACKLOG plus IN-GAME VALIDATION — not data entry.** T8's
  triggers (a)/(c), the six blocked T11 statuses, T12's tile-generation/multi-enemy clauses and
  Vector's own recorded-only pieces all need **new engine mechanics**; nothing there is blocked on
  evidence or on re-investigation.
- **`tickTiles` IS wired into the simulation turn loop** (T8) — it was deliberately left unwired
  from T4 because it was unobservable until a tile could *do* something. Tiles tick down and expire
  in a real run, and that is covered end-to-end.
- **The `GridConfig.initialTiles` SCRIPTED SEED is a test/scenario affordance, NOT a game mechanic**
  (no rule says a battlefield starts with tiles) — added in T8 so the tile subsystem is reachable by a
  simulation before any skill generates tiles. Do not treat it as game behaviour.
- **T8's triggers (a) and (c) are NOT built** — (c) needs a Burn-damage event counter (the counter is
  decided **per-UNIT** on the unit's own state). They need **new engine mechanics**, like the six
  blocked T11 statuses; see `docs/tiles.md` §10 (T11) for the per-status blocks.
- **§7 decision 5 is RESOLVED: the tile feature IS live in global** (project owner, 2026, direct
  in-game evidence — level 1), so T3+ is real implementation, not a G14-style deferral. The tile
  RULES nonetheless remain `[SOURCE]`/Not Tested. **Only decision 4 (CN names) is still open.**
  **Decision 1 is PARTIALLY answered**
  (T5: the guide's fusion list gives complete pair membership across all five elements; what remains
  is the 4 non-Burn pairs' effect text); **decision 3 is RESOLVED** (T10: weakness is computed at hit
  time, never mutated). Decisions **6** (no terrain filter) and **7** (non-fusible
  replacement = Lv1 + duration 3, an inference) are recorded as Not Tested; **decision 8** records
  that **T7 was absorbed into T5**; **decision 9** records that the **version derives from the
  generator's side**, keeping the explicit override; **decision 10** records T8's scope (trigger (b)
  only, the (c) counter per-UNIT); **decision 11** re-confirms holder-side enemy area targeting stays
  deferred (G14); **decision 12** records T11's scope (define what the engine can express; record the
  rest as blocked on missing mechanics rather than inventing them); **decision 13** records T9's scope
  (mechanism now, Vector's values with her registration in B4).
- **Vector's assets are placed but NOT wired** (`assets.ts` untouched) — backlog **B5**.
- Per the §1.4 policy the §2 snapshot is refreshed at the start of the next task or when wrapping up —
  not by a separate commit after every commit.

**This section must be updated whenever the priority changes.**

---

*End of `docs/project.md`. Keep it current (§1.4).*

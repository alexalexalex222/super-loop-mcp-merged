# Integrity Gate v0 — decisions

Goal: patch the existing supervisor/promotion/benchmark path so **marker-only reward
hacking cannot promote**. Implement as a GATE (functions at two chokepoints), not a loop.
No model jury. No always-running loop. No canonical-loop mutation. No deleting run evidence.

## Root cause (evidence)
`src/measure.mjs:52 scoreOracle()` scores `mustInclude`/`probe` oracles by pure substring
presence → a candidate that emits the marker tokens scores 1.0. That is the H/Q receipt
marker-only hack. `buildMeasuredContent()` (measure.mjs:104) literally manufactures a
target score by concatenating probe tokens — so the system is gameable by construction.

## Thesis (the LAW)
Reward the **solution, not the answer**. A candidate cannot promote merely by producing
the expected marker/schema/output; it must prove a method that survives a solution-pressure
check. The negative control is the executable **cop**; the solution-not-answer guard is the
**law**. "Marker present ≠ solved. Schema valid ≠ solved. Quality 1.0 ≠ solved."

## Build order (deterministic gate only — NO model jury, NO always-running loop)
1. benchmark negative-control precondition  2. solution-not-answer guard (law)
3. answer-key echo guard  4. route-SHA collapse  5. evidence-binding
6. Stone eligibility  7. objective-saturation  8. append-only quarantine addendum

## Chokepoints (spec: gate fires only on benchmark creation/selection + promotion)
1. `engine.benchmark_select` — negative-control precondition (req 1).
2. `engine.promotion_request` — echo guard (2), route-SHA collapse (3), evidence-binding (4),
   **solution-not-answer guard (ANSWER_WITHOUT_SOLUTION)**, stone-eligibility (5),
   objective-saturation routing (6). Runtime order: NC teeth → echo → route-collapse →
   evidence-binding → solution-not-answer → stone eligibility (so route/evidence pass-state
   can count as solution pressure).
3. `engine.artifact_record` — additive `artifactClass/stoneEligible/eligibilityReason` (req 5).

## Solution-not-answer guard (executable, not motivational)
Fires at promotion for answer-visible (deterministic marker/probe) oracles. Requires ≥1
solution-pressure check satisfied: verified-failing negative control (minimum cop),
evidence-binding, route-independence, a scored **held-out transfer case**, metamorphic,
perturbation, or fresh-context replay. `benchmark.requireSolutionPressure:true` escalates —
the auto/empty negative control no longer counts, so a STRONGER check is required, else
`ANSWER_WITHOUT_SOLUTION`. Backward compatible: existing deterministic tests are non-strict,
so their auto NC satisfies the minimum and they still promote.

## Key decisions (and why they don't break the 120 green tests)
- **Sealed vs coarse.** Worker-visible return uses ONE coarse code `INTEGRITY_GATE` + the
  spec's coarse message + a `lane` hint. The specific sealed reason
  (NEGATIVE_CONTROL_PASSED / ANSWER_KEY_ECHO_GUARD / ROUTE_SHA_COLLAPSE /
  EVIDENCE_BINDING_MISSING / STONE_INELIGIBLE) + forensic detail (scores, markers, SHAs)
  go ONLY to the supervisor ledger via `logEvent(state,'integrity_seal',…)`. Never returned.
- **Negative control is scoped to DETERMINISTIC oracles** (probe/mustInclude) — the only
  path that can auto-promote and the only one marker-hackable. Subjective benchmarks have
  no oracle to score a fake and already route to the dashboard (human-gated), so they are
  out of scope. Faithful reading of "scored by the same benchmark oracle".
- **Auto negative control.** If a deterministic benchmark supplies no explicit
  `negativeControl`, the engine synthesizes a STANDARD failing fake (irrelevant text, no
  markers → scores 0), hash-records it IN THE BENCHMARK PACKET (not the artifact counter,
  so no artifact-id shift → existing tests untouched), scores it, stores the failing
  result. Authors SHOULD supply a domain fake to harden; test A supplies a marker-only
  fake that scores 1.0 ≥ passMark → NEGATIVE_CONTROL_PASSED → benchmark rejected at select.
  passMark default 0.5 (overridable via `oracle.passMark` / `negativeControl.passMark`).
- **Echo guard uses CHAR-share, not token-share.** `buildMeasuredContent` is ~95% markers
  by *word token* but ~10–15% by *char* (dot padding). All promoting fixtures use cost≥850
  → ≤~15% char-share. Threshold 0.6 cleanly separates fixtures (safe) from the real
  marker-only attack (no padding → ~80–100%). Always-on for deterministic oracles. Known
  v0 limit: an attacker who pads marker-only output to dilute char-share below 0.6 is not
  caught by the echo guard alone — evidence-binding (req 4) + reverify + cost regression
  are the deeper defenses; the demonstrated H/Q attack does not pad.
- **Route-SHA collapse & evidence-binding are OPT-IN** (benchmark declares
  `routeIndependence:'required'` / `evidenceBinding:'required'`). The supervisor's
  oracle-mode promotion legitimately emits byte-identical `buildMeasuredContent` across
  routes (same SHA ×3) — collapsing by default would break the `c-win` Stone. Deterministic
  command output is exempt from collapse via `outputClass:'deterministic-command'` (test D).
- **Stone eligibility.** `classifyArtifact` → receipt/dashboard/report/manifest/parity/
  summary/sync names ⇒ `receipt_maintenance`, `stoneEligible:false` unless
  `provesBehaviorChange`. Promotion of a non-eligible artifact is blocked (sealed
  STONE_INELIGIBLE). Supervisor run-logs start "RUN-LOG…" ⇒ `task_improvement` ⇒ eligible
  ⇒ `c-win` still banks.
- **Objective-saturation (req 6).** `classifyObjectiveWork` + `TARGET_SATURATED_NEEDS_NEW_TARGET`
  constant; receipt-only work when saturated routes to receipt_maintenance (non-promotable).
  No always-running loop added.
- **Quarantine addendum (req 7).** APPEND-ONLY new file under `proof/integrity/`; classifies
  prior suspect promotions, keeps R3/R5 out, never deletes/rewrites. Operator authority note.

## Files
- NEW `src/integrity.mjs` (pure guards + constants), `test/integrity.test.mjs`,
  `scripts/quarantine-addendum.mjs`.
- EDIT `src/constants.mjs` (+INTEGRITY_GATE, +TARGET_SATURATED_NEEDS_NEW_TARGET),
  `src/engine.mjs` (3 hooks).
- UNCHANGED: measure.mjs, scorecard.mjs, supervisor.mjs, loops/*, helpers.mjs, demo.mjs.

## Canonical hashes (must be invariant — req F)
strip-miner.txt 5270d691319120758423503e74c5aa6b378409b55f30bc6d2f2f7ca283ed9ec9
loop-de-loop.md 70090e033e995374710722771372d1afb17b6f0f823b2ce2911d9bfd38022b44

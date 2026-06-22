# Memory-Module Validation Framework — Comparison Scorecard

**Pairs with:** `memory-module-validation-framework-brief.md` (criteria numbering matches
Section 8 of that brief).
**Who fills this in:** the LLM/engineer evaluating the *existing* framework built for the agent.
**Output:** a populated scorecard + an auto-derived keep / replace / hybrid verdict.

---

## How to fill this in

For each row, set **Status** to one of:

- `PASS` — fully meets the pass condition, with evidence.
- `PARTIAL` — meets it only in part, or requires non-trivial work to meet it.
- `FAIL` — does not meet it.
- `N/A` — not applicable to this framework's intended scope (justify in Evidence).

Rules:
- **Type C = Critical.** A `FAIL` on any C-item disqualifies the framework from making
  trustworthy *module-level* claims as-is (it may still be a valid Tier-2 / agent-level asset).
- **Type S = Scope/quality.** `FAIL`/`PARTIAL` here means "keep the base, add the missing
  piece," not "discard."
- **Evidence is mandatory** for PASS. Cite the file/module/test or behaviour that proves it.
  A PASS without evidence counts as PARTIAL.

---

## Section A — Identify the framework's intended scope first

Answer before scoring; it changes how FAILs are interpreted (see Decision Logic).

| Question | Answer |
|---|---|
| What is the framework's unit of evaluation? (whole agent / LLM output / memory module / other) | |
| Is it intended to be module-level, agent-level, or both? | |
| Does it already reuse public memory datasets (LoCoMo / LongMemEval / BEAM / other)? Which? | |
| Are there bespoke, domain-specific memory probes the public sets lack? (high-value — list them) | |

---

## Section B — Critical criteria (C). A FAIL here is disqualifying for module-level claims.

| # | Criterion | Pass condition | Status | Evidence / Notes |
|---|---|---|---|---|
| 1 | SUT boundary around the module | Evaluates retrieve/ingest with the LLM **frozen**, not just end-to-end agent output | | |
| 2 | Real-retrieval mode exists | Runs in real-retrieval mode, not only oracle/full-context | | |
| 3 | Retrieval/reasoning attribution | Reports retrieval-conditioned answer accuracy (or equivalent split of retrieval-miss vs reasoning-miss) | | |
| 4 | Separable `retrieve()` boundary | Adapter exposes retrieval independent of answer generation | | |

**C-items summary:** ___ PASS / ___ PARTIAL / ___ FAIL  →  **Any C FAIL? (Y/N): ___**

---

## Section C — Scope/quality criteria (S). FAIL/PARTIAL = add a plugin, not replace.

| # | Criterion | Pass condition | Status | Evidence / Notes |
|---|---|---|---|---|
| 5 | `as_of` / time-travel querying | Supports "answer as of time T"; handles temporal + mutation without future-leak | | |
| 6 | Cross-session synthesis depth | Includes >2-hop / deep-accumulation items (not only ≤2-session recall) | | |
| 7 | Mutation / forgetting coverage | Has a revision/correction/withdrawal set | | |
| 8 | Abstention coverage | Scores false-answer rate on unanswerable items | | |
| 9 | Operational metrics | Latency p50/p95, memory density, storage growth, cost per 1k turns | | |
| 10 | Judge + granularity pinned | Judge model version, turn-vs-session granularity, token tier fixed and stamped on results | | |
| 11 | Tier-2 integration gate | Has (or can add) an agent-level harness for API-call correctness + end-to-end uplift | | |
| 12 | Reuses standard datasets | LoCoMo / LongMemEval / BEAM or equivalent, for comparability | | |

**S-items summary:** ___ PASS / ___ PARTIAL / ___ FAIL

---

## Section D — Worked example (delete before use; shows expected granularity)

| # | Criterion | Pass condition | Status | Evidence / Notes |
|---|---|---|---|---|
| 3 | Retrieval/reasoning attribution | Reports retrieval-conditioned answer accuracy | `PARTIAL` | Logs retrieved chunks per question and final accuracy, but never computes accuracy *conditioned on* correct retrieval, so retrieval-miss vs reasoning-miss can't be separated. ~1 day to add given the chunks are already logged. |

---

## Section E — Verdict (derive from the rules in the brief, Section 9)

Fill the gates top-to-bottom; stop at the first that matches.

| Gate | Condition | Matches? | Resulting action |
|---|---|---|---|
| 1 | All C-items (1–4) PASS | | **KEEP** as Tier-1 base. Add failed/partial S-items as plugins. Add Tier-2 gate if absent. |
| 2 | A C-item FAILs **and** framework is agent-level **by design** (Section A) | | Treat as **Tier-2 complement**. Stand up a new Tier-1 module diagnostic (mem0ai/memory-benchmarks or LongMemEval-V2 `Memory` ABC) alongside it. Do not retrofit module attribution onto an agent-level harness. |
| 3 | C-items FAIL **and** framework is not cleanly agent-level (tries to be module-level but lacks attribution / real-retrieval) | | **REPLACE** the core with mem0ai/memory-benchmarks. Port bespoke datasets (Section A) as plugins behind the adapter. |

**Always, regardless of gate:**
- Keep BFCL / PinchBench (if present) as **Tier-2 only**.
- Pin judge model, retrieval granularity, token tier before any cross-run comparison.
- Port any bespoke domain-specific probes (Section A) rather than discarding them.

---

## Section F — Decision summary (write the call here)

- **Framework scope (from Section A):** ____________________
- **Any C-item FAIL:** ____  →  **Gate matched:** ____
- **Verdict (keep / replace / hybrid):** ____________________
- **Immediate next actions (plugins to add / components to build):**
  1. ____________________
  2. ____________________
  3. ____________________
- **Bespoke probes worth preserving:** ____________________
- **Open risks (judge variance, shallow-synthesis bias, mutation under-coverage, oracle trap):**
  ____________________

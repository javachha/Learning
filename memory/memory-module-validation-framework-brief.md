# Validation Framework for an Agent Memory Module — Architecture Brief

**Document type:** Decision-support brief, written to be handed to a second LLM that
already has knowledge of the validation framework(s) currently built for the agent under
development.
**Purpose:** Let that LLM compare the *recommended* design below against the *existing*
framework and decide whether to keep, replace, or hybridise.
**Scope:** Validation of the **memory module** specifically — not the whole agent.
**Currency:** Repo/benchmark facts reflect the state of the field as of June 2026. Treat
repository capabilities as verifiable-but-mutable; re-check before committing.

---

## 0. How to use this document (instructions for the receiving LLM)

1. Read Sections 1–2 first. The entire recommendation rests on **one principle** (the SUT
   boundary). If the existing framework violates that principle, most of its memory numbers
   are confounded regardless of how polished it is.
2. Use Section 8 (Comparison Rubric) as a scorecard against the existing framework.
3. Use Section 9 (Decision Logic) to convert the scorecard into a keep / replace / hybrid call.
4. Do **not** assume the existing framework is wrong because it differs. Differences in
   *scope* (whole-agent vs module) are legitimate and common; the rubric distinguishes a
   *scope* difference (acceptable, complementary) from an *attribution* defect (disqualifying
   for module-level claims).

---

## 1. The governing principle: where the SUT boundary is drawn

A validation framework is only as good as its ability to **attribute a failure to the unit
under test**. Therefore the first and most consequential design decision is where the
System-Under-Test (SUT) / Device-Under-Test (DUT) boundary sits.

- **DUT here = the memory module**: a component that ingests a trajectory, indexes it, and
  on demand returns evidence. Its quality is *retrieval and consolidation quality*, holding
  the LLM fixed.
- A base harness whose unit of evaluation is **"the whole agent"** cannot isolate the memory
  module. A memory failure is indistinguishable from a planning failure, a tool-use failure,
  or a base-model failure.

**Test to apply to any candidate base framework:** *Does its unit of evaluation coincide with
the memory module?* If the boundary is drawn around the agent or around the LLM's output, the
framework is the wrong level for module validation — independent of its quality.

This is the lens for everything below, including the rejection of agent-level benchmarks as a
base.

---

## 2. Shared vocabulary (so the comparison is on common terms)

- **SUT / DUT** — System/Device Under Test. The thing whose quality the score is supposed to
  reflect.
- **Oracle / full-context mode** — feed the entire history directly to the LLM, no retrieval.
  Tests the *model's* raw long-context ability, **not** the memory module. Useful only as a
  harness sanity check and as an upper bound.
- **Real-retrieval mode** — the memory module performs indexing + retrieval; only retrieved
  evidence reaches the LLM. **This is the mode that actually evaluates a memory module.**
- **Memory taxonomy** (the capability axes a memory module must be scored on):
  - *Session / short-term / working* — recall within a single session.
  - *Long-term / cross-session* — recall and **synthesis** across sessions.
  - *Temporal* — reasoning about when facts held; ordering; "as of time T".
  - *Knowledge update / mutation* — facts change, are corrected, or are withdrawn; the module
    must reconcile revisions and avoid serving stale values.
  - *Abstention* — declining when the evidence is not in memory (reliability axis).
  - *Episodic vs semantic* — specific time/place-bound experiences vs abstracted general
    knowledge (Tulving's distinction). Relevant only if the module distinguishes them.
- **Attribution metric** — any metric that separates a *retrieval* miss from a *reasoning*
  miss. The single most valuable property of a memory-validation framework.

---

## 3. Why agent-level benchmarks are rejected as the BASE

These are widely used and may already underpin the existing framework. They are not wrong;
they are the **wrong level** to serve as the base for *module* validation.

### 3.1 PinchBench (and any end-to-end task-success harness)
- Unit of evaluation = the whole agent completing a real task, scored end-to-end (automated +
  LLM judge). Vendor-coupled (Kilo / OpenClaw).
- No memory decomposition. A failure cannot be attributed to memory vs planning vs tool use
  vs base model.
- **Verdict:** Excellent *downstream* regression ("does the memory module improve end-task
  success?"). Disqualified as a module-level base — it produces one confounded scalar and a
  dependency on a third-party agent harness.

### 3.2 BFCL (Berkeley Function Calling Leaderboard)
- Core scope = tool-call correctness (AST match + execution). Its V4 "memory" category is
  **memory-as-tool-use**: does the LLM emit structurally correct `store()` / `retrieve()`
  calls.
- That measures the *agent's use of the module's API*, not the module's internal retrieval
  quality. A module that retrieves garbage but is called with valid arguments scores
  perfectly.
- **Verdict:** Right tool for "does the agent invoke the memory API correctly" (a Tier-2
  integration concern). Wrong abstraction level for "is the memory module good." Disqualified
  as a module-level base.

### 3.3 The shared disqualifier
Both draw the SUT around **the agent / the LLM**. The DUT is **a component inside the agent**.
A component-level DUT requires a component-level harness. This is a *level* mismatch, not a
*quality* judgement — which is why "PinchBench/BFCL is well-built" is not a counterargument.

---

## 4. Recommended architecture: two tiers, one adapter

Two tiers, sharing a single SUT adapter contract. Tier 1 is the day-to-day module diagnostic;
Tier 2 is the integration gate.

### Tier 1 — Module diagnostic (the base)
- **SUT boundary:** drawn around the memory module. LLM frozen. Datasets and scorers are
  plugins.
- **Recommended base:** `mem0ai/memory-benchmarks`.
  - Its adapter boundary is already around the memory system (ingest → index → retrieve).
  - Bundles LoCoMo + LongMemEval + BEAM behind one runner.
  - Exposes **per-question retrieval-level introspection** — the attribution signal that
    agent-level harnesses destroy.
- **Equally defensible alternative:** adopt `LongMemEval-V2`'s `Memory` base class as the
  contract and write thin dataset loaders against it. It already defines "consume trajectory →
  return compact evidence" and measures accuracy **and** latency. Choose this if you want a
  thinner core / smaller framework dependency footprint.
- **Default:** mem0's harness for speed; switch to the V2 ABC only if its dependency surface
  or judge coupling becomes a problem.

### Tier 2 — Integration gate (the SUT legitimately is the agent here)
- **Recommended base:** `Inspect Evals` (UKGovernmentBEIS) — already ports BFCL V4, uniform
  Task/Solver/Scorer abstraction.
- Run through it: (a) BFCL memory category → confirms the agent calls the module's API
  correctly; (b) optional PinchBench-style end-to-end tasks → confirms real task uplift.
- This tier answers "does the module **integrate**," not "is the module **good**." Run it less
  often, downstream of Tier 1.

**Why the split matters:** Tier 1 says the module is good in isolation; Tier 2 says the agent
uses it well. Collapsing them — which adopting BFCL or PinchBench as the single base forces —
is what makes most memory evaluations uninterpretable.

---

## 5. The reuse anchor: one SUT adapter contract

Write the integration **once**, as an adapter; every dataset reuses it. Split the **read path**
from the **answer path** — that split is what enables retrieval-vs-reasoning attribution.

```python
from typing import Protocol
from datetime import datetime

class MemorySystem(Protocol):
    def reset(self, session_id: str) -> None: ...

    # WRITE path — graded for *what gets stored*, not only what is later recalled.
    def ingest(self, events: list["Event"], at: datetime) -> None: ...

    # READ path — graded INDEPENDENTLY of the answer.
    def retrieve(self, query: str, k: int, as_of: datetime | None) -> list["Evidence"]: ...

    # ANSWER path — optional; lets you also score end-to-end with the LLM frozen.
    def answer(self, query: str, as_of: datetime | None) -> str: ...
```

- `as_of` is **non-negotiable** for temporal reasoning and mutation: it forces "answer as the
  world was known at time T," catching modules that serve stale or future-leaked facts.
- This contract maps onto both mem0's pipeline and the LongMemEval-V2 `Memory` ABC, so
  adopting either base means implementing it roughly once.
- **Reuse rule:** the existing framework should be inspected for whether it already exposes a
  separable retrieve() boundary. If it only exposes an end-to-end answer(), it cannot do
  attribution without refactoring — note this in the comparison.

---

## 6. Coverage matrix — datasets as plugins, mapped to owned capabilities

No single dataset covers the taxonomy. The framework composes them. Hold the framework to this
matrix:

| Capability (DUT must do) | Primary dataset | Notes / gap |
|---|---|---|
| Session / short-term recall | LongMemEval single-session | LLM frozen; isolates within-session hold |
| Cross-session **synthesis** | LongMemEval multi-session; LoCoMo multi-hop | **Both shallow:** ~85% (LongMemEval) / ~94% (LoCoMo) of questions need ≤2 sessions — under-tests deep accumulation |
| Temporal reasoning | LongMemEval + LoCoMo temporal | requires `as_of` |
| Knowledge update / **mutation** | LongMemEval knowledge-update (weak) | **Real gap** — add a Memora-style set for revisions/forgetting |
| Abstention | LongMemEval abstention; LoCoMo adversarial | production-reliability axis |
| Episodic vs semantic | EpBench | only if the module distinguishes them |
| Memory-as-tool-use (the API) | BFCL V4 memory (Tier 2) | tests the *agent*, not the module |
| End-to-end uplift | PinchBench (Tier 2) | confounded by design; regression only |

**Two gaps the standard datasets will not close on their own — must be built by hand:**
1. **Multi-session synthesis beyond two hops.** If the existing framework relies solely on
   LoCoMo/LongMemEval, it is structurally blind to deep accumulation.
2. **Memory mutation / forgetting.** If consolidation or conflict-resolution is the module's
   differentiator, an evaluation without a dedicated mutation set does not measure the main
   feature. Budget for this early.

---

## 7. Metrics: attribution, not a leaderboard scalar

The framework must refuse to report a single accuracy number. Required decomposition:

- **Retrieval-level** (against the gold evidence spans LoCoMo and LongMemEval annotate):
  `recall@k`, `precision@k`, `nDCG`.
- **Answer-level:** judge QA accuracy.
- **Cross term — retrieval-conditioned answer accuracy:** *given correct retrieval, was the
  answer right?* Splits every failure into **retrieval miss** vs **reasoning miss**. This is
  the number that says whether to fix the index or hand the problem to the model team.
- **Mutation:** update-correctness and staleness rate (needs `as_of`).
- **Abstention:** false-answer rate on unanswerable items.
- **Operational:** write/query latency p50/p95, memory density (memories per session), storage
  growth, cost per 1k turns. A module that wins accuracy at 115k tokens and collapses at 1.5M
  is not shippable; only the ops axis surfaces this.

**Comparison flag:** if the existing framework reports a single headline accuracy and no
retrieval-vs-reasoning split, it cannot localise regressions — a major gap even if its
datasets are good.

---

## 8. Comparison rubric (scorecard for the existing framework)

Score the existing framework on each. **C-items are disqualifying for module-level claims if
failed; S-items are scope/quality considerations.**

| # | Criterion | Type | Pass condition |
|---|---|---|---|
| 1 | **SUT boundary around the module** | C | Evaluates retrieve/ingest with the LLM frozen, not just end-to-end agent output |
| 2 | **Real-retrieval mode exists** | C | Not only oracle/full-context |
| 3 | **Retrieval/reasoning attribution** | C | Reports retrieval-conditioned answer accuracy or equivalent |
| 4 | **Separable retrieve() boundary** | C | Adapter exposes retrieval independent of answer |
| 5 | **`as_of` / time-travel querying** | S | Supports temporal + mutation correctly |
| 6 | Cross-session synthesis depth | S | Includes >2-hop / deep-accumulation items |
| 7 | Mutation / forgetting coverage | S | Has a revision/withdrawal set |
| 8 | Abstention coverage | S | Scores false-answer on unanswerable |
| 9 | Operational metrics | S | Latency p50/p95, density, storage, cost |
| 10 | Judge + granularity pinned | S | Judge model version, turn-vs-session, token tier fixed and stamped on results |
| 11 | Tier-2 integration gate | S | Has (or can add) an agent-level harness for API-call correctness + uplift |
| 12 | Reuses standard datasets | S | LoCoMo / LongMemEval / BEAM or equivalent, for comparability |

Interpretation:
- **Any C-item failed** → the framework cannot make trustworthy *module-level* claims as-is;
  it may still be a fine *agent-level* harness (Tier 2).
- **C-items pass, several S-items fail** → keep the base, add the missing plugins/metrics.

---

## 9. Decision logic (keep / replace / hybrid)

```
IF existing framework passes ALL C-items (1–4):
    → KEEP it as the Tier-1 base.
       Add missing S-items as plugins (mutation set, abstention, ops metrics, as_of, pinning).
       Add a Tier-2 gate (Inspect + BFCL) if absent.

ELIF existing framework FAILS a C-item but is agent-level by design (whole-agent SUT):
    → It is a Tier-2 asset, not a Tier-1 base. Treat it as complementary.
       Stand up a NEW Tier-1 module diagnostic on mem0ai/memory-benchmarks
       (or LongMemEval-V2 Memory ABC). Do NOT retrofit module attribution onto an
       agent-level harness — the boundary is in the wrong place.

ELIF existing framework FAILS C-items and is NOT cleanly agent-level
     (i.e. it tries to be module-level but lacks attribution / real-retrieval):
    → REPLACE the core with mem0ai/memory-benchmarks (fastest defensible path),
       port any bespoke datasets the team already built as plugins behind the adapter.

ALWAYS:
    → Keep BFCL + PinchBench (if present) as Tier-2 only.
    → Pin judge model, retrieval granularity, token tier before any cross-run comparison.
```

---

## 10. Build sequence (fastest path to a defensible v1)

1. Stand up the Tier-1 base; implement the adapter once; get LoCoMo + LongMemEval green in
   **oracle mode** (validates the harness, not yet the module).
2. Switch to **real-retrieval mode**; plug the index in behind `retrieve()`; enable the
   retrieval-vs-answer attribution metrics. First run that says anything about *the module*.
3. Add the **mutation/forgetting** set and **deep multi-session** probes (close the Section 6
   gaps).
4. Wire **Tier 2** (Inspect + BFCL memory category; optional PinchBench) as a periodic gate.
5. **Pin** judge model version, retrieval granularity (turn vs session), token tier in config;
   stamp them on every result. Unpinned runs are not comparable across time or against
   published leaderboards — this single discipline failure invalidates more memory evaluations
   than any modeling choice.

---

## 11. Known caveats and open questions (carry into the decision)

- **Judge variance:** LLM-judge scoring (LongMemEval/LoCoMo QA) drifts with judge model
  version. Pin it; consider periodic human spot-audits on a fixed subset.
- **Shallow-synthesis bias:** standard datasets over-index on ≤2-session recall. Deep
  accumulation must be added deliberately or it will not be measured.
- **Mutation under-coverage:** the most production-relevant axis is the least covered by
  off-the-shelf sets.
- **Oracle-mode trap:** strong oracle-mode numbers can mask a weak retriever. Always report
  real-retrieval separately; never headline oracle results.
- **Open question for the receiving LLM:** does the existing framework's dataset mix already
  include bespoke, domain-specific memory probes the public benchmarks lack? If so, those are
  high-value and should be ported as plugins rather than discarded, regardless of the
  keep/replace decision.

---

## 12. Reference inventory (verify current state before committing)

- **mem0ai/memory-benchmarks** — memory-augmented eval suite; bundles LoCoMo, LongMemEval,
  BEAM; per-question retrieval introspection; results UI. *Recommended Tier-1 base.*
- **LongMemEval** (xiaowu0162/LongMemEval, ICLR 2025) — dataset + LLM-judge scorer; thin I/O
  contract (`{question_id, hypothesis}` jsonl); optional baseline retrievers
  (bm25/contriever/stella/gte) at turn or session granularity. Five abilities: information
  extraction, multi-session reasoning, temporal reasoning, knowledge updates, abstention.
- **LongMemEval-V2** (xiaowu0162/LongMemEval-V2) — formalised `memory_modules.memory.Memory`
  base class; trajectory-in → evidence-out; scores accuracy + query latency; small/medium
  tiers. *Recommended thin-core alternative.*
- **LoCoMo** — very long multi-session dialogue (~32 sessions, ~600 turns, ~16k tokens);
  question types: single-hop, multi-hop, temporal, open-domain, adversarial; plus event
  summarization and multimodal tasks.
- **LightMem** (zjunlp/LightMem) — baseline eval framework supporting Mem0/A-MEM/LangMem on
  LoCoMo + LongMemEval. Alternative aggregator base.
- **Inspect Evals** (UKGovernmentBEIS/inspect_evals) — general agent eval harness; ports BFCL
  V4 (incl. memory/agentic categories); Task/Solver/Scorer abstraction. *Recommended Tier-2
  base.*
- **BFCL V4** (Berkeley/Gorilla) — tool-call correctness; AST + execution grading; V4 memory
  category = memory-as-tool-use. *Tier-2 only.*
- **PinchBench** (Kilo) — end-to-end agent task success; automated + LLM judge; vendor-coupled.
  *Tier-2 regression only.*
- **Memora / EpBench / PersonaMem / MSC** — fill specific gaps: mutation/forgetting (Memora),
  episodic at 100k–1M tokens (EpBench), preference evolution (PersonaMem), multi-session
  continuity (MSC).

---

## 13. One-paragraph executive summary (for the decision-maker)

Validate the memory module with a two-tier framework. **Tier 1** (the base) must draw the SUT
boundary around the module itself, run in real-retrieval mode, and report
retrieval-vs-reasoning attribution — `mem0ai/memory-benchmarks` is the recommended base, with
`LongMemEval-V2`'s `Memory` ABC as a thinner alternative; compose LoCoMo + LongMemEval + a
hand-built mutation/deep-synthesis set against a single adapter contract that exposes
`retrieve()` separately from `answer()`. **Tier 2** (integration gate) is where the agent is
legitimately the SUT: run BFCL's memory category and optional PinchBench tasks through Inspect
Evals to confirm the agent calls the memory API correctly and that the module yields real task
uplift. Do **not** base Tier 1 on BFCL or PinchBench: their unit of evaluation is the whole
agent (BFCL additionally tests only API-call formatting, not retrieval quality), so they cannot
attribute a failure to the module — they belong in Tier 2. If the existing framework passes the
four critical rubric items (module-level boundary, real-retrieval, attribution, separable
retrieve), keep it and add plugins; if it fails them because it is agent-level by design, treat
it as a Tier-2 complement and stand up a dedicated Tier-1 diagnostic alongside it.

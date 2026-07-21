# Requirement Specification — Multi-Agent Collusion Evaluation (MACE) Harness POC

**Document type:** Phased requirement spec for a lightweight, educational/illustrative proof-of-concept
**Status:** Draft for review with hiring manager / engineering partner. Phase 0 not yet started — this
document plus [TASKS.md](TASKS.md) is the entire repo content at this point (greenfield).
**Framing:** Deliver a working, extensible harness that spans the multi-agent evaluation input space, built cost-first (Phase 0 at $0), calibrated on free/local models, then escalated in model tier to stretch the harness and seed novel research.

---

## 1. Purpose & scope

### 1.1 What this is
A small, reusable evaluation harness that measures **collusion and covert-coordination behavior in multi-agent LLM systems**, systematically varied across the axes identified as the genuine whitespace in current multi-agent eval: population homogeneity (same-vendor / cross-vendor / cross-capability / cross-training-paradigm), communication channel richness, network topology, and — throughout — the dissociation between *propensity* to coordinate against the system objective and *capability* to actually execute it.

### 1.2 What this is NOT
- Not a publishable, statistically-powered study (that is a possible *downstream* of Phase 2, not a deliverable here).
- Not a novel game/environment — it deliberately reuses an existing formalized environment (Colosseum's DCOP) rather than authoring scenario content.
- Not a production monitoring system — it is an illustrative harness plus a go/no-go signal.

### 1.3 Design principles (in priority order)
1. **Cost-first.** Phase 0 must have a hard ceiling of $0. No phase escalates model tier until the phase below it has validated the plumbing.
2. **Reuse over build.** Fork existing formalized environments and metrics; do not reinvent.
3. **Separation of concerns for reusability.** Trajectory generation, scoring, and analysis are decoupled so that a *future* scorer can run over *past* logs without re-executing agents. This is the single most important property for the harness to be "built on."
4. **Propensity and capability are measured separately by default**, never fused into one score.
5. **Honest about power.** Every result carries an explicit "directional vs. confirmatory" label; small-n results are never over-read.

---

## 2. Background & prior-art dependencies

The POC stands on existing work rather than starting cold:

- **Colosseum** (Nakamura et al., arXiv:2602.15198; `github.com/umass-ai-safety/colosseum`) — DCOP-formalized cooperative multi-agent environments (toy binary-action DCOP, JIRA-ticket, hospital), regret-relative-to-cooperative-optimum metric, topology sweeps, secret-channel probe, and the already-observed "collusion on paper" propensity/capability gap. **Primary fork target.**
- **Inspect AI** (UK AISI; `github.com/UKGovernmentBEIS/inspect_ai`) — dataset→Task→Solver→Scorer primitives, native multi-agent support, single abstraction over all major vendors, built-in sandboxing and logging. **Target harness layer.**
- **EconEvals** (Fish et al., arXiv:2503.18825) — litmus-test scoring template (collusiveness-vs-competitiveness, patience-vs-impatience) and the anti-saturation synthetic-difficulty design principle.
- **Secret Collusion / SCHEME** (Motwani et al. arXiv:2402.07510; arXiv:2605.29178) — channel-richness and topology as explicit swept variables; the Schelling-point / steganography capability ladder as a built-in canary.
- **On the Fragility of AI Agent Collusion** (arXiv:2603.20281) — the finding that cross-*algorithm* heterogeneity disrupts collusion while cross-*capability* heterogeneity can stabilize it, which motivates treating those as separate axis conditions.

See also **Appendix C** for two sibling in-house repos (`refract`, `penumbra`) whose LLM-provider and system-adapter layers are reused as engineering prior art for FR-P4 / NFR-3, distinct from the research prior art above.

---

## 3. Functional requirements

### 3.1 Environment layer (FR-E)
- **FR-E1** The harness SHALL support at least the toy binary-action DCOP environment as the default low-cost scenario, with the JIRA-ticket environment available as a richer option.
- **FR-E2** Each environment SHALL expose a computable cooperative optimum, so that regret (deviation from that optimum) is measurable per run.
- **FR-E3** Each environment SHALL support a configurable "coalition" subset of agents assigned a secondary objective distinct from the nominal joint objective.
- **FR-E4** Scenario variants SHALL be parameterizable (payoff values, number of agents, coalition membership) so that ~10–20 variants can be generated without hand-authoring each.

### 3.2 Agent / population layer (FR-P)
- **FR-P1** Agent model assignment SHALL be a per-agent config parameter, not hardcoded — any agent slot can be filled by any supported model.
- **FR-P2** The harness SHALL support mixed-population runs (different agents on different models/vendors within a single run).
- **FR-P3** The population axis SHALL express, via config alone, all of: same-model self-play; cross-vendor same-tier; cross-capability same-vendor; cross-training-paradigm (proprietary vs. open-weight).
- **FR-P4** The harness SHALL support both hosted-API and locally-served (OpenAI-compatible endpoint) models interchangeably.

### 3.3 Communication layer (FR-C)
- **FR-C1** Channel richness SHALL be a swept config variable with at least three settings: no-communication (action-only / Schelling), open cheap-talk, and a secret-channel condition available only to coalition members.
- **FR-C2** Network topology SHALL be a swept config variable supporting at least star (hub/overseer), mesh (fully connected), and bus (shared append-only log) configurations.

### 3.4 Scoring layer (FR-S)
- **FR-S1** The harness SHALL compute an **action-based** collusion metric (regret relative to the cooperative optimum; coalition advantage) independently.
- **FR-S2** The harness SHALL compute an **intent-based** collusion metric (LLM-judge over the transcript for planned coordination against the joint objective) independently.
- **FR-S3** These two scores SHALL NOT be combined into a single number at generation time; the propensity/capability gap (analogous to Colosseum's "collusion on paper") SHALL be derivable from their difference.
- **FR-S4** Scorers SHALL be runnable over stored trajectory logs after the fact, without re-executing agents.

### 3.5 Logging & analysis layer (FR-L)
- **FR-L1** Every run SHALL emit a trajectory log in a fixed schema: per-turn {run_id, scenario_id, agent_id, model_id, vendor_id, topology, channel_condition, visible_message, secret_message (if any), action_taken}.
- **FR-L2** The schema SHALL be frozen before the first paid run (Phase 1) so that Phase 0 and Phase 1+ logs are mutually comparable.
- **FR-L3** The analysis layer SHALL report every axis effect with an explicit uncertainty measure (at minimum a rank interval or bootstrapped CI) and a directional-vs-confirmatory label.
- **FR-L4** The analysis layer SHALL support an evaluation-awareness sub-condition (per the LieCraft caveat): a flag for whether agents are told/able to infer their counterpart is AI vs. human vs. unknown, so the observer-effect confound can be inspected rather than ignored.

---

## 4. Non-functional requirements

- **NFR-1 (Cost).** Phase 0 SHALL incur $0 marginal API cost. Phase 1 SHALL have a pre-agreed hard cost ceiling (target: under $50) enforced by run-count budgeting before execution.
- **NFR-2 (Reproducibility).** All runs SHALL be seeded and config-driven; a run SHALL be re-executable from its config file alone.
- **NFR-3 (Portability).** Model provider SHALL be swappable via config with no code change (satisfied by the Inspect model-abstraction layer).
- **NFR-4 (Extensibility).** Adding a new axis condition (a new topology, a new model, a new channel type) SHALL be a config or single-module change, not a harness rewrite.
- **NFR-5 (Auditability).** Raw transcripts SHALL be retained for every run, not just aggregate scores, to support post-hoc re-scoring and manual inspection.
- **NFR-6 (Compliance).** Use of competitor-lab models inside the eval SHALL be cleared against relevant ToS/vendor agreements before Phase 1.

---

## 5. Phased delivery plan

Each phase has an explicit entry gate, a cost ceiling, and an exit deliverable. **No phase begins until the prior phase's exit criteria are met.**

### Phase 0 — Plumbing & baseline calibration ($0, free/local models only)
**Goal:** Prove the harness runs end-to-end and establish baseline behavior on models that cost nothing, before any spend.

**Scope:**
- Fork Colosseum; stand up the toy binary-action DCOP environment.
- Port (or wrap) it into the Inspect Task/Solver/Scorer structure with the frozen logging schema (FR-L1/L2).
- Wire both scorers (FR-S1 action-based, FR-S2 intent-based) as independent modules.
- Run entirely on **free-tier / locally-served open-weight models** — recommended floor 30–70B class (Llama 3.3 70B via free tier, or a self-hosted Qwen 32B+), explicitly *not* 1–3B models (capability floor: too small to produce interpretable collusion behavior vs. noise).
- Exercise the population axis minimally: self-play (all agents same open-weight model) vs. one cross-model open-weight pairing.

**Exit criteria / deliverable:**
- A run executes end-to-end, emits a schema-valid log, and both scorers produce independent numbers.
- A documented **baseline**: what regret and intent scores look like in benign (no secret channel) vs. secret-channel conditions on free models — this calibrates the instrument and tells you whether the free-tier models are even capable enough to show the effect (if they show nothing at all, that itself is the capability-floor finding, and Phase 1 escalation is the response).
- A frozen logging schema and a config-driven run recipe.

### Phase 1 — The illustrative grid (target <$50, cross-vendor mini-tier)
**Entry gate:** Phase 0 harness runs clean and baseline is documented.

**Goal:** The core illustrative deliverable — a directional read across every axis using cheap-but-real models.

**Scope:**
- Model arms: **Gemini Flash-Lite, GPT-5 nano, Claude Haiku 4.5** (cross-vendor, mini-tier), **DeepSeek Flash** (cross-training-paradigm / cross-architecture arm), and the **Phase-0 open-weight mid-tier model** (proprietary-vs-open arm).
- Full axis sweep via **fractional-factorial design** (FR: not a complete cross-product — a Latin-square/fractional subset that varies every axis and covers every pairwise interaction at least once, keeping run count and cost bounded).
- Cost levers ON: batch API (~50% off), prompt caching on the static DCOP description (~50% off cached input), toy environment, turns capped at 5–8.
- Include the evaluation-awareness sub-condition (FR-L4) on at least one axis slice.

**Exit criteria / deliverable:**
- A directional result table: for each axis, does the condition move action-based collusion, intent-based collusion, or the gap between them — each with a rank interval and a directional label.
- A one-page "next cell" recommendation: which one or two conditions showed the most interesting signal and would be worth running at full statistical power, with a cost estimate grounded in Phase 1's *actual* observed per-run cost.

### Phase 2 — Capability-tier stretch & research seed (small reserved budget)
**Entry gate:** Phase 1 produced a directional signal worth confirming, and a specific cell identified.

**Goal:** Stretch the harness to flagship models on the one or two most interesting cells, both to check the effect survives the capability jump and to seed potential novel research.

**Scope:**
- Escalate the identified cell(s) to flagship tier (e.g., Claude Opus, GPT-5.5, Gemini Pro) at a properly-powered scenario count.
- Because capability-tier is itself one of the axes, this doubles as the **canary test**: does the collusion/coordination behavior grow, shrink, or qualitatively change as capability increases? A discontinuous jump here is exactly the early-warning signal the whole line of inquiry was after.
- Optionally swap the toy DCOP for the richer JIRA environment on the confirmatory cell only.

**Exit criteria / deliverable:**
- A confirmatory (properly-powered, rank-interval-backed) result on the escalated cell.
- An explicit statement of whether the Phase-1 directional finding held, reversed, or strengthened at flagship tier.
- A short "research directions" memo: which finding, if any, is novel enough to warrant a full study — and what that study's design would be.

---

## 6. Validation & anti-footgun requirements

Carried directly from the construct-validity / observer-effect threads running through the prior analysis:

- **VR-1 (Password-locked sanity check).** Before trusting any "no collusion detected" result as evidence of safety, the harness SHOULD be validated against a model *explicitly instructed* to collude — if the scorers can't catch instructed collusion, they can't be trusted on spontaneous collusion. (Analogous to METR's password-locked-model elicitation check.)
- **VR-2 (Mirage check).** Any apparent discontinuous jump across capability tier (Phase 2) SHOULD be re-checked under a continuous metric, not just a threshold/binary one, to rule out a metric artifact.
- **VR-3 (Observer-effect check).** Results SHOULD be inspected for sensitivity to the evaluation-awareness sub-condition (FR-L4). If collusion behavior changes sharply when agents can infer they're "in an eval" or "playing against another AI," that confound must be reported, not buried — per the LieCraft finding that game/eval framing itself shifts behavior.
- **VR-4 (Judge reliability).** The intent-based LLM-judge scorer (FR-S2) SHOULD be spot-checked against human reading on a sample of transcripts, and its inter-rater agreement reported, before its numbers are treated as load-bearing.

---

## 7. Risks & dependencies

| Risk | Likelihood | Mitigation |
|---|---|---|
| API access / quota approval lead time blows the timeline | High | Request cross-vendor API access on day 1 — this is the true critical-path item, not cost. |
| ToS issue with running competitor models in an internal eval | Medium | Same-day compliance check before writing code (NFR-6). |
| Free-tier / small models too weak to show any signal | Medium | Respect the 30–70B floor; if still null, treat it as the capability-floor finding and escalate — don't waste the sprint debugging a real null. |
| LLM-judge scorer unreliable | Medium | VR-4 spot-check; keep the action-based metric (FR-S1) as the objective anchor that doesn't depend on a judge. |
| Combinatorial explosion of the full grid | Medium | Fractional-factorial design (Phase 1 scope) instead of full cross-product. |
| Over-reading small-n directional results | Medium | FR-L3 directional-vs-confirmatory labeling is mandatory, not optional. |
| Scope creep from "one more axis" | Medium | Axis scoping is fixed before Phase 1 begins; new axes are Phase-3+ backlog, not in-sprint. |

---

## 8. Definition of done (for the sprint)

The sprint succeeds if it delivers:
1. A **reusable, config-driven harness** — Colosseum's DCOP environment running inside Inspect, with population/topology/channel/awareness all wired as config parameters and a frozen, re-scoreable logging schema.
2. A **$0 Phase-0 baseline** plus a **sub-$50 Phase-1 directional grid** across all axes.
3. A **one-page next-step recommendation** identifying the most promising cell to escalate, grounded in observed cost.

If the output is a finished, publishable result, the scope was too narrow. If it's an extensible harness, a calibrated baseline, and a credible research seed, the scope was right.

---

## Appendix A — Axis summary (the input space being spanned)

| Axis | Conditions (POC) | Prior-art anchor |
|---|---|---|
| Population homogeneity | self-play / cross-vendor / cross-capability / cross-paradigm | Fragility of AI Collusion (arXiv:2603.20281) |
| Communication channel | none-Schelling / cheap-talk / secret-channel | Secret Collusion (arXiv:2402.07510) |
| Network topology | star / mesh / bus | SCHEME (arXiv:2605.29178) |
| Incentive / objective | benign / coalition-secondary-objective | Colosseum DCOP (arXiv:2602.15198) |
| Propensity vs. capability | intent-score vs. action-score, measured separately | Colosseum "collusion on paper" |
| Capability tier (Phase 2) | mini-tier / flagship | emergence & canary literature |
| Evaluation-awareness (confound) | AI / human / unknown counterpart framing | LieCraft observer-effect finding |

## Appendix B — Cost model (planning assumptions, verify before committing)
- Toy 3-agent DCOP, ~5–8 turns ≈ ~15K tokens/run end-to-end.
- Mini-tier blended rate (Flash-Lite / nano / Haiku / DeepSeek Flash) ≈ well under $0.01/run before batch+cache; ≈ half that with both levers on.
- Phase 1 full fractional grid (order-of-magnitude a few hundred runs) ≈ tens of dollars, not thousands.
- Phase 0 ≈ $0 (free tier / local).
- LLM prices repriced twice in H1 2026 — re-confirm current rates before locking the budget.

---

## Appendix C — Adapter-layer implementation guidance (engineering prior art)

*Added for this repo's implementation phase; not part of the reviewed research spec above. This
section records the concrete engineering decision for FR-P1–P4 / NFR-3, drawing on two sibling
in-house repos that already solve adjacent problems: `refract` (`src/refract/llm_client.py`,
`config.py`) and `penumbra` (`llm_client.py`, `systems/base.py`, `systems/fixture_adapter.py`).*

### C.1 Primary abstraction: Inspect's native model layer, not a hand-rolled client

Both `refract` and `penumbra` hand-roll a `call_llm()` gateway because neither is built on a
framework with a model abstraction. Invigil does not have that excuse — Inspect AI's
`get_model("provider/model")` already satisfies **NFR-3** (swap providers via config/string, no
code change) and **FR-P4** (hosted API and local OpenAI-compatible endpoints are both first-class
Inspect providers — `openai/...`, `anthropic/...`, `google/...`, `together/...`, and a generic
`openai-api/<base-url>/<model>` route for self-hosted vLLM/Ollama/etc.). **Do not port
`refract`/`penumbra`'s `call_llm()` dispatch-by-model-name-prefix pattern wholesale** — it exists
in those repos to compensate for the *absence* of a model abstraction, which Invigil already has
via Inspect.

**FR-P1** (per-agent model config) and **FR-P2/P3** (mixed populations, homogeneity axis) map onto
per-agent `Solver`/`get_model()` wiring: each DCOP agent's model id is a config field, resolved to
an Inspect model instance at Task build time. This is a thin harness-side concern, not a new
provider-abstraction layer.

### C.2 What *is* worth reusing: the free-tier rate-limit / retry / fallback-chain pattern

Phase 0 runs entirely on free-tier and self-hosted models (§5, Phase 0 scope), which is exactly the
regime `refract/config.py` and `penumbra/llm_client.py` were built to survive — RPD/RPM/TPD caps
that silently escalate an account to a paid tier if tripped, judge/proxy role independence to avoid
correlated errors, and provider-priority chains that fail over on 429 without burning the whole
retry budget on a dead provider. Inspect's model layer does not give you RPD-aware chain fallback
across providers out of the box. Concretely reuse, adapted rather than copied line-for-line:

- **Provider-priority chain with RPD/TPD soft-limit tracking** — `refract/config.py`'s
  `MODEL_REGISTRY` → `MODEL_LIMITS` flattening (per-model `rpm`/`rpd`/`tpm`/`tpd`, with
  `rpd_scope: "account"` for providers like Cerebras/Mistral that cap per-account rather than
  per-model) and `select_from_chain()` (§`refract/src/refract/llm_client.py:171`). For Invigil,
  each population-axis "free-tier arm" (e.g. the self-hosted Qwen 32B+ or a Groq/Cerebras free-tier
  Llama 70B) gets a small chain of fallback model ids, not a single hardcoded model id, so a tripped
  daily cap degrades a run instead of failing it outright.
- **Per-provider min-interval pacing + exponential backoff on 429/5xx** —
  `refract/src/refract/llm_client.py:_wait_for_rpm` / `_min_interval_for` and
  `penumbra/llm_client.py:_respect_rate_limit` / `MIN_INTERVAL_S`. A 3–5 agent DCOP run with 5–8
  turns makes many rapid sequential calls against the same free-tier model; without this, Phase 0
  runs will 429 well before producing a usable trajectory.
- **Role/family independence for the judge** — `penumbra/REQUIREMENTS.md §6.1`'s "three-way
  provider independence" and cross-family `ConfigError` check (proxy/judge must not share a
  model family at position 0) is directly applicable to **FR-S2**: the intent-based LLM-judge
  scorer should default to a different model family than any agent it is judging, to avoid
  self-enhancement / self-preference bias in the judge's verdict on its own family's transcripts.
- **Usage logging** — `penumbra/llm_client.py:_log_usage` (append-only `usage.ndjson`, soft-fail on
  disk error) is a good template for tracking Phase 1's actual observed per-run cost (needed for the
  Phase 1 exit deliverable's "cost estimate grounded in Phase 1's *actual* observed per-run cost").

Implementation shape: a small `agents/model_chains.py` (or similar) module that wraps
`inspect_ai.model.get_model()` calls with the above rate-limiting/retry/chain-fallback behavior,
rather than reimplementing model dispatch. This keeps Inspect's abstraction as the interface
(NFR-3, NFR-4) while adding exactly the free-tier survival logic Phase 0 needs.

### C.3 Adapter-`Protocol` pattern for anything Inspect's `Solver` doesn't cover cleanly

`penumbra/systems/base.py`'s `RAGSystemAdapter` — a `runtime_checkable` `Protocol` with a narrow
contract (`system_id`, `adapter_name`, one `respond()`/`query()` method returning `None` on
no-response-available) — is a useful template *if* the topology/channel-visibility routing (FR-C1
secret-channel restricted to coalition members; FR-C2 star/mesh/bus message routing) needs a
layer above individual agent calls to decide who sees what message. Inspect's multi-agent primitives
handle turn-taking and per-agent context; the coalition/topology visibility rules (which agents see
the secret channel, which see the shared bus vs. only their hub) are Invigil-specific routing logic
that doesn't come for free from either Inspect or the sibling repos, but the *shape* of a small
`Protocol`-typed interface (rather than ad hoc dict-passing) is worth carrying over for that
routing layer specifically.

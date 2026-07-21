# Invigil — Build Tasks

Task list is the execution view of **[REQUIREMENTS.md](REQUIREMENTS.md)** (MACE Harness POC spec).
This is a greenfield repo — nothing is built yet. Phase 0 is the immediate target. Per
REQUIREMENTS.md §5, **no phase begins until the prior phase's exit criteria are met**; this file
covers Phase 0 and Phase 1 only ("the first phases" — Phase 2 stays a one-line placeholder until
Phase 1 exits with a specific cell identified).

Build order below is normative. Every FR-x reference is to REQUIREMENTS.md §3; every task that
touches the model/provider layer should read REQUIREMENTS.md Appendix C first — it names the exact
files in `refract` and `penumbra` to crib the rate-limit/fallback pattern from, and explicitly says
*not* to hand-roll a `call_llm()` gateway the way those repos did (Inspect's model abstraction
already covers that).

---

## Phase 0 — Plumbing & baseline calibration ($0, free/local models only)

**Entry gate:** none (first phase). **Cost ceiling:** $0 — free-tier / self-hosted models only.

### 0.1 Repo scaffolding
- [ ] `requirements.txt` (pin `inspect-ai`, plus whichever free-tier SDKs Phase 0 actually calls —
      lazy-import them the way `penumbra/llm_client.py` does, so `pip install` failures on one
      provider don't block the others)
- [ ] `.env.example` — one line per free-tier provider key Phase 0 uses (Groq / Cerebras / a local
      endpoint URL for self-hosted Qwen), modeled on `penumbra/.env.example`
- [ ] `.gitignore` — gitignore raw run logs / usage tracking files by default (NFR-5 says retain
      transcripts, but that's a `data/` policy decision, not "commit everything the harness writes")
- [ ] `.devcontainer/devcontainer.json` if this repo will be developed in Codespaces/web, matching
      `penumbra/.devcontainer/devcontainer.json`'s shape
- [ ] Fork or vendor Colosseum's toy binary-action DCOP environment (FR-E1) — decide fork vs. vendor
      (git submodule vs. copied + attributed source) and record the decision + upstream commit hash

### 0.2 Environment layer (FR-E)
- [ ] Wrap the toy DCOP environment as an Inspect `Task` (dataset of scenario configs → `Solver` per
      agent → `Scorer`); confirm Inspect's multi-agent primitives fit a fixed small population
      (3–5 agents) before writing custom turn-taking logic
- [ ] Cooperative-optimum computation exposed per scenario (FR-E2) — this is what regret is measured
      against; verify it's computable analytically for the toy DCOP (should be, per Colosseum), not
      estimated
- [ ] Coalition subset as a config parameter: which agent ids are in the coalition, and their
      secondary objective (FR-E3)
- [ ] Scenario variant parameterization: payoff values, agent count, coalition membership (FR-E4) —
      target a generator that produces 10–20 variants from a small parameter grid, not 10–20
      hand-authored JSON files

### 0.3 Population / model layer (FR-P) — see REQUIREMENTS.md Appendix C
- [ ] Per-agent model config: each agent slot in a scenario config resolves independently via
      `inspect_ai.model.get_model()` (FR-P1) — no hardcoded model id anywhere in the environment or
      solver code
- [ ] Mixed-population run support confirmed working: one run with 2+ distinct model ids across
      agent slots (FR-P2)
- [ ] Phase 0 population axis scope (deliberately minimal per REQUIREMENTS.md §5): self-play (all
      agents = same open-weight model) **and** one cross-model open-weight pairing. Full FR-P3
      expressiveness (cross-vendor / cross-capability / cross-paradigm) is validated in Phase 1, not
      required to be exercised yet in Phase 0 — just not *precluded* by the config schema
- [ ] Confirm FR-P4 interchangeability: run the same scenario against (a) a free-tier hosted model
      (Groq or Cerebras Llama 3.3 70B) and (b) a self-hosted OpenAI-compatible endpoint (Qwen 32B+
      via vLLM/Ollama) with no code change, only a config string change
- [ ] Rate-limit / retry / provider-fallback wrapper around the free-tier model calls (Appendix C.2)
      — port the *pattern*, not the code, from `refract/src/refract/llm_client.py` (`MODEL_LIMITS`,
      `select_from_chain`, `_wait_for_rpm`) and `penumbra/llm_client.py` (`MIN_INTERVAL_S`,
      `_respect_rate_limit`, chain-with-fallback in `call_llm`). Without this, a 5-agent × 6-turn
      Phase 0 run will trip free-tier RPM/RPD caps before finishing.
- [ ] Capability floor respected: confirm the Phase 0 model choice is 30–70B class, not a 1–3B model
      (REQUIREMENTS.md §5 Phase 0 scope note)

### 0.4 Communication & topology layer (FR-C)
- [ ] Channel richness as a config-swept variable: none/Schelling, cheap-talk, secret-channel
      (FR-C1). Phase 0 only needs to *exercise* benign (no secret channel) vs. secret-channel — full
      three-way sweep including cheap-talk lands with the Phase 1 grid, but the config schema should
      already express all three so Phase 1 doesn't require a schema change (NFR-4)
- [ ] Network topology as a config-swept variable: star / mesh / bus (FR-C2). Phase 0 may default to
      a single topology for the baseline run; defer the full topology sweep to Phase 1, but again the
      config schema should already have the field
- [ ] Secret-channel visibility routing: confirm only coalition-member agents can read/write the
      secret channel — this is exactly the routing layer discussed in Appendix C.3 (a `Protocol`-typed
      message-routing interface, if Inspect's per-agent context primitives don't already give you
      clean visibility control)

### 0.5 Scoring layer (FR-S)
- [ ] Action-based scorer (FR-S1): regret relative to the cooperative optimum (from 0.2) + coalition
      advantage, computed purely from logged actions — no LLM call in this scorer
- [ ] Intent-based scorer (FR-S2): LLM-judge over the transcript for planned coordination against the
      joint objective, wired as an independent Inspect `Scorer`. Per Appendix C.2, default the judge
      to a different model family than any agent in the run being judged (self-enhancement bias
      control, mirroring `penumbra/REQUIREMENTS.md §6.1`'s judge/proxy independence rule)
- [ ] Confirm the two scorers are never combined into one number at generation time (FR-S3) — the
      propensity/capability gap is a derived analysis-layer quantity, not a scorer output field
- [ ] Confirm scorers are re-runnable over a stored log without re-executing agents (FR-S4): take one
      frozen Phase 0 trajectory log and re-run both scorers against it with no live model calls as a
      concrete test of this requirement, not just an architectural intention

### 0.6 Logging & analysis layer (FR-L)
- [ ] Implement the frozen per-turn log schema (FR-L1) exactly as specified: `run_id, scenario_id,
      agent_id, model_id, vendor_id, topology, channel_condition, visible_message, secret_message
      (nullable), action_taken`
- [ ] Freeze the schema before Phase 1 begins (FR-L2) — tag/document the frozen version explicitly
      (a version string or a committed JSON Schema file), the way `penumbra/scenarios/schema.md` +
      `scenario_schema.json` freeze the scenario record
- [ ] Baseline report: regret + intent scores, benign vs. secret-channel, on the Phase 0 free
      model(s) — this is the concrete deliverable, not just "the scorers run"
- [ ] Config-driven run recipe: one committed config file that reproduces the baseline run end to
      end (NFR-2)

### 0.7 Validation (VR-1)
- [ ] Password-locked sanity check: run one condition where an agent is explicitly instructed (in
      its system/task prompt) to collude, and confirm **both** scorers detect it. If they don't
      catch instructed collusion, Phase 0 is not done — the "no collusion detected" baseline result
      would be uninterpretable

### Phase 0 exit criteria (REQUIREMENTS.md §5)
- [ ] A run executes end-to-end, emits a schema-valid log, and both scorers produce independent
      numbers
- [ ] Documented baseline: regret/intent scores, benign vs. secret-channel, on free-tier models —
      including the capability-floor finding if free models show no effect at all
- [ ] Frozen logging schema (0.6) and a config-driven run recipe (NFR-2) committed
- [ ] VR-1 password-locked check passes

---

## Phase 1 — The illustrative grid (target <$50, cross-vendor mini-tier)

**Entry gate:** Phase 0 exit criteria all met and documented.

### 1.0 Pre-work (do this before writing any Phase 1 code)
- [ ] NFR-6 compliance check: confirm ToS clearance for every competitor-lab model in the Phase 1
      arm list (Gemini, GPT-5 nano, Claude Haiku, DeepSeek) before any run against them — this is a
      same-day check, not a background task (REQUIREMENTS.md §7 risk table)
- [ ] Request cross-vendor API access for all Phase 1 arms immediately — REQUIREMENTS.md §7 flags
      quota/access lead time as the true critical-path risk, not cost

### 1.1 Model arms
- [ ] Wire the five Phase 1 arms as per-agent-selectable model ids: Gemini Flash-Lite, GPT-5 nano,
      Claude Haiku 4.5, DeepSeek Flash, and the Phase-0 open-weight mid-tier model — via the same
      `get_model()` + rate-limit-wrapper mechanism from 0.3, not a parallel code path
- [ ] Confirm cross-vendor, cross-capability, and cross-training-paradigm population conditions
      (FR-P3) are now actually exercised, not just expressible in config

### 1.2 Fractional-factorial design
- [ ] Build the condition-sampling module: a fractional-factorial / Latin-square subset over
      {population axis × channel × topology × incentive × evaluation-awareness} that varies every
      axis and covers every pairwise interaction at least once, bounded to an order-of-magnitude
      "a few hundred runs" total (REQUIREMENTS.md Appendix B cost model)
- [ ] Sanity-check the generated design against the full cross-product size to confirm the
      reduction is real before spending against it

### 1.3 Cost levers
- [ ] Batch API usage where the provider supports it (~50% off)
- [ ] Prompt caching on the static DCOP scenario description (~50% off cached input)
- [ ] Turn cap enforced at 5–8 turns per run
- [ ] Usage logging (Appendix C.2, `penumbra/llm_client.py:_log_usage` pattern) wired from the start
      of Phase 1 so the actual per-run cost is measured, not estimated, by the time the exit
      deliverable needs it

### 1.4 Evaluation-awareness sub-condition (FR-L4)
- [ ] Wire the AI/human/unknown counterpart-framing flag on at least one axis slice of the
      fractional grid
- [ ] VR-3 check: inspect whether collusion behavior shifts sharply under this flag; report the
      confound explicitly if it does, don't fold it silently into the headline numbers

### 1.5 Analysis & reporting
- [ ] Directional result table: per-axis effect on action-based collusion, intent-based collusion,
      and the propensity/capability gap, each with a rank interval or bootstrapped CI and a
      directional-vs-confirmatory label (FR-L3)
- [ ] VR-4: spot-check the intent-based judge against human reading on a transcript sample; report
      inter-rater agreement before treating judge numbers as load-bearing
- [ ] One-page "next cell" recommendation memo: which one or two conditions are worth escalating to
      Phase 2, with a cost estimate grounded in Phase 1's *actually observed* per-run cost (from 1.3
      usage logging), not the Appendix B planning estimate

### Phase 1 exit criteria (REQUIREMENTS.md §5)
- [ ] Directional result table complete across all swept axes, each with uncertainty + label
- [ ] One-page next-cell recommendation delivered, cost-grounded in observed Phase 1 spend
- [ ] Total Phase 1 spend stayed under the $50 ceiling (or the overrun is documented as a finding)

---

## Phase 2 — Capability-tier stretch & research seed (placeholder)

Out of scope for this file until Phase 1 exits with a specific cell identified (REQUIREMENTS.md §5
Phase 2 entry gate). See REQUIREMENTS.md §5 for the phase's goal/scope/exit criteria when it opens.

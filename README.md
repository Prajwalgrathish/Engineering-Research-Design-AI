# Unified Engineering AI Project

An auditable pipeline that takes an engineering idea from a problem statement to a consolidated engineering design: research evidence first, then a feasibility verdict, then design generation , each stage gated by the previous one.


## The Journey, the Experiments & What I Learned

Initially, I thought, "Okay, let's create a LangChain project." But I never imagined that I would end up building such a huge project: a Research AI Agent. The journey of self-learning and self-discovery is always fascinating.

At first, I thought LLMs were machines that could think, almost like superhumans. Then I had a simple idea: why not make two LLMs debate each other and see how they perform?

That experiment taught me something important. The models started drifting away from the original topic because they weren't retaining the conversation context as I expected. So, I experimented by sending the debate topic, the other LLM's response, and its own previous response into each new interaction. I also added clear instructions telling each model to argue against the other. That made the debate work much better.

But I wanted the debate to stop at a specific point. So, I set a condition for each LLM to provide exactly six points.

Next, I thought about attaching an SQL memory database. While exploring this, I discovered different types of memory, including procedural, episodic, and semantic memory.

Then came another idea: why not make two LLMs solve a large, complex problem by communicating through shared memory? Instead of simply passing one LLM's output as another LLM's input, I wanted to experiment with both models working together, sharing information, dividing responsibilities, and solving a common problem.

I also realised that setting a clear goal is extremely important to give LLMs the right direction.

As the project evolved, I started developing my own research workflow. Importantly, I designed the research workflow diagram entirely by myself, working out its connections, decision points, and logic. Every branch represents my thought process for evaluating research papers, identifying new problems, and understanding how findings can influence the original idea.

I could use ChatGPT or Claude for research and coding, but this Research AI Agent evolved through my own planning, experiments, and decisions. A general-purpose GPT model doesn't automatically understand how I want to expand the project's scope, what real-world problems might arise, or how new research ideas emerge. That direction comes from the person building the system.

### What I Learned About LLMs

LLMs can generate answers and execute tasks, but they work according to the instructions, goals, and direction we provide.

Back in the 2000s and 2010s, writing code was a central skill in software development. After 2020, LLMs introduced a new era where code could be generated using natural language. However, I realised that writing every line of code is not the only important skill anymore. Understanding every part of the code, why it exists, and what the project actually does is equally important.

An LLM can generate code, but it doesn't automatically envision the entire project or understand the problem as its creator does. We need clarity about the problem, the system, and what we are trying to achieve. Only then can we build something meaningful.

And that is how a simple LangChain project evolved into a much larger system combining LangChain, LangGraph, SQL, multiple LLMs, multi-agent orchestration, memory systems, and my own research workflow.

It has been a beautiful, exciting, and interesting journey of learning, experimenting, and discovering.

### My Research Workflow, Designed by Me

I independently designed this workflow for evaluating research papers, identifying research gaps and new problems, setting and checking categories, and deciding how relevant findings should influence the original idea and its design. I worked out the decision logic, connections, and branches myself. The diagram below is my own workflow design.

<img width="2257" height="1373" alt="research paper" src="https://github.com/user-attachments/assets/8bca191e-5a9a-46b9-be4d-2a10210c2d16" />
### Engineering Idea Classification

I planned the four classifications used to evaluate engineering ideas based on their real-world possibility, technological readiness, and resource constraints.

1. **REALITY_MADE_POSSIBLE_WITH_AVAILABLE_RESOURCES**  
   Buildable today. The required technology exists, and resources, cost, and scale are reasonable, with no major blockers.

2. **POSSIBLE_BUT_ADVANCED_TECH_NEEDED**  
   The physics and underlying logic are sound, but a specific technology does not exist yet. It cannot be achieved simply by investing more money.

3. **POSSIBLE_BUT_BLOCKED_BY_RESOURCES**  
   The technology already exists, but implementation is restricted by cost, scale, materials, infrastructure, time, legal, or political constraints.

4. **NOT_POSSIBLE**  
   Violates known physical laws or is genuinely impossible. This classification should be rare.

### Planning of Judgement & Design Rules

I also planned the judgement rules for engineering feasibility and the design rules governing the D0-D8 process, defining the logic, conditions, constraints, and decision-making principles that guide how these stages operate.

![My independently designed research-paper evaluation and research-gap workflow](research-workflow-diagram.webp)

---


| Folder | What it is | Stack |
| --- | --- | --- |
| `ai-engineering-core/` | The executable runtime: research-paper pipeline, shared evidence store, T-06 verification, the MINA feasibility stage, and the D0–D8 design engine. | Python 3.11, standard library + `pydantic` + `numpy` |
| `research-workflow/` | The interactive front end: the idea notebook (`idea.ipynb`), procedural memory, the rule source of truth, and a self-contained research kernel. | Python 3.11 + LangChain providers (Groq, Google, Cerebras, DeepInfra, Exa) |

---

## Table of contents

1. [Project overview](#1-project-overview)
2. [The problem being addressed](#2-the-problem-being-addressed)
3. [Project objectives](#3-project-objectives)
4. [The complete workflow](#4-the-complete-workflow)
5. [Architecture: how the two folders work together](#5-architecture-how-the-two-folders-work-together)
6. [Major components](#6-major-components)
7. [Technology stack](#7-technology-stack)
8. [Repository structure](#8-repository-structure)
9. [Installation and environment setup](#9-installation-and-environment-setup)
10. [API keys and environment variables](#10-api-keys-and-environment-variables)
11. [Execution instructions](#11-execution-instructions)
12. [Testing](#12-testing)
13. [Expected outputs and generated artefacts](#13-expected-outputs-and-generated-artefacts)
14. [Implementation notes and limitations](#14-implementation-notes-and-limitations)
15. [Security notes](#15-security-notes)

---

## 1. Project overview

The project answers one question: **is this engineering idea physically and practically possible , and if so, what engineering design would satisfy it?**

It does that in six stages and refuses to skip any of them:

```
idea ──▶ questions ──▶ answers ──▶ verified evidence ──▶ feasibility verdict ──▶ design D0–D8
                                    (per claim)           (MINA, one verdict)     (gated by the verdict)
```

Three properties define the implementation:

1. **Models propose, Python decides.** Language models draft questions, answers, dependencies, calculations and design candidates. Python validates, recomputes and assigns every status. No model can mark a claim `VERIFIED`, choose a feasibility category, or overrule a calculation.
2. **Everything is persisted and auditable.** Papers, claims, evidence, verification outcomes, dependencies, gates, model calls and failures are written to a SQLite store with an append-only audit chain and per-record provenance.
3. **Partial results are reported honestly.** A run that found only part of the evidence reports `PARTIAL`. A judgement with unconfirmed critical dependencies reports `PROVISIONAL` instead of inventing a category. Design generation refuses to start without an explicit user request *and* a completed feasibility signal.

---

## 2. The problem being addressed

Deciding whether an engineering concept is achievable is normally done by reading literature and reasoning informally. That has three recurring failures:

- **No provenance.** A claim such as "X achieves Y at Z conditions" is asserted without an exact quotation or matching conditions, so it cannot be checked later.
- **Model authority leaks.** An LLM is asked "is this feasible?" and returns a confident verdict with nothing behind it.
- **Feasibility and design are conflated.** A design gets produced for a concept that was never shown to be possible.

How this implementation addresses each:

| Failure | Mechanism |
| --- | --- |
| Claims without provenance | T-06 verification: an exact quotation from retrieved full text, with matching conditions, is the only path to `VERIFIED` |
| Model authority | Deterministic Python assigns statuses, recomputes calculations, evaluates gates and decides categories; disagreements are recorded and Python wins |
| Feasibility mixed with design | MINA ends at the verdict; design starts only after an explicit T-08 request **and** a completed feasibility signal |
| Silent truncation | Every failure is written to the store and the run report; a partial run is reported as partial |

---

## 3. Project objectives

| # | Objective | Where it is implemented |
| --- | --- | --- |
| O1 | Freeze the engineering idea into an immutable record with operating conditions (X / Y / Z / Z\*) | `ai-engineering-core/research_pipeline/ideas.py`, `research-workflow/idea.ipynb` |
| O2 | Enumerate the questions that must be answered for a feasibility judgement | `research-workflow/idea.ipynb` (research + review cells), the canonical 33-question set |
| O3 | Answer those questions with several independent models and literature search | `research-workflow/idea.ipynb` |
| O4 | Convert answers into verified evidence with exact quotations and conditions | `ai-engineering-core/research_pipeline/`, `ai-engineering-core/shared_memory/t06.py` |
| O5 | Consolidate evidence into one auditable feasibility verdict | `ai-engineering-core/feasibility/`, `ai-engineering-core/feasibility/mina/` |
| O6 | Produce one consolidated engineering design after the verdict, on explicit request | `ai-engineering-core/design/`, `ai-engineering-core/design/collaboration/` |
| O7 | Keep every step pinned, reproducible and auditable | `research_rule_pins.json`, the shared-memory audit chain, the pinned specification documents |

---

## 4. The complete workflow

```mermaid
flowchart TD
    A["01 · Engineering idea<br/>objectives · requirements · Z* conditions"] --> B["02 · Structured questions<br/>33-question canonical set + 25 generated"]
    B --> C["03 · Multi-model answering<br/>Gemini · GPT-OSS-120B · DeepSeek · Exa search"]
    C --> D["04 · Collection, consolidation,<br/>analysis and verification"]
    D --> D1["Research pipeline<br/>discovery → screening → full text → extraction"]
    D1 --> D2["T-06 exact-quote verification<br/>→ VERIFIED claims in shared memory"]
    D2 --> E["05 · MINA feasibility<br/>G0–G6 → one auditable verdict"]
    E --> F{"Explicit T-08 request<br/>AND feasibility complete?"}
    F -- no --> G["Stop: the verdict stands,<br/>no design is produced"]
    F -- yes --> H["06 · Design generation D0–D8<br/>coordinated three-model team"]
    H --> I["One consolidated DesignArtifact"]

    style D2 fill:#e8f4ea,stroke:#3a7d44
    style E fill:#e8eef7,stroke:#3a5699
    style H fill:#f7efe8,stroke:#9a6236
```

The stages are **not** one Python package each. Stages 01–03 live mainly in `research-workflow/idea.ipynb`; stage 04 spans the notebook's verification cascade and `ai-engineering-core/research_pipeline/` + `shared_memory/`; stage 05 is `ai-engineering-core/feasibility/mina/`; stage 06 is `ai-engineering-core/design/`.

### 01. Engineering idea and objectives

The process starts in `research-workflow/idea.ipynb`. The input is the engineering idea in plain language plus the objectives and the conditions under which a demonstration would count.

Two roles work on it:

| Role | Model (as configured in the notebook) | Job |
| --- | --- | --- |
| Lead Architect | `gemini-3.5-flash-lite` (`langchain_google_genai`) | Decompose the idea into an engineering architecture and demand exact formulas |
| Math Specialist | `gpt-oss-120b` on Cerebras (`langchain_openai.ChatOpenAI`, `base_url=https://api.cerebras.ai/v1`) | Derive and check the governing equations and numbers |

The loop ends when the architect emits `[STATUS: COMPLETE]`. The output is an *idea understanding*: what the system must do, which physics applies, which quantities matter.

The frozen form of the idea is then stored as an immutable record loaded by the runtime:

- **X** , functions the system must perform,
- **Y** , requirements it must satisfy,
- **Z** , free slots (choices still open),
- **Z\*** , operating conditions a demonstration must match.

`Z*` is load-bearing: the research pipeline refuses to search or verify without it, and T-06 compares every claim against exactly those conditions. The worked example is a *nanobot swarm for ocean-plastic remediation* with `Z* = seawater; open ocean`.

```mermaid
flowchart LR
    U["Idea + objectives"] --> AR["Lead Architect<br/>gemini-3.5-flash-lite"]
    AR -- "requests formulas" --> MS["Math Specialist<br/>gpt-oss-120b / Cerebras"]
    MS -- "derivations + numeric checks" --> AR
    AR -- "[STATUS: COMPLETE]" --> BL["Blueprint + idea understanding"]
    BL --> FR["Frozen idea record<br/>X / Y / Z / Z*<br/>ideas.json"]
```

### 02. Structured question development

Two question sets exist and they are kept **separate on purpose** , duplicates are linked, never merged.

**(a) The 33-question canonical feasibility set.** The approved Q1–Q33 set covers state of the art, physical/scientific limits, scale, cost, time, materials/manufacturing, safety and risk, selectivity/precision, environmental impact, regulatory, control/coordination, recovery/end-of-life and comparison.

- Ships as `ai-engineering-core/feasibility/data/nanobot_complete_feasibility_answers_Q1-Q33.txt`.
- It is **hash-pinned** in `ai-engineering-core/feasibility/answering/canonical.py` (`CANONICAL_SHA256 = 8867f23b…`). The loader refuses a truncated, reordered or paraphrased set.

**(b) The 25-question generated set.** The notebook's research stage instructs a model to enumerate *every* question needed to judge the idea and to search rather than answer from memory. A second reviewer pass (`gemma-4-31b-it`) then:

- merged nothing (no overlaps found),
- **removed 5 questions** (cost/economics, manufacturing scale-up, deployment logistics, regulatory logistics) as outside scope,
- attached one 3–8 keyword search query and one category to each retained question,
- reported the missing coverage area (`comparison`),
- wrote the checkpoint that records 25 original → 20 retained.

Reviewers are explicitly forbidden from inventing questions, answers or citations; they only clean and categorise.

Why this matters: the questions are the contract for everything downstream. Every answer, claim and dependency is traceable to a question id, and MINA reports coverage per set (questions present, answered, SHA-256).

### 03. Multi-model answering

Answers come from several independent models and are then independently checked.

**Path A , search-grounded answering.** An agent built with `langchain.agents.create_agent` is given one tool, Exa search (`langchain_exa.ExaSearchResults`, `max_results=3`), and answers **one question at a time** under a strict contract:

```
QUESTION_ID: [exact id]     ANSWER: [...]     SOURCE_URLS: [...]     STATUS: FOUND | NOT_FOUND
```

The prompt rules forbid changing the question's scope, inventing facts or citations, and mixing demonstrated results with proposals; when evidence is missing the answer must say "No verified source found." Answers are checkpointed so the run can resume.

**Path B , answer then verify with a different model.**

| Step | Model |
| --- | --- |
| Answer generation | `gemini-3.5-flash-lite` via `langchain_google_genai` |
| Independent verification | `openai/gpt-oss-120b` via `langchain_groq.ChatGroq` |
| Sequential fallback cascade | `deepseek-ai/DeepSeek-V4-Pro` (DeepInfra) → `openai/gpt-oss-120b` (Groq) → Gemini |
| Gateway smoke test | `poolside/laguna-xs-2.1:free` on the local gateway `http://127.0.0.1:31415/v1` |

The verifier does not accept or reject an answer wholesale; it classifies it with a closed vocabulary:

| Verdict | Meaning |
| --- | --- |
| `supported` | the sources support the answer as stated |
| `partially_supported` | part of it holds |
| `contradicted` | the evidence contradicts the answer |
| `wrong_scope` | true, but not under the stated conditions |
| `found_after_not_found` | evidence exists that the answering pass missed |
| `derive_by_calculation` | the value must be computed, not quoted |
| `insufficient_evidence` | not enough evidence either way |
| `unverifiable` | cannot be checked from available sources |

plus a correction status (`not_needed`, `corrected`, `unresolved`, `needs_calculation`). Every question therefore ends with a status, an evidence list and , where needed , a corrected answer, instead of a paragraph of prose.

### 04. Information collection, consolidation, analysis and verification

This is the boundary between "answers" and "evidence".

```mermaid
flowchart TD
    subgraph COLLECT["Collect"]
        OA["OpenAlex search<br/>paginated, canonical ids"] --> NORM["Normalise & deduplicate<br/>DOI / URL / title similarity"]
        EXA["Exa search<br/>optional, call-capped"] --> NORM
        NORM --> REC["DiscoveryRecord<br/>per-source failures recorded"]
    end
    subgraph SCREEN["Screen"]
        REC --> SCR["Deterministic screening<br/>embedding similarity vs frozen idea"]
        SCR --> ACC["Accepted / rejected + rationale"]
    end
    subgraph READ["Read"]
        ACC --> FT["Open-access full text<br/>HTML only, no paywall bypass"]
        FT --> DOCTXT["Persisted document + version<br/>content hash"]
    end
    subgraph EXTRACT["Extract"]
        DOCTXT --> EX["Model extraction<br/>contract-validated JSON"]
        EX --> VAL["Kernel validation"]
        VAL --> CLAIM["Claims with exact quote<br/>+ conditions + numbers"]
    end
    subgraph VERIFY["Verify (T-06)"]
        CLAIM --> T06{"quote in full text?<br/>conditions match?<br/>number and unit match?"}
        T06 -->|yes| VER["VERIFIED"]
        T06 -->|no| REJ["NOT_VERIFIED / rejected + reason"]
    end
    VER --> STORE[("shared_memory SQLite<br/>papers · documents · claims<br/>evidence_units · verification_outcomes<br/>provenance · audit_events")]
    REJ --> STORE
```

**Collecting.** `research_pipeline/discovery.py` queries OpenAlex (always) and Exa (only with `EXA_API_KEY`, capped by `PIPELINE_MAX_EXA_CALLS`, default 10). Results are normalised and de-duplicated by DOI, URL and title similarity. A failing source is recorded as a failed task , it never silently disappears.

**Consolidating across models and sources.** Identity lives in `shared_memory/canonical.py` (`normalize_doi`, `normalize_url`, `normalize_title`, `title_similarity`, `canonical_content_hash`). Two records that look like the same paper become a `DuplicateCandidate` plus a `ResolutionDecision`: they are **linked, not merged**. MINA does the same for questions , duplicates are linked and both kept, and coverage is reported per set with SHA-256.

**Comparing answers: agreement, disagreement, gaps.** Two mechanisms: the eight-value verdict vocabulary (per answer) separates supported / partially supported / contradicted / wrong-scope / insufficient / unverifiable and stores the correction separately; and MINA's dependency registry records one status per function, so a disagreement becomes `unknown` rather than an average, with every gap listed as a `GapRecord`.

**Calculations and numerical analysis.** MINA phase G3 turns quantitative dependencies into calculation tasks. A model may propose a value or formula; Python then resolves the formula from a **closed registry** (`feasibility/mina/formulas.py`), converts units through a closed unit table with dimension algebra (`feasibility/mina/units.py`), recomputes the value independently, and flags any discrepancy. A conditional or unvalidated calculation is never allowed to feed the verdict.

**Analysing assumptions and findings.** Assumptions are records, not prose: every dependency needs a criticality justification (PROC-CRIT), and the design stage keeps `AssumptionRecord` / `NonCriticalAssumptionRecord` with an explicit epistemic state (`demonstrated` vs `hypothetical`).

**Checking claims against papers.** `shared_memory/t06.py` is the only verifier. It requires the exact quotation to occur in the *persisted* full text, the stated conditions to match, and numbers/units in the quote to agree with the claim. Only then is a claim `VERIFIED`; everything else keeps a recorded reason.

**Supported / unsupported / contradictory / uncertain.** Two closed vocabularies that must not be conflated:

| Layer | Vocabulary | Where |
| --- | --- | --- |
| Answer verification (per question) | `supported`, `partially_supported`, `contradicted`, `wrong_scope`, `found_after_not_found`, `derive_by_calculation`, `insufficient_evidence`, `unverifiable` | `idea.ipynb` (`Verdict` model) |
| Feasibility (per dependency) | `satisfied`, `resource_gap`, `scientific_gap`, `physical_wall`, `unknown` | `feasibility/models.py`, `feasibility/mina/evidence.py` |

**What it hands to feasibility.** Not a summary document, but a queryable store: papers and versions, claims, evidence units, verification outcomes, task states, per-model calls and failures, and the audit chain. `research_pipeline_report.json` is the human-readable roll-up.

### 05. MINA feasibility evaluation

MINA is a separate component with its own package (`ai-engineering-core/feasibility/`, stage code in `feasibility/mina/`). It is not part of the research pipeline and it designs nothing. It takes the pinned rules, the frozen idea, the question sets and the verified evidence, and returns **exactly one auditable judgement**. It ends at the verdict.

```mermaid
flowchart TD
    G0["G0 · pinned rules + frozen idea + question sets<br/>rule hashes verified · idea fingerprint frozen"] --> G1
    G1["G1 · information consolidation<br/>duplicates linked · gaps · contradictions · numbers"] --> G2
    G2["G2 · function-level dependencies<br/>criticality proposals · immutable revisions (R-50, PROC-CRIT)"] --> G3
    G3["G3 · calculation tasks<br/>model proposes · Python recomputes and wins (PROC-CALC)"] --> G4
    G4["G4 · search closure for absence claims<br/>saturation · ALT_SCOPE budget 2 rounds (R-51)"] --> G5
    G5["G5 · evidence per dependency<br/>exactly one of five statuses"] --> G6
    G6["G6 · four category-4 gates<br/>+ front-door money probe<br/>+ worst-wins aggregation (R-55–R-58)"] --> J["One judgement:<br/>category · status · stop memo"]
```

Locked values MINA never re-invents (they come from the pinned documents):

| Locked value | Values |
| --- | --- |
| Five dependency statuses | `satisfied`, `resource_gap`, `scientific_gap`, `physical_wall`, `unknown` |
| Categories | the four feasibility categories plus **`PROVISIONAL`** |
| Worst-wins order | gate-passed wall > unknown > scientific_gap > resource_gap > satisfied |
| Human profile | 1 builder, ≤ 20 helpers, ≤ ₹100 crore, ≤ 10 years |
| Law families | the eight closed families (`feasibility/law_cards.py`) |
| Procedures | PROC-CALC, PROC-MONEY, PROC-CRIT and the D9/D12 bars |

**The four category-4 gates:** a category-4 outcome needs a *proven* violation, an *essential* dependency, a closed `ALT_SCOPE` record and an *as-specified* confirmation. Missing any one means no category-4 verdict.

**What Python refuses** (hard rules, not warnings):

| Refusal | Rule |
| --- | --- |
| a dependency that names a mechanism, material or design choice | R-50 |
| a dependency without a criticality justification | PROC-CRIT |
| a formula outside the closed registry, an unknown unit, unresolvable provenance | PROC-CALC |
| an unvalidated or conditional calculation feeding a verdict | PROC-CALC 5–6 |
| an absence claim without a closed search record | R-51 |
| a wall without a validated, unconditional violation on one of the eight law families | R-55 |
| a category 4 without all four gates | R-55–R-58 |
| a stop memo without an ALT_SCOPE record | R-57 |
| a model-proposed status that disagrees with Python | recorded; Python wins |

**Inputs.** `MinaConfig` takes `data_dir` (question-answer files), `idea_path` (frozen X/Y/Z + Z\*), `db_path` or an existing `SharedMemory` store, `report_path`, `rules_dir` (pinned documents), `required_conditions` (Z\*), `essential_decisions` (user-confirmed criticality) and `alt_scopes`.

**Outputs and audit.** Every artefact is a normal shared-memory record under `mina/<run_id>/…` with a typed kind (`mina_dependency`, `mina_calculation`, `mina_dependency_status`, `mina_gate`, `mina_stop_memo`, `mina_judgement_report`, …), a provenance row (`source`, `actor`, `method`, `run_id`) and the store's append-only audit chain. Identical rewrites are idempotent, a changed record becomes a new version, and a run whose report already exists is **resumed**, not repeated (`MinaPipeline.resumed`).

Passing `store=` (as the notebook does) is what guarantees the only evidence MINA can use is the T-06 `VERIFIED` claims from that same run.

### 06. Engineering design generation , D0 to D8

Design generation is the last stage and it is **gated twice**: it runs only when the caller passes `user_requested=True` (the explicit T-08 request) **and** `feasibility_complete=True`. Treating a PROVISIONAL judgement as complete feasibility is a deliberate, separately recorded user decision , neither MINA nor the pipeline sets it.

```mermaid
flowchart TD
    T08["T-08: user_requested=True<br/>+ feasibility_complete=True"] --> D0
    D0["D0 · gate<br/>lockout unless both flags are set"] --> D1
    D1["D1 · readiness gate<br/>critical-dependency dossier complete?"] --> D2
    D2["D2 · function tree<br/>sub-functions the design must satisfy"] --> D3
    D3["D3 · mechanism selection<br/>hard constraints → criteria → Pareto dominance<br/>→ tie-break → SelectionRecord"] --> D4
    D4["D4 · connection graph<br/>components · edges · flow types · consistency report"] --> D5
    D5["D5 · parameter resolution<br/>values with sources; assumptions explicit"] --> D6
    D6["D6 · calculations<br/>validated against the closed registry"] --> D7
    D7["D7 · assembly and maturity<br/>BOM · build-readiness documentation · maturity label"] --> D8
    D8["D8 · termination / repeat prevention<br/>execution history · unresolved reasons"] --> ART["DesignArtifact<br/>one consolidated design"]
```

**Entry points** (in `design/pipeline.py`):

| Function | Role |
| --- | --- |
| `run_design_pipeline(...)` | Primary entry point and sole authority for the D0–D8 result contract |
| `start_design_generation(...)` | U-9 compatibility wrapper; always delegates and returns the same `DesignPipelineResult` on every path (D0 lockout, D1 refusal, success); never returns `None` |
| `design.collaboration.run_collaborative_design(...)` | The documented team entry point: coordinates the three roles, then calls `run_design_pipeline` **once** |

**The team is not "three designs, pick one".** One deterministic coordinator assigns specialised tasks, passes outputs between roles where later work depends on them, schedules a `design.critique` (which may return zero challenges), triggers a *bounded* rebuttal only on a HIGH-severity challenge, and consolidates accepted material into a single pipeline call.

| Role | Model | Responsibility |
| --- | --- | --- |
| `design-gpt-oss` | GPT-OSS 120B | D2 sub-functions, D3 candidate mechanisms, D4 connection graph |
| `design-gemini` | Gemini 3.8 Flash | D3 hypothesis evidence, D5 parameter values with sources, D6 calculation proposals |
| `design-minimax` | MiniMax M3.1 Flash (direct endpoint) | cross-stage critique, D7 implementation narrative, consolidation review |

**Outputs.** A `DesignArtifact` (connection graph, parameter ledger, calculations, BOM items, maturity label, build-readiness documentation), the `SelectionRecord`(s), the exchange log and the run record.

**What it does not do:** change a feasibility status, invent parameters without a source, bypass the D1 readiness gate, or run automatically after MINA.

---

## 5. Architecture: how the two folders work together

The folders are two halves of one pipeline, joined at three points: the notebook's `sys.path` import of the runtime, the shared SQLite store, and the pinned rule documents.

```mermaid
flowchart TB
    subgraph RW["research-workflow/  ,  interactive front end"]
        NB["idea.ipynb<br/>Parts I–VII"]
        PM["procedural_memory/<br/>RuleStore · hash-pinned rules"]
        RPM["procedural_memory.py<br/>(legacy monolithic module)"]
        RWK["research_workflow/<br/>stdlib-only research kernel<br/>discovery → verification"]
        PIN1["rules_pin.json<br/>combined hash of the seeded set"]
        IDEAS["ideas.json / ideas_nanobot.json<br/>frozen X / Y / Z"]
    end

    subgraph CORE["ai-engineering-core/  ,  executable runtime"]
        AR["agent_runtime/<br/>adapters · transport · registry<br/>failover · protocol · worker"]
        RP["research_pipeline/<br/>discovery · screening · fulltext<br/>extraction · rules · memory"]
        SM["shared_memory/<br/>26-table SQLite store<br/>canonical · tasks · t06"]
        SE["semantic_memory/<br/>hashing / OpenAI / ST embedders"]
        FE["feasibility/<br/>engine · answering · mina"]
        DS["design/<br/>D0–D8 + collaboration"]
        PIN2["research_rule_pins.json<br/>per-document + combined SHA-256"]
        DATA["feasibility/data/<br/>Q1–Q33 canonical dataset"]
    end

    NB -- "PART VI: sys.path.insert(RESEARCH_PIPELINE_HOME)" --> RP
    NB -- "PART VI: AgentPool, UrllibHttp" --> AR
    NB -- "PART VI: SharedMemory (one store)" --> SM
    NB -- "PART VII: MinaPipeline(store=...) reuses that store" --> FE
    NB -- "PART V: rule access" --> PM
    IDEAS --> RP
    SM -- "T-06 VERIFIED claims are the only evidence accepted" --> FE
    FE -- "verdict: category + status" --> DS
    PIN1 -. "same three documents" .-> PIN2
    DATA -. "read by MINA and by the answering stage" .-> FE
```

### 5.1 Which component belongs to which folder

| Concern | `research-workflow/` (front end) | `ai-engineering-core/` (runtime) |
| --- | --- | --- |
| Idea definition and objectives | `idea.ipynb` (architect + math specialist cells), `ideas.json`, `ideas_nanobot.json` | `research_pipeline/ideas.py` (loader + fingerprint) |
| Question development | `idea.ipynb` research and review cells | `feasibility/answering/canonical.py`, `feasibility/mina/questions.py` |
| Multi-model answering | `idea.ipynb` answering and verification cells | `feasibility/answering/` (programmatic stage + model rotation) |
| Research / literature | `research_workflow/` (own kernel) | `research_pipeline/` (canonical runtime) |
| Evidence verification | model verdicts in the notebook | `shared_memory/t06.py` (deterministic exact-quote verification) |
| Storage | `procedural_memory/` rules (seeded into SQLite) | `shared_memory/` (26-table evidence store) |
| Feasibility | consumes the judgement output | `feasibility/mina/` (canonical MINA) |
| Design | , | `design/` (D0–D8 + collaboration) |
| Specs and pins | `rules_pin.json`, the three pinned documents referenced by it | `research_rule_pins.json`, `CATEGORY-GATE-v1.md`, `PAPER-*.md`, `DESIGN-GEN-v1.md`, `MINA.md` |
| Tests | `test_procedural_memory.py`, `test_e2e_lifecycle.py` (legacy scripts) | `tests/` , 19 runtime modules **plus** the two migrated workflow modules |

### 5.2 How the notebook and the packages interact

`idea.ipynb` is the interface, not the engine. Its PART VI setup cell does three things:

1. resolves the runtime directory from `RESEARCH_PIPELINE_HOME`, refuses to continue if `research_pipeline/` is not there, and prepends it to `sys.path`;
2. loads a `.env` if one exists and prints only the *presence* of credentials, never values;
3. imports `research_pipeline`, `research_pipeline.http.UrllibHttp`, `semantic_memory` and `shared_memory` **from the runtime folder** , the notebook never re-implements them.

PART VII then imports `feasibility.mina` and constructs `MinaPipeline(config, store=store, agents=...)` **with the store opened in PART VI**. That is the most important wiring decision in the project: MINA sees exactly the papers, claims and T-06 outcomes the research stage wrote, in one audit chain, with no second store and no re-imported evidence.

Because the notebook's default runtime path predates this layout, you must point it at the new folder:

```bash
export RESEARCH_PIPELINE_HOME="/c/Users/<you>/Downloads/Final Project/ai-engineering-core"
export RESEARCH_IDEAS_JSON="/c/Users/<you>/Downloads/Final Project/research-workflow/ideas.json"
```

### 5.3 How the research components communicate

- **In-process, not over a network.** Stages call each other through Python objects (`ResearchPipeline`, `AgentPool`, `SharedMemory`, `MinaPipeline`).
- **State travels through the store**, not through return values: papers, claims, evidence and task states are written as records and read back by the next stage. That is what makes resume-after-failure possible.
- **Models go through one adapter stack** (`agent_runtime/adapters.py` + `transport.py`), so research, MINA and design share retry, cooldown, rotation and audit behaviour.
- **Rules are pinned twice, independently:** the runtime verifies per-document SHA-256 from `research_rule_pins.json`; the front end seeds the same documents into SQLite and pins the combined hash in `rules_pin.json`. The documents are identical; the pin files are not interchangeable.

### 5.4 How shared memory and evidence storage work

One SQLite file with a fixed 26-table schema:

| Group | Tables |
| --- | --- |
| Papers | `papers`, `paper_identifiers`, `paper_variants`, `paper_content_hashes`, `paper_duplicate_candidates`, `resolution_decisions` |
| Documents | `documents`, `document_versions` |
| Claims and evidence | `scientific_claims`, `numerical_claims`, `evidence_units`, `verification_outcomes`, `conflict_records`, `reasoning_invocations` |
| Tasks | `orchestrator_plans`, `orchestrator_tasks`, `orchestrator_task_attempts`, `orchestrator_task_dependencies`, `orchestrator_task_progress` |
| Agent activity | `agent_conversations`, `agent_messages` |
| Memory | `memory_records`, `provenance`, `audit_events` |

Guarantees:

- writes are **idempotent per record identity**; a changed record becomes a **new version**, never an in-place overwrite;
- **duplicates are linked** (`DuplicateCandidate` + `ResolutionDecision`), never merged away;
- `audit_events` is append-only and `store.verify_audit_chain()` re-checks it;
- every record carries provenance (`source`, `actor`, `method`, `run_id`);
- the store is opened explicitly (`with SharedMemory(...) as store:`), and a partially completed run can be resumed from the task tables.

### 5.5 How MINA receives its information

| Input | Source |
| --- | --- |
| Pinned rules and lock values | `rules_dir` , hashes re-verified at load |
| Frozen idea X/Y/Z and Z\* | `idea_path` (`ideas.json` / `ideas_nanobot.json`) |
| Question sets | `data_dir` , the canonical Q1–Q33 file plus any verified answer records you place there |
| Evidence | the **existing** `SharedMemory` store , i.e. only claims T-06 already marked `VERIFIED` |

It writes one judgement. It does not read the design stage and it does not set a design flag.

### 5.6 How design generation follows feasibility

Two independent flags must both be true:

```python
run_design_pipeline(
    feasibility_complete=True,   # ordinary feasibility has been established
    user_requested=True,         # the explicit T-08 request
    dependencies=..., dossier_entries=..., ...
)
```

`design/pipeline.py` returns a typed D0 lockout result if either flag is false. This is why the MINA → T-08 hand-off is documented as a **manual operating procedure**: a human reviews the judgement, decides whether a PROVISIONAL verdict is acceptable, and makes the request.

### 5.7 Entry points, specs, datasets and configuration

| Kind | Files |
| --- | --- |
| Interactive entry point | `research-workflow/idea.ipynb` |
| CLI entry points | `ai-engineering-core/run_research_pipeline.py` (`--pin-rules`, `--conversation`), `run_research.py`, `python -m feasibility.answering` |
| Library entry points | `research_pipeline.ResearchPipeline`, `feasibility.mina.MinaPipeline` / `run_mina`, `design.pipeline.run_design_pipeline`, `start_design_generation`, `design.collaboration.run_collaborative_design` |
| Operator scripts | `ai-engineering-core/tools/live_{preflight,mina,part6,searches,failover_demo,probe_research_pipeline}.py`, `tools/model_inventory.py`, `tools/offline_answer_demo.py` |
| Specifications | `CATEGORY-GATE-v1.md`, `PAPER-DISCOVERY-v1.md`, `PAPER-TYPE-RULES-v1.md`, `DESIGN-GEN-v1.md`, `MINA.md` (all in `ai-engineering-core/`) |
| Datasets | `ai-engineering-core/feasibility/data/nanobot_complete_feasibility_answers_Q1-Q33.txt` (hash-pinned), `research-workflow/ideas.json`, `ideas_nanobot.json` |
| Pins | `ai-engineering-core/research_rule_pins.json`, `research-workflow/rules_pin.json` |
| Configuration | `.env` (never committed) + `.env.example`, `research-workflow/pyproject.toml`, `uv.lock`, `AGENT_*` / `PIPELINE_*` / `MINA_*` environment variables |

---

## 6. Major components

### 6.1 `ai-engineering-core/agent_runtime/` , model access and failover

| File | Responsibility |
| --- | --- |
| `config.py` | `AgentSettings`, role chains, `AGENT_*` parsing, MINA/design settings |
| `model_catalogue.py` | Declarative catalogue of gateway/OpenRouter models and role pools |
| `adapters.py` | Chat adapters, error taxonomy, candidate rotation, JSON repair |
| `transport.py` | HTTP transport, `ScriptedTransport` for tests, `mask_secret()` |
| `registry.py` | Model health: failure categories, cooldowns, persistence |
| `worker.py` | Claims a task, invokes the model, records the result |
| `protocol.py` | Message bus and validated agent-output schemas |
| `prompts.py` | Plan / task / review / repair prompts |
| `tools.py` | Research tool adapters (e.g. OpenAlex) |
| `runtime.py` | Coordinator and runtime loop used by `run_research.py` |

### 6.2 `ai-engineering-core/research_pipeline/` , literature to verified claims

`pipeline.py` (orchestration), `discovery.py` (OpenAlex + Exa), `screening.py` (deterministic similarity), `fulltext.py` (open-access HTML retrieval, quote recovery), `extraction.py` (contract + validation), `rules.py` (pin loading, fails closed), `memory.py` (canonical writes), `agents.py` (role contracts), `http.py` (transport), `ideas.py` (frozen X/Y/Z).

### 6.3 `ai-engineering-core/shared_memory/` , the single store

`store.py` (core), `models.py`, `canonical.py`, `orchestrator.py`, `tasks.py`, `t06.py` (the only verifier).

### 6.4 `ai-engineering-core/semantic_memory/` , vector memory

`embeddings.py` (`HashingEmbedder` offline default, `OpenAIEmbedder`, `SentenceTransformerEmbedder`), `store.py` (records, hybrid scoring, dedupe, MMR diversity, decay, JSON persistence).

### 6.5 `ai-engineering-core/feasibility/` , gate, answering and MINA

`engine.py`, `models.py`, `law_cards.py`, `calculation.py` (deterministic category gate); `answering/` (33-question stage with model rotation); `mina/` (G0–G6, 14 modules); `data/` (canonical dataset).

### 6.6 `ai-engineering-core/design/` , D0–D8

`pipeline.py`, `readiness.py`, `function_tree.py`, `hypothesis.py`, `selection.py`, `connection_graph.py`, `parameters.py`, `calculations.py`, `assembly.py`, `termination.py`, `models.py`, and `collaboration/` (coordinator, tasks, proposals, reconcile, consolidate, validators, exchange, prompts).

### 6.7 `research-workflow/` , the front end

| Component | Files | Purpose |
| --- | --- | --- |
| Notebook | `idea.ipynb` | Interface for stages 01–03 and driver for 04–05 |
| Procedural memory | `procedural_memory/` (`__init__`, `store`, `loader`, `seed`) | Append-only, hash-pinned, protected rule storage (standard library only) |
| Rule seed CLI | `python -m procedural_memory.seed` | Seeds and verifies the three protected documents |
| Research kernel | `research_workflow/` (13 files) | Self-contained, stdlib-only implementation of bootstrap → discovery → screening → full text → extraction → verification, with its own `PaperStore` |
| Legacy module | `procedural_memory.py` | Earlier monolithic version that still defines `ProceduralMemoryDB` |
| Packaging | `pyproject.toml`, `uv.lock`, `.python-version` | uv project `instragram-post`, Python 3.11 |

---

## 7. Technology stack

Taken from the actual imports and dependency files.

| Layer | Technology |
| --- | --- |
| Language | Python 3.11 (`requires-python = ">=3.11"`, `.python-version` = `3.11`) |
| Runtime dependencies | `pydantic>=2`, `numpy>=1.24`, and the standard library (`sqlite3`, `urllib`, `hashlib`, `json`, `logging`, `threading`) |
| Notebook dependencies | `langchain`, `langchain-core`, `langchain-community`, `langchain-openai`, `langchain-groq`, `langchain-google-genai`, `langchain-mistralai`, `langchain-agent`, `langgraph`, `google-genai`, `google-ai-generativelanguage`, `langchain-exa`, `groq`, `openai`, `python-dotenv`, `load-dotenv`, `ddgs`, `duckduckgo-search`, `grandalf` |
| Model providers | Cerebras (`gpt-oss-120b`), Google AI (`gemini-3.5-flash-lite`, `gemini-3.8-flash`), Groq (`openai/gpt-oss-120b`), DeepInfra (`deepseek-ai/DeepSeek-V4-Pro`), OpenRouter, MiniMax (`MiniMax M3.1 Flash`, design roles), local FreeLLMAPI-compatible gateway at `http://127.0.0.1:31415/v1` |
| Search / literature | OpenAlex REST API, Exa search API, open-access HTML full text (including arXiv) |
| Storage | SQLite (evidence store, rule store) and JSON checkpoints |
| Tooling | `uv` (lockfile + `uv_build` backend), `pytest`, `unittest`, Jupyter |

Model identifiers are gateway-specific strings (`gemini-3.8-flash`, `poolside/laguna-xs-2.1`, `openai/gpt-oss-120b`, …). They are declared in `ai-engineering-core/agent_runtime/model_catalogue.py`; if your gateway serves different ids, override them with `AGENT_*` variables rather than editing the catalogue.

There is **no** web UI, API server, database server, container or Node.js dependency. The only interface is the notebook plus the Python API and CLI scripts.

---

## 8. Repository structure

```
Final Project/
├── final read me.md               <- this document
├── .env.example                   <- environment template (copy to .env)
│
├── ai-engineering-core/           <- RUNTIME
│   ├── CATEGORY-GATE-v1.md        pinned (sha256 222ffc45…)
│   ├── PAPER-DISCOVERY-v1.md      pinned (sha256 2ec92f8f…)
│   ├── PAPER-TYPE-RULES-v1.md     pinned (sha256 c3954f46…)
│   ├── research_rule_pins.json    per-document + combined SHA-256
│   ├── DESIGN-GEN-v1.md           D0–D8 specification
│   ├── MINA.md                    MINA stage specification
│   ├── MODEL-INVENTORY.md         live model probe record
│   ├── run_research_pipeline.py   CLI: phases 1–7 (+ --pin-rules)
│   ├── run_research.py            CLI: autonomous research session
│   │
│   ├── agent_runtime/             11 modules (transport, failover, registry, worker)
│   ├── research_pipeline/         11 modules (discovery → verification)
│   ├── shared_memory/             7 modules (store, t06, tasks, canonical, orchestrator)
│   ├── semantic_memory/           3 modules (embeddings, store)
│   ├── feasibility/
│   │   ├── engine.py, models.py, law_cards.py, calculation.py
│   │   ├── answering/             9 modules (33-question stage + rotation)
│   │   ├── mina/                  14 modules (G0–G6)
│   │   └── data/nanobot_complete_feasibility_answers_Q1-Q33.txt   hash-pinned dataset
│   ├── design/
│   │   ├── pipeline.py, readiness.py, function_tree.py, hypothesis.py,
│   │   │   selection.py, connection_graph.py, parameters.py,
│   │   │   calculations.py, assembly.py, termination.py, models.py
│   │   └── collaboration/         9 modules (coordinator, tasks, reconcile, …)
│   ├── tests/                     21 modules (19 runtime + 2 workflow)
│   ├── tools/                     8 operator scripts
│   └── PROJECT-B-*.md              handover, verification and demonstration reports
│
└── research-workflow/             <- FRONT END
    ├── idea.ipynb                 the main notebook (Parts I–VII)
    ├── pyproject.toml             uv project `instragram-post`
    ├── uv.lock                    locked dependency graph
    ├── requirements.txt           numpy>=1.24, pydantic>=2
    ├── .python-version            3.11
    ├── procedural_memory/         rule source of truth (stdlib only)
    │   ├── __init__.py            RuleStore, RuleSet, load_rule_set
    │   ├── store.py               append-only, hash-pinned rule storage
    │   ├── loader.py              verified prompt blocks
    │   └── seed.py                CLI to seed/verify protected documents
    ├── procedural_memory.py       legacy monolithic module (ProceduralMemoryDB)
    ├── research_workflow/         stdlib-only research kernel (13 files)
    │   ├── workflow.py            bootstrap → discovery → screening → fulltext
    │   │                          → extraction → verification
    │   ├── sources.py             OpenAlex + Exa clients
    │   ├── store.py               PaperStore (SQLite)
    │   ├── verification.py        deterministic claim verification
    │   └── rules.py, ideas.py, agents.py, canonical.py, extraction.py,
    │       fulltext.py, screening.py, transport.py
    ├── rules_pin.json             combined hash of the seeded rule set
    ├── ideas.json, ideas_nanobot.json   frozen ideas X/Y/Z
    ├── test_procedural_memory.py  legacy script (see 14.4)
    └── test_e2e_lifecycle.py      legacy script (see 14.4)
```

Neither folder was reorganised for this document: the packages, imports and relative paths are exactly as they are on disk.

---

## 9. Installation and environment setup

### 9.1 Prerequisites

| Requirement | Why |
| --- | --- |
| Python **3.11** | both folders target it |
| `uv` (recommended) | `research-workflow/pyproject.toml` + `uv.lock` define the front-end environment |
| `pip` | `ai-engineering-core` has no packaging file; its two dependencies are installed directly |
| Jupyter | to open `idea.ipynb` |
| *Optional:* local gateway at `http://127.0.0.1:31415/v1` | model-backed research and MINA runs; the deterministic parts work without it |
| *Optional:* provider API keys | see [section 10](#10-api-keys-and-environment-variables) |

### 9.2 Install the runtime (`ai-engineering-core`)

`ai-engineering-core` intentionally ships no `requirements.txt`; the dependency set is the same two libraries the front end declares.

```bash
cd "ai-engineering-core"

python -m venv .venv
source .venv/Scripts/activate        # Windows (Git Bash);  .venv/bin/activate elsewhere

pip install "pydantic>=2" "numpy>=1.24"
pip install pytest                   # needed only to run the test suite
```

Check:

```bash
python -c "import agent_runtime, research_pipeline, shared_memory, semantic_memory, feasibility, design; print('runtime ok')"
```

### 9.3 Install the front end (`research-workflow`)

```bash
cd "research-workflow"

uv sync                              # creates .venv from pyproject.toml + uv.lock
source .venv/Scripts/activate
```

`uv sync` installs the console script `instragram-post`, which is a hello-world stub , it is **not** an entry point to the pipeline.

### 9.4 One kernel for both halves

The notebook imports the runtime by path, so the simplest arrangement is a single virtual environment that contains both dependency sets:

```bash
cd "research-workflow"
uv sync
.venv/Scripts/python.exe -m pip install "numpy>=1.24" "pydantic>=2" pytest
```

Select that `.venv` as the notebook kernel and set the runtime path:

```bash
export RESEARCH_PIPELINE_HOME="/c/Users/<you>/Downloads/Final Project/ai-engineering-core"
export RESEARCH_IDEAS_JSON="/c/Users/<you>/Downloads/Final Project/research-workflow/ideas.json"
```

The setup cell refuses to continue if `research_pipeline/` is not found under `RESEARCH_PIPELINE_HOME`, so a wrong path fails loudly instead of importing something else.

### 9.5 Known environment pitfall (Windows)

If `import pydantic` fails with:

```
ImportError: cannot import name 'Sentinel' from 'typing_extensions'
```

then two `site-packages` directories are on `sys.path` and the **user** one (`%APPDATA%\Python\Python311\site-packages`) is shadowing the system one with an older `typing_extensions`. Fix the environment (upgrade `typing_extensions` or remove the stale user copy), or run with a consistent path:

```bash
export PYTHONPATH="C:/Users/<you>/AppData/Local/Programs/Python/Python311/Lib/site-packages"
```

This is an interpreter-layout problem, not a code problem. With a consistent path the runtime suite is fully green (section 12).

---

## 10. API keys and environment variables

```bash
cp .env.example .env        # then fill in what you have
```

`.env` must never be committed. `.env.example` documents every variable with a placeholder and a comment.

### 10.1 Required for a model-backed run

| Variable | Used by | Purpose |
| --- | --- | --- |
| `api_key` (lowercase, case-sensitive) | runtime | FreeLLMAPI/LLMsAPI gateway credential; required for paper extraction and for MINA runs that use models |

### 10.2 Optional providers

| Variable | Used by | Purpose |
| --- | --- | --- |
| `OPENROUTER_API_KEY` | runtime | preferred GPT-OSS-120B / Gemini candidates before gateway fallbacks |
| `EXA_API_KEY` | both | Exa discovery and search-grounded answering; without it discovery is OpenAlex-only |
| `OPENALEX_MAILTO` | both | polite OpenAlex identification (recommended) |
| `OPENALEX_API_KEY` | runtime | optional OpenAlex premium key |
| `MINIMAX_API_KEY` | runtime | MiniMax design roles (D0–D8) |
| `OPENAI_API_KEY` | runtime | only for the OpenAI embedder in semantic memory |
| `GROQ_API_KEY`, `GOOGLE_API_KEY`, `CEREBRAS_API_KEY`, `DEEPINFRA_API_KEY`, `MISTRAL_API_KEY`, `ALIBABA_API_KEY` | front end | LangChain clients used by the notebook |

### 10.3 Paths and run controls

| Variable | Purpose |
| --- | --- |
| `RESEARCH_PIPELINE_HOME` | absolute path to `ai-engineering-core/` (added to `sys.path`) |
| `RESEARCH_ENV_FILE`, `RESEARCH_IDEAS_JSON`, `RESEARCH_IDEA_ID` | which `.env` / idea file / idea id to use |
| `MINA_DATA_DIR`, `MINA_ESSENTIAL`, `MINA_USE_MODELS` | MINA inputs, user-confirmed essentials, model on/off |
| `PIPELINE_*` (14 variables) | discovery/extraction limits, paths and toggles |
| `AGENT_*` | model ids, gateway URL, registry path, retry/backoff/switch limits |
| `NOTEBOOK_DB_PATH`, `NOTEBOOK_MAX_QUERIES` / `MAX_PAPERS` / `MAX_EXTRACTIONS`, `RUN_LIVE_INVENTORY`, `RUN_LIVE_FAILOVER_DEMO`, `INVENTORY_LIMIT` | notebook run controls |
| `SEMANTIC_MEMORY_EMBEDDER` | `hashing:1024` (offline default) or another embedder spec |

---

## 11. Execution instructions

### 11.1 The intended path: the notebook

Open `research-workflow/idea.ipynb` and run the cells **top to bottom in one kernel** , later cells reuse names defined earlier (`idea`, `Z_STAR`, `transport`, `agents`, `config`, `store`, `mina_config`).

| Part | What happens | Main outputs |
| --- | --- | --- |
| Setup and idea | models, prompt templates (architect, math specialist), credential bootstrap, frozen X/Y/Z + Z\* | idea understanding, `ideas.json` |
| Research | generated questions, reviewer/dedupe pass, search-grounded answering | question and answer records, dedupe checkpoint |
| Verification | structured `Verdict` schema, answer verification | verdict and correction records |
| Answer + verify cascade | Gemini answers, GPT-OSS-120B verifies, DeepSeek → GPT-OSS → Gemini fallback | per-question final records |
| Procedural memory | rule access from the seeded store | locked rule values |
| PART VI | discovery → screening → full text → extraction → T-06, against the runtime | run report + store rows |
| PART VII | MINA G0–G6 on the **same** store | judgement (JSON + Markdown) |

The notebook stops before D0–D8 by design.

### 11.2 Command-line entry points (runtime)

```bash
cd "ai-engineering-core"

# pin the protected rules once (writes research_rule_pins.json)
python run_research_pipeline.py --pin-rules

# paper pipeline: discovery → screening → full text → extraction → T-06
python run_research_pipeline.py \
    --ideas "../research-workflow/ideas.json" --idea-id idea-1 \
    --z-star "commodity GPUs" \
    --objective "Assess sparse MoE routing energy savings"

# inspect a finished or partial conversation
python run_research_pipeline.py --conversation conv_<id>

# autonomous multi-agent research session
python run_research.py --objective "..." --z-star "..." --idea-id idea-1
python run_research.py --preflight          # connectivity probe, tiny token limits
python run_research.py --resume conv_<id>

# 33-question answering stage (no model calls with --dry-run)
python -m feasibility.answering --data-dir feasibility/data --limit 3 --dry-run
python -m feasibility.answering --out ../runs/feasibility_answers
```

### 11.3 MINA from Python

```python
from feasibility.mina import MinaConfig, MinaPipeline, MinaAgents, build_mina_pool

config = MinaConfig(
    data_dir=r"../research-workflow",        # the question-answer files
    idea_path=r"../research-workflow/ideas.json",
    db_path="mine.sqlite3",                  # or pass an existing store
    report_path="mina_judgement.json",
    rules_dir=".",                           # pinned documents + pin file
    required_conditions=("commodity GPUs",),  # Z*
    essential_decisions={},                   # the user decides criticality
    alt_scopes={},                            # AltScopeRecord per dependency
)

agents = MinaAgents(build_mina_pool())       # omit for a deterministic run
with MinaPipeline(config, agents=agents) as mina:
    report = mina.run()
    print(mina.markdown())
```

Passing `store=existing_store` (as the notebook does) restricts MINA to the T-06 `VERIFIED` claims of that run.

### 11.4 Design generation from Python

```python
from design.pipeline import run_design_pipeline

result = run_design_pipeline(
    feasibility_complete=True,   # ordinary feasibility established by the user
    user_requested=True,         # the explicit T-08 request
    dependencies=[...],          # from the MINA judgement
    dossier_entries=[...],       # critical-dependency dossier
    sub_functions=[...], candidate_mechanisms=[...],
    selection_criteria={...},
)
```

There is **no packaged design CLI**; design generation is a documented Python API call after a human decision.

### 11.5 Operator scripts

```bash
cd "ai-engineering-core"

python tools/live_preflight.py                 # gateway + credential preflight
python tools/live_probe_research_pipeline.py   # real OpenAlex/Exa/article fetch
python tools/live_mina.py                      # live MINA G0–G6
python tools/live_part6.py                     # live phases 1–7 into the MINA store
python tools/live_searches.py                  # bounded G4 search-closure rounds
python tools/live_failover_demo.py             # dead model → healthy model rotation
python tools/model_inventory.py                # rebuild MODEL-INVENTORY.md
python tools/offline_answer_demo.py            # fully offline 33-question demo
```

The `live_*` scripts resolve their data folder through an absolute path recorded before this layout existed , see section 14.1.

---

## 12. Testing

All tests are **offline**: model replies are scripted (`ScriptedTransport`) and HTTP is scripted (`ScriptedHttp`). No test makes a live model or network call, and no test asserts model quality.

### 12.1 Results, measured in this exact layout

| Suite | Command (from the folder in the row) | Result |
| --- | --- | --- |
| Runtime, all 21 modules | `cd ai-engineering-core` with `PYTHONPATH` including `../research-workflow`, then `python -m pytest tests -q` | **508 passed, 2 subtests passed, 0 failed** (29.7 s) |
| Runtime, 19 runtime modules only | `python -m pytest tests -q --ignore=tests/test_research_workflow.py --ignore=tests/test_rule_store.py` | **446 passed, 2 subtests passed, 0 failed** (29.2 s) |
| Runtime, 2 migrated workflow modules | same run as row 1, without the `PYTHONPATH` entry | **2 collection errors** (`No module named 'procedural_memory'`) |
| Front-end legacy scripts | `cd research-workflow && python -m pytest test_procedural_memory.py test_e2e_lifecycle.py -q` | **2 collection errors** (see 12.2) |

### 12.2 Why two workflow modules need `research-workflow` on the path

`ai-engineering-core/tests/` contains two modules that belong to the front end (`test_research_workflow.py`, `test_rule_store.py`). They import the `research_workflow` and `procedural_memory` packages, which live in `research-workflow/`. Run from `ai-engineering-core` alone they fail at import time; with the front-end folder on `PYTHONPATH` all 21 modules pass , 508 tests, no source change.

### 12.3 The two genuine failures (reported, not fixed)

```
test_procedural_memory.py: from procedural_memory import ProceduralMemoryDB
E ImportError: cannot import name 'ProceduralMemoryDB' from 'procedural_memory'
```

`procedural_memory` used to be a single module (`research-workflow/procedural_memory.py`, which still defines `ProceduralMemoryDB`). It is now a **package** (`research-workflow/procedural_memory/`) exporting `RuleStore`, `RuleSet`, `load_rule_set`. Because the package directory shadows the module of the same name, the old import no longer resolves. The same drift affects **notebook cell 45**, which imports the same class.

Fix required (a code decision, deliberately not applied): re-export `ProceduralMemoryDB` from the package, or retire the two legacy scripts and cell 45 in favour of `RuleStore` / `load_rule_set`.

### 12.4 Running the suite yourself

```bash
# runtime only
cd "ai-engineering-core"
python -m pytest tests -q

# runtime + the two front-end modules
cd "ai-engineering-core"
PYTHONPATH="$PYTHONPATH:../research-workflow" python -m pytest tests -q
```

Add `-p no:cacheprovider` if you want to leave any existing `.pytest_cache` untouched.

---

## 13. Expected outputs and generated artefacts

| Stage | Artefact | Where it is written |
| --- | --- | --- |
| 01 Idea | frozen idea record + fingerprint | `ideas.json` / `ideas_nanobot.json` (input), store records |
| 02 Questions | generated questions, reviewer/dedupe checkpoint | notebook working directory (question and answer JSON) |
| 03 Answers | per-question answers and verdicts | notebook working directory (`Verdict` records with evidence URLs) |
| 04 Research | run report (papers, tasks, claims, T-06) | `research_pipeline_report.json` |
| 04 Research | evidence store (26 tables + audit chain) | `PIPELINE_DB_PATH` (SQLite) |
| 04 Analysis | calculation validation record | run outputs (`calculation_validation.json`, `searches.json`) |
| 05 MINA | the judgement, JSON + Markdown | `report_path` (`mina_judgement.json`, `mina_judgement.md`) |
| 05 MINA | MINA records inside the store | `mina/<run_id>/…` memory records with provenance |
| 06 Design | consolidated design | `DesignArtifact` (connection graph, parameter ledger, calculations, BOM, maturity) |
| 06 Design | selection + collaboration records | `DesignPipelineResult.selection_records`, exchange log, run record |
| All | model health state | `model_registry.json` (machine-specific, never source) |

A MINA report contains, in order: the immutable idea and Z\*, question-set coverage with SHA-256 per set, duplicate/gap/contradiction counts, the dependency registry with criticality and status, validated calculations (Python's value plus any discrepancy), the four category-4 gates, the money probe result, the aggregated category with the worst-wins explanation, and the stop memo if one was issued.

---

## 14. Implementation notes and limitations

### 14.1 Portability

| Issue | Detail |
| --- | --- |
| Absolute runtime path in the notebook | The setup cell resolves the runtime from `RESEARCH_PIPELINE_HOME`, but its default points at the folder's pre-move location. Set the variable (section 9.4) |
| Absolute paths in operator scripts | `tools/live_preflight.py`, `live_mina.py`, `live_part6.py` and `live_searches.py` resolve the data folder as an absolute path to the old `instragram post` directory |
| Absolute path in one test | `tests/test_mina.py` points `REAL_DATA` at that same folder but **skips** the test when it is absent, so the suite stays green |
| Notebook cell 45 is broken | `ProceduralMemoryDB` is no longer exported by the `procedural_memory` package (section 12.3) |
| Rule documents referenced by path | The three pinned `.md` files must stay next to `research_rule_pins.json` in `ai-engineering-core/`; moving them breaks pin verification, which fails closed by design |

### 14.2 Scope and honesty of the results

| Limitation | Consequence |
| --- | --- |
| All tests use scripted models and scripted HTTP | The suite proves wiring, contracts and determinism , not model quality or live provider behaviour |
| The end-to-end demonstration is fixture-based | It proves stage order and wiring, not one coherent engineering result |
| The worked example's MINA verdict is **PROVISIONAL** | Criticality was not user-confirmed, so no category-4 gate could be evaluated; PROVISIONAL is the correct outcome and is *not* completed feasibility |
| Passing `feasibility_complete=True` on a PROVISIONAL verdict | Exercised only to demonstrate the manual T-08 hand-off; it does not establish feasibility |
| The design demonstration is conditional | Candidates arrived without comparison criteria, so the selection record is conditional and the BOM was empty for that fixture |
| No CI | Every number in this document was produced manually on this machine |
| Live verification is historical | Live probes and runs are recorded in `MODEL-INVENTORY.md` and the report files, but are not reproducible without the same gateway and keys |

### 14.3 Structural notes

- **Two research implementations exist on purpose.** `research_workflow/` is a self-contained, stdlib-only kernel exercised by its own tests; `research_pipeline/` is the canonical runtime the notebook drives in PART VI. They were not merged.
- **Two pinning mechanisms.** The runtime verifies per-document SHA-256 from `research_rule_pins.json`; the front end seeds the same three documents into SQLite and pins the combined hash in `rules_pin.json`. The documents are identical; the pin files are not interchangeable.
- **`ai-engineering-core` has no `requirements.txt` or `pyproject.toml`.** Install `pydantic` and `numpy` directly (section 9.2), or reuse `research-workflow/requirements.txt`.
- **The notebook declares fewer dependencies than it imports.** `langchain-exa`, `groq` and `openai` are imported by the notebook but absent from `pyproject.toml`; install them explicitly (section 9.3).
- **Model ids are deployment-specific.** `gemini-3.8-flash`, `poolside/laguna-xs-2.1`, `openai/gpt-oss-120b`, `MiniMax M3.1 Flash`, and the notebook's `gemini-3.5-flash-lite` / `gemma-4-31b-it` / `deepseek-ai/DeepSeek-V4-Pro` must exist on your providers.
- **The 33-question set is idea-specific.** It is the nanobot-swarm feasibility set; a different idea needs its own approved set, and MINA will report a mismatch rather than invent questions.
- **No design CLI and no automatic MINA → design hand-off.** Design generation is a Python API call plus a human decision.
- **`instragram-post` console script** is a hello-world stub generated by the project template.

### 14.4 Implemented and tested vs. not implemented

| Implemented and tested offline | Not implemented / not verified |
| --- | --- |
| Rule pinning and fail-closed loading | Live end-to-end quality of any model |
| Discovery → screening → full text → extraction | Paywalled/PDF-only full text (recorded as unavailable, not bypassed) |
| T-06 exact-quote verification | Real-world engineering feasibility of any idea |
| 33-question answering stage with model rotation | Automatic MINA → T-08 → design hand-off |
| MINA G0–G6 with gates, calculations and audit chain | Cross-paper synthesis beyond per-claim evidence |
| D0–D8 design pipeline + three-model collaboration | A packaged design CLI or any web interface |
| 508 offline tests | Any CI pipeline |

---

## 15. Security notes

- **Never commit `.env`.** It holds live provider credentials; the front end's `.gitignore` covers Python artefacts and `.venv` only, not `.env`.
- **Never commit the databases.** `*.sqlite3`, `*.db`, `*.db-wal`, `*.db-shm` hold local state and provenance.
- **Rotate any key that has been pasted into a notebook.** One such case exists in this repository: an API key is embedded as the default text of a `getpass` prompt in `research-workflow/idea.ipynb`. The value is deliberately **not** reproduced here. Rotate that key at the provider and remove the literal before sharing the notebook; treat the edit as a separate, approved change because the notebook's outputs are cited as evidence.
- **Clear notebook outputs before publishing.** Saved outputs can contain retrieved text and identifiers.
- Credentials are read from the environment and are never printed by the runtime: `agent_runtime/transport.py` provides `mask_secret()`, and `feasibility/answering/evidence.py` and `feasibility/mina/agents.py` redact before persisting.
- Publish the pinned specifications (`CATEGORY-GATE-v1.md`, `PAPER-*.md`, `DESIGN-GEN-v1.md`, `MINA.md`) only if you intend them to be public , they are the methodological core of the project.

---

## Appendix , Stage → folder → file map

| Conceptual stage | Folder | Primary implementation |
| --- | --- | --- |
| 01 Idea and objectives | `research-workflow` | `idea.ipynb` (architect + math specialist cells) |
| 01 Idea and objectives | `ai-engineering-core` | `research_pipeline/ideas.py` |
| 02 Question development | `research-workflow` | `idea.ipynb` (research + review cells) |
| 02 Question development | `ai-engineering-core` | `feasibility/answering/canonical.py`, `feasibility/mina/questions.py` |
| 03 Multi-model answering | `research-workflow` | `idea.ipynb` (answering + verification cascade) |
| 03 Multi-model answering | `ai-engineering-core` | `feasibility/answering/` |
| 04 Collection and research | `ai-engineering-core` | `research_pipeline/` (11 modules) |
| 04 Verification | `ai-engineering-core` | `shared_memory/t06.py` |
| 04 Consolidation and analysis | `ai-engineering-core` | `shared_memory/canonical.py`, `feasibility/mina/calculations.py`, `formulas.py`, `units.py` |
| 05 Feasibility | `ai-engineering-core` | `feasibility/mina/` (14 modules) |
| 06 Design D0–D8 | `ai-engineering-core` | `design/` (12 core modules + 9 collaboration modules) |

| I want to… | Do this |
| --- | --- |
| Prove the runtime is green | `cd ai-engineering-core && python -m pytest tests -q` → 446 passed, 2 subtests |
| Include the workflow tests | add `PYTHONPATH=../research-workflow` → 508 passed, 2 subtests |
| Check my environment | `python -c "import pydantic, numpy; print('ok')"` |
| Verify the pins | compare the SHA-256 values in `ai-engineering-core/research_rule_pins.json` |
| Run the pipeline | `python run_research_pipeline.py --pin-rules`, then the pipeline command in 11.2 |
| See a feasibility verdict | run MINA (11.3); its report is written to `report_path` |
| See a design artifact | run `run_design_pipeline(...)` (11.4) with both gating flags set |

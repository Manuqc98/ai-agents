# AI Agents — LLM-Agnostic Multi-Agent System

**English** | [Español](README.es.md)

[![CI](https://github.com/Manuqc98/ai-agents/actions/workflows/ci.yml/badge.svg)](https://github.com/Manuqc98/ai-agents/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A modular team of agents, *skills* and *specs* (guided, phase-by-phase scripts) that takes software **from the problem statement to verified code**, **without being tied to any specific model or tool**.

> The agent prompts, skills, specs and docs are written in Spanish. This README is the English overview; the [Spanish version](README.es.md) is the original.

---

## 1. Guiding principle: LLM-agnostic and harness-agnostic

The repository follows two portability rules:

1. **Model independence (LLM-agnostic):** no agent or *skill* is tied to Claude, Gemini, GPT or Llama. Agents declare **the capability level they need** (`sencilla` = simple, `media` = medium, `complicada` = complex), and [`docs/LLM.md`](docs/LLM.md) maps that level to the `<provider>/<model>` you choose to use at any given time.
2. **Tool independence (harness-agnostic):** it works the same in Antigravity, Claude Code, OpenCode, Cursor, Codex or through direct API calls.
   - **[`AGENTS.md`](AGENTS.md) is the single source of truth** (open standard [agents.md](https://agents.md/)).
   - `CLAUDE.md` is a symlink to `AGENTS.md`, so there is no duplicated file to drift out of sync.
   - Each agent's permissions and limits are declared both in the YAML frontmatter (for clients that enforce it) and as **explicit instructions in the Markdown body** (so any LLM follows them just by reading).

---

## 2. Repository layout

```text
.
├── AGENTS.md                  # Single entry point: golden rules, circuits and handoff contract
├── CLAUDE.md -> AGENTS.md     # Symlink for automatic Claude Code compatibility
├── README.md                  # English overview (this file)
├── README.es.md               # Spanish overview, portability principles and roadmap
├── LICENSE                    # MIT
├── .github/workflows/
│   └── ci.yml                 # Automated checks (check-repo.py + unit tests)
├── .agents/
│   └── schema.sql             # 4-table SQLite schema (tasks, notes, decisions, model usage)
├── agents/                    # Core team of 4 roles (Iteration 2) + security reviewer
│   ├── orchestrator.md        # Coordinator: classifies, delegates, stops loops, consolidates verdicts and reports
│   ├── architect.md           # Architect: measurable requirements, options, reframing and ADRs
│   ├── implementer.md         # Implementer: clean code, minimal change and rollback plan
│   ├── qa.md                  # Independent verifier: tests, evidence and verdict
│   └── security-reviewer.md   # Security reviewer: reviews the diff in parallel with qa, on a different provider
├── skills/                    # Modular knowledge loaded on demand
│   ├── agent-routing/         # Request classification, circuits and handoff contract
│   ├── design-patterns/       # Design pattern selection and triage (Refactoring Guru)
│   ├── engram-memory/         # Persistent episodic and semantic memory (Engram via MCP/CLI)
│   └── ponytail/              # Pragmatic simplicity and anti-over-engineering (simplicity ladder)
├── specs/                     # Interactive phase-by-phase scripts (Iteration 4)
│   ├── codebase-onboarding/   # Builds the brain (docs/brain/ + Engram) of an unfamiliar repository
│   └── solution-design-spec/  # 4-phase SDD script for the full circuit
├── docs/
│   ├── LLM.md                 # Multi-provider model policy by complexity level
│   ├── glosario.md            # Shared canonical vocabulary (glossary)
│   ├── mcp/                   # MCP configuration templates (Engram)
│   ├── patrones/              # Canonical pattern catalog (22 indexed GoF patterns)
│   └── plantillas/            # Neutral templates for new agents and skills
├── tests/
│   ├── clasificacion.md       # 16-case routing regression suite (Type × Severity)
│   ├── test_check_repo.py     # Tests for check-repo.py provider resolution
│   ├── test_project_memory.py # Tests for the multi-repository SQLite memory (project-memory.py)
│   └── test_risk_gate.py      # Tests for the risk gate on temporary git repositories
└── tools/
    ├── check-repo.py          # Deterministic validator: links + anchors, frontmatter, multi-LLM portability, classification and provider diversity
    ├── install-engram.sh      # Automated installer that builds the Engram binary
    ├── project-memory.py      # SQLite memory manager: tasks, cut-off after 3 rounds, ADRs and multi-LLM usage
    └── risk-gate.py           # Risk gate: low/high level of a diff from sensitive paths, sensitive content and size
```

---

## 3. The core team (`agents/`)

| Agent | Role | Level (`LLM.md`) | Writes production code? |
|---|---|---|---|
| [`orchestrator`](agents/orchestrator.md) | Classifies, picks the circuit, delegates under contract, stops loops at the 3rd round and reports deviations | `media` | **No** (`edit`/`write` denied) |
| [`architect`](agents/architect.md) | Pins down requirements, [reframes](docs/glosario.md#replanteo) the problem, compares options and writes [ADRs](docs/glosario.md#adr) | `complicada` | **No** (`edit`/`write` denied) |
| [`implementer`](agents/implementer.md) | Implements scoped changes, migrations and fixes with a local check | `media` | **Yes** (never signs off its own QA) |
| [`qa`](agents/qa.md) | Verifies acceptance criteria with real evidence, adds tests and issues a verdict | `media` | **Tests only** (production code is off limits) |
| [`security-reviewer`](agents/security-reviewer.md) | Reviews the security of the diff in parallel with `qa` when the [risk gate](docs/glosario.md#puerta-de-riesgo) requires it, using a different provider from `implementer` | `complicada` | **No** (`edit`/`write` denied) |

---

## 4. Workflow

Every request first goes through [`skills/agent-routing/SKILL.md`](skills/agent-routing/SKILL.md) to choose the lightest possible path:

```text
[Request] ──► Classify (Type × Severity)
                  │
                  ├─► Surgical : Blocking incident (mitigate → verify → document)
                  ├─► Concise  : Scoped change or question (execute → verify)
                  └─► Full     : solution-design-spec (Problem → Architecture → SQLite plan → Code → QA)

[Delivery in REVIEW] ──► risk-gate.py ──► low  : qa
                                      └─► high : qa + security-reviewer (in parallel) ──► orchestrator consolidates
```

In an unfamiliar repository, the first step is to build its brain with [`specs/codebase-onboarding`](specs/codebase-onboarding/SKILL.md).

---

## 5. Incremental build roadmap

- [x] **Iteration 1 — The agnostic skeleton:** a single [`AGENTS.md`](AGENTS.md), multi-model policy [`docs/LLM.md`](docs/LLM.md), router [`skills/agent-routing/SKILL.md`](skills/agent-routing/SKILL.md), base [`docs/glosario.md`](docs/glosario.md) and universal templates in [`docs/plantillas/`](docs/plantillas/).
- [x] **Iteration 2 — The minimum viable team (4 agents):** [`orchestrator`](agents/orchestrator.md), [`architect`](agents/architect.md), [`implementer`](agents/implementer.md) and [`qa`](agents/qa.md).
- [x] **Iteration 3 — Deterministic guardrails:** a Python validator ([`tools/check-repo.py`](tools/check-repo.py)) and a regression suite ([`tests/clasificacion.md`](tests/clasificacion.md)) that check links, anchors, frontmatter and **multi-LLM portability** without spending tokens.
- [x] **Iteration 4 — Persistent memory and specs:** state in SQLite ([`tools/project-memory.py`](tools/project-memory.py) + [`.agents/schema.sql`](.agents/schema.sql)) and a multi-phase script ([`specs/solution-design-spec/SKILL.md`](specs/solution-design-spec/SKILL.md)).
- [x] **Extension — Dual memory with Engram:** semantic episodic memory across sessions with [Engram](docs/glosario.md#engram) via [MCP](docs/glosario.md#mcp) ([`docs/mcp/engram.json`](docs/mcp/engram.json)), the [`skills/engram-memory/SKILL.md`](skills/engram-memory/SKILL.md) skill and the universal installer [`tools/install-engram.sh`](tools/install-engram.sh).
- [x] **Extension — Canonical pattern catalog:** the 22 GoF patterns indexed to [Refactoring Guru](docs/patrones/diseno.md), a mandatory rule in [`AGENTS.md`](AGENTS.md) and the triage skill [`skills/design-patterns/SKILL.md`](skills/design-patterns/SKILL.md).
- [x] **Extension — Pragmatic simplicity with Ponytail:** a native skill ([`skills/ponytail/SKILL.md`](skills/ponytail/SKILL.md)) adapted into Spanish from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT), rule 13 in [`AGENTS.md`](AGENTS.md) and directives in [`architect`](agents/architect.md), [`implementer`](agents/implementer.md) and [`qa`](agents/qa.md). The original plugin is optional and is installed per client following its [guide](https://github.com/DietrichGebert/ponytail#install).
- [x] **Extension — Deterministic risk gate:** [`tools/risk-gate.py`](tools/risk-gate.py) computes the `bajo`/`alto` (low/high) level of a diff from sensitive paths, sensitive words in added lines and size (with [tests](tests/test_risk_gate.py)), replacing the LLM's judgment on how much review is needed.
- [x] **Extension — Independent security review:** [`security-reviewer`](agents/security-reviewer.md) reviews in parallel with `qa` on a different provider ([`docs/LLM.md`](docs/LLM.md#5-diversidad-de-proveedor-en-revision), enforced by `check-repo.py --solo diversidad`); the [`orchestrator`](agents/orchestrator.md#consolidacion-de-dictamenes) consolidates the verdicts.
- [x] **Extension — Brain for new repositories:** [`specs/codebase-onboarding`](specs/codebase-onboarding/SKILL.md) generates `docs/brain/` with verifiable pointers, open questions for the team, Engram memories and the sensitive paths for the risk gate.

---

## License

[MIT](LICENSE) © 2026 Manuel Queiro Castro. The [`skills/ponytail`](skills/ponytail/) skill is adapted from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) and keeps its own [MIT license](skills/ponytail/LICENSE).

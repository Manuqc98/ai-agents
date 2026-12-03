# AI Agents — Sistema de Agentes Agnóstico de LLM

[English](README.md) | **Español**

[![CI](https://github.com/Manuqc98/ai-agents/actions/workflows/ci.yml/badge.svg)](https://github.com/Manuqc98/ai-agents/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Equipo modular de agentes, *skills* (habilidades) y *specs* (especificaciones guiadas) para llevar software **desde el problema hasta el código verificado**, en español y **sin atarse a ningún modelo ni herramienta concreta**.

---

## 1. Principio rector: Agnóstico de LLM y de cliente (*Harness*)

Este repositorio está diseñado bajo dos reglas de portabilidad:

1. **Independencia de modelo (LLM-Agnostic):** ningún agente ni *skill* está atado a Claude, Gemini, GPT o Llama. Los agentes declaran **qué nivel de capacidad necesitan** (`sencilla`, `media`, `complicada`), y [`docs/LLM.md`](docs/LLM.md) traduce ese nivel al `<proveedor>/<modelo>` que decidas usar en cada momento.
2. **Independencia de herramienta (Harness-Agnostic):** funciona igual en Antigravity, Claude Code, OpenCode, Cursor, Codex o mediante llamadas directas por API.
   - **[`AGENTS.md`](AGENTS.md) es la única fuente de verdad** (estándar abierto [agents.md](https://agents.md/)).
   - `CLAUDE.md` es un enlace simbólico (*symlink*) a `AGENTS.md`, evitando duplicar y desincronizar ficheros.
   - Los permisos y límites de cada agente se declaran tanto en el frontmatter YAML (para clientes que lo soportan en frío) como en **instrucciones explícitas en el cuerpo del Markdown** (para que cualquier LLM los respete por comprensión lectora).

---

## 2. Estructura del repositorio

```text
.
├── AGENTS.md                  # Punto de entrada único: reglas de oro, circuitos y contrato de handoff
├── CLAUDE.md -> AGENTS.md     # Enlace simbólico para compatibilidad automática con Claude Code
├── README.md                  # Visión general en inglés
├── README.es.md               # Visión general, principios de portabilidad y hoja de ruta (este fichero)
├── LICENSE                    # MIT
├── .github/workflows/
│   └── ci.yml                 # Validación automática (check-repo.py + pruebas unitarias)
├── .agents/
│   └── schema.sql             # Esquema SQLite de 4 tablas (tareas, notas, decisiones, uso de modelos)
├── agents/                    # Equipo base de 4 roles (Iteración 2) + revisor de seguridad
│   ├── orchestrator.md        # Coordinador: clasifica, delega, controla bucles, consolida dictámenes y reporta
│   ├── architect.md           # Arquitecto: requisitos medibles, opciones, replanteo y ADRs
│   ├── implementer.md         # Implementador: código limpio, cambio mínimo y plan de reversión
│   ├── qa.md                  # Verificador independiente: pruebas, evidencias y dictamen
│   └── security-reviewer.md   # Revisor de seguridad: diff en paralelo con qa y con otro proveedor
├── skills/                    # Conocimiento modular cargado bajo demanda
│   ├── agent-routing/         # Clasificación de peticiones, circuitos y contrato de traspaso
│   ├── design-patterns/       # Selección y triaje de patrones de diseño (Refactoring Guru)
│   ├── engram-memory/         # Memoria episódica y semántica persistente (Engram vía MCP/CLI)
│   └── ponytail/              # Simplicidad pragmática y anti-sobreingeniería (escalera de simplicidad)
├── specs/                     # Guiones interactivos por fases (Iteración 4)
│   ├── codebase-onboarding/   # Genera el brain (docs/brain/ + Engram) de un repositorio desconocido
│   └── solution-design-spec/  # Guion SDD en 4 fases para el circuito completo
├── docs/
│   ├── LLM.md                 # Política de modelos multi-proveedor por nivel de complejidad
│   ├── glosario.md            # Vocabulario canónico compartido
│   ├── mcp/                   # Plantillas de configuración MCP (Engram)
│   ├── patrones/              # Catálogo canónico de patrones (22 patrones GoF indexados)
│   └── plantillas/            # Plantillas neutras para crear nuevos agentes y skills
├── tests/
│   ├── clasificacion.md       # Batería de 16 casos de regresión del enrutado (Tipo × Severidad)
│   ├── test_check_repo.py     # Pruebas de la resolución de proveedor de check-repo.py
│   ├── test_project_memory.py # Pruebas de la memoria SQLite multi-repositorio (project-memory.py)
│   └── test_risk_gate.py      # Pruebas de la puerta de riesgo sobre repositorios git temporales
└── tools/
    ├── check-repo.py          # Validador determinista: enlaces+#anclas, frontmatter, portabilidad multi-LLM, clasificación y diversidad de proveedor
    ├── install-engram.sh      # Instalador automático y compilado del binario de Engram
    ├── project-memory.py      # Gestor de memoria SQLite: tareas, corte a las 3 vueltas, ADRs y uso multi-LLM
    └── risk-gate.py           # Puerta de riesgo: nivel bajo/alto de un diff según rutas sensibles, contenido sensible y tamaño
```

---

## 3. El equipo base (`agents/`)

| Agente | Rol | Nivel (`LLM.md`) | ¿Escribe código de producción? |
|---|---|---|---|
| [`orchestrator`](agents/orchestrator.md) | Clasifica, elige circuito, delega con contrato, corta bucles a la 3.ª vuelta y reporta desviación | `media` | **No** (`edit`/`write` denegados) |
| [`architect`](agents/architect.md) | Aterriza requisitos, hace [replanteo](docs/glosario.md#replanteo), compara opciones y redacta [ADRs](docs/glosario.md#adr) | `complicada` | **No** (`edit`/`write` denegados) |
| [`implementer`](agents/implementer.md) | Implementa cambios acotados, migraciones y correcciones con comprobación local | `media` | **Sí** (no firma su propio QA) |
| [`qa`](agents/qa.md) | Verifica criterios de aceptación con evidencias reales, añade tests y emite dictamen | `media` | **Solo tests** (prohibido tocar código de producción) |
| [`security-reviewer`](agents/security-reviewer.md) | Revisa la seguridad del diff en paralelo con `qa` cuando lo exige la [puerta de riesgo](docs/glosario.md#puerta-de-riesgo), con un proveedor distinto al de `implementer` | `complicada` | **No** (`edit`/`write` denegados) |

---

## 4. Flujo de trabajo

Toda petición pasa primero por [`skills/agent-routing/SKILL.md`](skills/agent-routing/SKILL.md) para elegir el camino más ligero posible:

```text
[Petición] ──► Clasificar (Tipo × Severidad)
                  │
                  ├─► Quirúrgico : Incidencia bloqueante (mitigar → verificar → documentar)
                  ├─► Conciso    : Cambio acotado o consulta (ejecutar → verificar)
                  └─► Completo   : solution-design-spec (Problema → Arquitectura → Plan SQLite → Código → QA)

[Entrega en REVIEW] ──► risk-gate.py ──► bajo : qa
                                     └─► alto : qa + security-reviewer (en paralelo) ──► orchestrator consolida
```

En un repositorio desconocido, el primer paso es generar su brain con [`specs/codebase-onboarding`](specs/codebase-onboarding/SKILL.md).

---

## 5. Hoja de ruta de construcción incremental

- [x] **Iteración 1 — El esqueleto agnóstico:** [`AGENTS.md`](AGENTS.md) único, política multi-modelo [`docs/LLM.md`](docs/LLM.md), enrutador [`skills/agent-routing/SKILL.md`](skills/agent-routing/SKILL.md), [`docs/glosario.md`](docs/glosario.md) base y plantillas universales en [`docs/plantillas/`](docs/plantillas/).
- [x] **Iteración 2 — El equipo mínimo viable (4 agentes):** [`orchestrator`](agents/orchestrator.md), [`architect`](agents/architect.md), [`implementer`](agents/implementer.md) y [`qa`](agents/qa.md).
- [x] **Iteración 3 — Guardarraíles deterministas:** validador en Python ([`tools/check-repo.py`](tools/check-repo.py)) y batería de regresión ([`tests/clasificacion.md`](tests/clasificacion.md)) para verificar enlaces, anclas, frontmatter y **portabilidad multi-LLM** sin consumir tokens.
- [x] **Iteración 4 — Memoria persistente y specs:** estado en SQLite ([`tools/project-memory.py`](tools/project-memory.py) + [`.agents/schema.sql`](.agents/schema.sql)) y guion multifase ([`specs/solution-design-spec/SKILL.md`](specs/solution-design-spec/SKILL.md)).
- [x] **Extensión — Memoria dual con Engram:** memoria episódica semántica entre sesiones con [Engram](docs/glosario.md#engram) vía [MCP](docs/glosario.md#mcp) ([`docs/mcp/engram.json`](docs/mcp/engram.json)), skill [`skills/engram-memory/SKILL.md`](skills/engram-memory/SKILL.md) e instalador universal [`tools/install-engram.sh`](tools/install-engram.sh).
- [x] **Extensión — Catálogo canónico de patrones:** los 22 patrones GoF indexados a [Refactoring Guru](docs/patrones/diseno.md), regla obligatoria en [`AGENTS.md`](AGENTS.md) y skill de triaje [`skills/design-patterns/SKILL.md`](skills/design-patterns/SKILL.md).
- [x] **Extensión — Simplicidad pragmática con Ponytail:** skill nativa del repositorio ([`skills/ponytail/SKILL.md`](skills/ponytail/SKILL.md)), adaptación al español de [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT), regla 13 en [`AGENTS.md`](AGENTS.md) y directivas en [`architect`](agents/architect.md), [`implementer`](agents/implementer.md) y [`qa`](agents/qa.md). El plugin original es opcional y se instala en cada cliente según su [guía](https://github.com/DietrichGebert/ponytail#install).
- [x] **Extensión — Puerta de riesgo determinista:** [`tools/risk-gate.py`](tools/risk-gate.py) calcula el nivel `bajo`/`alto` de un diff a partir de rutas sensibles, palabras sensibles en las líneas añadidas y tamaño (con [pruebas](tests/test_risk_gate.py)), y sustituye la decisión del LLM sobre cuánto revisar.
- [x] **Extensión — Revisión de seguridad independiente:** [`security-reviewer`](agents/security-reviewer.md) revisa en paralelo con `qa` y con un proveedor distinto ([`docs/LLM.md`](docs/LLM.md#5-diversidad-de-proveedor-en-revision), comprobado por `check-repo.py --solo diversidad`); el [`orchestrator`](agents/orchestrator.md#consolidacion-de-dictamenes) consolida los dictámenes.
- [x] **Extensión — Brain de repositorios nuevos:** [`specs/codebase-onboarding`](specs/codebase-onboarding/SKILL.md) genera `docs/brain/` con punteros verificables, preguntas abiertas para el equipo, recuerdos en Engram y las rutas sensibles de la puerta de riesgo.

---

## Licencia

[MIT](LICENSE) © 2026 Manuel Queiro Castro. La skill [`skills/ponytail`](skills/ponytail/) es una adaptación de [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) y mantiene su propia [licencia MIT](skills/ponytail/LICENSE).

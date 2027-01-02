# Company OS

**Creado por [Rojen Wairokpam](https://github.com/rojenwai)**

**Leer en** [English](README.md) · Español · [Français](README.fr.md) · [हिन्दी](README.hi.md)

> **El sistema operativo de código abierto para empresas tecnológicas que integran la IA desde el primer día.**
>
> Versión 3.1 · Clona el repositorio, adáptalo y dirige tu empresa desde la idea inicial hasta la expansión internacional.

[![CI](https://github.com/rojenwai/CompanyOS/actions/workflows/docs-check.yml/badge.svg)](https://github.com/rojenwai/CompanyOS/actions/workflows/docs-check.yml) [![Licencia](https://img.shields.io/badge/license-Apache_2.0-blue)](LICENSE)

<p align="center">
  <img src="images/demo.gif" width="100%" alt="Con un solo comando de CompanyOS en la terminal, el entorno de ejecución selecciona cuatro agentes, los pone en marcha, revisa su trabajo y muestra el mapa de agentes" />
</p>

*La demostración muestra el sistema en marcha. Por defecto, el entorno de ejecución funciona sin conexión
y usa un proveedor de prueba. La orquestación es real y las respuestas de los agentes son simuladas.
[Conecta un modelo](runtime/README.md#providers) para obtener respuestas reales.*

Company OS va más allá de una colección de prompts, una plantilla de código o un plan de negocio.
Es la **referencia central** para entender cómo funciona una empresa que integra la IA desde sus inicios.
Abarca la estructura organizativa, la cultura de ingeniería, el desarrollo de productos, la investigación,
las operaciones, el equipo de agentes de IA, la orquestación y la memoria. También incluye estándares,
plantillas, guías prácticas y kits de inicio para distintos sectores.

Su diseño es **modular** y **se adapta a cualquier sector**. Puedes usarlo con cualquier modelo de negocio.
Cada departamento cuenta con un breve manual de operaciones independiente. Todos siguen la misma
estructura, lo que permite anticipar dónde está cada cosa, ampliar el sistema y reproducirlo fácilmente.

**En cifras** · un [equipo directivo de IA](ai/agents/executive/README.md) · 20 departamentos completos · 107 agentes de IA · 16 kits de inicio · cada carpeta tiene su propio índice en `README.md`.

**También puedes ponerlo en marcha.** Más abajo verás cómo el [entorno de ejecución](runtime/README.md) coordina a los agentes.

---

## Dos partes que facilitan la personalización

El repositorio se divide en dos partes. Saber qué contiene cada una te ayuda a decidir dónde hacer los cambios.

| | [handbook/](handbook/README.md) · Lo que **leen** las personas | [ai/](ai/README.md) · Lo que la IA **necesita para funcionar** |
|---|---|---|
| **Contenido** | Identidad de la empresa, gobierno corporativo, 20 manuales departamentales, flujos de trabajo, estándares, guías prácticas, plantillas y guías de consulta | 107 especificaciones de agentes (equipo directivo y 20 divisiones), núcleo de orquestación y sistema de memoria |
| **Para qué editarlo** | Describir cómo funciona *tu* empresa | Cambiar los agentes disponibles y la forma de asignar el trabajo |
| **A quién se dirige** | Fundadores, empleados y personas que se incorporan a la empresa | Equipo de agentes |

Un tercer componente, [runtime/](runtime/README.md), *ejecuta* lo que se define en la segunda parte.

---

## Cómo ejecutar los agentes

El [entorno de ejecución](runtime/README.md) coordina a los agentes según las especificaciones de
[ai/agents/](ai/agents/README.md). Para cada solicitud, crea instancias temporales solo de los agentes
que necesita. Ejecuta en paralelo las tareas independientes, revisa el trabajo y reúne los resultados
en una respuesta. Para probarlo basta con Python 3.11 o posterior. No necesitas dependencias externas ni
una clave de API.

```bash
git clone https://github.com/rojenwai/CompanyOS.git
cd CompanyOS/runtime
python -m companyos run "Design and implement authentication for a web application."
```

```
CEO Agent
|-- Planner
|   `-- Task Decomposer
|       |-- Software Architect Agent                    [delegated]
|       |   |-- Backend Engineer Agent                       [done]
|       |   |-- Frontend Engineer Agent                      [done]
|       |   `-- API Architect Agent                          [done]
|       `-- Chief Security Officer Agent                [delegated]
|           `-- Security Architect Agent                     [done]
|-- Review panel (3)                                      [approve]
`-- CEO Agent                                                [done]
```

Las 107 especificaciones son **definiciones** que sirven de plantilla. En cada ejecución, el sistema crea
solo las instancias que necesita y las cierra al terminar el trabajo. Nunca hay 107 agentes en ejecución a
la vez. Consulta [ai/orchestration/runtime.md](ai/orchestration/runtime.md).

---

## Cómo personalizar Company OS

Company OS viene completo. Para hacerlo *tuyo*, concéntrate en **eliminar lo que no necesitas**
y **definir la identidad de tu empresa**. Sigue estos pasos en orden.

**1. Define la identidad de tu empresa** *(~30 min)*. Basta con editar los cinco archivos siguientes.
Los demás documentos remiten a ellos.
[misión](handbook/company/mission.md) · [visión](handbook/company/vision.md) · [principios](handbook/company/principles.md) · [estructura](handbook/company/structure.md) · [funciones](handbook/company/roles.md)

**2. Elige un kit de inicio** *(~10 min)*. Busca el [kit](#kits-de-inicio) que corresponda a tu tipo de empresa.
El kit indica qué departamentos activar primero e incluye estándares propios del sector. Elimina los demás kits.

**3. Conserva solo los departamentos que necesites** *(~30 min)*. No hace falta contar con los veinte desde
el primer día. Una empresa de software que acaba de empezar suele usar `product`, `engineering`, `design`,
`post-launch` y `strategy`. Para quitar un departamento, borra `handbook/departments/<name>/` y
`ai/agents/<name>/`, elimina las filas correspondientes de los índices y quita su nombre de
`DEPARTMENT_NAMES` en [scripts/check-structure.py](scripts/check-structure.py). Luego ejecuta las
comprobaciones que se indican más abajo.
Para añadir un departamento, ejecuta `python scripts/scaffold.py department <name>`.

**4. Elige los agentes** *(~20 min)*. Abre [ai/agents/README.md](ai/agents/README.md), conserva los agentes
que vayas a usar y elimina el resto. Para añadir uno, ejecuta `python scripts/scaffold.py agent <department> <agent-name>`.

**5. Ajusta las reglas** *(de forma continua)*. Adapta los [controles de calidad](handbook/governance/quality-gates.md),
el [marco para tomar decisiones](handbook/governance/decision-framework.md) y el archivo `standards.md` de
cada departamento al nivel de exigencia de tu empresa.

### Guía rápida de los archivos que conviene editar

| | Archivos | Recomendación |
|---|---|---|
| ✏️ **Edita siempre** | `handbook/company/*`, `ai/agents/*` | Aquí defines *tu* empresa y tu equipo |
| ⚙️ **Edita a menudo** | `standards.md`, `metrics.md` y `quality-gates.md` de cada departamento, `governance/*` | Adáptalos a tus criterios |
| 📖 **Solo lectura** | `handbook/guides/*` | Son guías de consulta para ti |
| 🔒 **Deja intactos** | `handbook/templates/*`, `STRUCTURE.md`, `scripts/*`, `.github/*` | Mantienen la coherencia del sistema |

### Comprueba los cambios

```bash
python scripts/check-links.py        # every internal link resolves
python scripts/check-structure.py    # departments + agent specs conform
python scripts/check-conventions.py  # README per folder, no placeholder text
python runtime/run_tests.py          # the runtime still orchestrates your agents
```

La integración continua (CI) ejecuta las cuatro comprobaciones con cada envío de cambios y cada pull request (PR).
Si eliminaste un departamento, `check-links.py` te indica qué enlaces siguen apuntando a él.

👉 En **[CUSTOMIZE.md](CUSTOMIZE.md)** encontrarás todas las instrucciones, incluida la forma de añadir un departamento o un agente de manera manual.

---

## Estructura de carpetas

```
company-os/
│
├── handbook/                  ◀── MATERIAL DE LECTURA ────────────────────────
│   ├── company/                   identidad (misión, visión, principios, estructura, funciones)
│   ├── governance/                marco para tomar decisiones, controles de calidad, criterios de finalización
│   │
│   ├── departments/               20 manuales departamentales con la misma estructura de 18 archivos
│   │   ├── engineering/  product/  design/  post-launch/  ai-engineering/
│   │   ├── research/  strategy/  data/  hardware/
│   │   ├── marketing/  sales/  customer-success/
│   │   └── operations/  hr/  finance/  legal/  security/  devops/
│   │       documentation/  investor-relations/
│   │           └─ README · mission · vision · principles · organization · roles
│   │              agents · workflows · playbooks · sops · decision-frameworks
│   │              standards · review-process · quality-gates · automation
│   │              metrics · dashboards · tools + templates/ checklists/ examples/
│   │
│   ├── workflows/                 procesos entre departamentos (las 20 fases del SDLC)
│   ├── standards/                 índice de los estándares comunes a toda la empresa
│   ├── playbooks/                 lluvia de ideas · MVP · lanzamiento · sprint · contratación · captación de capital
│   ├── templates/                 department-template/ + documents/ (PRD, RFC, ADR, OKR…)
│   └── guides/                    company-building-guide · onboarding-paths · okrs · example-company
│
├── ai/                        ◀── LO QUE LA IA NECESITA PARA FUNCIONAR ───────
│   ├── agents/                    107 especificaciones de agentes
│   │   ├── executive/             equipo directivo · cofundador de IA · CTO · CPO · COO · CFO · CMO · CRO
│   │   │                          responsables de diseño, ciencia, datos, seguridad, asuntos legales y personal · jefe de gabinete
│   │   └── engineering/ product/ post-launch/ design/ research/ ai-engineering/ …
│   │                              una carpeta por departamento, cada uno a cargo de un directivo
│   ├── orchestration/             núcleo (agente CEO, planificador, motores y revisores)
│   └── memory/                    14 tipos de memoria + recuperación, conservación y control de versiones
│
├── runtime/                   ◀── NÚCLEO EJECUTABLE ──────────────────────────
│   ├── companyos/                 registro · planificador · descomposición de tareas · selección y creación de agentes
│   │                              programación de tareas · revisión · síntesis · mapa de agentes
│   │                              proveedores (anthropic · openai · local · mock) · herramientas · memoria
│   └── tests/                     222 pruebas, solo con la biblioteca estándar y sin claves de API
│
├── starter-kits/              ◀── ELIGE TU TIPO DE EMPRESA ───────────────────
│   └── ai-startup/ saas/ developer-tools/ enterprise-b2b/ marketplace/
│       consumer-app/ robotics/ drone/ embedded/ iot/ research-lab/
│
├── scripts/                       herramientas de CI para la documentación (check-links.py, check-structure.py)
├── .github/                       plantillas de issues y PR, recursos para la comunidad y flujos de CI
│
└── README.md  CUSTOMIZE.md  STRUCTURE.md  GLOSSARY.md
    CONTRIBUTING.md  CHANGELOG.md  ROADMAP.md  LICENSE  NOTICE
```

---

## Índice

- [Cómo personalizar Company OS](#cómo-personalizar-company-os) · [Estructura de carpetas](#estructura-de-carpetas)
- [Primeros pasos](#primeros-pasos) · [Archivos del proyecto y convenciones](#archivos-del-proyecto-y-convenciones)
- [handbook/ para las personas](#handbook-para-las-personas)
- [ai/ para los agentes](#ai-para-los-agentes)
- [Etapas para fundar una empresa](#etapas-para-fundar-una-empresa) · idea → validación → desarrollo → lanzamiento → ventas → captación de capital → crecimiento
- [Kits de inicio](#kits-de-inicio) · [Automatización](#automatización)
- [Filosofía de diseño](#filosofía-de-diseño) · [Cómo contribuir](#cómo-contribuir-y-ampliar-el-sistema) · [Licencia](#licencia)

---

## Primeros pasos

1. **¿Es la primera vez que fundas una empresa?** La **[guía para crear una empresa](handbook/guides/company-building-guide.md)** explica qué habilidades necesitas y qué pasos seguir para ponerla en marcha y dirigirla.
2. **¿Quieres adaptar el sistema a tu empresa?** Sigue las instrucciones de **[CUSTOMIZE.md](CUSTOMIZE.md)**.
3. **¿Vas a adoptar Company OS?** Empieza por la [identidad de la empresa](handbook/company/README.md) → [gobierno corporativo](handbook/governance/README.md) → [núcleo](ai/orchestration/README.md) y [memoria](ai/memory/README.md).
4. **¿Tienes en mente un tipo de empresa en particular?** Elige un [kit de inicio](#kits-de-inicio).

> Cada directorio contiene su propio índice en `README.md`. Esta página es el índice general. Sigue los enlaces al índice de cada área para consultar los detalles.

## Archivos del proyecto y convenciones

| Archivo | Para qué sirve |
|---|---|
| [CUSTOMIZE.md](CUSTOMIZE.md) | Cómo adaptar el repositorio a tu empresa |
| [STRUCTURE.md](STRUCTURE.md) | Mapa del repositorio y convenciones para nombrar archivos y redactar documentos |
| [GLOSSARY.md](GLOSSARY.md) | Vocabulario común |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Cómo añadir departamentos, agentes y documentación |
| [CHANGELOG.md](CHANGELOG.md) · [ROADMAP.md](ROADMAP.md) | Cambios recientes y próximos pasos |
| [LICENSE](LICENSE) | Apache 2.0 |
| [NOTICE](NOTICE) | Reconocimiento de la autoría que debes conservar al compartir el proyecto |

---

## handbook/ para las personas

Índice completo en **[handbook/README.md](handbook/README.md)**

| Área | Contenido |
|---|---|
| [company/](handbook/company/README.md) | [misión](handbook/company/mission.md) · [visión](handbook/company/vision.md) · [principios](handbook/company/principles.md) · [estructura](handbook/company/structure.md) · [funciones](handbook/company/roles.md) |
| [governance/](handbook/governance/README.md) | [marco para tomar decisiones](handbook/governance/decision-framework.md) · [controles de calidad](handbook/governance/quality-gates.md) · [reglas de comunicación](handbook/governance/communication-rules.md) · [criterios de finalización](handbook/governance/definition-of-done.md) · [gestión de fallos](handbook/governance/failure-handling.md) |
| [workflows/](handbook/workflows/README.md) | Las 20 fases del [ciclo de vida del desarrollo de software (SDLC)](handbook/workflows/sdlc.md) |
| [standards/](handbook/standards/README.md) | Índice de los estándares comunes a toda la empresa |
| [templates/](handbook/templates/README.md) | [plantilla de departamento](handbook/templates/department-template/) · 17 [plantillas de documentos](handbook/templates/documents/README.md), entre ellas [PRD](handbook/templates/documents/prd.md) · [RFC](handbook/templates/documents/rfc.md) · [ADR](handbook/templates/documents/adr.md) · [informe de incidentes](handbook/templates/documents/incident-report.md) · [revisión de seguridad](handbook/templates/documents/security-review.md) · [lista de verificación para publicar una versión](handbook/templates/documents/release-checklist.md) · [OKR](handbook/templates/documents/okr.md) · [resumen de una página](handbook/templates/documents/one-pager.md) · [carta de oferta laboral](handbook/templates/documents/offer-letter.md) · [contrato de trabajo](handbook/templates/documents/employment-agreement.md) · [informe para el consejo de administración](handbook/templates/documents/board-update.md) · [propuesta comercial](handbook/templates/documents/sales-proposal.md) · [QBR](handbook/templates/documents/qbr.md) · [DPA](handbook/templates/documents/dpa.md) |
| [playbooks/](handbook/playbooks/README.md) | [lluvia de ideas](handbook/playbooks/brainstorming-ideas.md) · [validación de una idea](handbook/playbooks/validating-an-idea.md) · [desarrollo de un MVP](handbook/playbooks/building-an-mvp.md) · [lanzamiento de un producto](handbook/playbooks/launching-a-product.md) · [gestión de un sprint](handbook/playbooks/running-a-sprint.md) · [contratación de un ingeniero](handbook/playbooks/hiring-an-engineer.md) · [presentación ante inversores](handbook/playbooks/pitching-to-investors.md) · [captación de capital](handbook/playbooks/fundraising.md) · [gestión de quejas de clientes](handbook/playbooks/handling-a-customer-complaint.md) · [crecimiento de un equipo](handbook/playbooks/scaling-a-team.md) · [expansión internacional](handbook/playbooks/international-expansion.md) |
| [guides/](handbook/guides/README.md) | [guía para crear una empresa](handbook/guides/company-building-guide.md) · [itinerarios de incorporación](handbook/guides/onboarding-paths.md) · [OKR](handbook/guides/okrs.md) · [ejemplo práctico](handbook/guides/example-company.md) |

### Departamentos (20)

Índice completo en **[handbook/departments/README.md](handbook/departments/README.md)**

| Departamento | Responsabilidades |
|---|---|
| [engineering/](handbook/departments/engineering/README.md) | Software seguro, probado y fácil de mantener. Estándares, revisión y entrega |
| [product/](handbook/departments/product/README.md) | Definición del producto *adecuado*, exploración de necesidades, PRD, prioridades, hoja de ruta y ajuste del producto al mercado (PMF) |
| [post-launch/](handbook/departments/post-launch/README.md) | Fiabilidad tras el lanzamiento, supervisión, incidentes, mantenimiento, [deuda técnica](handbook/departments/post-launch/technical-debt/) y fin de vida útil (EOL) |
| [design/](handbook/departments/design/README.md) | Usabilidad, accesibilidad y mantenimiento del [sistema de diseño](handbook/departments/design/design-system.md) |
| [research/](handbook/departments/research/README.md) | Selección de los próximos proyectos mediante la [generación de ideas](handbook/departments/research/ideation.md), el análisis del [nivel de madurez tecnológica (TRL)](handbook/departments/research/technology-readiness.md) y la [evaluación de oportunidades](handbook/departments/research/opportunity-scoring.md) |
| [ai-engineering/](handbook/departments/ai-engineering/README.md) | Desarrollo de productos de IA, RAG, [evaluación](handbook/departments/ai-engineering/evaluation-and-testing.md), [estándares para prompts](handbook/departments/ai-engineering/prompt-engineering.md) y [seguridad de la IA](handbook/departments/ai-engineering/ai-security.md) |
| [strategy/](handbook/departments/strategy/README.md) | Desarrollo de la empresa, [ciclo de vida](handbook/departments/strategy/startup-lifecycle.md), [análisis de mercado](handbook/departments/strategy/market-analysis.md), [modelo de negocio](handbook/departments/strategy/business-model.md) y [economía unitaria](handbook/departments/strategy/unit-economics.md) |
| [security/](handbook/departments/security/README.md) | Modelado de amenazas, pruebas de penetración, gestión de vulnerabilidades, cumplimiento normativo y privacidad |
| [devops/](handbook/departments/devops/README.md) | CI/CD, infraestructura como código, publicación de versiones y fiabilidad (DORA/SRE) |
| [finance/](handbook/departments/finance/README.md) | Proyecciones, presupuestos, contabilidad, facturación, meses de liquidez disponible y costos |
| [legal/](handbook/departments/legal/README.md) | Contratos, propiedad intelectual, cumplimiento normativo, privacidad y condiciones de uso |
| [hr/](handbook/departments/hr/README.md) | Selección de personal, incorporación, desempeño y cultura |
| [operations/](handbook/departments/operations/README.md) | Ritmo de trabajo y gestión de proyectos, procesos, proveedores y conocimientos |
| [marketing/](handbook/departments/marketing/README.md) | Posicionamiento, contenidos, SEO, marca, crecimiento y [psicología](handbook/departments/marketing/psychology.md) |
| [sales/](handbook/departments/sales/README.md) | [Metodología de ventas](handbook/departments/sales/methodology.md), [psicología](handbook/departments/sales/psychology.md) y [canales de venta](handbook/departments/sales/channels.md) |
| [customer-success/](handbook/departments/customer-success/README.md) | Incorporación de clientes, evaluación del estado de cada cuenta, retención y ampliación de contratos |
| [data/](handbook/departments/data/README.md) | Flujos de procesamiento de datos, capa de métricas, análisis y gobierno de datos |
| [documentation/](handbook/departments/documentation/README.md) | Documentación del producto y de la API, base de conocimientos y actualización de contenidos |
| [hardware/](handbook/departments/hardware/README.md) | Firmware, electrónica, mecánica y pruebas de productos físicos |
| [investor-relations/](handbook/departments/investor-relations/README.md) | Informes para inversores, funcionamiento del consejo de administración y tabla de capitalización |

---

## ai/ para los agentes

Índice completo en **[ai/README.md](ai/README.md)**

| Área | Contenido |
|---|---|
| [agents/](ai/agents/README.md) | Registro de **107 especificaciones de agentes** y [modelo estándar de 11 secciones](ai/agents/agent-template.md) |
| [agents/executive/](ai/agents/executive/README.md) | **Equipo directivo de IA** · [cofundador de IA](ai/agents/executive/ai-cofounder-agent.md) · [CTO](ai/agents/executive/cto-agent.md) · [CPO](ai/agents/executive/cpo-agent.md) · [COO](ai/agents/executive/coo-agent.md) · [CFO](ai/agents/executive/cfo-agent.md) · [CRO](ai/agents/executive/cro-agent.md) · [CMO](ai/agents/executive/cmo-agent.md) · [director de diseño](ai/agents/executive/chief-designer-agent.md) · [director científico](ai/agents/executive/chief-scientist-agent.md) · [CDO](ai/agents/executive/chief-data-officer-agent.md) · [CSO](ai/agents/executive/chief-security-officer-agent.md) · [CLO](ai/agents/executive/chief-legal-officer-agent.md) · [CPeO](ai/agents/executive/chief-people-officer-agent.md) · [jefe de gabinete](ai/agents/executive/chief-of-staff-agent.md) |
| [orchestration/](ai/orchestration/README.md) | [agente CEO](ai/orchestration/ceo-agent.md) · [planificador](ai/orchestration/planner.md) · [descomposición de tareas](ai/orchestration/task-decomposer.md) · [coordinador](ai/orchestration/coordinator.md) · [revisor](ai/orchestration/reviewer.md) · revisores de [calidad](ai/orchestration/qa-reviewer.md), [seguridad](ai/orchestration/security-reviewer.md) y [documentación](ai/orchestration/documentation-reviewer.md) · motores de [aprobación](ai/orchestration/approval-engine.md), [ejecución](ai/orchestration/execution-engine.md) y [mejora](ai/orchestration/continuous-improvement-engine.md) · [ciclo de vida](ai/orchestration/execution-lifecycle.md) |
| [memory/](ai/memory/README.md) | 14 tipos de memoria (sesión → empresa, proyecto, cliente, decisión, [lecciones aprendidas](ai/memory/lessons-learned.md), [prompts](ai/memory/prompt-memory.md), [base de conocimientos](ai/memory/knowledge-base.md)…) · [contexto](ai/memory/context-management.md) · [recuperación](ai/memory/retrieval.md) · [conservación y control de versiones](ai/memory/retention-and-versioning.md) |

> En `ai/` se define el **equipo de agentes de IA**. En [handbook/departments/ai-engineering/](handbook/departments/ai-engineering/README.md) se explica cómo aplicar la **ingeniería de IA** al desarrollo de productos.

---

## Etapas para fundar una empresa

Aquí encontrarás el documento correspondiente a cada etapa de la empresa. La [guía para crear una empresa](handbook/guides/company-building-guide.md) explica el proceso completo.

| Etapa | Documentación |
|---|---|
| **0 · Generar ideas** | [generación de ideas](handbook/departments/research/ideation.md) · [guía práctica](handbook/playbooks/brainstorming-ideas.md) |
| **1 · Validar la idea** | [validación de ideas](handbook/departments/strategy/idea-validation.md) · [exploración de necesidades del usuario](handbook/departments/product/discovery.md) · [guía práctica](handbook/playbooks/validating-an-idea.md) |
| **2 · Evaluar y priorizar** | [madurez tecnológica (TRL)](handbook/departments/research/technology-readiness.md) · [evaluación de oportunidades](handbook/departments/research/opportunity-scoring.md) · [análisis de mercado](handbook/departments/strategy/market-analysis.md) |
| **3 · Definir el modelo de negocio** | [modelo de negocio y precios](handbook/departments/strategy/business-model.md) · [economía unitaria](handbook/departments/strategy/unit-economics.md) |
| **4 · Desarrollar el producto** | [SDLC](handbook/workflows/sdlc.md) · [guía para crear un producto mínimo viable (MVP)](handbook/playbooks/building-an-mvp.md) · [ingeniería](handbook/departments/engineering/README.md) · [diseño](handbook/departments/design/README.md) |
| **5 · Lanzar el producto** | [guía de lanzamiento](handbook/playbooks/launching-a-product.md) · [gestión de versiones](handbook/departments/post-launch/release-management.md) |
| **6 · Vender** | [cómo vender](handbook/departments/sales/methodology.md) · [psicología del comprador](handbook/departments/sales/psychology.md) · [dónde vender](handbook/departments/sales/channels.md) · [estrategia de salida al mercado (GTM)](handbook/departments/strategy/go-to-market.md) |
| **7 · Captar capital** | [presentación del proyecto](handbook/departments/strategy/pitching.md) · [búsqueda de inversores](handbook/departments/strategy/finding-investors.md) · [guía para captar capital](handbook/playbooks/fundraising.md) |
| **8 · Gestionar y hacer crecer la empresa** | [ritmo de trabajo](handbook/guides/company-building-guide.md) · [OKR](handbook/guides/okrs.md) · [mejora continua](handbook/departments/post-launch/continuous-improvement.md) |

---

## Kits de inicio

En [starter-kits/](starter-kits/README.md) encontrarás configuraciones para distintos tipos de empresa. Cada kit parte de la base de Company OS y añade prácticas propias del sector.

[ai-startup](starter-kits/ai-startup/) · [saas](starter-kits/saas/) · [developer-tools](starter-kits/developer-tools/) · [enterprise-b2b](starter-kits/enterprise-b2b/) · [marketplace](starter-kits/marketplace/) · [consumer-app](starter-kits/consumer-app/) · [robotics](starter-kits/robotics/) · [drone](starter-kits/drone/) · [embedded](starter-kits/embedded/) · [iot](starter-kits/iot/) · [research-lab](starter-kits/research-lab/) · [fintech](starter-kits/fintech/) · [healthtech](starter-kits/healthtech/) · [climate-tech](starter-kits/climate-tech/) · [gaming](starter-kits/gaming/) · [edtech](starter-kits/edtech/)

## Automatización

| Script | Función |
|---|---|
| [scripts/scaffold.py](scripts/scaffold.py) | Crea la estructura de un departamento o agente a partir de las plantillas |
| [scripts/check-links.py](scripts/check-links.py) | Comprueba que todos los enlaces internos funcionen |
| [scripts/check-structure.py](scripts/check-structure.py) | Verifica que los departamentos y las especificaciones de los agentes sigan la estructura prevista |
| [scripts/check-conventions.py](scripts/check-conventions.py) | Comprueba que cada carpeta tenga un índice y que no haya texto de relleno |

Con cada envío de cambios y cada PR, la integración continua ejecuta las tres comprobaciones.
En [.github/](.github/) también encontrarás plantillas para issues y PR, el código de conducta, la política de
seguridad, información sobre soporte y financiación, y un bot que detecta los issues inactivos.

---

## Filosofía de diseño

- **Dos partes bien diferenciadas**. [handbook/](handbook/README.md) es para las personas y [ai/](ai/README.md) para el equipo de agentes. Esta separación facilita la personalización.
- **Diseño modular para cualquier sector**. Se adapta a empresas de SaaS, IA, robótica, sistemas embebidos, IoT, hardware, drones, salud, tecnología financiera y tecnología climática, así como a laboratorios de investigación y a quienes desarrollan herramientas de programación o productos para consumidores y empresas.
- **Estructura uniforme**. Cada departamento sigue la [estructura estándar](STRUCTURE.md#standard-department-structure) y cada agente se ajusta a la [especificación estándar](ai/agents/agent-template.md). Esta uniformidad facilita la ampliación del sistema.
- **Dar prioridad a los hechos frente a las suposiciones, partir de principios fundamentales y crear valor a largo plazo**. Consulta [handbook/company/principles.md](handbook/company/principles.md).
- **Listo para usar, sin texto de relleno**. Cada documento responde a una necesidad concreta de la empresa.

---

## Cómo contribuir y ampliar el sistema

Para añadir un departamento, copia [handbook/templates/department-template/](handbook/templates/department-template/)
y completa la plantilla. Para añadir un agente, copia [ai/agents/agent-template.md](ai/agents/agent-template.md).
Antes de abrir una PR, ejecuta `python scripts/check-links.py` y `python scripts/check-structure.py`.
Consulta todas las convenciones en [CONTRIBUTING.md](CONTRIBUTING.md) o elige una
[tarea para empezar](https://github.com/rojenwai/CompanyOS/labels/good%20first%20issue).

Si Company OS te resulta útil, dale una estrella para que otros fundadores puedan encontrarlo.

> El manual de operaciones que dio origen a este repositorio ocupaba un solo archivo. Su contenido se distribuyó
> en la estructura anterior. El historial de Git conserva el texto íntegro en el `README.md` original.

---

## Otros proyectos del mismo autor

- Con [SimuLab](https://github.com/rojenwai/simulab-sandbox) puedes definir unas pocas reglas y ver cómo cobra vida un mundo en tu navegador.
- [Astralis](https://github.com/rojenwai/astralis-universe) transforma fenómenos cósmicos reales en arte y música en directo.

---

## Créditos

[Rojen Wairokpam](https://github.com/rojenwai) creó, diseñó y desarrolló Company OS.

---

## Licencia

Company OS se distribuye bajo la [licencia Apache 2.0](LICENSE). Puedes clonarlo, personalizarlo y usarlo con fines comerciales de forma gratuita. Si lo compartes o creas otro proyecto a partir de él, conserva los archivos [LICENSE](LICENSE) y [NOTICE](NOTICE), que reconocen la autoría original.

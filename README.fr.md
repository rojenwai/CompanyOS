# Company OS

**Créé par [Rojen Wairokpam](https://github.com/rojenwai)**

**Lire en** [English](README.md) · [Español](README.es.md) · Français · [हिन्दी](README.hi.md)

> **Le système d’exploitation open source des entreprises technologiques conçues dès le départ autour de l’IA.**
>
> Version 3.1 · Clonez le dépôt, adaptez-le à vos besoins et pilotez votre entreprise de l’idée initiale au développement international.

[![CI](https://github.com/rojenwai/CompanyOS/actions/workflows/docs-check.yml/badge.svg)](https://github.com/rojenwai/CompanyOS/actions/workflows/docs-check.yml) [![Licence](https://img.shields.io/badge/license-Apache_2.0-blue)](LICENSE)

<p align="center">
  <img src="images/demo.gif" width="100%" alt="Dans un terminal, une seule commande CompanyOS suffit pour que le moteur d’exécution sélectionne et lance quatre agents, vérifie leur travail et affiche leur arborescence." />
</p>

*Le moteur d’exécution fonctionne ici dans sa configuration par défaut, hors ligne et avec un
fournisseur fictif. Il orchestre réellement les agents et simule leurs réponses.
[Connectez un modèle](runtime/README.md#providers) pour obtenir de vraies réponses.*

Company OS va au-delà d’une collection de prompts, d’un modèle de code ou d’un plan d’affaires.
C’est le **référentiel commun** qui décrit le fonctionnement d’une entreprise conçue autour de l’IA.
Il couvre la structure de l’entreprise, la culture d’ingénierie, le développement de produits, la recherche,
les opérations, les équipes d’agents IA, l’orchestration et la mémoire. Il rassemble aussi des normes,
des modèles, des guides pratiques et des kits de démarrage propres à chaque domaine.

Le système est **modulaire** et s’adapte à **tous les secteurs d’activité**. Il ne présuppose aucun
modèle d’entreprise particulier. Chaque département dispose d’un manuel autonome et concis, construit
sur le même plan que les autres. Cette organisation rend le système prévisible, extensible et reproductible.

**En chiffres** · une [équipe de direction composée d’agents IA](ai/agents/executive/README.md) · 20 départements complets · 107 agents IA · 16 kits de démarrage · un fichier `README.md` par dossier pour en répertorier le contenu.

**Les agents sont opérationnels.** L’exemple ci-dessous montre comment le [moteur d’exécution](runtime/README.md) les orchestre.

---

## Deux volets pour simplifier la personnalisation

Le dépôt comprend deux volets. Pour savoir lequel modifier, partez de ce que vous voulez changer.

| | [handbook/](handbook/README.md) pour **les équipes** | [ai/](ai/README.md) pour **les agents IA** |
|---|---|---|
| **Contenu** | Identité de l’entreprise, gouvernance, 20 manuels de département, processus de travail, normes, guides pratiques, modèles et guides de référence | 107 fiches d’agents (une équipe de direction et 20 divisions), noyau d’orchestration et système de mémoire |
| **Objectif des modifications** | Décrire le fonctionnement de *votre* entreprise | Choisir les agents disponibles et la façon de leur attribuer les tâches |
| **Public** | Fondateurs, salariés et nouvelles recrues | Agents IA |

Un troisième composant, [runtime/](runtime/README.md), *exécute* les agents définis dans le second volet.

---

## Les agents en action

Le [moteur d’exécution](runtime/README.md) lit les fiches des agents dans [ai/agents/](ai/agents/README.md)
et orchestre leur travail. Pour chaque demande, il sélectionne les agents nécessaires et en crée des
instances temporaires. Il lance les tâches indépendantes en parallèle, vérifie le travail et produit une
synthèse des résultats. Pour l’essayer, Python 3.11 ou une version ultérieure suffit. Vous n’avez besoin
d’aucune dépendance externe ni d’aucune clé API.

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

Les 107 fiches sont des **définitions** qui servent de modèles. À chaque exécution, le moteur crée
uniquement les quelques instances nécessaires et les arrête une fois le travail terminé. Les 107 agents
ne fonctionnent jamais tous en même temps. Pour en savoir plus, consultez
[ai/orchestration/runtime.md](ai/orchestration/runtime.md).

---

## Personnaliser Company OS

Company OS contient déjà tous les éléments nécessaires. Pour l’adapter à *votre* entreprise,
commencez par **définir son identité** et **retirer ce dont vous n’avez pas besoin**. Voici comment procéder.

**1. Définissez l’identité de votre entreprise** *(~30 min)*. Modifiez les cinq fichiers suivants.
Eux seuls définissent cette identité. Tous les autres documents s’y réfèrent.
[Mission](handbook/company/mission.md) · [Vision](handbook/company/vision.md) · [Principes](handbook/company/principles.md) · [Structure](handbook/company/structure.md) · [Rôles](handbook/company/roles.md)

**2. Choisissez un kit de démarrage** *(~10 min)*. Retenez le [kit](#kits-de-démarrage) qui correspond
à votre type d’entreprise. Il indique les départements à activer en priorité et ajoute les normes propres
à votre domaine. Supprimez les autres kits.

**3. Gardez uniquement les départements nécessaires** *(~30 min)*. Vous n’avez pas besoin des vingt
départements dès le premier jour. Un éditeur de logiciels démarre généralement avec `product`,
`engineering`, `design`, `post-launch` et `strategy`.
Pour retirer un département, supprimez `handbook/departments/<name>/` et `ai/agents/<name>/`, puis effacez
les lignes correspondantes dans les index. Retirez son nom de `DEPARTMENT_NAMES` dans
[scripts/check-structure.py](scripts/check-structure.py) et lancez les vérifications ci-dessous.
Pour en ajouter un, exécutez `python scripts/scaffold.py department <name>`.

**4. Choisissez vos agents** *(~20 min)*. Ouvrez [ai/agents/README.md](ai/agents/README.md),
gardez les agents que vous comptez utiliser et supprimez les autres. Pour en ajouter un, exécutez
`python scripts/scaffold.py agent <department> <agent-name>`.

**5. Ajustez les règles** *(en continu)*. Adaptez les [contrôles qualité](handbook/governance/quality-gates.md),
le [cadre de décision](handbook/governance/decision-framework.md) et le fichier `standards.md` de chaque
département à votre niveau d’exigence.

### Les fichiers à modifier en un coup d’œil

| | Fichiers | Conseils |
|---|---|---|
| ✏️ **À modifier systématiquement** | `handbook/company/*`, `ai/agents/*` | Vous y définissez *votre* entreprise et vos équipes |
| ⚙️ **À modifier souvent** | `standards.md`, `metrics.md` et `quality-gates.md` de chaque département, `governance/*` | Adaptez-les à vos exigences |
| 📖 **À consulter uniquement** | `handbook/guides/*` | Ces guides vous conseillent et ne servent pas à configurer le système |
| 🔒 **À laisser en l’état** | `handbook/templates/*`, `STRUCTURE.md`, `scripts/*`, `.github/*` | Ces fichiers garantissent la cohérence du système |

### Vérifier vos modifications

```bash
python scripts/check-links.py        # every internal link resolves
python scripts/check-structure.py    # departments + agent specs conform
python scripts/check-conventions.py  # README per folder, no placeholder text
python runtime/run_tests.py          # the runtime still orchestrates your agents
```

L’intégration continue (CI) exécute ces quatre vérifications à chaque envoi de commits et à chaque
pull request (PR). Si vous avez supprimé un département, `check-links.py` signale tous les liens
qui pointent encore vers celui-ci.

👉 **[CUSTOMIZE.md](CUSTOMIZE.md)** détaille toutes les étapes, y compris l’ajout manuel d’un département ou d’un agent.

---

## Arborescence des dossiers

```
company-os/
│
├── handbook/                  ◀── LES DOCUMENTS À LIRE ──────────────────────
│   ├── company/                   identité, mission, vision, principes, structure, rôles
│   ├── governance/                cadre de décision, contrôles qualité, critères de fin de tâche
│   │
│   ├── departments/               20 manuels de département de 18 fichiers chacun, sur le même plan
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
│   ├── workflows/                 processus interdépartementaux (SDLC en 20 phases)
│   ├── standards/                 index de toutes les normes communes à l’entreprise
│   ├── playbooks/                 recherche d’idées · MVP · lancement · sprint · recrutement · levée de fonds
│   ├── templates/                 department-template/ + documents/ (PRD, RFC, ADR, OKR…)
│   └── guides/                    company-building-guide · onboarding-paths · okrs · example-company
│
├── ai/                        ◀── LES RESSOURCES DES AGENTS IA ──────────────
│   ├── agents/                    107 fiches d’agents
│   │   ├── executive/             direction · cofondateur IA · CTO · CPO · COO · CFO · CMO · CRO
│   │   │                          responsables design, sciences, données, sécurité, droit et RH · chef de cabinet
│   │   └── engineering/ product/ post-launch/ design/ research/ ai-engineering/ …
│   │                              un dossier par département, chacun rattaché à son responsable
│   ├── orchestration/             noyau · agent PDG, planificateur, moteurs et évaluateurs
│   └── memory/                    14 types de mémoire + recherche, conservation et gestion des versions
│
├── runtime/                   ◀── LE NOYAU EXÉCUTABLE ───────────────────────
│   ├── companyos/                 registre · planification · décomposition · sélection · création d’instances
│   │                              ordonnancement · évaluation · synthèse · arborescence des agents
│   │                              fournisseurs (anthropic · openai · local · mock) · outils · mémoire
│   └── tests/                     222 tests, bibliothèque standard uniquement, aucune clé API requise
│
├── starter-kits/              ◀── CHOISISSEZ VOTRE TYPE D’ENTREPRISE ───────
│   └── ai-startup/ saas/ developer-tools/ enterprise-b2b/ marketplace/
│       consumer-app/ robotics/ drone/ embedded/ iot/ research-lab/
│
├── scripts/                       outils de CI pour la documentation · check-links.py, check-structure.py
├── .github/                       modèles de tickets et de PR, vie de la communauté et workflows de CI
│
└── README.md  CUSTOMIZE.md  STRUCTURE.md  GLOSSARY.md
    CONTRIBUTING.md  CHANGELOG.md  ROADMAP.md  LICENSE  NOTICE
```

---

## Sommaire

- [Personnaliser Company OS](#personnaliser-company-os) · [Arborescence des dossiers](#arborescence-des-dossiers)
- [Premiers pas](#premiers-pas) · [Documents de référence et conventions](#documents-de-référence-et-conventions)
- [handbook/ pour les équipes](#handbook-pour-les-équipes)
- [ai/ pour les agents IA](#ai-pour-les-agents-ia)
- [Le parcours des fondateurs](#le-parcours-des-fondateurs) · idée → validation → développement → lancement → vente → levée de fonds → croissance
- [Kits de démarrage](#kits-de-démarrage) · [Automatisation](#automatisation)
- [Principes de conception](#principes-de-conception) · [Contribuer](#contribuer-au-projet-et-lenrichir) · [Licence](#licence)

---

## Premiers pas

1. **Vous créez votre première entreprise ?** Le **[guide de création d’entreprise](handbook/guides/company-building-guide.md)** présente les compétences à acquérir et toutes les étapes pour créer et gérer une entreprise.
2. **Vous souhaitez adapter Company OS à votre entreprise ?** Suivez les instructions de **[CUSTOMIZE.md](CUSTOMIZE.md)**.
3. **Vous mettez Company OS en place ?** Commencez par [l’identité de l’entreprise](handbook/company/README.md) → [la gouvernance](handbook/governance/README.md) → [le noyau](ai/orchestration/README.md) et [la mémoire](ai/memory/README.md).
4. **Vous avez un type d’entreprise en tête ?** Choisissez un [kit de démarrage](#kits-de-démarrage).

> Chaque dossier possède un fichier `README.md` qui en répertorie le contenu. Cette page sert d’index général. Suivez les liens vers les index des différentes rubriques pour en consulter le détail.

## Documents de référence et conventions

| Fichier | Objet |
|---|---|
| [CUSTOMIZE.md](CUSTOMIZE.md) | Personnalisation du dépôt |
| [STRUCTURE.md](STRUCTURE.md) | Plan du dépôt et conventions de nommage et de rédaction |
| [GLOSSARY.md](GLOSSARY.md) | Vocabulaire commun |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Ajout de départements, d’agents et de documents |
| [CHANGELOG.md](CHANGELOG.md) · [ROADMAP.md](ROADMAP.md) | Dernières modifications et prochaines étapes |
| [LICENSE](LICENSE) | Apache 2.0 |
| [NOTICE](NOTICE) | Mention de l’auteur à conserver en cas de partage |

---

## handbook/ pour les équipes

Consultez l’index complet dans **[handbook/README.md](handbook/README.md)**.

| Rubrique | Contenu |
|---|---|
| [company/](handbook/company/README.md) | [mission](handbook/company/mission.md) · [vision](handbook/company/vision.md) · [principes](handbook/company/principles.md) · [structure](handbook/company/structure.md) · [rôles](handbook/company/roles.md) |
| [governance/](handbook/governance/README.md) | [cadre de décision](handbook/governance/decision-framework.md) · [contrôles qualité](handbook/governance/quality-gates.md) · [règles de communication](handbook/governance/communication-rules.md) · [critères de fin de tâche](handbook/governance/definition-of-done.md) · [gestion des échecs](handbook/governance/failure-handling.md) |
| [workflows/](handbook/workflows/README.md) | [Cycle de développement logiciel (SDLC)](handbook/workflows/sdlc.md) en 20 phases |
| [standards/](handbook/standards/README.md) | Index de toutes les normes communes à l’entreprise |
| [templates/](handbook/templates/README.md) | [modèle de département](handbook/templates/department-template/) · 17 [modèles de documents](handbook/templates/documents/README.md) dont [PRD](handbook/templates/documents/prd.md) · [RFC](handbook/templates/documents/rfc.md) · [ADR](handbook/templates/documents/adr.md) · [rapport d’incident](handbook/templates/documents/incident-report.md) · [revue de sécurité](handbook/templates/documents/security-review.md) · [liste de contrôle avant publication](handbook/templates/documents/release-checklist.md) · [OKR](handbook/templates/documents/okr.md) · [fiche de synthèse](handbook/templates/documents/one-pager.md) · [lettre d’offre d’emploi](handbook/templates/documents/offer-letter.md) · [contrat de travail](handbook/templates/documents/employment-agreement.md) · [point d’étape pour le conseil d’administration](handbook/templates/documents/board-update.md) · [proposition commerciale](handbook/templates/documents/sales-proposal.md) · [QBR](handbook/templates/documents/qbr.md) · [DPA](handbook/templates/documents/dpa.md) |
| [playbooks/](handbook/playbooks/README.md) | [recherche d’idées](handbook/playbooks/brainstorming-ideas.md) · [validation d’une idée](handbook/playbooks/validating-an-idea.md) · [développement d’un MVP](handbook/playbooks/building-an-mvp.md) · [lancement d’un produit](handbook/playbooks/launching-a-product.md) · [gestion d’un sprint](handbook/playbooks/running-a-sprint.md) · [recrutement d’un ingénieur](handbook/playbooks/hiring-an-engineer.md) · [présentation aux investisseurs](handbook/playbooks/pitching-to-investors.md) · [levée de fonds](handbook/playbooks/fundraising.md) · [traitement d’une réclamation client](handbook/playbooks/handling-a-customer-complaint.md) · [croissance d’une équipe](handbook/playbooks/scaling-a-team.md) · [développement international](handbook/playbooks/international-expansion.md) |
| [guides/](handbook/guides/README.md) | [guide de création d’entreprise](handbook/guides/company-building-guide.md) · [parcours d’intégration](handbook/guides/onboarding-paths.md) · [OKR](handbook/guides/okrs.md) · [exemple détaillé](handbook/guides/example-company.md) |

### Départements (20)

Consultez l’index complet dans **[handbook/departments/README.md](handbook/departments/README.md)**.

| Département | Responsabilités |
|---|---|
| [engineering/](handbook/departments/engineering/README.md) | Développement de logiciels faciles à maintenir, testés et sécurisés, normes, revue de code et livraison |
| [product/](handbook/departments/product/README.md) | Choix du *bon* produit, exploration des besoins, PRD, priorités, feuille de route et adéquation produit-marché (PMF) |
| [post-launch/](handbook/departments/post-launch/README.md) | Fiabilité après la mise en production, supervision, incidents, maintenance, [dette technique](handbook/departments/post-launch/technical-debt/) et fin de vie (EOL) |
| [design/](handbook/departments/design/README.md) | Conception d’expériences intuitives et accessibles, [système de design](handbook/departments/design/design-system.md) |
| [research/](handbook/departments/research/README.md) | Choix des prochains projets, [recherche d’idées](handbook/departments/research/ideation.md), [maturité technologique (TRL)](handbook/departments/research/technology-readiness.md) et [évaluation des opportunités](handbook/departments/research/opportunity-scoring.md) |
| [ai-engineering/](handbook/departments/ai-engineering/README.md) | Développement de produits d’IA, RAG, [évaluation](handbook/departments/ai-engineering/evaluation-and-testing.md), [normes de rédaction des prompts](handbook/departments/ai-engineering/prompt-engineering.md) et [sécurité de l’IA](handbook/departments/ai-engineering/ai-security.md) |
| [strategy/](handbook/departments/strategy/README.md) | Développement de l’entreprise, [cycle de vie](handbook/departments/strategy/startup-lifecycle.md), [marché](handbook/departments/strategy/market-analysis.md), [modèle économique](handbook/departments/strategy/business-model.md) et [rentabilité unitaire](handbook/departments/strategy/unit-economics.md) |
| [security/](handbook/departments/security/README.md) | Modélisation des menaces, tests d’intrusion, gestion des vulnérabilités, conformité et protection de la vie privée |
| [devops/](handbook/departments/devops/README.md) | CI/CD, infrastructure sous forme de code, gestion des versions et fiabilité (DORA/SRE) |
| [finance/](handbook/departments/finance/README.md) | Prévisions, budget, comptabilité, facturation, autonomie de trésorerie et coûts |
| [legal/](handbook/departments/legal/README.md) | Contrats, propriété intellectuelle, conformité, protection de la vie privée et conditions générales |
| [hr/](handbook/departments/hr/README.md) | Recrutement, intégration, évaluation des performances et culture d’entreprise |
| [operations/](handbook/departments/operations/README.md) | Rythme de travail, gestion de projet, processus, gestion des fournisseurs et des connaissances |
| [marketing/](handbook/departments/marketing/README.md) | Positionnement, contenu, référencement (SEO), marque, croissance et [psychologie](handbook/departments/marketing/psychology.md) |
| [sales/](handbook/departments/sales/README.md) | [Méthode de vente](handbook/departments/sales/methodology.md), [psychologie des acheteurs](handbook/departments/sales/psychology.md) et [canaux de vente](handbook/departments/sales/channels.md) |
| [customer-success/](handbook/departments/customer-success/README.md) | Intégration des clients, évaluation de la relation client, fidélisation et développement des comptes |
| [data/](handbook/departments/data/README.md) | Pipelines de données, gestion des indicateurs, analyse et gouvernance |
| [documentation/](handbook/departments/documentation/README.md) | Documentation des produits et des API, base de connaissances et mise à jour des contenus |
| [hardware/](handbook/departments/hardware/README.md) | Micrologiciels, électronique, mécanique et essais des produits physiques |
| [investor-relations/](handbook/departments/investor-relations/README.md) | Information des investisseurs, gouvernance du conseil d’administration et tableau de capitalisation |

---

## ai/ pour les agents IA

Consultez l’index complet dans **[ai/README.md](ai/README.md)**.

| Rubrique | Contenu |
|---|---|
| [agents/](ai/agents/README.md) | Registre des **107 fiches d’agents** et [modèle de fiche en 11 sections](ai/agents/agent-template.md) |
| [agents/executive/](ai/agents/executive/README.md) | **Équipe de direction composée d’agents IA** · [cofondateur IA](ai/agents/executive/ai-cofounder-agent.md) · [CTO](ai/agents/executive/cto-agent.md) · [CPO](ai/agents/executive/cpo-agent.md) · [COO](ai/agents/executive/coo-agent.md) · [CFO](ai/agents/executive/cfo-agent.md) · [CRO](ai/agents/executive/cro-agent.md) · [CMO](ai/agents/executive/cmo-agent.md) · [directeur du design](ai/agents/executive/chief-designer-agent.md) · [directeur scientifique](ai/agents/executive/chief-scientist-agent.md) · [CDO](ai/agents/executive/chief-data-officer-agent.md) · [CSO](ai/agents/executive/chief-security-officer-agent.md) · [CLO](ai/agents/executive/chief-legal-officer-agent.md) · [CPeO](ai/agents/executive/chief-people-officer-agent.md) · [chef de cabinet](ai/agents/executive/chief-of-staff-agent.md) |
| [orchestration/](ai/orchestration/README.md) | [agent PDG](ai/orchestration/ceo-agent.md) · [planificateur](ai/orchestration/planner.md) · [module de décomposition des tâches](ai/orchestration/task-decomposer.md) · [coordinateur](ai/orchestration/coordinator.md) · [évaluateur](ai/orchestration/reviewer.md) · évaluateurs spécialisés en [assurance qualité](ai/orchestration/qa-reviewer.md), [sécurité](ai/orchestration/security-reviewer.md) et [documentation](ai/orchestration/documentation-reviewer.md) · moteurs d’[approbation](ai/orchestration/approval-engine.md), d’[exécution](ai/orchestration/execution-engine.md) et d’[amélioration continue](ai/orchestration/continuous-improvement-engine.md) · [cycle de vie](ai/orchestration/execution-lifecycle.md) |
| [memory/](ai/memory/README.md) | 14 types de mémoire (session → entreprise, projet, client, décision, [retours d’expérience](ai/memory/lessons-learned.md), [prompts](ai/memory/prompt-memory.md), [base de connaissances](ai/memory/knowledge-base.md)…) · [contexte](ai/memory/context-management.md) · [recherche](ai/memory/retrieval.md) · [conservation et gestion des versions](ai/memory/retention-and-versioning.md) |

> Le dossier `ai/` décrit les **équipes d’agents IA**. Le dossier [handbook/departments/ai-engineering/](handbook/departments/ai-engineering/README.md) traite de **l’ingénierie** des produits d’IA.

---

## Le parcours des fondateurs

Retrouvez les documents utiles à chaque étape de la vie d’une entreprise. Le [guide de création d’entreprise](handbook/guides/company-building-guide.md) décrit l’ensemble du parcours.

| Étape | Ressources |
|---|---|
| **0 · Trouver des idées** | [recherche d’idées](handbook/departments/research/ideation.md) · [guide pratique](handbook/playbooks/brainstorming-ideas.md) |
| **1 · Valider l’idée** | [validation d’une idée](handbook/departments/strategy/idea-validation.md) · [exploration des besoins](handbook/departments/product/discovery.md) · [guide pratique](handbook/playbooks/validating-an-idea.md) |
| **2 · Évaluer et classer les pistes** | [maturité technologique (TRL)](handbook/departments/research/technology-readiness.md) · [évaluation des opportunités](handbook/departments/research/opportunity-scoring.md) · [analyse du marché](handbook/departments/strategy/market-analysis.md) |
| **3 · Définir le modèle économique** | [modèle économique et tarification](handbook/departments/strategy/business-model.md) · [rentabilité unitaire](handbook/departments/strategy/unit-economics.md) |
| **4 · Développer le produit** | [SDLC](handbook/workflows/sdlc.md) · [guide pratique du MVP](handbook/playbooks/building-an-mvp.md) · [ingénierie](handbook/departments/engineering/README.md) · [design](handbook/departments/design/README.md) |
| **5 · Lancer le produit** | [guide pratique du lancement](handbook/playbooks/launching-a-product.md) · [gestion des versions](handbook/departments/post-launch/release-management.md) |
| **6 · Vendre** | [méthode de vente](handbook/departments/sales/methodology.md) · [psychologie des acheteurs](handbook/departments/sales/psychology.md) · [canaux de vente](handbook/departments/sales/channels.md) · [stratégie de mise sur le marché (GTM)](handbook/departments/strategy/go-to-market.md) |
| **7 · Lever des fonds** | [présentation du projet](handbook/departments/strategy/pitching.md) · [recherche d’investisseurs](handbook/departments/strategy/finding-investors.md) · [guide pratique de la levée de fonds](handbook/playbooks/fundraising.md) |
| **8 · Gérer et développer l’entreprise** | [rythme de travail](handbook/guides/company-building-guide.md) · [OKR](handbook/guides/okrs.md) · [amélioration continue](handbook/departments/post-launch/continuous-improvement.md) |

---

## Kits de démarrage

Chaque kit reprend les bases de Company OS et y ajoute les pratiques propres à un type d’entreprise. Retrouvez les configurations disponibles dans [starter-kits/](starter-kits/README.md).

[ai-startup](starter-kits/ai-startup/) · [saas](starter-kits/saas/) · [developer-tools](starter-kits/developer-tools/) · [enterprise-b2b](starter-kits/enterprise-b2b/) · [marketplace](starter-kits/marketplace/) · [consumer-app](starter-kits/consumer-app/) · [robotics](starter-kits/robotics/) · [drone](starter-kits/drone/) · [embedded](starter-kits/embedded/) · [iot](starter-kits/iot/) · [research-lab](starter-kits/research-lab/) · [fintech](starter-kits/fintech/) · [healthtech](starter-kits/healthtech/) · [climate-tech](starter-kits/climate-tech/) · [gaming](starter-kits/gaming/) · [edtech](starter-kits/edtech/)

## Automatisation

| Script | Fonction |
|---|---|
| [scripts/scaffold.py](scripts/scaffold.py) | Crée la structure d’un département ou d’un agent à partir des modèles |
| [scripts/check-links.py](scripts/check-links.py) | Vérifie que chaque lien interne mène à une cible existante |
| [scripts/check-structure.py](scripts/check-structure.py) | Vérifie la conformité des départements et des fiches d’agents |
| [scripts/check-conventions.py](scripts/check-conventions.py) | Vérifie que chaque dossier possède un index et que les documents ne contiennent aucun texte de remplissage |

L’intégration continue exécute ces trois vérifications à chaque envoi de commits et à chaque PR.
Le dossier [.github/](.github/) contient les workflows de CI, les modèles de tickets et de PR, le code de
conduite, la politique de sécurité, les informations sur l’assistance et le financement, ainsi qu’un robot
qui gère les tickets inactifs.

---

## Principes de conception

- **Deux volets distincts**. Le dossier [handbook/](handbook/README.md) s’adresse aux équipes et [ai/](ai/README.md) aux agents IA. Cette séparation permet de savoir d’emblée où apporter les modifications.
- **Un système modulaire adapté à tous les secteurs**. Company OS couvre le SaaS, l’IA, la robotique, les systèmes embarqués, l’Internet des objets, le matériel, les drones, la santé, les technologies financières et climatiques, les laboratoires de recherche, les outils de développement et les produits destinés au grand public ou aux entreprises.
- **Une structure uniforme**. Chaque département suit la [structure standard](STRUCTURE.md#standard-department-structure) et chaque agent utilise le [modèle de fiche standard](ai/agents/agent-template.md). Ces repères communs facilitent l’extension du système.
- **Préférer les faits aux suppositions, raisonner à partir des principes fondamentaux et créer de la valeur à long terme**. Consultez [handbook/company/principles.md](handbook/company/principles.md).
- **Des documents prêts à l’emploi**. Chaque document répond à un besoin concret et ne contient aucun texte de remplissage.

---

## Contribuer au projet et l’enrichir

Pour ajouter un département, copiez [handbook/templates/department-template/](handbook/templates/department-template/)
et complétez les fichiers. Pour ajouter un agent, copiez [ai/agents/agent-template.md](ai/agents/agent-template.md).
Exécutez `python scripts/check-links.py` et `python scripts/check-structure.py` avant d’ouvrir une PR.
Consultez [CONTRIBUTING.md](CONTRIBUTING.md) pour connaître toutes les conventions ou choisissez un
[ticket pour une première contribution](https://github.com/rojenwai/CompanyOS/labels/good%20first%20issue).

Si Company OS vous est utile, donnez une étoile au dépôt pour aider d’autres fondateurs à le découvrir.

> À l’origine de ce dépôt, un seul fichier regroupait tout le manuel de fonctionnement. Son contenu
> a été réparti selon la structure présentée ci-dessus. Vous pouvez retrouver le texte intégral dans
> l’historique Git (fichier `README.md` avant la réorganisation).

---

## Autres projets du même auteur

- Avec [SimuLab](https://github.com/rojenwai/simulab-sandbox), écrivez quelques règles et regardez un monde prendre vie dans votre navigateur.
- [Astralis](https://github.com/rojenwai/astralis-universe) transforme des événements cosmiques réels en créations visuelles et musicales en temps réel.

---

## Crédits

[Rojen Wairokpam](https://github.com/rojenwai) a créé, conçu et développé Company OS.

---

## Licence

Company OS est distribué sous [licence Apache 2.0](LICENSE). Vous pouvez librement le cloner, l’adapter et l’utiliser à des fins commerciales. Si vous le partagez ou vous en servez comme base pour vos projets, conservez les fichiers [LICENSE](LICENSE) et [NOTICE](NOTICE) qui mentionnent l’auteur d’origine.

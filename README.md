# SDV-Pr_26 — Plateforme e-commerce materielsgaming.com

> Projet d'études **B3 Systèmes & Réseaux** · Sup de Vinci · promotion 2026-2027
> Mise en situation professionnelle pour la certification **RNCP38478**

![Statut](https://img.shields.io/badge/statut-cadrage-blue)
![Licence stack](https://img.shields.io/badge/stack-100%25%20logiciels%20libres-green)
![Hébergement](https://img.shields.io/badge/h%C3%A9bergement-on--premise-orange)
![RGPD](https://img.shields.io/badge/RGPD-conforme-success)

---

## Sommaire

- [Le contexte](#le-contexte)
- [Objectifs](#objectifs)
- [Besoins](#besoins)
- [Stack technique](#stack-technique)
- [Architecture cible](#architecture-cible)
- [Sécurité et conformité](#sécurité-et-conformité)
- [Planning et jalons](#planning-et-jalons)
- [Évaluation RNCP38478](#évaluation-rncp38478)
- [Organisation du dépôt](#organisation-du-dépôt)
- [Environnement agentique (OpenCode)](#environnement-agentique-opencode)
- [Équipe](#équipe)

---

## Le contexte

| | |
| --- | --- |
| **Prestataire** | Devincilab (devincilab.fr) — équipe de 2 à 5 personnes |
| **Client** | materielsgaming.com — grossiste et détaillant de matériel informatique, gaming, GPU et mini-datacenters IA |
| **Cibles clientes** | Gamers et particuliers · entreprises IA (GPU pro A100/H100) · PME voulant leur propre mini data-center on-premise |
| **Durée** | Septembre 2026 → juin 2027 (~10 mois, 40 semaines) |
| **Positionnement** | Souveraineté numérique, indépendance vis-à-vis d'AWS/Azure/GCP, stack entièrement libre et auto-hébergée, conformité RGPD |

**Mission :** concevoir, piloter et déployer la plateforme e-commerce **B2B + B2C** de materielsgaming.com
sur une infrastructure cloud **on-premise** entièrement en logiciels libres, sécurisée et conforme au RGPD,
avec un environnement d'exploitation complet (IaC, monitoring, supervision, sécurité).

## Objectifs

1. Développer la plateforme e-commerce complète (catalogue, panier, commandes, administration).
2. Déployer l'infrastructure on-premise en logiciels libres (k3s, MySQL, EFK), surveillée et sécurisée.
3. Mettre en place une politique de sécurité documentée et la conformité RGPD.
4. Justifier les choix par une étude comparée cloud public vs on-premise (coûts, souveraineté).
5. Produire les preuves attendues par la grille d'évaluation RNCP38478.

## Besoins

### Fonctionnels

- E-commerce B2B + B2C multi-catégories (gaming, IA pro, mini data-center)
- Panier, commandes et paiement sécurisé
- Authentification multi-rôles : client, pro, admin
- Gestion des stocks et des approvisionnements
- Recherche avancée de produits et tableau de bord d'administration

### Non fonctionnels

- Disponibilité **99,9 %** (SLA) et temps de réponse **< 200 ms**
- Sécurité : sessions signées, hachage **Argon2**, journalisation EFK
- Scalabilité pour les pics de ventes (Black Friday)
- Conformité RGPD, données hébergées 100 % en local
- Aucune licence propriétaire ni dépendance à un cloud externe

## Stack technique

Toute la stack est sous licence libre (OSI) ; un audit de licences fait partie des livrables.

| Couche | Technologies | Licences |
| --- | --- | --- |
| **Application** | FastAPI (Python) · Tailwind CSS (exécutable autonome, sans Node) · JavaScript vanilla · sessions FastAPI + Argon2 · SQLAlchemy, Alembic, PyMySQL, Pydantic | MIT / BSD |
| **Données** | MySQL 8 Community · InnoDB Cluster 3 nœuds (Group Replication, MySQL Shell, MySQL Router) · sauvegardes mysqldump, binlogs, XtraBackup, Restic | GPLv2 / BSD |
| **Orchestration & déploiement** | k3s (Kubernetes) + containerd · Docker Engine (CI et build d'images uniquement) · Nginx Ingress Controller en DaemonSet · cert-manager · Ansible + ansible-vault · GitLab CE Omnibus + Runner hors cluster | Apache 2.0 / GPLv3 / MIT |
| **Journalisation & supervision** | Fluent Bit · Elasticsearch + Kibana (AGPLv3 depuis 8.16) · Prometheus · Grafana · Alertmanager | Apache 2.0 / AGPLv3 |
| **Sécurité** | Trivy · UFW · Fail2ban · OpenBao hors cluster | Apache 2.0 / GPL / MPL 2.0 |

> **Pourquoi l'auto-hébergement ?** Le TCO sur 3 ans est estimé à **~26 000 €**, contre **31 000 à 35 000 €**
> sur AWS/Azure, avec en plus la souveraineté totale des données et l'absence de dépendance fournisseur.

## Architecture cible

```mermaid
flowchart TB
    U([Clients B2C / B2B / Admin]) -->|HTTPS · TLS cert-manager| ING

    subgraph K3S["Cluster k3s — 3 nœuds"]
        ING["Entrée<br/>Nginx Ingress (DaemonSet)"]
        APP["Application<br/>FastAPI · Tailwind · JS vanilla"]
        ING --> APP
    end

    subgraph DATA["Données"]
        ROUTER["MySQL Router"]
        DB[("MySQL 8 InnoDB Cluster<br/>3 nœuds")]
        ROUTER --> DB
    end

    APP --> ROUTER

    subgraph OPS["Exploitation (hors cluster)"]
        GIT["GitLab CE + Runner<br/>tests · build · scan Trivy"]
        EFK["Fluent Bit → Elasticsearch → Kibana"]
        MON["Prometheus · Grafana · Alertmanager"]
        BAO["OpenBao (secrets)"]
    end

    GIT -->|déploiement| K3S
    K3S -.->|logs| EFK
    K3S -.->|métriques| MON
    BAO -.->|secrets| APP
```

**Segmentation réseau**

- **Entrée** : Nginx Ingress en DaemonSet, cert-manager
- **Application** : FastAPI, Tailwind CSS, JavaScript vanilla
- **Données** : MySQL 8 Community, InnoDB Cluster, MySQL Router
- **Exploitation** : GitLab CE, EFK, Prometheus, Grafana, OpenBao

**Parc et haute disponibilité**

- Trois serveurs par équipe et une baie de stockage partagée
- Trois nœuds k3s pour la reprise sur panne, trois nœuds MySQL pour le quorum, bascule via MySQL Router
- Entrée sur les trois nœuds sans adresse virtuelle : bascule par DNS et reprise côté client (non instantanée)
- CI/CD : GitLab CE et son Runner hors cluster (tests, construction d'images, scan Trivy)

## Sécurité et conformité

### RGPD

- Registre des traitements, gestion du consentement, DPO désigné
- Droits des utilisateurs exposés via l'API (accès, effacement, portabilité…)
- Chiffrement en transit (TLS via cert-manager et une autorité de certification interne)
- Journalisation EFK avec une rétention bornée

### Politique de sécurité (ISO 27001 / 27005)

- **Accès** : rôles applicatifs FastAPI, sessions signées, moindre privilège
- **Réseau** : UFW et Fail2ban, réseau interne du LAB
- **Outillage** : Trivy, UFW, Fail2ban, OpenBao hors cluster
- **Risques** : grille R01 à R10 chiffrée (menace → impact → contre-mesure)

## Planning et jalons

```mermaid
gantt
    title Planning du projet (sept. 2026 → juin 2027)
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    section Cadrage
    Besoins, CdC, veille, architecture :a1, 2026-09-01, 2026-10-31
    section Planification
    Gantt, ressources, risques, SLA     :a2, 2026-11-01, 2026-11-30
    section Développement
    FastAPI, Tailwind, k3s, Docker, tests :a3, 2026-12-01, 2027-02-28
    section Infra & sécurité
    Ansible, UFW, Trivy, EFK            :a4, 2027-03-01, 2027-04-30
    section On-prem & migration
    Déploiement, comparatif, données    :a5, 2027-05-01, 2027-05-31
    section Finalisation
    Tests, documentation, soutenance    :a6, 2027-06-01, 2027-06-30
```

| Phase | Période | Focus | Jalons |
| --- | --- | --- | --- |
| Cadrage | Sept. – oct. | Analyse des besoins, CdC, veille, architecture | **J0** entretien client · **J1** CdC validé |
| Planification | Nov. | Gantt, ressources, risques, SLA, équipe | **J2** planning validé |
| Développement | Déc. – fév. | FastAPI, Tailwind, k3s et Docker, tests | **J3** MVP · **J4** application complète |
| Infra & sécurité | Mars – avr. | Ansible, UFW, Trivy, EFK | **J5** infrastructure sécurisée |
| On-prem & migration | Mai | Déploiement, comparatif, données | **J6** migration testée |
| Finalisation | Juin | Tests, documentation, soutenance, client | **J7** livraison finale |

## Évaluation RNCP38478

Le projet est évalué par **preuves** : 25 compétences officielles, 40 indicateurs à 0,5 point chacun
(/20, plus 2 points de bonus). Un indicateur n'est validé que si la **preuve** est fournie **et**
accompagnée d'un **argumentaire** qui la relie à la compétence visée.

| Bloc | Intitulé | Compétences | Indicateurs | Points | Modalité |
| --- | --- | :---: | :---: | :---: | --- |
| **BC01** | Piloter un projet informatique | 8 | 10 | 5,0 | Écrit |
| **BC02** | Coordonner une équipe projet | 5 | 8 | 4,0 | Oral |
| **BC03** | Superviser la mise en œuvre d'un projet informatique | 8 | 12 | 6,0 | Écrit |
| **BC04** | Orchestrer l'infrastructure cloud | 4 | 10 | 5,0 | Pratique |
| | **Total** | **25** | **40** | **20,0** | |

Bonus : qualité du support de présentation (+1) et qualité de l'oral (+1).

> Ce dépôt GitHub sert lui-même de preuve (BC04.9 : au moins 5 commits sur au moins 3 dates différentes ;
> BC02.1 : au moins 5 tickets GitHub ; BC03.8 : documentation du dépôt).

## Organisation du dépôt

```
SDV-Pr_26/
├── README.md                 ce fichier
├── suivi.json                suivi des tâches, décisions et journal horodaté
├── docs/
│   └── cdc/                  cahier des charges, contexte projet et annexes
└── .opencode/                environnement agentique (agents + skills)
    ├── opencode.json
    ├── agents/               orchestrator, dev, reviewer
    └── skills/               web-app-conventions, code-review-web, suivi-taches
```

Les dossiers de code applicatif, d'IaC (Ansible, manifestes k3s) et de documentation technique
seront ajoutés au fil des phases du projet.

## Environnement agentique (OpenCode)

Le développement est assisté par une chaîne d'agents [OpenCode](https://opencode.ai) qui fonctionne
uniquement avec le modèle gratuit `opencode/big-pickle`.

| Agent | Rôle | Droits |
| --- | --- | --- |
| `orchestrator` | Cadre le CdC, découpe en tâches, pilote et tient le suivi | Lit tout, écrit uniquement `suivi.json`, lance `dev` et `reviewer` |
| `dev` | Implémente une tâche, la teste et rend un rapport | Écrit dans le projet (sauf `suivi.json` et `.env`) |
| `reviewer` | Audite le travail et rend un verdict `PASS` / `CHANGES_REQUESTED` | Lecture seule, plus tests, lint et build |

```
orchestrator → cadrage → tâches dans suivi.json
             → dev (brief autosuffisant)
             → reviewer (périmètre du diff)
             → CHANGES_REQUESTED ? retour à dev (3 cycles max)
             → PASS → tâche done → suivi.json mis à jour
```

Pour reprendre le travail : ouvrir une session OpenCode dans `SDV-Pr_26/` (l'orchestrateur est
l'agent par défaut), puis dire « Reprends le projet ». Le détail est dans [`.opencode/README.md`](.opencode/README.md).

## Équipe

**Devincilab** — B3 Systèmes & Réseaux, Sup de Vinci

| Membre | Rôle |
| --- | --- |
| _À compléter_ | Chef de projet |
| _À compléter_ | Développeur·se |
| _À compléter_ | Administrateur·rice systèmes & réseaux |

---

<sub>Projet pédagogique réalisé dans le cadre du titre RNCP38478 — Sup de Vinci, 2026-2027.</sub>

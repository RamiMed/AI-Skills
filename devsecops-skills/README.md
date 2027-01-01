# DevSecOps Skills

14 skills DevOps et sécurité pour **Claude Code** et **Codex**. Un seul jeu de fichiers `SKILL.md` sert aux deux agents.

Les skills sont rédigés en anglais, mais se déclenchent aussi sur des demandes en français, et l'agent répond dans votre langue.

## Installation

### Par script

```bash
./install.sh
```

| Option | Effet |
|---|---|
| `--target claude` ou `codex` | Un seul agent (par défaut : les deux) |
| `--project DIR` | Installe dans un dépôt, à commiter pour toute l'équipe |
| `--only a,b` | Seulement ces skills |
| `--link` | Liens symboliques, pour suivre les mises à jour |
| `--dry-run`, `--list`, `--uninstall` | Simuler, lister, retirer |

| | Claude Code | Codex |
|---|---|---|
| Compte utilisateur | `~/.claude/skills` | `~/.agents/skills` |
| Dépôt | `.claude/skills` | `.agents/skills` |

Un skill du même nom que le script n'a pas installé n'est jamais modifié. Ouvrez une nouvelle session après l'installation.

### Comme plugin

Depuis ce dossier, ou en remplaçant `.` par `OWNER/REPO` une fois publié sur GitHub :

```bash
claude plugin marketplace add .
claude plugin install devsecops@devsecops-skills
```

```bash
codex plugin marketplace add .
codex plugin add devsecops@devsecops-skills
```

Choisissez le script **ou** le plugin : les deux ensemble chargeraient chaque skill deux fois.

## Utilisation

Décrivez simplement le besoin, l'agent choisit le skill. Pour en imposer un :

| | Script | Plugin |
|---|---|---|
| Claude Code | `/devsecops-audit` | `/devsecops:devsecops-audit` |
| Codex | `$devsecops-audit` | `$devsecops:devsecops-audit` |

Pour commencer : « audite ce dépôt et dis-moi quoi corriger en premier ».

## Les skills

| Skill | Usage | Inclus |
|---|---|---|
| `devsecops-audit` | Audit complet, s'appuie sur tous les autres | Inventaire, modèle de rapport |
| **DevOps** | | |
| `container-hardening` | Dockerfile, images, compose | Modèles Node, Python, Go |
| `cicd-pipelines` | GitHub Actions, GitLab CI | Auditeur de workflows, 3 pipelines |
| `kubernetes-manifests` | Manifestes, Helm, RBAC, réseau | Déploiement durci, NetworkPolicy |
| `kubernetes-troubleshooting` | Pods en erreur, 502, DNS | Collecte en lecture seule |
| `terraform-review` | « Ce plan est-il sûr ? » | Analyse des changements risqués |
| `safe-deployments` | Canary, rollback, migrations SQL | Guide PostgreSQL et MySQL |
| `observability-slo` | SLO, alertes, métriques | Générateur de règles Prometheus |
| `incident-response` | Panne, intrusion, postmortem | Procédure intrusion, modèle |
| **Sécurité** | | |
| `secrets-leaks` | Clé exposée, rotation | Scan gitleaks masqué, guide de rotation |
| `vulnerability-triage` | CVE, dépendances | Fusion Trivy, Grype, npm ; tri KEV et EPSS |
| `secure-code-review` | Failles applicatives | Points de contrôle par thème |
| `threat-modeling` | Menaces avant de construire | Modèle STRIDE |
| `cloud-iam-review` | AWS, GCP, Azure, RBAC | Auditeur de policies AWS |

## Prérequis

Python 3.9 ou plus récent, et Bash. Les scripts Python n'ont aucune dépendance et n'utilisent pas le réseau.

Facultatifs, utilisés s'ils sont présents : `gitleaks` (8.19 ou plus, nécessaire au scan de secrets), `trivy`, `grype`, `semgrep`, `hadolint`, `actionlint`, `zizmor`, `kubeconform`, `checkov`, `tflint`. Un outil absent est signalé dans la couverture de l'audit.

## Sécurité

- Les audits sont en lecture seule, et les skills demandent à l'agent d'obtenir votre accord avant toute modification en production, des droits ou de l'historique Git.
- Ces consignes guident l'agent mais ne le contraignent pas. La vraie barrière reste la configuration des permissions de Claude Code ou de Codex, et des identifiants aux droits limités.
- Une analyse sans résultat ne prouve pas l'absence de faille.

## Développement

```bash
python3 -m unittest discover -s tests
```

La version est à modifier dans les deux fichiers `plugin.json`. Pour ajouter un skill, créez `plugins/devsecops/skills/<nom>/` avec `SKILL.md` et `agents/openai.yaml`. Les tests vérifient la cohérence de l'ensemble.

Licence MIT.

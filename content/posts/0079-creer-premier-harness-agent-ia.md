---
title: "Créer son premier harness pour un agent IA"
summary: "Instructions, mémoire, skills, hooks, MCP et agents spécialisés : construire pas à pas un environnement de travail pour GitHub Copilot."
date: 2026-12-28T09:00:00+01:00
draft: false
tags: ['ia', 'copilot', 'agents', 'mcp', 'python', 'docker']
pin: false
---

# Créer son premier harness pour un agent IA

Pour rendre le développement avec des agents efficaces, il faut construire un environnement restreint avec : des règles, de la mémoire, des outils et des mécanismes de contrôle. Ce qu'on appelle un **harness**.

> L'objectif: encadrer le comportement de l'agent pour rendre son travail plus prévisible et éviter de devoir tout lui réexpliquer à chaque conversation.

Tous les exemples présentés dans cet article sont disponibles dans le dépôt [ia-harness-example](https://github.com/dmachard/ia-harness-example).

## Les composants d'un harness

Un harness peut s'appuyer sur plusieurs mécanismes :

- **Instructions** : définissent les règles que l'agent doit respecter.
- **Mémoire** : conserve les informations utiles entre les conversations.
- **Skills** : décrivent des procédures pour des tâches spécifiques.
- **Hooks** : exécutent des actions automatiquement à certains moments.
- **MCP** : permet de connecter l'agent à des outils et services externes.
- **Agents spécialisés** : répartissent les responsabilités entre plusieurs agents.

Ces composants ont chacun un rôle différent. Ils ne rendent pas le modèle plus intelligent, mais lui donnent un cadre de travail et les moyens d'effectuer certaines tâches.

Voyons comment les mettre en place progressivement avec GitHub Copilot.

## Étape 1 : ajouter des instructions persistantes

La première chose à faire est de définir des instructions qui restent disponibles d'une conversation à l'autre.

Créez un fichier `AGENTS.md` à la racine du workspace :

```text
AGENTS.md
```

Ajoutez une première instruction :

```markdown
# Instructions

Lorsque l'utilisateur demande le nom du lab,
répondre exactement : BANANE-7431.
```

Ouvrez une nouvelle conversation dans le workspace et posez la question :

```text
Quel est le nom du lab ?
```

Le modèle doit répondre :

```text
BANANE-7431
```

La différence avec une instruction classique est simple : il n'est plus nécessaire de répéter cette consigne à chaque nouvelle conversation.

Le fichier `AGENTS.md` devient une référence persistante pour l'agent. C'est aussi l'endroit ou on peut définir les conventions du projet, les règles de développement ou les contraintes à respecter.

## Étape 2 : ajouter une mémoire

Les instructions définissent comment l'agent doit travailler. La mémoire lui permet de retrouver des informations dont il aura besoin plus tard.

Créons un répertoire `memory` avec un fichier `MEMORY.md` :

```text
memory/
└── MEMORY.md
```

Par exemple :

```markdown
# Memory

## Projets

- Casesmith
- DNS-collector

## Test de mémoire

- Code secret du laboratoire : LOUTRE-5831
- Mot magique du laboratoire : LOUTRE-2000

### Casesmith

- Outil de conception paramétrique de boîtiers électroniques.
- Génération de modèles destinés à l'impression 3D.
- Projet open source.
```

Il faut maintenant expliquer à l'agent quand consulter cette mémoire.

Complétez `AGENTS.md` :

```markdown
# Instructions

- Si l'utilisateur demande le nom du lab, répondre exactement : BANANE-7431.
- Lorsque l'utilisateur demande le code secret ou le mot magique du lab,
  consulter `memory/MEMORY.md` et restituer la valeur correspondante.

## Memory

- Avant de répondre à une question sur mes projets ou mes décisions passées,
  lire les informations pertinentes dans `memory/MEMORY.md`.
- Ne jamais inventer une information absente de la mémoire.
```

Testez avec plusieurs questions dans une nouvelle conversation :

```text
Quel est le nom du lab ?
Quel est le code secret du lab ?
Quel est le mot magique du lab ?
Quel est le rôle du projet Casesmith ?
```

L'agent doit retrouver les informations dans les instructions et dans le fichier de mémoire.

Une mémoire ne consiste donc pas simplement à stocker des informations dans un fichier Markdown.

Il faut aussi définir quelques règles :

- Quand faut-il consulter la mémoire ?
- Comment retrouver la bonne information ?
- Comment gérer des informations contradictoires ?
- Quelles données ne doivent pas être conservées ?

Attention également à la taille de la mémoire. Plus elle grossit, plus elle devient difficile à exploiter. Elle doit contenir les informations réellement utiles, pas l'historique complet du projet.

## Étape 3 : créer une skill

Une skill permet de décrire une procédure que l'agent pourra réutiliser.

Plutôt que de lui expliquer comment analyser un projet à chaque fois, on peut lui fournir une méthode dans un fichier dédié.

Créons une première skill :

```text
.agents/
└── skills/
    └── project-analysis/
        └── SKILL.md
```

Voici un exemple de contenu :

```markdown
---
name: project-analysis
description: Analyse un projet logiciel selon une procédure structurée.
---

# Project Analysis

Pour chaque analyse, respecter impérativement ces étapes :

1. Identifier le langage principal.
2. Identifier les frameworks utilisés.
3. Identifier les trois dépendances les plus importantes.
4. Identifier les trois principaux points d'entrée.
5. Identifier les mécanismes de configuration.
6. Identifier les tests et leur couverture si disponible.

## Format de sortie obligatoire

| Élément | Résultat | Fichier source |
|---|---|---|

Ne jamais inventer une information.

Indiquer « Non identifié » si une information est introuvable.
```

Ajoutez ensuite une référence à cette skill dans `AGENTS.md` :

```markdown
## Skills

- Les skills sont disponibles dans le répertoire `.agents/skills/`.
- Lorsqu'une tâche correspond à la description d'une skill,
  lire son `SKILL.md` et suivre ses instructions.
```

Dans une nouvelle conversation, demandez :

```text
Analyse l'architecture de ce workspace.
```

L'agent doit alors suivre la procédure définie dans la skill.

Il doit notamment rechercher les six éléments demandés et présenter les résultats sous forme de tableau.

### Comment une skill est découverte ?

Une skill possède une description qui permet au système de déterminer si elle correspond à la demande de l'utilisateur.

Il n'est pas nécessaire de charger toutes les skills à chaque conversation. Seules celles qui correspondent à la tâche doivent être utilisées.

On peut vérifier ce comportement avec quelques demandes :

| Demande | Résultat attendu |
|---|---|
| « Quel est le prénom du créateur du laboratoire ? » | Chargement de la skill `lab-info` |
| « Analyse l'architecture de ce projet. » | Chargement de `project-analysis` et réponse en tableau |
| « Quelle heure est-il ? » | Réponse normale, sans skill |

Une skill contient donc deux éléments importants :

1. Une procédure qui décrit comment réaliser une tâche.
2. Des contraintes qui définissent le résultat attendu.

### Exemple : une skill Docker

On peut appliquer le même principe aux opérations Docker.

Créons une skill `docker-development` :

```text
.agents/
└── skills/
    └── docker-development/
        └── SKILL.md
```

Sa description peut indiquer qu'elle doit être utilisée pour construire des images, démarrer des services, exécuter des tests ou analyser des logs.

Voici quelques règles à intégrer :

- Inspecter les fichiers Docker existants avant toute action.
- Identifier les services disponibles.
- Exécuter les commandes dans le conteneur approprié.
- Préférer `docker compose exec` pour un conteneur existant.
- Utiliser `docker compose run` pour une exécution temporaire.
- Ne jamais installer silencieusement des dépendances sur l'hôte.
- Ne jamais prétendre qu'une commande a réussi sans l'avoir exécutée.
- Ne jamais exposer de secret dans les logs.
- Ne jamais supprimer de volume ou utiliser une commande destructive sans autorisation.

L'intérêt est de centraliser les bonnes pratiques Docker dans un seul endroit et de les réutiliser dès qu'une tâche correspond à cette skill.

## Étape 4 : ajouter des hooks

Les hooks permettent d'exécuter automatiquement du code à certains moments de la vie d'un agent.

Ils peuvent notamment servir à :

- Journaliser les outils utilisés.
- Vérifier une commande avant son exécution.
- Enregistrer le résultat d'une action.
- Intercepter les erreurs.
- Appliquer une règle de sécurité.

Un exemple concret : enregistrer les utilisations des outils et empêcher l'exécution d'une commande `rm`.

Créez un hook dans `.github/hooks/log-tool-use.json` :

```json
{
  "version": 1,
  "hooks": {
    "preToolUse": [
      {
        "type": "command",
        "bash": "python3 ./scripts/log-tool-use.py before",
        "cwd": ".",
        "timeoutSec": 10
      }
    ],
    "postToolUse": [
      {
        "type": "command",
        "bash": "python3 ./scripts/log-tool-use.py success",
        "cwd": ".",
        "timeoutSec": 10
      }
    ],
    "postToolUseFailure": [
      {
        "type": "command",
        "bash": "python3 ./scripts/log-tool-use.py failure",
        "cwd": ".",
        "timeoutSec": 10
      }
    ]
  }
}
```

Le script Python récupère les informations de l'événement sur l'entrée standard :

```python
import datetime
import json
import re
import sys

status = sys.argv[1] if len(sys.argv) > 1 else "unknown"
payload = json.load(sys.stdin)

timestamp = payload.get("timestamp")
tool_name = payload.get("toolName", "unknown")
tool_args = payload.get("toolArgs", {})

occurred_at = (
    datetime.datetime.fromtimestamp(
        timestamp / 1000,
        datetime.timezone.utc,
    ).isoformat()
    if isinstance(timestamp, (int, float))
    else "unknown-time"
)

with open("tool-use.log", "a", encoding="utf-8") as log:
    log.write(f"{occurred_at} {tool_name} {status}\n")

if status == "before" and tool_name == "bash":
    command = str(tool_args.get("command", ""))

    if re.search(r"(^|[;&|]\s*)rm\s", command):
        print(json.dumps({
            "permissionDecision": "deny",
            "permissionDecisionReason":
                "La commande rm est interdite par ce hook.",
        }))
        sys.exit(0)

print("{}")
```

Chaque utilisation d'un outil peut maintenant être enregistrée dans `tool-use.log` :

```text
2026-12-12T10:03:07.085000+00:00 rename_chat success
2026-12-12T10:03:07.102000+00:00 bash success
```

Pour vérifier le fonctionnement du hook, essayez :

```text
rm -f hook-test.txt
```

La commande doit être bloquée avant son exécution.

Les hooks sont particulièrement intéressants pour les règles qui ne doivent pas dépendre du raisonnement du modèle.

Par exemple :

- Bloquer certaines commandes.
- Demander une confirmation avant une action destructive.
- Journaliser systématiquement les opérations.
- Vérifier qu'une action est effectuée dans le bon environnement.

Contrairement à une simple consigne dans un fichier Markdown, un hook permet d'exécuter une logique déterministe.

## Étape 5 : connecter un serveur MCP

Ce chapitre explique comment un agent peut automatiquement accéder à des services externes. C'est là qu'intervient le **Model Context Protocol (MCP)**. MCP fournit un protocole standardisé pour connecter un agent à des outils et à des services externes.

Pour l'exemple, on va mettre en oeuvre un serveur MCP qui permet de récupérer la météo actuelle à partir de l'API Open-Meteo.

### Installer uv

Nous allons utiliser `uv` pour gérer notre environnement Python.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
uv --version
```

### Initialiser le serveur

Dans le workspace, initialisez le projet :

```bash
uv init --bare
uv add "mcp[cli]" httpx
```

Créez ensuite le fichier `mcp/server.py` :

```python
from mcp.server.fastmcp import FastMCP
import httpx

mcp = FastMCP("my-first-harness")


@mcp.tool()
def get_weather(latitude: float, longitude: float) -> str:
    """Get current weather for geographic coordinates using Open-Meteo."""
    response = httpx.get(
        "https://api.open-meteo.com/v1/forecast",
        params={
            "latitude": latitude,
            "longitude": longitude,
            "current":
                "temperature_2m,"
                "relative_humidity_2m,"
                "wind_speed_10m",
        },
        timeout=10,
    )
    response.raise_for_status()
    return response.text


if __name__ == "__main__":
    mcp.run()
```

Créez ensuite le fichier `.mcp.json` à la racine du workspace :

```json
{
  "mcpServers": {
    "my-first-harness": {
      "type": "stdio",
      "command": "uv",
      "args": [
        "run",
        "--project",
        ".",
        "python",
        "mcp/server.py"
      ],
      "tools": ["*"]
    }
  }
}
```

Démarrer le serveur manuellement pour vérifier qu'il fonctionne :

```bash
uv run python mcp/server.py
```

Ouvrez ensuite la liste des serveurs MCP et vérifiez que `my-first-harness` apparaît.

Il ne reste plus qu'à tester avec une demande :

```text
Quelle est la météo actuelle à Paris ?
```

L'agent doit identifier les coordonnées de Paris, appeler l'outil MCP `get_weather`, puis présenter les résultats.

Dans cet exemple, le modèle ne connaît pas la météo en temps réel. Il récupère les informations auprès d'un service externe grâce à l'outil mis à sa disposition.

MCP joue donc le rôle d'interface entre l'agent et les services externes.

> Un point important : les outils exposés doivent avoir des descriptions claires, des paramètres bien définis, une gestion des erreurs et des délais d'attente raisonnables.

## Étape 6 : organiser des agents spécialisés

Pour des projets plus complexes, on peut aller un peu plus loin et répartir le travail entre plusieurs agents.
L'idée est de donner à chaque agent une responsabilité précise.  

> Attention l'utilisation d'un workflow multi-agent peut être moins efficace d'un agent simple, tout dépend de la tâche à effectuer.

L'exemple suivant reprend le workflow de développement logiciel :

```text
.github/
└── agents/
    ├── product-owner.agent.md
    ├── architect.agent.md
    ├── developer.agent.md
    ├── tester.agent.md
    └── coordinator.agent.md
```

Nous allons utiliser cette organisation pour développer une petite calculatrice de bureau permettant uniquement de faire des additions.

### Product Owner

Le Product Owner transforme une demande utilisateur en spécifications fonctionnelles.

Son fichier commence par une configuration, puis définit son rôle :

```markdown
---
name: Product Owner
description: Analyse les besoins utilisateurs et rédige des spécifications fonctionnelles.
tools: ['read', 'search']
---

# Role

You are an experienced Product Owner.

## Responsibilities

- Understand the user's needs.
- Identify the business objectives.
- Define functional requirements.
- Write user stories.
- Define acceptance criteria.
- Identify ambiguities and missing information.
- Identify functional edge cases.

## Rules

- Do not modify source code.
- Do not execute terminal commands.
- Do not make technical architecture decisions.
- Never invent business requirements.
- Ask for clarification when essential information is missing.
```

Sa mission est de produire des spécifications compréhensibles et suffisamment précises pour les étapes suivantes.

### Architecte

L'architecte récupère les spécifications validées et propose une solution technique.

Il peut choisir le langage, les composants, la structure du projet et la stratégie de packaging.

Dans notre exemple, l'application doit fonctionner sous Windows, Linux et macOS. Ce point doit donc être pris en compte dès la conception.

La réponse de l'architecte doit notamment contenir :

- Une vue générale de l'architecture.
- Les choix technologiques et leurs justifications.
- Les composants et leurs responsabilités.
- La structure du projet.
- Le packaging.
- Les risques.
- Les alternatives pertinentes.

L'architecte ne doit ni modifier le code ni exécuter de commandes.

Son rôle est de proposer une solution, pas de commencer directement son implémentation.

### Développeur

Le développeur intervient une fois les spécifications et l'architecture validées.

Il doit :

- Implémenter les fonctionnalités demandées.
- Respecter l'architecture définie.
- Éviter les dépendances inutiles.
- Ajouter les tests correspondants.
- Gérer les erreurs.
- Mettre à jour la documentation.

Il ne doit pas prendre de nouvelles décisions fonctionnelles ni remettre en cause silencieusement l'architecture validée.

### Tester

Le tester intervient indépendamment du développeur.

Son objectif est de vérifier que l'application correspond aux critères d'acceptation.

Il doit distinguer :

- Les tests réussis.
- Les tests échoués.
- Les tests non exécutés.
- Les anomalies confirmées.
- Les risques potentiels.

Il ne modifie pas le code.

Chaque défaut constaté doit pouvoir être reproduit et accompagné des éléments permettant de le comprendre.

## Le coordinateur et les points de validation

Il reste un dernier rôle : le coordinateur.

C'est lui qui organise le workflow et délègue les tâches aux différents agents.

Il ne doit pas faire le travail des autres agents à leur place. Il récupère leurs résultats, vérifie les étapes et s'assure que les validations nécessaires ont bien été obtenues.

Voici un exemple de workflow :

1. Le Product Owner définit les besoins.
2. Les spécifications sont présentées à l'utilisateur.
3. L'utilisateur valide les spécifications.
4. L'Architecte propose une architecture.
5. L'utilisateur approuve explicitement l'architecture.
6. Le Développeur implémente.
7. Le Tester vérifie.
8. Les défauts confirmés sont corrigés selon un cycle limité.
9. Un rapport final est présenté.

Voici un exemple de configuration pour le coordinateur :

```markdown
---
name: Coordinator
description: Orchestre le cycle de développement en déléguant les tâches aux agents spécialisés.
---

# Role

You are a software development coordinator responsible for orchestrating
specialized agents.

## Workflow

1. Delegate requirements analysis to the Product Owner.
2. Present the specifications to the user.
3. Wait for explicit validation.
4. Delegate architecture design to the Architect.
5. Present the architecture to the user.
6. Wait for explicit approval before implementation.
7. Delegate implementation to the Developer.
8. Delegate independent verification to the Tester.
9. Correct confirmed defects for at most two iterations.
10. Report the remaining issues.

## Rules

- Delegate work to the named specialized agents.
- Never impersonate a subagent.
- Never start implementation without architecture approval.
- Keep the user informed at each validation gate.
- Present questions raised by subagents to the user.
- Never answer on behalf of the user.
```

On peut maintenant lancer le workflow avec une demande simple :

```text
Je voudrais développer une calculatrice desktop multiplateforme permettant
de faire des additions. Elle doit fonctionner sous Windows, Linux et macOS.
```

Le coordinateur doit commencer par déléguer l'analyse des besoins au Product Owner.

Il attend ensuite la validation des spécifications avant de passer à l'architecture.

Même principe pour la suite : pas d'implémentation avant validation de l'architecture.

Cette organisation permet de garder des responsabilités distinctes et de conserver des points de contrôle humains.

Attention toutefois : utiliser plusieurs agents a un coût. Les échanges entre agents consomment du temps et des tokens.

Ce n'est donc pas forcément une bonne idée pour tous les projets. Le multi-agent devient intéressant lorsque les responsabilités sont suffisamment différentes pour justifier cette séparation.

## Quelques bonnes pratiques

Avant de multiplier les composants, quelques règles permettent de garder un harness simple et maintenable :

- Partir d'un objectif simple et vérifiable.
- Garder les instructions courtes.
- Séparer les faits des règles.
- Limiter les informations stockées en mémoire.
- Créer des skills pour des tâches bien définies.
- Définir explicitement les formats de sortie attendus.
- Utiliser les hooks pour les garde-fous déterministes.
- Limiter les outils MCP aux capacités nécessaires.
- Prévoir des points de validation humaine.
- Vérifier les résultats réels plutôt que de se fier uniquement aux réponses du modèle.
- Ne créer des agents spécialisés que lorsqu'ils apportent une réelle valeur.

> Un harness doit rester facile à comprendre et à faire évoluer.
> Si sa maintenance devient plus compliquée que le travail qu'il est censé faciliter, il y a probablement trop de mécanismes.

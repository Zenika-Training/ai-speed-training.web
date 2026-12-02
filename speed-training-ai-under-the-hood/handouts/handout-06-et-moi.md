---
url: >-
  /ai-speed-training.web/speed-training-ai-under-the-hood/handouts/handout-06-et-moi.md
---
# Handout — Et moi dans tout ça ?

**Sous le capot : LLM, agents, harness et orchestrateurs · Zenika · fiche partie 6**

Huit niveaux d'usage des agents de code, de l'autocomplétion aux équipes d'agents, pour savoir où vous en êtes et quelle marche viser ensuite. Le cadre est celui de Bassim Eledath, « The 8 Levels of Agentic Engineering » (2026) : une grille de lecture, pas une norme ni une échelle de valeur.

## Huit niveaux, trois paliers

*Partie 6 · slide « Huit niveaux, trois paliers »*

Chaque niveau s'appuie sur les précédents.

| Niveau | Nom                        | En une phrase                                                   | Palier     |
| ------ | -------------------------- | --------------------------------------------------------------- | ---------- |
| 1      | Autocomplétion             | l'IA termine la ligne ou le bloc commencé                       | assistance |
| 2      | IDE agentique              | un agent lit le projet et modifie plusieurs fichiers            | assistance |
| 3      | Ingénierie du contexte     | on choisit ce que l'agent lit, sans rien d'inutile              | fondations |
| 4      | Ingénierie cumulative      | chaque erreur devient une règle, relue au démarrage             | fondations |
| 5      | MCP et skills              | l'agent est branché sur vos outils et vos procédures            | fondations |
| 6      | Ingénierie du harness      | tests, linters et contrôles : l'erreur revient à l'agent        | autonomie  |
| 7      | Agents en arrière-plan     | des agents asynchrones, pilotés par un orchestrateur            | autonomie  |
| 8      | Équipes d'agents autonomes | les agents se coordonnent entre eux, sans orchestrateur central | autonomie  |

## Niveaux 1 et 2 · Assistance : l'IA aide, vous pilotez

*Partie 6 · slide « Niveaux 1 et 2 · Assistance : l'IA aide, vous pilotez »*

* **Autocomplétion** : suggestions acceptées d'un Tab, sur quelques lignes. Vous restez l'auteur du code. C'est la boucle autorégressive de la partie 2, à l'état brut.
* **IDE agentique** : vous décrivez, l'agent écrit, sur une tâche complète ; le mode plan sert de garde-fou. Vous relisez le diff. C'est la boucle d'agent et le tool calling de la partie 3.

## Niveaux 3 à 5 · Fondations : contexte, mémoire, outils

*Partie 6 · slide « Niveaux 3 à 5 · Fondations : contexte, mémoire, outils »*

* **Contexte** : fichiers de règles du projet, documentation ciblée, sans bruit. Effet : une meilleure session. Voir [Ce qu'il y a dans la context window](handout-02-llm-slm#ce-qu-il-y-a-dans-la-context-window).
* **Cumulatif** : les leçons de chaque session sont consignées dans les règles du projet (AGENTS.md, CLAUDE.md), que l'agent relit au démarrage. Effet : toutes les sessions suivantes.
* **MCP et skills** : bases de données, tickets, navigateur, Git ; des procédures prêtes à l'emploi. L'agent agit, il n'écrit plus seulement. Voir [Derrière les tools](handout-03-agent#derriere-les-tools-mcp-skills-sous-agents-rag).

## Niveaux 6 à 8 · Autonomie : l'agent travaille sans vous

*Partie 6 · slide « Niveaux 6 à 8 · Autonomie : l'agent travaille sans vous »*

* **Harness** : tests, linters et contrôles automatiques ; l'erreur revient à l'agent, pas à vous. C'est ce qui rend l'autonomie fiable, et la parade au faux succès et à la boucle sans fin.
* **Arrière-plan** : travail lancé le soir, relu le matin ; un orchestrateur, plusieurs agents. Vous relisez le résultat, pas l'exécution. Prévoir un budget par tâche et une gateway.
* **Équipes d'agents** : communication d'agent à agent (A2A), sans chef d'orchestre unique. Stade encore expérimental.

## Le rôle de l'humain se déplace

*Partie 6 · slide « Le rôle de l'humain se déplace »*

| Palier           | Vous                                           | L'agent                                        |
| ---------------- | ---------------------------------------------- | ---------------------------------------------- |
| 1–2 · Assistance | écrivez et validez chaque changement           | complète, puis édite sur demande               |
| 3–5 · Fondations | préparez le contexte, les règles et les outils | travaille mieux informé, agit sur vos systèmes |
| 6–8 · Autonomie  | fixez le cap et relisez les résultats          | se vérifie, s'exécute seul, se coordonne       |

> Les niveaux 3 à 5 sont les **fondations** des niveaux 6 à 8 : sans contexte soigné ni outils bien branchés, l'autonomie amplifie les erreurs. Identifiez votre niveau actuel et investissez d'abord dans la marche suivante : pour la plupart des équipes, le contexte et les règles qui s'accumulent.

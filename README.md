# Claude Code Stack

Comment un non-développeur livre du SaaS en production avec Claude Code : config réelle, workflows réels, résultats mesurés.

Ceci n'est pas un portfolio de code. Je ne code pas — je pilote des agents IA sur des projets réels (SaaS en production, outils de données publiques) et je supervise chaque changement avant qu'il parte en prod. Ce repo documente comment.

## Philosophie

**Superviseur, pas vibe-coder.** Chaque diff est review avant merge. Aucun code ne part en prod sans que j'aie compris ce qu'il fait et pourquoi. Le rôle n'est pas d'écrire des lignes, c'est de cadrer le problème, valider les décisions d'architecture, et arbitrer les trade-offs — exactement le travail qu'on attend d'un opérateur senior, appliqué au code.

**Commits atomiques.** Un commit = un changement logique, un message clair (conventional commits), testé avant push. Pas de commits fourre-tout de fin de session.

**Méthodo avant vitesse.** Sur tout ce qui dépasse la correction triviale, la même séquence : cadrer avant de coder, découper avant d'exécuter, vérifier avant de déclarer fini.

## Méthodologie — Superpowers

La progression suivie pour toute tâche non triviale :

1. **Brainstorm** — clarifier l'intention réelle avant toute solution. Explorer les options, pas sauter sur la première.
2. **Spec** — figer ce qui doit être vrai à la fin, avant d'écrire du code.
3. **Writing plans** — découper en étapes vérifiables, avec un point de vérification par étape.
4. **Subagent-driven dev** — exécuter les étapes indépendantes en parallèle via des agents dédiés, chacun scope à sa tâche, review du diff à la sortie.

En complément : debugging systématique (reproduire avant de corriger), TDD quand c'est pertinent, et une vérification factuelle avant toute déclaration de succès (on fait tourner les tests, on ne les suppose pas verts).

## Stack — MCP en usage réel

| MCP | Rôle concret |
|---|---|
| **Supabase** | Migrations, RLS, requêtes DB directement depuis l'agent — sans changer d'onglet |
| **Vercel** | Déploiements, logs de build, variables d'environnement |
| **Stripe** | Intégration paiements / Stripe Connect, test des flux API en sandbox |
| **Sentry** | Remontée des erreurs prod pendant une session de debug |
| **GitHub** | Gestion PR/issues, contexte de repo sans quitter l'agent |
| **Playwright** | Vérification end-to-end réelle (pas de "ça devrait marcher") |
| **Context7** | Doc à jour des libs au moment de l'implémentation — évite le code basé sur une API obsolète |
| **Serena** | Navigation et édition sémantique du code (LSP), utile sur une base qui grossit |
| **Obsidian** | Interface avec le vault de connaissance (voir [docs/vault.md](docs/vault.md)) |

Détail de configuration (sans secrets) : [docs/mcp-setup.md](docs/mcp-setup.md).

## Résultats mesurés

Sur un SaaS en production (mise en relation, paiements intégrés) :

- **LCP mobile : 9,2s → 2,2s**
- **TBT : -96 %**
- **26 policies RLS auditées et corrigées** (isolation des données par utilisateur, table par table)
- **Intégration Stripe Connect testée end-to-end** (onboarding, paiement, payout en sandbox)

Détail des workflows qui ont produit ces résultats : [docs/workflows.md](docs/workflows.md).

## Structure de ce repo

```
README.md           — ce fichier
docs/mcp-setup.md    — chaque MCP, son rôle, sans secrets
docs/workflows.md    — 3 patterns de travail documentés en détail
docs/vault.md        — méthode de vault de connaissance (pattern Karpathy)
```

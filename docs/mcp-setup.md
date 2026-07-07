# Configuration MCP

Les serveurs MCP connectés à Claude Code sur mes projets actifs, et pourquoi chacun est là. Aucun token, URL privée, ou identifiant de projet n'apparaît ici — uniquement le rôle fonctionnel.

## Supabase
**Rôle** : migrations, lecture/écriture DB, gestion des policies RLS directement depuis l'agent.
**Pourquoi** : évite l'aller-retour entre l'agent et le dashboard Supabase pour vérifier un schéma ou une policy pendant une session de travail.

## Vercel
**Rôle** : déploiements, consultation des logs de build, gestion des variables d'environnement.
**Pourquoi** : diagnostiquer un échec de build ou un problème d'env var sans quitter la session.

## Stripe
**Rôle** : test des flux de paiement et de Stripe Connect (onboarding vendeur, paiement, payout) en sandbox.
**Pourquoi** : valider un flux de paiement complexe (Connect) nécessite d'interroger l'état réel des objets Stripe (comptes, transferts) pendant le développement, pas seulement de lire la doc.

## Sentry
**Rôle** : remontée des erreurs de production pendant une session de debug.
**Pourquoi** : partir d'une stack trace réelle plutôt que d'un rapport utilisateur vague accélère drastiquement le diagnostic.

## GitHub
**Rôle** : gestion des pull requests, issues, contexte de repo.
**Pourquoi** : garder le contexte de review et de suivi des tâches dans le même outil que l'exécution.

## Playwright
**Rôle** : tests end-to-end réels sur l'application (navigateur piloté), pas des tests qui simulent le DOM.
**Pourquoi** : un changement UI ou un flux critique (inscription, paiement) doit être vérifié en conditions réelles avant d'être déclaré fonctionnel — c'est le principe de vérification avant complétion appliqué au front.

## Context7
**Rôle** : documentation à jour des librairies utilisées, récupérée au moment de l'implémentation.
**Pourquoi** : réduit le risque de code généré sur une version d'API obsolète (problème classique des modèles dont la connaissance a une date de coupure).

## Serena
**Rôle** : navigation et édition sémantique du code (basé sur le LSP — recherche de symboles, références, définitions).
**Pourquoi** : sur une base de code qui grossit, chercher par grep devient insuffisant ; Serena donne à l'agent une compréhension structurelle du code, pas juste textuelle.

## Obsidian
**Rôle** : interface entre l'agent et le vault de connaissance personnel (notes de méthodo, décisions, contexte projet).
**Pourquoi** : détaillé dans [vault.md](./vault.md).

---

**Note sur la sécurité** : les serveurs MCP HTTP (Supabase, Vercel, Stripe, Sentry, GitHub) s'authentifient via token dans les headers de requête, jamais en clair dans la config versionnée. Aucun de ces tokens n'est dans ce repo, ni dans aucun projet public.

# Workflows

Trois patterns de travail récurrents, illustrés par des cas réels. Les détails de code source et de schéma propriétaire ne sont pas reproduits ici — l'objectif est de documenter la démarche, pas d'exposer une base de code privée.

## 1. Audit sécurité RLS

**Contexte** : sur une base Supabase multi-tables, la Row Level Security (RLS) doit être active sur chaque table sans exception — y compris les tables de log ou de configuration qu'on oublie facilement.

**Démarche** :
1. Lister toutes les tables et croiser avec les policies existantes (via le MCP Supabase, pas via une lecture manuelle du dashboard).
2. Pour chaque table sans policy — ou avec une policy trop permissive (`USING (true)` par exemple) — écrire la policy correcte en fonction du modèle d'accès réel (propriétaire, membre d'une organisation, lecture publique contrôlée, etc.).
3. Pour chaque policy corrigée, écrire un test E2E qui vérifie explicitement qu'un utilisateur A ne peut pas lire/modifier les données d'un utilisateur B.
4. Committer policy + test ensemble, jamais l'un sans l'autre.

**Résultat** : 26 policies auditées et corrigées sur l'ensemble du schéma. Zéro régression fonctionnelle détectée (les tests E2E existants continuaient de passer).

**Pourquoi ça marche en pilotage agent** : c'est un audit systématique et répétitif — exactement le type de tâche où un agent est plus exhaustif et plus rapide qu'une revue manuelle, à condition que chaque correction soit vérifiée par un test avant d'être considérée close.

## 2. Sprint performance mobile

**Contexte** : LCP mobile à 9,2s sur les pages critiques — bien au-dessus du budget de performance fixé (< 2,5s). Cause principale : chargement non optimisé des images et du JS non essentiel au-dessus de la ligne de flottaison.

**Démarche** :
1. Profiler avant de toucher au code (Lighthouse / Web Vitals réels, pas des suppositions) pour identifier les postes de dépense : taille du JS first-load, images non optimisées, polices bloquantes.
2. Traiter par ordre d'impact : conversion des images vers `next/image` (AVIF avec fallback), `next/font` avec `display: swap`, découpage des composants lourds en `dynamic()` avec chargement différé.
3. Mesurer après chaque changement individuel, pas en fin de sprint — pour attribuer le gain à la bonne cause et pouvoir revenir en arrière si un changement dégrade autre chose.
4. Fixer un budget de performance dans la CI (bundle analyzer sur chaque PR) pour éviter la régression silencieuse.

**Résultat** : LCP mobile 9,2s → 2,2s, TBT -96 %.

**Pourquoi ça marche en pilotage agent** : la performance web est mesurable à chaque étape — le cycle mesure → change → re-mesure est un boucle de vérification naturelle, qui colle exactement au principe "vérifier avant de déclarer fini".

## 3. Unification RSVP — cas d'école architecture

**Contexte** : un flux public (répondre à une invitation via un lien signé, sans compte) était initialement mélangé dans la même table que l'identité interne des utilisateurs. Résultat : policies RLS complexes à raisonner, et un couplage fort entre une donnée publique éphémère (la réponse à une invitation) et une donnée privée durable (le compte utilisateur).

**Démarche** :
1. Identifier le couplage comme source de complexité, pas juste comme un problème de performance ou de schéma.
2. Séparer en deux tables : une table d'identité (compte, accès, données privées, RLS stricte) et une table d'événement public (réponse à l'invitation, accessible via token signé, sans lien direct vers l'identité authentifiée).
3. Le lien entre les deux se fait uniquement côté serveur, jamais exposé côté client.
4. Réécrire les policies RLS en conséquence : la table publique n'a pas besoin d'authentification pour être lue/écrite (le token signé fait office de capability), la table privée reste strictement RLS par utilisateur.

**Résultat** : policies RLS simplifiées (une règle par table au lieu d'une règle conditionnelle complexe), et surface d'attaque réduite — un lien d'invitation compromis n'expose jamais l'identité du compte associé.

**Pourquoi c'est un cas d'école** : c'est l'exemple typique où le bon réflexe n'est pas d'optimiser le code existant mais de remettre en question le découpage des données — une décision d'architecture, pas une tâche d'implémentation. Le rôle de superviseur ici a été de reconnaître le problème et de valider la direction, pas d'écrire le SQL.

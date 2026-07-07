# Vault de connaissance — pattern appliqué

Inspiré des recommandations d'Andrej Karpathy sur la gestion de contexte long terme avec des agents IA : externaliser la mémoire de projet dans un vault structuré plutôt que de compter sur le contexte de conversation ou la mémoire du modèle.

Le contenu du vault n'est pas public (notes de projet, décisions, contexte métier). Ce document décrit uniquement la structure et le process — pas le contenu.

## Structure en trois couches

**`raw/`** — capture brute, non retravaillée : notes de session, décisions prises à chaud, extraits de conversation avec l'agent qui méritent d'être gardés. Zéro friction à l'écriture : tout entre, rien n'est trié à ce stade.

**`wiki/`** — connaissance curatée : une fois qu'une information de `raw/` s'avère durable (une décision d'architecture, une convention, un contexte projet qui reste vrai dans le temps), elle est reformulée et déplacée ici. C'est la version qu'un agent doit lire pour comprendre le projet sans avoir à rejouer l'historique complet.

**`schema/`** — métadonnées structurées : taxonomie des tags, relations entre notes, index. Permet à un agent de naviguer le vault par requête plutôt que par lecture linéaire.

## Process

**Lint périodique** : passe régulière qui vérifie les liens cassés, les notes orphelines (dans `raw/` depuis longtemps sans jamais être montées en `wiki/`), et la cohérence des tags avec le `schema/`. Un vault qui grossit sans lint devient aussi peu fiable qu'un code sans tests.

**Synthèse hebdomadaire** : revue de ce qui est arrivé dans `raw/` sur la semaine, décision explicite pour chaque entrée — promue en `wiki/`, ou laissée en `raw/` parce qu'elle n'a pas montré sa pertinence dans la durée. Ce tri manuel régulier est ce qui empêche le vault de devenir un dépotoir.

## Pourquoi ce pattern plutôt que "tout mettre dans CLAUDE.md"

Un fichier de contexte unique grossit indéfiniment et finit par contenir autant de bruit que de signal. Séparer capture (raw), connaissance validée (wiki) et structure de navigation (schema) permet à un agent de charger seulement ce qui est pertinent à la tâche en cours, et à l'humain de faire le tri sans tout relire à chaque fois.

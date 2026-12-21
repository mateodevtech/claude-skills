---
name: "agent-code-workflow"
description: "Configurer ou appliquer un workflow Claude Code fiable (CLAUDE.md, leçons, spec, tickets, revue). Utiliser pour cadrer un projet ou une fonctionnalité non triviale."
---

# Workflow de code par agent

Deux modes. Choisis selon la demande.

- **Mode A, installation** : une fois par projet (sections 1 et 2).
- **Mode B, fonctionnalité** : à chaque fonctionnalité non triviale (sections 3 à 5).

## Seuil de proportionnalité

La chaîne du mode B s'applique si la tâche touche plusieurs fichiers, change un comportement ou une interface, ou si le besoin est ambigu. Pour une correction locale et claire (typo, renommage, bug évident), saute à l'étape 4 avec un plan d'une ligne.

## 1. CLAUDE.md (mode A)

Lis le fichier s'il existe, sinon crée-le à la racine du dépôt. Contenu minimal, sans remplissage :

```
# <Projet>
Stack : ...
Commandes : build=..., test=..., lint=...
Périmètre : on touche ... ; on ne touche pas ...
Conventions : ...
Règles : 1) plan avant code 2) preuve avant « terminé » 3) changement minimal
Leçons : voir lessons.md
```

Maximum environ 40 lignes : il est chargé à chaque session. Les commandes doivent être celles qui existent vraiment, vérifie-les.

## 2. Leçons (mode A)

Crée `lessons.md`, référencé dans CLAUDE.md pour qu'il soit lu à chaque session. Format d'une entrée :

```
- Règle : <consigne à suivre>
  Cause : <ce qui s'est passé>
```

Ajoute une entrée seulement si l'erreur peut se reproduire dans une autre tâche. Une préférence ponctuelle ne s'écrit pas. Si le fichier dépasse environ 30 lignes, fusionne les doublons et supprime les règles devenues inutiles.

## 3. Cadrage (mode B)

Réutilise d'abord les skills installés qui couvrent une étape (`grill-me` pour le questionnement, `to-spec` pour la spec, `to-tickets` pour le découpage). Sans eux :

1. **Questions** : une série courte, uniquement sur les décisions qui appartiennent à l'utilisateur, chacune avec une réponse recommandée. Ne demande rien qu'on peut lire dans le code.
2. **Spec** : un fichier avec objectif, hors périmètre, comportement attendu, critères d'acceptation testables. Fais-la valider.
3. **Tickets** : tâches petites, chacune avec son critère de vérification et ses dépendances.

## 4. Implémentation (mode B)

Une tâche à la fois : plan court, test qui échoue si pertinent, code minimal, vérification. Ne modifie que les fichiers du périmètre de la tâche ; signale tout le reste au lieu de le corriger.

## 5. Revue et clôture

**Revue** : lance un sous-agent en contexte vierge. Donne-lui seulement le diff, la spec, CLAUDE.md et lessons.md, pas ton raisonnement. Consigne : chercher ce qui viole la spec ou les règles, ce qui manque (cas limites, tests, sécurité), et rapporter chaque constat avec fichier, ligne et gravité. Corrige les constats importants et relance une fois. Signale à l'utilisateur ce qui touche à l'authentification, aux données personnelles, aux paiements ou aux migrations : une relecture humaine reste nécessaire.

**Preuve avant « terminé »** : exécute les commandes de test et de lint du CLAUDE.md et cite leur résultat. Si aucune commande ne couvre le changement, dis-le et décris ce qui n'a pas été vérifié.

**Boucle** : si l'utilisateur corrige un comportement, applique la règle de la section 2.

## Option : hooks

Pour une règle qui doit toujours s'appliquer (lancer les tests avant de finir, interdire certains fichiers), propose un hook plutôt qu'une consigne dans CLAUDE.md : un hook s'exécute à coup sûr, une consigne peut être oubliée.
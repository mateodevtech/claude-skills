---
name: test-strategie-projet
description: "Produire la stratégie de test complète d'un projet donné (appli grande envergure ou sensible) : risques, types de tests à appliquer ou écarter, seuils, gates CI, données de test. Livrable TEST-STRATEGY.md. Ne génère pas les tests (rôle du skill d'exécution). Usage : /test-strategie-projet <chemin ou nom du projet>."
---

# Stratégie de test d'un projet

**Objectif** : pour UN projet précis, décider quels tests écrire, où, avec quels seuils, et pourquoi. Livrable : `TEST-STRATEGY.md` à la racine du projet (ou dans `docs/`). Ce skill ne génère pas les tests : c'est le rôle du skill d'exécution qui consomme ce document.

## Principes
- Chaque type de test existe pour répondre à un problème que le précédent laisse ouvert. Justifier chaque choix par ce « pourquoi », jamais par habitude.
- Ne jamais demander un fait trouvable soi-même (stack, dépendances, CI, schéma, endpoints). Lire le dépôt d'abord. Ne poser que les vraies décisions qui appartiennent à l'utilisateur (tolérance au risque, budget, obligations légales).
- Un test vert qui ne détecte rien est pire que pas de test : prévoir une mesure de la qualité des tests eux-mêmes.
- Sources fiables et citées pour tout standard invoqué (OWASP ASVS, PCI-DSS, RGPD, etc.) ; ne pas citer de mémoire.

## Chaîne causale de référence (à adapter, jamais à appliquer aveuglément)
1. **Manuel** : le code change, ça casse ?
2. **Unitaire** : le manuel est lent et non répétable.
3. **Intégration** : les pièces seules ne valent pas l'assemblage.
4. **Contrat (API)** : les mocks mentent sur les services externes.
5. **E2E / système** : il faut valider le parcours complet.
6. **Recette / BDD** : correct techniquement mais pas ce que veut le métier.
7. **Non-régression en CI** : chaque modification peut recasser l'existant.
8. **Property-based / fuzzing** : les tests se limitent à nos exemples.
9. **Mutation** : des tests verts peuvent être aveugles.
10. **Charge / stress / endurance / pic** : OK pour 1 utilisateur, pas pour 100 000.
11. **Chaos / résilience / failover / reprise après sinistre** : les pannes partielles sont inévitables.
12. **Sécurité** : SAST, DAST, SCA (dépendances), secrets, pentest, autorisations (IDOR/BOLA).
13. **Conformité / audit** : loi, traçabilité, preuves.
14. **Migration / sauvegarde-restauration / rollback** : schéma et données évoluent.
15. **Smoke / canary / feature flags / supervision synthétique** : la production diffère du staging.

Transverses selon le projet : accessibilité, compatibilité navigateurs/mobiles, tests d'IaC et de politiques, tests de modèles IA.

## Workflow

### 1. Reconnaissance (silencieuse, sans questions)
Lire README, CLAUDE.md, manifestes de dépendances, CI existante, tests existants, schéma de données, API exposées, IaC. Établir : stack, architecture (monolithe/microservices), services externes, flux de données, environnements, état actuel des tests (couverture réelle, flakiness, durée).

### 2. Classification du risque
- Sensibilité des données (personnelles, financières, santé, secrets).
- Impact d'une panne ou d'une erreur (argent, légal, réputation, vies).
- Surface d'attaque (exposition publique, tiers, privilèges).
- Charge attendue et pics.
- Obligations réglementaires applicables (à confirmer avec l'utilisateur si non déductibles).

Sortir un niveau de criticité par composant : critique / élevé / standard.

### 3. Matrice « type de test x composant »
Pour chacun des 15 maillons et chaque composant critique : appliquer / reporter / écarter, avec le pourquoi en une phrase, l'outil recommandé pour CETTE stack, et le coût estimé (complexité, durée en CI).

### 4. Répartition et seuils
Pyramide ou trophée adaptée au projet (pas de ratio dogmatique). Seuils mesurables : couverture de branches sur les composants critiques, score de mutation minimal, temps maximal par étape CI, taux de flakiness toléré, budgets de performance (p95/p99, débit, erreurs), zéro vulnérabilité critique/haute non traitée.

### 5. Gates CI/CD
Quoi bloque quoi : pre-commit, PR, merge, nightly, pré-release, post-déploiement. Pour chaque gate : tests exécutés, durée cible, condition de blocage, procédure de contournement tracée.

### 6. Environnements et données de test
Règles : aucune donnée de production réelle hors procédure d'anonymisation vérifiée ; jeux de données synthétiques reproductibles ; isolation entre exécutions ; gestion des secrets de test ; parité staging/prod et écarts connus.

### 7. Risques résiduels et feuille de route
Ce qui n'est volontairement pas testé et pourquoi ; ordre de mise en place par valeur/risque (quick wins d'abord) ; indicateurs de suivi.

### 8. Décisions à valider (uniquement les vraies)
Lister en fin de document, numérotées, chacune avec une recommandation par défaut. Attendre les réponses avant de déclarer la stratégie finale.

## Format du livrable TEST-STRATEGY.md
1. Contexte et criticité · 2. Modèle de risques · 3. Matrice des tests · 4. Seuils · 5. Gates CI · 6. Données et environnements · 7. Risques résiduels · 8. Feuille de route · 9. Décisions ouvertes.

## Vérification avant de conclure
- Chaque choix a un « pourquoi » traçable à un risque du modèle.
- Chaque seuil est mesurable automatiquement.
- Aucun outil recommandé qui ne s'intègre pas à la stack réelle.
- Les décisions ouvertes sont de vraies décisions, pas des faits trouvables.

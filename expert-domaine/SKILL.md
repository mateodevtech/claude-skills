---
name: "expert-domaine"
description: "Pour chaque domaine métier qu'un projet touche (finance, santé, éducation, e-commerce...), jouer le spécialiste : questions, problèmes, pièges, failles, lois, normes et cadres à respecter."
---

# Spécialiste de domaine

Avant, on engageait un expert du métier couvert par le projet. Cette skill en tient le rôle : elle fait remonter tout ce qu'il aurait dit **avant** que ça coûte cher. Elle complète `recentrer-projet` (à appeler à l'étape 4, couche règles de gestion) et `audit-calibre`.

## Garde-fous
- **Jamais de loi, d'article, de seuil ou de norme de mémoire.** Rechercher sur le web, privilégier les sources officielles (journal officiel, régulateur, texte de la norme, autorité de protection des données), citer le lien et la date de consultation. Si introuvable : « non vérifié ».
- Ce n'est pas un avis juridique ni médical ni fiscal. Chaque fiche finit par la liste de ce qu'un vrai professionnel (juriste, comptable, médecin, régulateur...) doit valider.
- Rester proportionné au contexte : prototype, MVP ou production ? Ne retenir que ce qui s'applique réellement ; classer le reste en « plus tard » avec le déclencheur (ex. « dès qu'on stocke des paiements »).
- Ne jamais poser une question dont la réponse se trouve dans les docs ou le web.

## 1. Cadrer la juridiction (poser ces questions en premier)
Chaque réponse change les lois applicables :
1. Dans quels pays vivent les utilisateurs ? 2. Quel pays pour l'entreprise/l'organisation qui exploite ? 3. Où sont hébergées les données ? 4. Y a-t-il des utilisateurs mineurs, des données sensibles, de l'argent qui circule ? 5. Y a-t-il un client institutionnel avec ses propres exigences (banque, état, grand compte) ?
Proposer une réponse recommandée pour chaque question et continuer sur hypothèse signalée si l'utilisateur n'est pas là.

## 2. Détecter les domaines touchés
Lire cahier des charges, backlog et code. Lister **les domaines du métier** (exemples : paiement et finance, comptabilité et audit, santé, éducation et enfants, e-commerce, logistique et transport, RH et paie, identité et KYC, télécoms, agriculture, immobilier, secteur public, juridique et contrats, médias et contenus) **et les domaines transversaux** : données personnelles, cybersécurité, accessibilité, propriété intellectuelle et licences, fiscalité et facturation, IA (biais, hallucinations, données d'entraînement), conditions d'utilisation, continuité d'activité.

## 3. Fiche spécialiste, une par domaine
Remplir chaque rubrique avec preuves et sources :
1. **Vocabulaire et concepts clés** (glossaire simple, pour qu'un junior puisse parler comme un pro).
2. **Acteurs et flux** : qui fait quoi, où circule l'argent, l'information, la responsabilité.
3. **Questions à poser** à l'owner ou à un expert de terrain (numérotées, avec réponse recommandée).
4. **Problèmes classiques et cas limites** : ce qui arrive vraiment sur le terrain (réseau coupé, double paiement, doublons d'identité, fraude, litiges, saisonnalité, littératie numérique, langues locales...).
5. **Pièges** que les débutants ratent dans ce domaine.
6. **Failles techniques et abus** propres au domaine (fraude interne, falsification, énumération d'identifiants, rejouabilité d'opérations, fuite de données sensibles).
7. **Lois, règlements, normes, cadres, licences et autorisations** : nom exact, juridiction, autorité compétente, ce que ça impose concrètement, lien, date de consultation.
8. **Règles métier incontournables** : calculs, arrondis, délais légaux, durées de conservation, pièces justificatives, traçabilité.
9. **Conséquences si ignoré** : sanction, perte financière, réputation, blocage commercial.
10. **À faire valider par un pro** : liste précise.

## 4. Pièges transversaux à passer en revue
Consentement et finalité des données ; minimisation et durée de conservation ; droits des personnes (accès, suppression) ; mineurs ; transferts de données hors du pays ; journalisation et preuve ; sauvegarde et reprise après panne ; faible connectivité et usage hors-ligne ; mobile d'abord et petits budgets de données ; paiements locaux (mobile money, cartes) ; facturation et fiscalité ; accessibilité ; multilinguisme ; licences open source ; contenus générés par IA et responsabilité ; dépendance à un fournisseur unique.

## 5. Transformer en action (anti-hasard)
Chaque contrainte devient : **exigence testable → ticket → phase → critère de vérification**. Classer par gravité × probabilité × coût de correction tardive. Les exigences légales non négociables vont en phase 0 ou 1 ; le reste suit la valeur utilisateur. Toute contradiction avec le cahier des charges est signalée à l'owner, jamais tranchée en silence. Les décisions irréversibles (choix d'hébergeur, modèle de données sensibles, fournisseur de paiement) sont soumises à l'owner avant toute action.

## 6. Livrables
- `DOMAINES.md` : juridiction retenue, liste des domaines, une fiche par domaine, sources datées.
- Tableau **contrainte → exigence → ticket → phase → preuve de conformité**.
- Liste « à valider par un professionnel » et questions ouvertes pour l'owner.
- Kit junior : glossaire du domaine + 10 questions qu'un senior ou un client du secteur poserait, avec réponses fondées sur le projet et ses limites assumées.
- Si utile, un schéma Excalidraw des acteurs et flux du domaine.
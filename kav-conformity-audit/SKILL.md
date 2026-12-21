---
name: "kav-conformity-audit"
version: "1.4.0"
description: "Audite un backlog KAV (nouveau ou corrige) contre le cahier des charges officiel, les regles d'architecture des 3 depots (CLAUDE.md), les incidents/ADR deja documentes, et le code reel -- jamais de supposition, toujours verifie par lecture/grep direct. Produit un cadrage trancbe (conforme / a corriger / hors perimetre / incoherence architecturale) et des questions de decision la ou un vrai choix produit reste ouvert. Triggers: nouveau backlog KAV, verifie la conformite, audit cahier des charges, ce ticket est-il conforme, coherence architecture KAV, re-audit backlog."
tags: ["kav", "cahier-des-charges", "conformite", "architecture", "adr", "grilling", "cadrage"]
---

# Audit de conformité KAV (backlog × cahier des charges × code réel)

**Contexte projet** : KAV a 3 dépôts (`~/KAV/Kav-backend`, `~/KAV/Kav-frontend`,
`~/kyc/LBCFT-API`). Les backlogs fournis au fil du projet se sont déjà révélés
**non fiables une fois** (décrivaient une architecture comptes-séparés que le
cahier des charges interdit explicitement) — ne jamais traiter un backlog
comme une source de vérité en soi. La hiérarchie d'autorité, du plus au
moins fort :

1. **Cahier des charges officiel** (`Cahier_de_charge_KAV.docx` — emplacement
   à confirmer avec l'utilisateur s'il a bougé, typiquement `~/Downloads/`).
   C'est un `.docx` : le lire avec `textutil -convert txt <path> -output
   <scratchpad>/cahier.txt` (macOS) avant toute lecture — jamais deviner son
   contenu depuis un résumé en mémoire, le relire en entier à chaque audit
   car il peut avoir été révisé.
2. **CLAUDE.md** des dépôts concernés (architecture, conventions, règles de
   dépendances entre apps). Backend et frontend ont chacun le leur.
3. **Incidents déjà documentés** (`docs/integration-nexkyc/ERREURS-CONSTATEES.md`,
   codes `E-K*`/`E-N*`) — ce sont des décisions d'architecture déjà prises
   pour une raison précise (ex. E-K17/E-K22/ADR-D7 : jamais de mot de passe
   en clair par e-mail, toujours un lien de première connexion). Un ticket
   qui redemande littéralement ce que ces incidents ont corrigé **ne doit
   pas être suivi au pied de la lettre** — signaler l'écart et proposer
   l'équivalent sécurisé.
4. **`features/*/cadrage.md` déjà écrits** — décisions déjà tranchées avec
   l'utilisateur. Ne jamais les re-débattre sauf si l'utilisateur signale
   explicitement une nouvelle incohérence (comme c'est arrivé une fois ici).
5. **Le code réel** — seul juge de "ce qui existe aujourd'hui". Jamais de
   mémoire de session antérieure sans revérification : les branches
   changent, et une info vraie sur une branche peut être fausse sur une
   autre (cas réel rencontré : `Livraison` existait sur une branche F3.2 non
   fusionnée, absent de `develop`).

Le backlog lui-même (le ticket utilisateur apporte) est **le moins
autoritaire des cinq** : c'est ce qu'on audite, pas ce qu'on applique
aveuglément.

## Processus (à dérouler pour chaque lot de tickets)

### Phase 1 — Rafraîchir les sources
- Reconvertir et relire le cahier des charges en entier (pas de grep seul,
  le lire — les règles de gestion (`RG-xx`) et exigences (`F-xxx`) sont
  denses et se recoupent).
- Relire les deux `CLAUDE.md` pertinents (backend si le ticket touche
  l'API/les services, frontend si UI).
- Lister les `features/*/cadrage.md` existants pour savoir ce qui est déjà
  tranché (et donc à ne pas re-cadrer).
- Noter les codes `E-K*`/`E-N*` pertinents au domaine du ticket (comptes,
  KYC, paiements...).

### Phase 2 — Consigner puis décomposer le backlog
D'abord, ajouter le texte **brut, intégral, tel que reçu** du nouveau lot
dans `~/KAV/Kav-backend/features/BACKLOG-KAV.md` (fichier versionné, source
unique de tous les lots reçus — ne jamais le remplacer, toujours ajouter un
nouveau lot daté en bas, et mettre à jour son tableau "Statut des lots
reçus" si un lot antérieur s'avère invalide comme ça a déjà été le cas
pour "JALON 1"). Ensuite seulement, extraire chaque critère d'acceptation
comme un item **atomique et vérifiable séparément** (un critère = une
ligne de tableau d'audit, jamais un paragraphe entier résumé).

### Phase 3 — Faire correspondre au cahier des charges
Pour chaque critère, chercher la règle (`RG-xx`) ou exigence (`F-xxx`)
correspondante :
- **Conforme** : le critère traduit fidèlement une règle du cahier.
- **Hors périmètre du cahier** : rien dans le cahier ne demande ni
  n'interdit ça (ex. permissions granulaires par utilisateur) — pas
  forcément un problème, mais à signaler comme scope ajouté.
- **Contredit le cahier** : le ticket décrit l'inverse d'une règle actée
  (ex. comptes séparés acheteur/fournisseur vs RG-01). À ne jamais
  implémenter tel quel sans trancher avec l'utilisateur.

### Phase 4 — Vérifier le code réel (jamais supposer)
Dispatcher un sous-agent (fork ou general-purpose) par groupe de tickets
pour explorer le code et citer précisément fichier:ligne — jamais répondre
de mémoire. Classer chaque critère :
`Déjà fait` / `À corriger (lacune confirmée)` / `Non localisé (à creuser)` /
`Incohérence structurelle` (voir Phase 5).

Dans le prompt du sous-agent : lui donner le texte exact du critère, lui
interdire toute recommandation de design (il rapporte des faits, pas des
avis), lui demander un grep de confirmation explicite si un élément est
annoncé absent (jamais conclure à une absence sans l'avoir cherché).

#### Grille de verdict (étalonnée le 14 déc. 2026 contre l'audit du 8 déc.)
En plus de la classe ci-dessus, chaque critère reçoit un verdict sur le
texte **lu littéralement** : `CONFORME` / `PARTIEL` / `ECART`. Le verdict
décrit le code ; la recommandation (« ne pas appliquer tel quel », écart
assumé) est un champ **séparé** et ne change jamais le verdict.

0. **Découper le critère en éléments.** Un élément = une chose demandée
   (un résultat ou un objet distinct). « Un e-mail lui signifie que son
   compte est créé, et [lui donne] un mot de passe temporaire » = 2
   éléments (l'annonce + le mot de passe). Une parenthèse ou une
   précision — « (un seuil est défini) » — est un élément à part entière,
   jamais une nuance. En revanche le **canal, le moment ou le moyen** ne
   sont pas des éléments à eux seuls : « reçoit par e-mail un mot de passe
   temporaire » = 1 élément (le mot de passe ; l'e-mail n'est que le
   canal), « se connecter avec son e-mail et le mot de passe reçu » = 1
   élément. Un e-mail envoyé sans la chose demandée ne satisfait rien.
   Lister les éléments dans le rapport avec le statut de chacun. Les
   règles 1 et 2
   s'appliquent élément par élément ; le verdict agrège : tous satisfaits
   = CONFORME, au moins un satisfait littéralement = PARTIEL, aucun =
   ECART.
1. **Équivalent fonctionnel = ECART** (pour l'élément concerné). Si le code satisfait l'intention par
   un autre mécanisme, sur un autre objet ou sous un autre libellé (offre
   regroupée au lieu de commande, lien de première connexion au lieu d'un
   mot de passe temporaire, bouton « Voir » au lieu de « Voir plus »,
   choix manuel au lieu de « le système dévoile »), le verdict est ECART,
   même si une décision ou un ADR l'assume. Noter alors « écart assumé »
   + la référence dans la recommandation.
2. **Code inatteignable = absent.** Un écran, bouton ou service ne compte
   que s'il est atteint dans un parcours réel. Vérifier qui écrit le
   statut dont dépend l'affichage et qui appelle le service, hors tests
   (un `grep` des écritures, pas seulement des lectures). Statut jamais
   posé, fonction appelée seulement par les tests, filtre serveur non
   branché à l'écran : l'élément n'existe pas pour le verdict.
   **Portée = la section du backlog du critère.** Tout maillon décrit dans
   la MÊME section (ou que la fonction du critère attend elle-même)
   compte : dans « MODE DE PAIEMENT », le statut « en attente de
   paiement » et la cotation qui rendent le paiement possible font partie
   du critère, donc une notification « paiement confirmé » jamais
   atteinte est ECART, et un écran de paiement jamais atteint aussi. Un
   maillon d'une AUTRE section est en amont : dans « Suivi des
   livraisons », la création des livraisons (qui dépend du paiement) est
   supposée faite. Juger alors le critère en supposant l'objet existant,
   et signaler la rupture comme lacune transverse (phase 5), sans la
   compter dans le verdict.
3. **PARTIEL seulement si un morceau du texte lui-même est satisfait** dans
   un parcours atteignable. « Des briques existent mais l'essentiel
   manque », c'est ECART.
4. **Contre-épreuve obligatoire avant tout CONFORME** : chercher un
   contre-exemple concret, et rétrograder en PARTIEL s'il existe.
   - Volume : la liste est-elle paginée côté serveur sans que l'écran
     charge la suite (seule la première page de 25 est visible) ? Une
     limite fixe tronque-t-elle des éléments ?
     **Règle de portée (décidée par le PO le 14 déc. 2026, option A)** :
     une liste coupée ne rétrograde QUE les critères qui portent sur la
     liste elle-même (consulter, identifier, choisir, filtrer, compter
     « tous » les éléments). Un critère qui porte sur autre chose
     (publier, notifier, changer un statut) et passe seulement par cet
     écran garde son verdict ; la coupure est signalée **une seule fois**
     comme lacune transverse (phase 5), avec la liste des écrans touchés.
   - États : un objet dans un statut intermédiaire ou ultérieur (suspendu,
     annulé, expiré, désactivé) casse-t-il le parcours, par exemple par un
     lien qui mène à une 404 ?
   - Audiences : le critère tient-il pour tous les rôles et tous les
     objets visés, et pas seulement le cas nominal ?
   - Aller-retour : une valeur fixée (durée, montant, date) survit-elle à
     une modification ultérieure ? Le format renvoyé par le serveur est-il
     relu correctement par le formulaire d'édition (durée > 24 h, fuseau,
     décimales) sans être écrasée par une valeur par défaut ?
   - Bout en bout : le serveur ET l'écran le font-ils ? Une donnée servie
     mais jamais affichée ne satisfait pas « le membre peut voir ».

### Mode « vérification complète du projet »
Pour auditer tout le backlog déjà reçu contre le code (et non un nouveau
lot), sauter la phase 2 (rien à consigner). Figer d'abord le code audité
(commit de chaque dépôt, noté en tête du rapport). Appliquer les phases 3 à
5 à chaque critère de `features/BACKLOG-KAV.md`, avec la grille ci-dessus.
Référence d'étalonnage : `~/KAV/relecture/etalonnage-audit/` (banc, script
`noter.py`, résultats par tour).

### Phase 5 — Critique architecturale
Appliquer, sur toute lacune ou tout écart confirmé, une grille de critique
— pas seulement "est-ce fait", mais "est-ce bien fait" :
- Respect des conventions `CLAUDE.md` : services audités (`@audited`),
  `select_for_update` + machine à états sur toute transition de statut,
  un serializer par audience, pas de logique métier dans les vues ni côté
  frontend, hiérarchie de dépendances entre apps (signal si échange en sens
  inverse — précédent réel : `apps.accounts.signals.user_anonymized`).
- Vocabulaire du skill `codebase-design` (si installé) pour nommer
  précisément un défaut structurel : un lien par chaîne de texte libre
  entre deux tables au lieu d'une vraie `ForeignKey` est un manque de
  **profondeur** et un **seam** non garanti, pas juste "un détail".
- Chercher les lacunes transverses qui bloquent plusieurs tickets à la fois
  (précédent réel : `apps/notifications` vide bloque simultanément un
  critère F1.10 ET un ticket labellisation — la construire une fois comme
  brique commune plutôt que de la contourner ticket par ticket).

### Phase 6 — Trancher ce qui reste ouvert
Pour toute vraie fourche produit (pas résoluble par un fait) : utiliser le
skill `mattpocock-skills:grilling` — rounds numérotés, une recommandation
par question formulée pour que "oui" l'accepte, jamais plus que la
frontière de décisions dont les prérequis sont réglés. Ne jamais faire
deviner un fait à l'utilisateur : c'est toujours le travail d'un sous-agent
(retour à la Phase 4).

### Phase 7 — Écrire le cadrage
Un fichier `features/<slug>/cadrage.md` par chantier, même format que les
chantiers déjà existants (`f1.10-gestion-utilisateurs`,
`f1.11-garde-fous-produit-indisponible`) : tableau Critère / Constat /
Décision, section "Décisions (session de grilling, date)" si une session de
questions a eu lieu, section "Statut" précisant explicitement si
l'implémentation a déjà commencé ou pas.

### Phase 8 — Ne pas implémenter avant confirmation explicite
Le cadrage se termine quand la frontière de questions est vide ET que
l'utilisateur confirme un partage de compréhension. Le passage à
l'implémentation est une étape **séparée**, demandée explicitement.

## Pièges déjà rencontrés sur ce projet (à ne pas reproduire)

- Un backlog peut décrire une architecture entièrement différente du
  cahier des charges (comptes séparés vs compte unique) — ne jamais
  supposer qu'un backlog a été relu contre le cahier avant d'arriver ici.
- Une correction faite sur un ticket peut en introduire une nouvelle sur un
  autre point du même cahier (ex. "un compte peut cumuler acheteur et
  fournisseur" corrigé, mais remplacé par deux parcours d'inscription
  séparés qui contredisent "un seul formulaire, KYC pour tous").
- Ne jamais conclure qu'un mécanisme n'existe pas sans grep de confirmation
  explicite dans le rapport du sous-agent.
- Un fait vrai sur une branche peut être faux sur une autre — toujours
  préciser la branche/l'état exploré si l'information est sensible au
  contexte.
- Suivre un ticket "au pied de la lettre" quand il contredit un incident
  déjà corrigé et documenté (mot de passe en clair, etc.) réintroduit une
  faille déjà fermée — préférer l'équivalent sécurisé et l'expliquer.

## Skills/plugins à invoquer selon la phase

- Phase 1/4 : sous-agents fork ou general-purpose pour la lecture/le grep
  factuel (jamais l'inverse : ne jamais faire deviner un fait à
  l'utilisateur).
- Phase 5 : `codebase-design` / `improve-codebase-architecture` (plugin
  `mattpocock-skills`, si installé) pour le vocabulaire de critique
  architecturale et la détection de "shallow modules".
- Phase 6 : `mattpocock-skills:grilling` pour toute décision produit non
  résoluble par un fait.
- Sujets sensibles (auth, mots de passe, KYC, permissions) : plugin
  `security-guidance` si installé, en complément — ne pas remplacer la
  vérification factuelle par une recommandation générique de sécurité.

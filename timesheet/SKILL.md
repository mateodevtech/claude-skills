---
name: timesheet
description: Produit un recap quotidien, en langage non technique, des fonctionnalites livrees sur les trois depots du projet KAV (Kav-backend, Kav-frontend, LBCFT-API), pret a transmettre au chef de projet pour remplir les fiches de temps. Invoquer en fin de journee.
---

Ce skill ne modifie aucun fichier et n'envoie rien automatiquement -- il
produit un texte que l'utilisateur relit et transmet lui-meme a son chef
de projet (la "PMP"). Ne jamais appeler un outil d'envoi de message
(e-mail, Slack, etc.) depuis ce skill : la transmission reste manuelle,
par decision explicite de l'utilisateur.

## Perimetre fixe

Toujours les trois depots suivants, dans cet ordre, meme si un seul a ete
touche ce jour-la :

1. `~/KAV/Kav-backend`
2. `~/KAV/Kav-frontend`
3. `~/kyc/LBCFT-API`

Si l'un de ces chemins n'existe pas sur la machine qui invoque ce skill,
le signaler et continuer avec les autres -- ne jamais echouer entierement
pour un chemin manquant.

## Date couverte

Par defaut : aujourd'hui (date du jour au moment de l'invocation). Si
l'utilisateur passe un argument (`args`), l'interpreter comme une date
specifique (ex. "2026-11-18", "hier") ou une plage ("du 17 au 19
novembre") et couvrir cette periode a la place. Toujours annoncer
clairement en debut de reponse quelle date/plage est couverte, pour que
l'utilisateur puisse corriger si ce n'est pas celle voulue.

## Identite a filtrer

Le commit author a surveiller est **`mateodevtech <<VOTRE-EMAIL>>`**
-- c'est l'identite git utilisee pour tout le travail humain sur ce
projet dans les trois depots, etablie et verifiee tout au long des
sessions precedentes. Ne jamais se fier a l'identite GitHub authentifiee
par `gh` (`gh api user --jq '.login'`) comme proxy du travail de
l'utilisateur -- elle peut correspondre a un compte de service/deploiement
partage (confirme : `stage-nexora`), pas a l'auteur reel des commits.
Les PR ouvertes via `gh pr create` apparaissent donc sous ce compte de
service cote GitHub ; ce n'est pas un signal fiable pour filtrer "qui a
fait le travail", seulement l'auteur du commit l'est.

## Collecte, par depot

Pour chaque depot du perimetre, dans son dossier :

1. Recuperer les commits de la periode couverte, sur toutes les branches,
   filtres par auteur :
   ```
   git log --all --since="<date> 00:00:00" --until="<date> 23:59:59" \
     --author="mateodevtech\|<VOTRE-EMAIL>" \
     --pretty=format:"%h|%ad|%s" --date=format:"%H:%M"
   ```
   Si le resume court (`%s`) ne suffit pas a comprendre la tache (cas
   frequent pour les commits de ce projet, qui portent des messages
   detailles sur plusieurs lignes), lire le corps complet du commit
   (`git show --no-patch --format="%B" <hash>`) avant de synthetiser.

2. Lister les PR touchees ce jour-la (ouverture OU fusion), sans filtrer
   par auteur GitHub (voir section identite ci-dessus) :
   ```
   gh pr list --repo <org/repo> --state all --json number,title,headRefName,createdAt,mergedAt,state
   ```
   Filtrer ensuite en Python plutot qu'en jq brut (un filtre jq du type
   `.mergedAt // "" | startswith(...)` plante des que `mergedAt` est
   `null` sur certaines entrees -- confirme empiriquement) :
   ```
   gh pr list --repo <org/repo> --state all --json number,title,headRefName,createdAt,mergedAt | python3 -c "
   import json, sys
   data = json.load(sys.stdin)
   date_cible = '<YYYY-MM-DD>'
   for pr in data:
       created = pr['createdAt'][:10]
       merged = (pr['mergedAt'] or '')[:10]
       if created == date_cible or merged == date_cible:
           print(f\"#{pr['number']} | {pr['headRefName']} | created={created} merged={merged}\")
   "
   ```
   Ne retenir que les entrees affichees. Recouper avec les commits du
   point 1 via le nom de branche (`headRefName`) pour attacher le numero
   de PR a la bonne tache -- ne jamais citer un numero de PR sans avoir
   confirme qu'il correspond reellement a un commit de la periode.

3. Si le depot n'a aucun commit de l'auteur ni aucune PR pertinente sur la
   periode, le dire simplement ("Rien sur Kav-frontend ce jour-la") --
   ne jamais inventer d'activite.

## Synthese -- destinataire non technique, c'est la regle la plus importante

Le recap est lu par un chef de projet qui ne comprend pas toujours le
vocabulaire technique (confirme explicitement par l'utilisateur : "le
gestionnaire de projet ne comprend pas tjr"). Consequences concretes,
non negociables :

- **Jamais** de jargon dans le texte final : pas de "endpoint", "DTO",
  "serializer", "PR", "commit", "API", "backend"/"frontend", "repo",
  "TDD", nom de fichier ou de fonction. Si un mot ne serait pas compris
  par quelqu'un qui ne code pas, le reformuler ou le supprimer.
- **Jamais** de numero de PR, de nom de branche, ni de code de chantier
  (`F1.7`, `E-K<n>`, etc.) dans le texte final -- ce sont des reperes
  utiles pour le developpeur, pas pour le chef de projet. Ces elements
  peuvent rester dans le raisonnement interne (pour recouper/regrouper),
  mais ne doivent jamais apparaitre dans la sortie montree a
  l'utilisateur.
- **Regrouper par fonctionnalite livree, pas par depot.** Un meme
  changement touche souvent les trois depots a la fois (ex. "ajouter un
  choix cote outil interne" + "le transmettre cote plateforme" + "afficher
  le choix a l'ecran" sont TROIS taches techniques pour UNE seule
  fonctionnalite livree). Le recap final doit presenter une entree par
  fonctionnalite/capacite livree, pas une entree par commit ni par
  depot touche.
- **Decrire l'effet, pas le mecanisme.** Chaque entree repond a "qu'est-ce
  que ca change pour quelqu'un qui utilise le produit ou qui gere le
  projet", jamais a "qu'est-ce que le code fait techniquement". Exemple :
  pas "ajout d'un champ optionnel formCode dans le DTO de creation de
  dossier KYC", mais "possibilite de choisir quel formulaire utiliser
  quand plusieurs modeles existent pour une entreprise".
- Un correctif de bug peut etre mentionne, mais formule comme un
  probleme resolu pour l'utilisateur final ("la creation d'un compte
  commercial echouait quand certains champs etaient laisses vides -- 
  corrige"), jamais comme une description du code fautif.

Format de sortie, une entree par fonctionnalite/capacite, en gras le
titre bref suivi d'une phrase d'explication :

```
1. **<Titre bref, langage courant>** -- <une ou deux phrases expliquant
   ce qui a change et pour qui/pourquoi, sans aucun terme technique>.
2. ...
```

Pas de decoupage par depot dans la sortie. Pas de ligne de total
PR/commits. Ne jamais inventer une estimation d'heures -- ce n'est pas a
ce skill de decider combien de temps une tache a pris.

Si plusieurs tâches tres differentes ont ete faites le meme jour (pas
seulement des variations d'une meme fonctionnalite), les lister comme
des entrees separees -- regrouper par fonctionnalite ne veut pas dire
tout compresser en une seule ligne si le travail couvre reellement
plusieurs sujets distincts.

## Taches a faire -- deuxieme moitie obligatoire du recap

Le recap ne doit jamais se limiter a ce qui a ete fait : l'utilisateur a
besoin, tous les jours, d'une liste de ce qui reste a faire (confirme
explicitement : "il me faut aussi la liste des tache a faire tte la
journée durant"). Deux sources, toutes les deux a lire a chaque
invocation (rien ne doit venir de la memoire de la conversation, une
invocation future n'en aura aucune) :

1. **Les PR ouvertes, pas encore fusionnees**, sur les trois depots du
   perimetre :
   ```
   gh pr list --repo <org/repo> --state open --json number,title,body
   ```
   Pour chacune, reformuler le titre (et le corps si le titre seul ne
   suffit pas a comprendre l'enjeu) en langage courant, meme regle que
   pour les taches accomplies : decrire l'effet/l'objectif, jamais
   l'implementation. Si le corps de la PR mentionne explicitement une
   limite non corrigee ou un point signale mais pas traite (ce projet a
   l'habitude d'ecrire ce genre de remarque dans ses PR), la reprendre
   aussi comme un point en attente a part entiere.

2. **Le fichier `~/KAV/Kav-backend/POINTS-EN-ATTENTE.md`**, s'il existe
   -- une liste de decisions/problemes connus qui ne sont visibles ni
   dans le code ni dans les PR (ex. un diagnostic en cours, une
   decision de conception jamais prise). Le lire integralement et
   reprendre chaque ligne, dans le meme langage non technique. Si ce
   fichier n'existe pas ou est vide, ne pas inventer de contenu --
   passer cette source sous silence plutot que de combler le vide.

Presenter cette partie separement de ce qui a ete fait, sous un titre
du type "A faire" ou "En attente", meme format a puces numerotees que
la premiere partie. Ne jamais melanger les deux dans une seule liste --
le chef de projet doit pouvoir distinguer d'un coup d'oeil ce qui est
termine de ce qui ne l'est pas.

## Fin

Apres avoir produit le recap, demander simplement si le contenu convient
tel quel ou s'il faut l'ajuster avant transmission -- ne jamais presumer
que c'est pret a envoyer sans confirmation. Si `POINTS-EN-ATTENTE.md` a
ete lu, rappeler a l'utilisateur de le tenir a jour lui-meme (retirer les
lignes tranchees, en ajouter des nouvelles) -- ce skill le lit mais ne
le modifie jamais tout seul.

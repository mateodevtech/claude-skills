---
name: "memoire-contexte"
description: "Ne plus perdre le fil d'un projet entre les sessions ni dans les longues sessions : mémoire externe versionnée, protocole début/fin, compaction contrôlée, sous-agents et vérification."
---

# Mémoire de contexte

## Vérité de départ
Une fenêtre de contexte est finie, et plus elle se remplit, moins le rappel est précis (Anthropic parle de « context rot »). « Ne jamais perdre le contexte » ne veut donc pas dire « tout garder dans la conversation ». Cela veut dire : **ne jamais dépendre de la fenêtre**. Tout ce qui compte vit dans le dépôt, est relu au bon moment, puis est vérifié contre la réalité (code, git, tests).

## 5 principes
1. **Le chat est jetable, le dépôt est la mémoire.** Une décision non écrite n'existe pas.
2. **Petit et à haut signal.** Ce qui est toujours chargé reste court ; le reste est chargé à la demande, au moment utile.
3. **Un seul endroit par type d'information** (pas de doublons qui divergent).
4. **Écrire au moment de la décision**, pas à la fin de la session.
5. **Vérifier plutôt que croire** : un état relu est confronté au code et à `git`, jamais accepté tel quel. Ce qu'un outil peut faire respecter (test, lint, hook, CI) ne se met pas en simple prose : un test est une mémoire exécutable.

## Architecture de la mémoire (par couches)
- **Couche 0, toujours chargée** : `CLAUDE.md` / `AGENTS.md`. Règles essentielles, commandes de build et de test, pointeurs vers les autres fichiers, protocole de session. Court (viser 60 à 150 lignes). Chaque ligne passe ce test : « si je la supprime, l'IA fera-t-elle une erreur ? » Sinon, la supprimer. Aucune info éphémère, aucune contradiction.
- **Couche 1, vérité stable** : `CAP.md` (besoin, non-objectifs), `GLOSSAIRE.md`, `DECISIONS.md`, `ARCHITECTURE.md`, `CONVENTIONS.md`. Chargés à la demande.
- **Couche 2, état vivant** : `STATE.md` (voir modèle).
- **Couche 3, passages de relais** : `handoffs/AAAA-MM-JJ-sujet.md` pour toute tâche qui dépasse une session.
- **Couche 4, preuves** : tests, historique git, CI, hooks. Commits fréquents et messages clairs : git est la mémoire fine.

## Protocole de session
### Début (2 minutes)
1. Lire couche 0, puis `STATE.md` et le dernier handoff ; charger le reste seulement si la tâche le demande.
2. Vérifier la réalité : `git status`, `git log` récent, tests rapides.
3. Reformuler en 5 lignes : où on en est, prochaine étape, décisions qui contraignent. Signaler tout écart entre les notes et le code **avant** d'agir.

### Pendant
- Décision prise → `DECISIONS.md` dans la minute. Nouveau terme métier → `GLOSSAIRE.md`. Piège découvert → `STATE.md`.
- Chercher avant de créer. Une session = un objectif ; changer de sujet = nouvelle session.
- **Seuil** : à environ la moitié de la fenêtre, ou à la fin d'une sous-tâche, faire un checkpoint (mise à jour des fichiers), puis soit compacter manuellement avec une consigne explicite, soit repartir d'une session propre à partir du handoff. Ne pas attendre la compaction automatique.
- **Compaction** : demander de conserver décisions d'architecture, bugs non résolus, détails d'implémentation, critères d'acceptation, fichiers en cours ; de jeter sorties d'outils redondantes et essais abandonnés. Ne jamais compter sur elle pour les décisions : elles sont déjà dans le dépôt.
- **Déléguer** les lectures volumineuses (explorer un module, lire des logs, comparer beaucoup de fichiers) à un sous-agent qui renvoie un résumé court avec références fichier:ligne. Le contexte principal reste propre.

### Fin
1. Mettre à jour `STATE.md`, `DECISIONS.md`, `GLOSSAIRE.md`. Écrire un handoff si la tâche est inachevée. Committer.
2. **Test de l'amnésique** : un lecteur sans aucun souvenir peut-il reprendre le travail en lisant uniquement ces fichiers ? Si non, compléter.

## Signaux de perte de contexte
L'IA redemande ce qui est déjà décidé, renomme un concept, recrée un utilitaire existant, contredit une décision, répète une erreur déjà corrigée, ou donne des résumés vagues. Réaction : s'arrêter, relire couches 1 et 2, comparer au dépôt, réparer l'écart, puis continuer.

## Automatiser (selon l'outil)
- Claude Code : `CLAUDE.md` hiérarchique, compaction manuelle avec consigne, session propre ou reprise, sous-agents, hooks (par exemple injecter `STATE.md` au démarrage de session et sauvegarder l'état avant une compaction), skills pour les procédures récurrentes.
- Claude.ai : un Projet avec les fichiers de mémoire joints.
- Autre outil : même arborescence dans le dépôt et fichier d'instructions équivalent.
- Jamais de secrets, mots de passe ni données personnelles dans ces fichiers.

## Modèles
**STATE.md** : Date · Fait et prouvé (avec preuve) · En cours · Bloqué · Décisions récentes (liens) · Pièges découverts · Prochaine étape unique.
**Handoff** : Statut · Fichiers touchés · Décisions · Bloqué · Suivant · Commande de reprise.

## Sources de la méthode
Anthropic, « Effective context engineering for AI agents » (contexte comme ressource finie, compaction, notes structurées, sous-agents) et le cookbook de contexte (mémoire, compaction, nettoyage des résultats d'outils). La skill `coherence-projet` utilise les mêmes fichiers.
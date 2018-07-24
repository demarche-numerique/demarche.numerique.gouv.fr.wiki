- Demander à tout le monde de recetter
- S’assurer que la colonne “À recetter” du [tableau de bord du projet](https://github.com/betagouv/tps/projects/1) est vide
- Demander aux devs s’ils sont OK pour la MEP
- Pendant que `master` pointe encore sur l’ancienne release, ouvrir la [page de comparaison master / dev](https://github.com/betagouv/tps/compare/master...dev) qui servira à rédiger la release note dans une étape ultérieure
- En local, s’assurer que `dev` et `master` sont à jour, puis merger `dev` dans `master` et pousser `master` sur `origin`
- Créer [une nouvelle release sur GitHub](https://github.com/betagouv/tps/releases/new) et y inclure le changelog des modifications
  * Pour le titre, utiliser le format `YYYY-MM-DD-XX` (où `XX` est le numéro de la release du jour en question)
  * Pour le contenu, utiliser le format suivant, à alimenter avec la page de comparaison ouverte plus haut ainsi que les issues dans la colonne “Prêt à mettre en prod” du project :
```
# Nouveautés

- Item 1

# Améliorations et correctifs

## Majeurs

- Item 2

## Mineurs

- Item 3

# Technique

- Item 4
```
- Poster un [message de succès](https://github.com/betagouv/beta.gouv.fr/wiki/Slack#--succ%C3%A8s-) sur [`#startup-ds`](https://startups-detat.slack.com/messages/startup-ds) une avec le lien vers la release
- Faire le ménage dans le [project](https://github.com/betagouv/tps/projects/1) :
  * Déplacer dans la colonne “À communiquer” les issues avec le label `a-communiquer`
  * Enlever de la colonne les autres issues (flèche en haut à droite de la carte, puis "Remove from project")
- Si la mise en production est conséquente, envoyer une newsletter informant nos utilisateurs des mises-à-jour principales
- Traiter les issues avec les tags `a-communiquer` et `sentry`, cf. [[Gestion des issues | Utilisation des issues#Gestion des issues]]
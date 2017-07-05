- Demander à tout le monde de recetter
- S’assurer que la colonne “À recetter” du project est vide
- Demander aux devs s’ils sont OK pour la MEP
- En local, s’assurer que `dev` et `master` sont à jour, puis merger `dev` dans `master` et pousser `master` sur `origin`
- Créer [une nouvelle release sur GitHub](https://github.com/sgmap/tps/releases/new) et y inclure le changelog des modifications
  * Utiliser [le format utilisé par une release précédente](https://github.com/sgmap/tps/releases/tag/2017-06-12-01)
  * Pour le contenu, voir [le diff entre `dev` et `master`](https://github.com/sgmap/tps/compare/master...dev) et les issues dans la colonne “Prêt à mettre en prod” du project
- Poster un [message de succès](https://github.com/sgmap/beta.gouv.fr/wiki/Slack#--succ%C3%A8s) sur [`#incubateur-annonces`](https://startups-detat.slack.com/messages/incubateur-annonces) une avec le lien vers la release
- Faire le ménage dans le project :
  * Déplacer dans la colonne “À communiquer” les issues avec le label `a-communiquer`
  * Enlever de la colonne les autres issues (flèche en haut à droite de la carte, puis "Remove from project")
- Si la mise en production est conséquente, envoyer une newsletter informant nos utilisateurs des mises-à-jour principales
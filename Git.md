# Branches

- `dev`, branche qui contient le code du site tel qu'il est [en intégration](https://dev.demarches-simplifiees.fr/)
- `master`, branche qui contient le code du site tel qu'il est [en production](https://www.demarches-simplifiees.fr/)

# Workflow

- Pour chaque ensemble de modifications, créer une branche associée
- Une fois les modifications faites, créer une pull request sur GitHub
- Quand la pull request a été validée :
  * rebaser la branche par rapport à `develop`
  * push-forcer la branche sur `origin`
  * merger la PR

# Bonnes pratiques

- Donner un nom descriptif à ses branches
- Dans le cas où un commit corrige un bug ou implémente une feature, commencer le message de commit par `[Fix #XX]` ou `[Ref #XX]`
- Les messages de commit sont écrits en anglais
- Faire une branche par "sujet", ne pas faire de branches trop lourdes
- Faire les commits les plus unitaires possible
- Les commits correctifs sont à fixuper dans les commits qu'ils corrigent
- Séparer les modifications relatives à du nettoyage dans un commit séparé, voire une PR séparée

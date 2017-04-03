# Workflow Git

## Nouvelle feature
* Pour chaque nouvelle feature créer une branche `feature-x` associée
* Une fois les modifications faites, créer une pull request sur Github
* Quand la feature est prête à être merge dans `develop`:
  * rebase `develop` sur la branche `feature-x`
  * push-force la branche `feature-x`
  * puis merger `feature-x` dans `develop`
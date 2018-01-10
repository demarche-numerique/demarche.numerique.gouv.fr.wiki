- Optimiser les assets avant de les commiter
  * Avec [`svgo`](https://github.com/svg/svgo) pour les SVG
  * Avec [ImageOptim](https://imageoptim.com/) pour les PNG et JPG. Faire attention à [ne pas supprimer les “optional chunks”](https://github.com/betagouv/beta.gouv.fr/pull/505#pullrequestreview-23937817), pour tous les formats d'images (à configurer dans ImageOptim)

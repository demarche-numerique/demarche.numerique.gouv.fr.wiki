_Prototype de feuille de route 2023 établie par l'équipe de la DINUM (novembre 2021)_

# Roadmap 2023

- Animation DS
    - rassembler physiquement au premier trimestre 2023 les différents acteurs (admin, instructeurs, usagers, contributeurs, equipe coeur)
    - contributeurs : faire avancer un sujet (sso par exemple) où ce sont les contributeurs qui sont moteurs
    - rencontrer davantage les utilisateurs

- Gouvernance DS
- Améliorer la qualité des démarches
    - Package Demarches de qualité

- Interopérabilité
    - "augmenter" le dossier
    - rpa dernier km

- Améliorer l'expérience instructeur
  - informer des nouvelles fonctionnalités 
  - etq instructeur, envoyer les dossiers par lots aux experts invités
  - permettre aux instructeurs de rerouter les dossiers
  - interface instructeur
  - SVA/SVR
  - canal messagerie usager-instructeur
  - permettre la modification et la soumission d'un dossier par un instructeur pour le compte d'un utilisateur avec son authorisation

- côté admin
  - informer des nouvelles fonctionnalités 
  - choisir quels éléments on envoie à l'expert invité
  - améliorer la mise en forme attestation, etc
  - choisir les champs à vider lors de la duplication usager
  - délégation de création de compte admin
  - ajout csv même sans routage et si démarche en test
  - copier un champ (dans un formulaire ou dans un autre formulaire)

  - traitement par lot

- Améliorer le support
  - intégrer le support dans DS
  - faq par type utilisateur
  - intégrer la doc dans DS

- Améliorer l'UX/UI Formulaire
  - signaler les erreurs de remplissage à l'usager 
  - champ commune
  - conditionnel
    - par section complète
    - dans un bloc répétable
    - côté instructeur
    - sur routage
  - pouvoir choisir pour chaque pj si doc unique ou possibilité d'en mettre plusieurs
  - résoudre le problème de la fatalité (pas possible de déposer un dossier lorsqu'un usager a un profil particulier qui ne rentre pas dans les cases, et qu'il aimerait l'expliquer à l'instructeur. Champ libre ?)

- Prolonger le travail initié sur la sécurité

- nettoyage (dossiers et usagers)

## Points à approfondir

- autosave en construction
- generaliser workflow existants ?
- connecteur vers BI ?

# Prototype de feuille de route 2022 établie par l'équipe de la DINUM (novembre 2021)_

- [x] Admin: champs conditionnel
  - [x] v1
  - [ ] v1.1 : a appliquer sur le routage
  - [ ] v1.2 : les sections [un groupe de champs]
- [x] Admin: améliorer l'archivage des dossiers
  - [x] generalisation des exports pour les admins
  - [ ] confirmation que le systeme marche bien a l'échelle
- [ ] Instructeurs : traitement multiple de dossiers
  - [x] archivage multiple de dossiers
  - [x] acceptation multiple de dossiers
  - [ ] faire toutes les autres actions, jusqu'a traiter toutes les pages d'un coup 
- [x] Usagers : Faciliter pour l'usager la possiblité de contacter l'administration pour une démarche donnéees
  - essai de mettre un robot pour tester les numéros, ne marche pas car appelle d'autres robots
  - [x] on a renforcé le texte pour mettre des info correctes
  - tester le format des numéro de tel ?
- [ ] Usagers
  - [ ] (engagement: budget plan de relance, fin 2022) interconnection des api particulier france connecté
  - [ ] (engagement: budget plan de relance, fin 2022) exposer les avancements des dossiers sur MonFranceConnect
- [ ] Usagers : implémenter le travail de l'UX
  - [x] taille des inputs
  - [ ] message des erreurs a coté des champs + résumé en haut
  - [ ] amelioration de l'accessibilité (grâce notamment au recrutement d'une experte)
- [ ] Décideurs : Statistiques sur les démarches de mon ministère
  - [x] associer une zone à chaque démarche
  - [x] lister toutes les démarches d'une zone
  - [ ] open data
    - [x] publier les chiffres aggrégés
    - [ ] publier le contenu des démarches
- [ ] Décideurs: offre d'accompagnement
  - [x] Tour de France
  - [x] Guide avec la DITP
  - [x] webinaire spécialisé
  - [ ] (engagement: budget fast 2022/2023) professionnalisation des ministères pour utilisation de DS
- [x] Contributeurs : mettre en place la communauté des contributeurs
  - [x] point mensuel
- [ ] Securité (engagement plan de relance, fin 2022) : migrer vers un hébergement SecNumCloud
  - [x] mise en place d'un env de développement
  - [ ] mise en place d'un env de production
  - [ ] conformité juridique et sécu

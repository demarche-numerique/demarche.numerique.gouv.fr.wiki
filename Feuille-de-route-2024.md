Remise en forme de la roadmap

# Vision

Faciliter la vie des citoyens

# Objectifs

- doubler le nb de démarches
- des questions plus compréhensibles
- moins de questions par formulaire
- améliorer la collaboration entre l'usager et l'instructeur
- faciliter la vie à l'instructeur
- augmenter la transparence des démarches
    
    
## En tâche de fond

- sécurité
- accessibilité
- performance

# Feuille de route 2024

## Semestre 2 

In progress : 
- [ ] traitement automatisé des PJ, @sim est dessus (le lecteur de 2doc)
- [ ] 2fa : concretement utiliser agent connect pr forcer le 2fa des agents, Agent Connect fait le boulot
- [ ] attestation v2 (ac du sytle), @colinux est dessus
- [ ] export (plus de liberté / personnalisation sur les exports), @krichtof est dessus
- [ ] modif dossier par instructeur, @tchak est dessus
- [ ] filtrer les sous champs (ETQ instructeur, pouvoir filtrer les dossiers par les info d'un champs de type SIRET, mais en cherchant sur la réponse API entreprise), @mfo a fait un bébé POC
- [ ] stop spam (assurer le COI, eviter la saisie de mail avec des typos, cleaner la db de la bad data), @lisa-durand est dessus
- [ ] open data (sortir de la donnée des types de champs de DS afin de la mettre a dispo pour de la data science / ia)
- [ ] label sur dossiers (cible etant : 1. permettre de la validation hierarchique / 2. utiliser les labels pour d'autres status / 3. équivalent aux post-it)
- [ ] refonte interface instructeur (donc digerer et agir sur les ITWs administrateur de notre UX)
- [ ] prise de rdv
- [ ] api particulier, champs : Caf coefficient familiale et Status Etudiant


RAF en 2024 :

- Réflexion 2ieme zone (+ commandes ?)
  - espoir bare metal ovh secnum, en actif/actif, vrack interne ?

- clippy, l'assistant pour l'éditeur de champs afin d'aider les administrateurs a construire des formulaire simple et sans redondance
  - rajouter le son de motus (hooooo la boule noire)

- dilnuf interne (éviter aux usagers d'avoir a re-saisir les mm infos de dossier en dossier)
  - technique a base de clée technique
  - Paul : est ce qu'il y a suffisamment de cas pour que ce soit pertinent
    - c'est une typologie particuliere d usager

- champs et API (permettre aux administrateurs d'utiliser des sources de données externes dans les champs d'une demarche
  - peut etre essayer d'abords d'attacher un fichier referentiel (excel / csv) directement au champ ?

- Conditionnel – sur les sections (permettre aux administrateurs de conditionner tous les champs d'une section en 1 seul endroit)

- Conditionnel – permettre d'avoir des groupes de OU et ET (pour le moment on fait soit du ou, soit du et).

- Personnaliser les IDS des dossiers. a +10M de dossier, les IDs unique des dossiers ne sont pas tres fonctionnel pour permettre des echange fluide/facile entre administration et citoyen
  - faire gaffe au support

voir en 2025

- documenter comment faire des stats (permettre aux administrations qui souhaitent faire du reporting/stats de cabler un superset ac leurs demarche)
- personnaliser les mail sortant de ds (donc ajouter un minimum d'info personnelle sans pour autant leaker de la data et se faire retoquer par le RSSI)
- signer les PDF (ex: attestation ursaff, qui donne un code, et on peut retrouver les infos basique de l'attestation en saisissant ce code sur un lien)



## annexes
- sms -> **on a decidé d'abandonnée l'idée**


## Semestre 1
- [x] Affichage PJ côté instructeur
- [x] Conditions avant dépôt
- [x] accusé lecture
- [x] améliorer éditeur
- et bcp d'autres choses
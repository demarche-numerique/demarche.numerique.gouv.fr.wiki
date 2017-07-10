# Comportement actuel

Un dossier est suivi si :
* l'accompagnateur émet un commentaire sur le dossier (CommentairesController:create)
* l'accompagnateur clique sur le bouton suivre d'un dossier

Légende urbaine qui s'avère être fausse :
* instruire un dossier ne provoque pas le 'suivi' de ce dossier.

# Comportement cible

Un dossier est suivi si :
* l'accompagnateur clique sur le bouton suivre
* l'accompagnateur émet un commentaire sur le dossier
* l'accompagnateur passe le dossier en instruction

Un dossier n'est plus suivi si :
* le dossier est archivé
* le dossier est supprimé (par le biais de la procédure)

On peut suivre un dossier si (conditions d'affichage du bouton) :
* le dossier est en instruction ou en construction, et il n'est pas archivé

# Conséquences cibles du suivi dossier

* l'accompagnateur reçoit une notification lorsque le dossier, quel que soit son état, est modifié par par quiconque
* l'accompagnateur reçoit par mail la liste des dossiers suivis en construction et en instruction

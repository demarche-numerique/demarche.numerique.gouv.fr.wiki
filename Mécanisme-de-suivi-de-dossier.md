# Ancien Comportement

Un dossier est suivi si :
* l'instructeur émet un commentaire sur le dossier (CommentairesController:create)
* l'instructeur clique sur le bouton suivre d'un dossier

Légende urbaine qui s'avère être fausse :
* instruire un dossier ne provoque pas le 'suivi' de ce dossier.

# Comportement cible

Un dossier est suivi si :
* l'instructeur clique sur le bouton suivre (OK)
* l'instructeur émet un commentaire sur le dossier (OK nouvelle UI)
* l'instructeur passe le dossier en instruction (OK)

Un dossier n'est plus suivi si :
* le dossier est archivé (OK nouvelle UI)
* le dossier est supprimé (par le biais de la procédure) (OK)

On peut suivre un dossier si (conditions d'affichage du bouton) :
* le dossier est en instruction ou en construction, et il n'est pas archivé (OK)

# Conséquences cibles du suivi dossier

* l'instructeur reçoit une notification lorsque le dossier, quel que soit son état, est modifié par par quiconque
* l'instructeur reçoit par mail la liste des dossiers suivis en construction et en instruction

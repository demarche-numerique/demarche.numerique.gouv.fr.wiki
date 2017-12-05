# But
La notification permet au gestionnaire de savoir si un dossier a subit des modifications par l'usager, si de nouveaux avis ont été rendus ou si des annotations privées ont changées.

# Comportement actuel
Une notification est ajoutée lors de la sauvegarde `after_save :internal_notification` de 
* cerfa
* champ
* commentaire
* pièce justificative
* avis

les notifications sont modélisées sous la forme d'un objet `Notification already_read: bool, list: string[], type_notif: string`

# Comportement cible
_brouillon_

on veut être notifié lorsque
* des champs publiques, privée ont été modifiés
* des pièces jointes ont été ajoutés
* des avis ont été ajoutés
* ...

## Implémentation

on propose d'ajouter une méthode à dossier
```
def modifications_since(datetime)
  Modifications.new(self, updated_champs_since(datetime), updated_comments_since(datetime))
end
```
de rajouter un champ datetime `last_view_at` à la table `follows`,
et d'ajouter à accompagnateur

```
def notifications
  follows.map { |f| f.dossier.modifications_since(f.last_view_at) }
end
```

## Avantages
* Plus de gestion d'état compliquée (`next_step!`)
* Facilement extensible à de nouveaux évènements, nouveaux avis par exemple
* Gestion des notifications par gestionnaire

## Prérequis
les champs doivent posséder les champs updated_at
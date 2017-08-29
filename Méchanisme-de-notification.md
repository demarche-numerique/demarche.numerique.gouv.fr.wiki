# But
La notification permet au gestionnaire de savoir si un dossier a subit des modifications par l'usager.

# Comportement actuel

Les modifications peuvent être :
* un nouveau commentaire
* l'ajout de pièces jointes (description_controller:86)

Pour que le gestionnaire bénéficie de cette fonctionnalité, il faut qu'il suive le dossier.

## Implémentation

La notification est stockée dans le champ `state` du dossier, `state = updated`. Cette valeur n'est possible que si le dossier est en construction.
De plus le mécanisme est partagé entre tous les accompagnateurs.

### Machine à état
La mise à jour de cet état se fait uniquement dans la méthode `next_step!` du modèle dossier.

![state](https://user-images.githubusercontent.com/907405/29820333-6e9fe2a2-8cc4-11e7-997c-c03b943844ec.jpg)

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
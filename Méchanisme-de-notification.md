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

## Utilisation
### updated

La valeur updated ne semble être utilisée nul part directement.
```
grep -R updated app/ | grep -v dossier.rb | grep -v scss | grep -v updated_at | grep -v states
app//views/dossiers/_dossier_show.html.haml:        
  - if !@current_gestionnaire && ["draft", "updated", "replied", "initiated"].include?(@facade.dossier.state)
app//views/layouts/left_panels/_left_panel_backoffice_dossierscontroller_index.html.haml:            
  .updated-at-index= dossier.first_unread_notification.created_at.localtime.strftime('%d/%m %H:%M')
```

le champ est utilisé à travers le scope `waiting_for_gestionnaire` qui est utilisé par `dossiers_waiting_gestionnaire_total` dans le dossier facade, qui à son tour est appelé lors du dashboard synthétique des procédures coté admin pour savoir combien de procédure sont en attentes de réponse gestionnaire.

### replied
idem pour replied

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
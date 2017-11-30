# ETQ Accompagnateur, il est pénible actuellement de devoir retourner sur la liste des dossiers, trouver la bonne page de la liste et cliquer sur le dossier, et recommencer à chaque fois.

Exemples à trouver

# Solution envisagée

## Meilleure solution (selon MMA)
Sur la liste des dossiers, liens vers les dossiers contiennent en paramètre le contexte de la liste (nom de l'onglet + page).
Ces paramètres sont conservés entre les différents onglets du dossier en repassant dans les helpers de lien ces paramètres.

Au final, si ces paramètres sont présents, un bouton supplémentaire 'retour à la liste' est affiché pour retourner au bon endroit dans la liste.

### Avantages

* Contexte clair associé à chaque page
* Absence de comportement magique / absence d'effet de bord

### Inconvénients

* Il faut propager les params sur tous les liens et bouton d'action
* L'accompagnateur doit repasser par la liste pour aller au dossier suivant, mais il peut le faire quand meme si on veut, donc ça va

## Meilleure solution (selon SLE)
Au moment de visualisation de la liste, on stocke coté client, la liste des dossiers id.
Au moment de l'affichage d'un dossier, si la liste existe, on calcule coté client le bouton next et suivant

### Avantages
* C'est plutôt simple à faire

### Inconvénients
* possibilité de comportement magique, mais qui n'aime pas la magie ?
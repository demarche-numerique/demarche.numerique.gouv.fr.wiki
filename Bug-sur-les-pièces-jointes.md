### Contexte
On a 2 types de pièces jointes dans les formulaires : 
- Ancienne pièce jointe : elles sont créées dans l'onglet "piece jointe" et affichées à la fin du formulaire. Le poids total supporté par le serveur est limité à 20 mega
- Nouvelle pièce jointe : elles sont crées dans l'onglet "champ", disponible dans type par "pièce justificative. Pour l'usager, elles apparaissent dans le corps du formulaire. Le poids total supporté limité à 500 mega. Et la vérification faite par le serveur est  différente. Concretement quand l'usager appuie sur "soumettre un dossier", ça se fait en 2 temps : 
1/ un serveur enregistre d'abord les pièces jointes et genère des liens pour chacune
2/ le dossier est soumis avec le contenu du dossier, et uniquement les liens des PJ

Aujourd'hui les nouvelles pièces jointes sont activées à la demande. On va généraliser ça dans le futur. Et à terme l'onglet "pièce jointe" dans l'interface administrateur n'existera plus, et nous convertirons toutes les anciennes pièces jointes en nouvelles pièces jointes. 

### Problème généré au support
Quand les usagers ont beaucoup de PJ a enregistrer (avec l'ancienn type de PJ), et que le total dépasse les 20 mega, ça pète. 

Conséquence : on a des appels d'usager disant 
- "je n'arrive pas à enregistrer mon brouillon" : l'usager clique sur enregistrer, ça affiche "envoi...", et ça reste comme ça. 
- "je n'arrive pas à soumettre mon dossier" 
Parfois ça génère un message d'erreur de ce type : "echec de la connexion sécurisé [...] La plateforme que vous essayé de consulter ne peut pas être affichée car l'authenticité des données reçues ne peut être vérifiée] .

Solution: 
Ajouter les PJ une à une en enregistrant à chaque fois, puis soumettre le dossier. 
Le but : le serveur va enregistrer une à une les PJ, comme ça on ne dépassera pas la limite des 20 mega. 
Par ex : s'il y a 2 PJ de 15 mega chacune, le serveur enregistre d'abord la première, puis la deuxième. Donc on evite qu'il ait 30 mega d'un coup à enregistrer et que ça pète. 

Attention : on a pas de solution aujourd'hui pour que l'usager puisse supprimer les PJ. Si cela lui demande un travail important de recommencer le formulaire depuis le début, demander à un développeur de supprimer les PJ manuellement. 
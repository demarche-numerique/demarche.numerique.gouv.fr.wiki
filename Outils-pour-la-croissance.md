Cette page répertorie les différents outils utilisés pour suivre et améliorer la croissance.

## Emails automatiques sur SendInBlue

Le but est d'envoyer des messages email ou via le chat qui soient ciblés et contextualisés aux usagers de la plateforme afin de les aider dans son utilisation. 

Actuellement, seuls les administrateurs bénéficient de ces messages et uniquement entre le moment où ils s'inscrivent et celui où ils passent en production une 1re démarche. Cette étape clef est importante, car la grande majorité des administrateurs ne publient jamais de démarche. 

Dans ce message on compte : le message de bienvenu avec différent lien pour aider a publier sa première démarche, un message pour prendre RDV avec nous si on n’a pas publier de démarche 1 mois après son inscription, un message pour nous contacter si on n’a pas réussi a valider son compte DS après 2 mois, etc. 

Certains emails peuvent aussi servir a connaitre le taux de satisfaction des administrateurs actifs après 3 mois d'utilisation de DS

Voir la vidéo : https://youtu.be/q1UZMLCrODo

## Matomo

Matomo permet de connaitre précisément le nombre, la qualité et la provenance des visites des utilisateurs sur notre site. 

- Le nombre : permets de savoir si on est passé au journal de 20h :D 
- La qualité : les usagers quittent-ils le site sans avoir rempli de démarche ? Pourquoi ?
- La provenance : d'où vient notre trafic ? Est-il légitime ? 

Il est important de surveiller ces statistiques régulièrement afin de pouvoir détecter au plutôt une hausse future de notre support, mais aussi de notre charge serveur. 

## Metabase

Metabase permet de faire et d'enregistrer des questions (requêtes SQL) sur notre base anonymisée. Cela permet de rester au plus proche de nos données et donc de l'usage qui est fait de l'outil. Cette interface est très visuelle, ce qui permet à un non Dev de faire des requêtes moyennant une formation d'une heure. 



## SurveyGizmo

SurveyGizmo permet de créer facilement des sondages et enquêtes performants. Nous l'utilisons pour connaitre le taux de satisfaction des admins, mais aussi savoir ce qu'ils voudraient comment fonctionnalités.

Parmi ces questions, la plus importante est le NPS (Net Promoter score). 


## Linkody

Abandonné. Linkody permettait de connaitre les pages web qui diffusaient des liens vers notre site. Typiquement les liens d'une démarche. Bien pratique pour savoir si une démarche est en ligne, ou si un webmaster a mis un mauvais lien vers une démarche (lien mort ou lien de connexion), source de support. 

## Zapier

Zapier permet d'automatiser beaucoup de choses et de faire communiquer différents outils entre eux. En gros Zapier permet d'implémenter des règles entre logiciels que nous utilisons déjà, sous la forme "SI il se passe ceci sur ce logiciel, alors que je veux qu'il se passe cela sur tel autre". 
Exemple : Si un RDV est pris par un admin sur calendly , alors je veux une notification de ces RDV, avec les détails, sur le slack Bizdev. 

La plupart de nos outils sont compatibles avec Zapier : Pipedrive, Sendinblue, Slack, Sentry, Gmail (ou une autre messagerie) etc. 

Zapier est donc parfait pour automatiser des taches répétitives

Vidéo : https://youtu.be/Z3tD4hCZbPQ
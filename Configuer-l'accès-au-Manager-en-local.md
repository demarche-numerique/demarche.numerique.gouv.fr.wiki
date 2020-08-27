Pour accéder au Manager en environnement de développement local :

1. Dans le fichier `.env`, remplir les variables `GITHUB_CLIENT_ID` et `GITHUB_CLIENT_SECRET` par les identifiants d'une application GitHub valide.
2. En local, créer un nouvel Administrateur en exécutant la tâche :
    ```shell
    $ bin/rake superadmin:create\["email.de.votre.compte.github@exemple.fr"\]
    ```
3. Il est maintenant possible de s'authentifier dans le Manager avec votre compte Github.
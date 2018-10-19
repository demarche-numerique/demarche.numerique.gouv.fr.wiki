# Processus de MEP temporaire pour le double run

* sur la dev
  * merger sur la branche `dev`
  * ouvrir un tunnel sur l'env de dev
  * http://localhost:8000/root/deploy/-/jobs
  * lancer un job (un triangle à droite des lignes)

* sur la prod
  * merger sur la branche `master`
  * attendre que circle déploie sur l'infra legacy
  * ouvrir un tunnel sur l'env de prod
  * http://localhost:9000/root/deploy/-/jobs
  * lancer un job (un triangle à droite des lignes)

# Gestion du loadbalancer

plus d'info la http://localhost:9000/root/ansible/wikis/loadbalancer
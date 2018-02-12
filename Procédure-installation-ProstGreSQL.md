La procédure d'installation décrite ci-dessous à été testé sur un PC tournant sous Ubuntu.

# Mise à jour Finger

`sudo apt-add-repository main`

`sudo apt-get update`

`sudo apt-get install finger`

# Installation du serveur PostgreSQL

On installe postgreSQL : 

`sudo apt-get install postgresql postgresql-contrib`

Une fois l'installation faite, progre crée un utilisateur "postgres". On switch sur ce user.

`sudo -i -u postgres`

puis on peut rentrer dans un commande prompt : 

`psql`


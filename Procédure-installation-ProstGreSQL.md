La procédure d'installation décrite ci-dessous à été testé sur un PC tournant sous Ubuntu.

# Installation du serveur PostgreSQL

On installe postgreSQL : 

`sudo apt-get install postgresql postgresql-contrib`

Une fois l'installation faite, progre crée un utilisateur "postgres". On switch sur ce user.

`sudo -i -u postgres`

puis on peut rentrer dans un commande prompt : 

`psql`


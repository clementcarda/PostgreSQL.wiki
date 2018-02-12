La procédure d'installation décrite ci-dessous à été testé sur un PC tournant sous Ubuntu.

# Installation du serveur PostgreSQL

On installe postgreSQL : 

`sudo apt-get install postgresql postgresql-contrib`

Une fois l'installation faite, progre crée un utilisateur "postgres". On switch sur ce user.

`sudo -i -u postgres`

puis on peut rentrer dans un commande prompt : 

`psql`

# Installation pgAdmin

PgAdmin nécessite d'autres composants pour fonctionner (Python 2, Virtualenv, pip) nous allons tout installer d'un coup.

`sudo apt-get install python2.7-dev virtualenv python-pip libpq-dev`

Nous allons isoler l'environnement de travail python : 

`mkdir -p ~/apps/pgadmin4/`

`cd ~/apps/pgadmin4`

`virtualenv venv -p /usr/bin/python2.7`

`source ./venv/bin/activate`

Maintenant que l'on a cloné l'environnement, on lance l'installation de postgre.

`wget https://ftp.postgresql.org/pub/pgadmin/pgadmin4/v2.0/pip/pgadmin4-2.0-py2.py3-none-any.whl`

`pip install pgadmin4-1.4-py2.py3-none-any.whl`

Comme pgAdmin4 à besoin du fichier "config.py" pour fonctionner on va donc le coller dans "config_local.py" :

`cp ./venv/lib/python2.7/site-packages/pgadmin4/config.py \
./venv/lib/python2.7/site-packages/pgadmin4/config_local.py`


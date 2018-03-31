# Installation PostGre

Première étape vérifier le système est à jour.
Passer en root

`su - root`

`apt update`

`apt upgrade`

Nous installons ensuite la derniére version de Postgre 

`apt-get install postgresql`

Postgre sera installé. 
Pour démarrer le service : 

`systemctl start postgresql`

Pour accèder à postgre : 

`su - postgres`
`psql`

On peut changer le mot de passe de postgre via la commande : 
`sudo passwd postgres`


# Installation PgAdmin4

Si ce n'est pas le cas, passer en root
`su - root`

Nous allons créer un "Virtual environment" : 
`apt-get install virtualenv python-pip libpq-dev`


`cd`


`virtualenv pgadmin4`

Maintenant nous allons activer pgadmin4 : 
 
`cd pgadmin4`

`source bin/activate`

Télécharger pgadmin4: 
`wget https://ftp.postgresql.org/pub/pgadmin/pgadmin4/v1.4/pip/pgadmin4-1.4-py2.py3-none-any.whl`

Puis installons pgadmin4 : 
 `pip install pgadmin4–1.4-py2.py3-none-any.whl`

On l'active : 

`cd ~/pgadmin4/`

`source bin/activate`


On l'exécute : 

`python lib/python2.7/site-packages/pgadmin4/pgAdmin4.py`


Lors de l'exécution du programme Python, si vous recevez un message indiquant l'absence de paquets : 

Le plus souvent l'erreur peut être résolu en utilisant : 
`pip install {Nom_du_module}`

Seul psycopg2 peut necessité une commande spéciale : 

`virtualenv -p /usr/bin/python3 test_env`

`source test_env/bin/activate`

`pip install psycopg2`

`pip3 install psycopg2`


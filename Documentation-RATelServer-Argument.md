**Cette documentation permet d'expliquer le fonctionnement du serveur (RATelServer.py) ainsi que ses fonctionnalités.**

---
## Fonctionnement :

Le fonctionnement du serveur peut varier en fonction des arguments passés, c'est pour cela que je vais essayer de faire une description assez générale du serveur.  

Lors de la connexion d'un nouveau client sur le serveur, le client envoie les premières informations : le token, le dossier actuel du RAT, les droits de l'utilisateur et le login de l'utilisateur. Cette étape est appelée HANDSHAKE. 

À chaque nouveau client, le serveur attribue un ID qui est présenté comme un numéro de session. 
Une fois le HANDSHAKE fini, le serveur stocke toutes les informations reçues (Numéro de session, adresse IP, port, chemin du RAT, les droits de l'utilisateur et login de l'utilisateur) dans un base de données SQLite.

Cela permet en cas de problèmes de réseau ou autres, d'identifier et de reconnecter les clients au serveur.

---
## Arguments:  
|Argument|Syntax|Example|Commant|
|--------|------|-------|-------|
|**-i** / **--ip**| `--ip <ip of server>`| `-i 127.0.0.1`|The ip address of the server, cela est pratique si vous avez plusieurs adresses IP.
|**-p** / **--port**| `--port <port of server>`| `--port 4444`| Le port d'écoute du serveur.|
|**-t** / **--time** | `--time <seconds>`| `--time 120` | Le nombre de secondes d'envoi automatique d'un message pour vérifier si la connexion est vivante ou morte.|
|**-pa** /**--password** | `--password <your password>` | `--password ciscoTheBoss` | Le mot de passe pour chiffrer et déchiffrer les données sur le réseau. Si le mot de passe n'est pas le même que le client alors il sera impossible de déchiffrer les messages|
|**-c** / **--clean**| `--clean`|`--clean`| Nettoie toutes les données dans la base de données SQLite. |
|**-d** / **--display** | `--display` | `--display`| Désactive l'affichage des informations sur le client (déconnexion et connexion entrante).|
|**-h** / **--help**| `--help`|`--help` | show this help message|

---

### Exemple de commande

`$ /usr/bin/python3 RATelServer.py --port 8888 --password LinuxIsBestOS --time 120 --clean`

Cette commande permet d'écouter sur le port 8888, déchiffrer et chiffrer les données avec le mot de passe LinuxIsBestOS, ping toutes les 2 minutes le client et supprimer les données de base de données. 


## Documentations
- **Installations:** 
    - [Windows Installation](https://github.com/FrenchCisco/RATel/wiki/Windows-Installation-Tutorial)
    - [Linux Installation](https://github.com/FrenchCisco/RATel/wiki/Windows-Installation-Tutorial)
- [**RATelServer:**](https://github.com/FrenchCisco/RATel/wiki/Windows-Installation-Tutorial)
- **RATelGenerator:**
- **Simple usage:**
- **Advanced usage:**
---
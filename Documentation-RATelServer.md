**Cette documentation permet d'expliquer le fonctionnement du serveur (RATelServer.py) ainsi que ses fonctionnalités.**

---
## Fonctionnement :

Le fonctionnement du serveur peut varier en fonction des arguments passé, c'est pour cela que je vais essayer de faire une description assez générale du serveur.  

Lors de la connexion d'un nouveau client sur le serveur, le client envoie les premières informations : le token, le dossier actuel du RAT, les droits de l'utilisateur et le login de l'utilisateur. Cette étape est appelée HANDSHAKE. 

À chaque nouveau client le serveur attribut un ID qui est présenter comme un numéro de session. 
Une fois le HANDSHAKE fini, le serveur stock toutes les informations reçue (Numéro de session, adresse IP, port, chemin du RAT, les droits de l'utilisateur et login de l'utilisateur) dans un base de donnée SQLite.

Cela permet en cas de problèmes de réseau ou autre, d'identifier et de reconnecter les clients au serveur.

---
**Avant de commencer, je vous invite à lire : https://github.com/FrenchCisco/RATel/wiki/Documentation-RATelServer-Argument**

**Cette documentation explique comment utiliser RATelServer.py**

**RATelServer fonctionne avec un système de mode. Chaque mode a ses commandes spécifiques**

---

### Mode main :

Le mode main est le mode principale du serveur. Il permet de faire de nombreuses choses comme:

|Argument|Syntax|Example|Commant|
|--------|------|-------|-------|
|**-t** / **--target**|`--target ID`|`RatelServer> --target 8` |Cette commande permet de sélectionner un client (**Mode Session**).|
|**-ls** / **--list**|`--list`|`RatelServer> --list`|Affiche tous les client avec leurs informations.|
|**-sa** / **--selectAll**|`--selectAll`|`RatelServer> --selectAll` |Démarre le mode **Session broadcast**.|
|**-cde** / **--connectionDisplayEnable**|`-cde`|`RatelServer> -cde` |Activez l'affichage des  informations sur le client (connexion et déconnexion).|
|**-cdd** / **--connectionDisplayDisable**|`-cdd`|`RatelServer> -cdd` |Desactive l'affichage des  informations sur le client (connexion et déconnexion).|
|**-h** / **--help**|`--help`|`RatelServer> --help` |Affiche toutes les commandes du mode main.|

#### Pic:
![--help](https://github.com/FrenchCisco/RATel/blob/main/docs/pics/--help.png)

### Mode session : 

Le mode session permet de sélectionner une session(client) et de pouvoir interagir avec lui comme par exemple: Exécution de commande,démarrer la persistance, etc.

|Argument|Syntax|Example|Commant|
|--------|------|-------|-------|
|**-c** |`-c "command"`|`-c "ipconfig /all"` | Exécute une seul commande est renvoi le résultat.|
|**--command** |`--command`|`192.168.1.36> --command` | Démarre une invite de commande (cmd .exe) sur la machine distante.|
|**--powershell** |`--powershell`|`192.168.1.36> --powershell` | Démarre une command Powershell (powershell.exe) sur la machine distante.|
|**-p** / **--persistence**| `--persistence` | `192.168.1.36> --persistence`| Rend le client persistant au démarrage en changeant les clés du registre|
|**-b** / **--back** |`--b `|`192.168.1.36> -b` | Reviens au menu du serveur.|
|**-h** / **--help**|`--help`|`192.168.1.36> --help` |Affiche toutes les commandes du mode main.|


**Attention toutes commandes exécuter avec cette fonction ne seront pas chiffrées sur le réseau. Si vous voulez exécuter des commandes chiffrées, utilisez la commande -c .**


|Argument|Syntax|Example|Commant|
| :---:  | :---:|:---:  |:---:  |
|**-c** |`-c "command"`|`-c "ipconfig /all"` | Exécute une seul commande est renvoi le résultat.|
|**--powershell** |`--powershell`|`192.168.1.36> --powershell` | Démarre une command Powershell (powershell.exe) sur la machine distante.|
#### Pic:
![mod session](https://github.com/FrenchCisco/RATel/blob/main/docs/pics/mod_session.png)

---
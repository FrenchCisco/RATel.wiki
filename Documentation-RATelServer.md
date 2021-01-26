**Avant de commencer, je vous invite à lire : https://github.com/FrenchCisco/RATel/wiki/Documentation-RATelServer-Argument**

**Cette documentation explique comment utiliser RATelServer.py**

**RATelServer fonctionne avec un système de mode. Chaque mode a ses commandes spécifiques**

---


### Mode  main :

Le mode main est le mode principale du serveur. Il permet de faire de nombreuses choses.

|Argument|Syntax|Example|Commant|
|--------|------|-------|-------|
|**-t** / **--target**|`--target ID`|`RatelServer> --target 8` |Cette commande permet de sélectionner un client (**Mode Session**).|
|**-ls** / **--list**|`--list`|`RatelServer> --list`|Affiche tous les client avec leurs informations.|
|**-sa** / **--selectAll**|`--selectAll`|`RatelServer> --selectAll` |Démarre le mode **Session broadcast**.|
|**-cde** / **--connectionDisplayEnable**|`-cde`|`RatelServer> -cde` |Activez l'affichage des  informations sur le client (connexion et déconnexion).|
|**-cdd** / **--connectionDisplayDisable**|`-cdd`|`RatelServer> -cdd` |Desactive l'affichage des  informations sur le client (connexion et déconnexion).|
|**-h** / **--help**|`--help`|`RatelServer> --help` |Affiche toutes les commandes du mode main.|

#### Pic:
![--help](https://github.com/FrenchCisco/RATel/blob/main/docs/pics/--list.png)

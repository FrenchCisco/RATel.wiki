
---
## Installation et configuration de toutes les dépendances sur Windows:

### Première étape :  Télécharger et installer Python3 et MinGw.
#### **MinGw:**

Si vous voulez compiler des RATs (client) depuis Windows il est indispensable d'avoir MinGw sur votre machine.

1. Rendez-vous sur https://sourceforge.net/projects/mingw/ puis télécharger  et installer MinGwInstaller.
2.  Une fois MinGwInstaller installée, exécutée MinGwInstaller puis cocher "mingw32-gcc-g++" ensuite cliquer sur "installation" puis cliquer sur "Changes".
3. Une fois, toutes les dépendances de MinGw installée, copié le chemin du dossier ou se trouvent les binaires de MinGw normalement  "C:\MinGw\bin" puis enregistrer ce répertoire dans la variable système PATH.

##### Pics:
![mingw setup](https://github.com/FrenchCisco/RATel/blob/main/docs/pics/tuto_mingw_2.png)
<br/>
<br/>
![path var](https://github.com/FrenchCisco/RATel/blob/main/docs/pics/6.png)


#### **Python3:**

Vous devez posséder Python3 sur votre machine, car le server  (RATelServer.py)  et le generator (RATelGenerator.py) sont tous les deux coder en Python3.

1. Rendez-vous sur  https://www.python.org/downloads/windows/  pour  télécharger  Python 3 en fonction de votre architecture.
2. Installer Python3.

Assurez-vous que Python et G++ (MinGw) peuvent bien s'exécuter depuis la commande Windows, si l'un des programmes ne s'exécute pas, alors ajouter le chemin du programme dans la variable PATH de votre système. 
PHOTO

---
### Secondes étape : Télécharger le dépôt RATel.
1. Rendez-vous sur https://github.com/FrenchCisco/RATel
2. Cliquer sur "Code" puis cliquer sur "Download ZIP"
3. Une fois le dépôt téléchargé, vous devez obtenir un fichier zip. 
4. Extrayez le fichier zip. 
##### Pic:
![download](https://github.com/FrenchCisco/RATel/blob/main/docs/pics/down_code.png)

---
### Troisième étape : Exécuter le win_setup.py
1. Aller sur le dossier "RATel" precedament telecharger et dezipper .
2. Puis lancer le script "win_setup.py"

Le script "win_setup.py" permet d'installer toutes les librairies Python, puis de vérifier si MinGw et Python est bien accessible depuis la commande Windows.

Si vous obtenez "Finished installation" cela veut  dire que toutes les dépendances pour le projet RATel sont installées sur votre machine. Si vous obtenez un message d'erreur, vérifier toutes les étapes précédemment cité dans ce tutoriel. Si malgré cela vous obtenez toujours un message erreur, laisser moi une issue sur https://github.com/FrenchCisco/RATel/issues.

##### Pic:
![win setup](https://github.com/FrenchCisco/RATel/blob/main/docs/pics/setup1.png)
---
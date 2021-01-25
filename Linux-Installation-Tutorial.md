**Cette documentation est basée sur une configuration Debian, les étapes de cette documentation sera donc identique pour les distributions dérivées de Debian comme Kali Linux, Ubuntu, Tails, PureOSl, etc. Je n'ai pas fait de documentation pour les autres distributions, mais le principe reste le même.** 


## Installation et configuration de toutes les dépendances sur Debian:


#### Première étape : Télécharger et installer Git, Python3 et MinGw.
1.  Pour éviter tout problème, mettez à jour votre système.
```
$ sudo apt-get update && sudo apt-get upgrade
```
2. Installer Git, Python3, Pip3 et Mingw-w64:
```
$ sudo apt-get install git python3 python3-pip mingw-w64
```
---

#### Seconde étape : Cloner le dépôt RATel.

1. git clone https://github.com/FrenchCisco/RATel

---
#### Troisième étape : Installer les dépendances pour Python3.


1. Aller sur le dossier "RATel/setup".
```

$ cd RATel/setup
```
2. Installer les dépendances.

```

$ pip3 install -r requirement.txt
```

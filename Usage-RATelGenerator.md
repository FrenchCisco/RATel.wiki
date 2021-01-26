**Cette documentation permet d'expliquer le fonctionnement du generator (RATelGenerator.py) ainsi que ses arguments.**

---
## Fonctionnement :

RATelGenerator permets de compiler le RAT (client). Le RAT est compiler avec MinGw. Le script prend en compte de nombreux arguments.

Le comportement du RAT change en fonction des arguments passé. Le seul argument obligatoire est --ip pour déterminer sur quelle adresse IP 
le RAT va se connecter. 

## Arguments:

|Argument|Syntax|example|Commant|
|--------|------|-------|-------|
|**-h** / **--help**| `--help`| `--help`|ddd
|**-a** / **--auto**| `--auto`| `--auto` | tss|
|**-p** / **--port**| `--port <port>`| `--port 8888`|ddd
|**-i** / **--ip**| `--ip <address ip>`| `--ip 192.168.1.32`|ddd
|**-r** / **--reconnect**| `--reconnect <time>`| `--reconnect 10`|ddd
|**-n** / **--name**| `--name <name of rat>`| `--name my_rat.exe`|ddd
|**-rs** / **--registry**| `--registry <name>`| `--registry win_key`|ddd
|**-pa** / **--password**| `--password <password>`| `--password linusIsBestOS`|ddd
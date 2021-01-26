**Cette documentation permet d'expliquer le fonctionnement du generator (RATelGenerator.py) ainsi que ses arguments.**

---
## Fonctionnement :

RATelGenerator permets de compiler le RAT (client). Le RAT est compiler avec MinGw. Le script prend en compte de nombreux arguments.

Le comportement du RAT change en fonction des arguments passé. Le seul argument obligatoire est --ip pour déterminer sur quelle adresse IP 
le RAT va se connecter. 

## Arguments:

|Argument|Syntax|example|Commant|
|--------|------|-------|-------|
|**-h** <br /> **--help**| `--help`| `--help`|ddd
|**-a** <br /> **--auto**| `--auto`| `--auto` | tss|
|**-p** <br /> **--port**| `--port <port>`| `--port 8888`|ddd
|**-i** <br /> **--ip**| `--ip <address ip>`| `--ip 192.168.1.32`|ddd
|**-r** <br /> **--reconnect**| `--reconnect <time>`| `--reconnect 10`|ddd
|**-n** <br /> **--name**| `--name <name of rat>`| `--name my_rat.exe`|ddd
|**-rs** <br /> **--registry**| `--registry <name>`| `--registry win_key`|ddd
|**-pa** <br /> **--password**| `--password <password>`| `--password linusIsBestOS`|ddd
## How to create a runit service for daphne

:warning: If you aren't using the server provided by the HE-Arc, you might need to change thing. Good luck !

1. Install daphne via your package manager
```
sudo apt-get install daphne
```
2. Create a run service in `/etc/service`
```bash
sudo mkdir /etc/service/daphne
sudo touch /etc/service/daphne/run
```
3. Add the content below in the `run` file, you might need to change thing in it :wink:
```bash
#!/bin/bash

set -e

DJANGO_NAME="sousmot"
PROJET_NAME="SousMot"

LOG_FILE="/home/poweruser/www/logs/daphne.log"
SOCKET_FILE="/tmp/daphne.sock"

ENV_FILE="/etc/container_environment"
COMMAND="/var/www/$PROJET_NAME/shared/env/bin/daphne -u $SOCKET_FILE $DJANGO_NAME.asgi:application --access-log $LOG_FILE"

cd /var/www/$PROJET_NAME/current/$DJANGO_NAME
source /var/www/$PROJET_NAME/shared/env/bin/activate

exec chpst -e $ENV_FILE $COMMAND
```
4. Chmod the script so it can be executed
```bash
sudo chmod +x /etc/service/daphne/run
```
5. Start the service
```bash
sudo sv restart daphne
```
6. Voilà ! It should works now 

### Notes

- You might need to run daphne in the folder and virtual env at least one to create the `daphne` in the `env` folder (I don't know, maybe you can skip this)
- There is also a `daphne` in `/usr/bin` but I saw someone having problem using it with virtualenv...

### See also

- [HE-Love : Deploy](https://github.com/HE-Arc/HE-Love/wiki/Deploy)
- [HE-Arc : webapp-server](https://github.com/HE-Arc/webapp-server)
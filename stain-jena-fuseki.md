# stain/jena-fuseki

* https://hub.docker.com/r/stain/jena-fuseki/
* https://github.com/stain/jena-docker

## Data in the container

```
# echo $FUSEKI_HOME
/jena-fuseki

# echo $FUSEKI_BASE
/fuseki

# ls -1 /jena-fuseki/
LICENSE
NOTICE
README
bin
fuseki
fuseki-backup
fuseki-server
fuseki-server.bat
fuseki-server.jar
fuseki.service
load.sh
shiro.ini
tdbloader
webapp

# ls -1 /fuseki
backups
config.ttl
configuration
databases
logs
shiro.ini
system
system_files
templates
```

* Datasets are stored in `/fuseki/databases/`
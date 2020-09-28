### Backup

```
docker exec contrail_command commandutil convert --intype rdbms --outtype yaml --out /tmp/db.yml -c /etc/contrail/command-app-server.yml
docker cp contrail_command:/tmp/db.yml /tmp/db.yml
```

### Restore

```
docker cp /tmp/db.yml contrail_command:/tmp/db.yml
docker exec contrail_command commandutil convert --intype yaml --in /tmp/db.yml --outtype rdbms -c /etc/contrail/command-app-server.yml
```
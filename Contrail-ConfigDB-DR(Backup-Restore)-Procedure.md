Backup procedure
=================
1]. On the first controller, copy the contrail_api conf file and the db-dump.json to a backup location. 

> mkdir /tmp/db-dump


> docker cp config_api_1:/etc/contrail/contrail-api.conf /tmp/db-dump/

> docker exec -it config_api_1 bash

> python /usr/lib/python2.7/site-packages/cfgm_common/db_json_exim.py --export-to db-dump.json

> docker cp config_api_1:/etc/contrail/contrail-api.conf /tmp/db-dump/

> docker cp config_api_1:/root/db-dump.json /tmp/db-dump/

Recovery procedure
===================
1]. Stop the config services

> docker stop config_svcmonitor_1

> docker stop config_devicemgr_1

> docker stop config_api_1

> docker stop config_schema_1

> docker stop config_database_cassandra_1

> docker stop config_database_zookeeper_1

> docker stop analytics_database_cassandra_1 .  (Without stopping this, I had run into ZookeeperNotEmptyError: Zookeeper has entries at /analytics-discover)

2]. Backup the datastore

> cp -R /var/lib/docker/volumes/config_database_config_zookeeper/_data/version-2 /var/lib/docker/volumes/config_database_config_zookeeper/_data/version-2-slave

> rm -f /var/lib/docker/volumes/config_database_config_zookeeper/_data/version-2/*

> cp -R /var/lib/docker/volumes/config_database_config_cassandra/_data /var/lib/docker/volumes/config_database_config_cassandra/_data-slave

> rm -rf /var/lib/docker/volumes/config_database_config_cassandra/_data/*

3]. Start the database services

> docker start config_database_zookeeper_1

> docker start config_database_cassandra_1

4]. Start a new config_api docker and copy the saved config and db-dump into it. 

> docker image ls | grep config-api

> docker run --rm -it -v /tmp/db-dump/:/tmp/ --network host --entrypoint=/bin/bash 10.84.5.81:5010/contrail-controller-config-api:<correct tag>

5]. Restore the config and dump

> cd /usr/lib/python2.7/site-packages/cfgm_common

> python db_json_exim.py --import-from /tmp/db-dump.json --api-conf /tmp/contrail-api.conf

5]. Start the config services
> docker start analytics_database_cassandra_1

> docker start config_schema_1

> docker start config_devicemgr_1

> docker start config_svcmonitor_1

> docker start config_api_1
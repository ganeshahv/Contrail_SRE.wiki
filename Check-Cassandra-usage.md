1]. To check the Cassandra usage across all the nodes in the cluster, 

on the analyticsdatabase_cassandra_1 docker, execute: 

`nodetool status -p 7200`

2]. To clean up the Cassandra, on the node execute: 

`rm -rf /var/lib/docker/volumes/analyticsdatabase_analytics_cassandra/_data/*`

3]. To repair

`nodetool repair -p 7200`
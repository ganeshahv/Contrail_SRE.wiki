Issue with Heap Size can be resolved by following these steps:

```
1. Login to docker container using command : docker exec -it analytics_database_cassandra bash
2. Navigate to /etc/Cassandra using command : cd /etc/cassandra
3. Edit Cassandra-env.sh and search for values of MAX_HEAP_SIZE and HEAP_NEWSIZE and set it as 16G and 2G 
  respectively.

Before changes:
#MAX_HEAP_SIZE="4G"
#HEAP_NEWSIZE="800M"
 
After changes:
MAX_HEAP_SIZE="16G"
HEAP_NEWSIZE="2G"
```
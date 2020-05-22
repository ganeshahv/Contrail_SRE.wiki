**SYMPTOMS**

```
== Contrail control ==
control: initializing (Number of connections:2, Expected:3 Missing: Database:Cassandra, IFMap Server End-Of-RIB not computed, No BGP configuration for self)
(snip)
collector: initializing (Number of connections:5, Expected:6 Missing: Database:Cassandra)

```

**LOGS**

```
AMQP_QUEUE_DELETE_METHOD caused: RESOURCE_LOCKED - cannot obtain exclusive access to locked queue 'contrail-control.ip-ip' in vhost '/'
```

**SOLUTION**

Note: In a multi-node setup, this needs to be executed on all Contrail Controller nodes.

Stop the rabbitmq process from the host by using `docker exec config_database_rabbitmq_1 rabbitmqctl stop`

The process will exit the container and container config_database_rabbitmq_1 will then start automatically.

Restart docker container control_control_1 by using the command `docker restart control_control_1` in a rolling manner (on all nodes) to avoid any down time.
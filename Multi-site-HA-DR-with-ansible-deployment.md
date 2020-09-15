### Scenario
1. One fabric, spread across 2 geo-locations.
1. The spines are connected by dark-fiber.
1. The Contrail controllers spread across the two sites equally. 

### Problem - Disaster at one of the sites.

* Failure of one site will cause a loss of quorum for Cassandra and Zookeper.
```
api: initializing (Zookeeper:Zookeeper[Connection to zookeeper lost. Retrying] connection down)
schema: initializing (Zookeeper:Zookeeper[Connection to zookeeper lost. Retrying] connection down)```
```

### Disaster Recovery - Steps

1. Select a spare node as the third controller.
2. In the command node get inside the ansible-player docker.
3. Edit the instances.yml under /var/tmp/contrail_cluster/<cluster_id> 
   1. Remove the two nodes which are down.
   1. Add the spare-node, with config_database role only.
   1. Change the CONFIGDB_NODES under contrail_configuration to include the new node.

      `CONFIGDB_NODES: <Add the new node along with the remaining nodes>`
4. Re-run the ansible deployment under `/root/contrail-ansible-deployer`
`ansible-playbook -i inventory -e config_file=/var/tmp/contrail_cluster/<cluster_id>/instances.yml playbooks/configure_instances.yml`
   1. If there is an error pointing to: `Internal Server Error for url: http://<IP>:8082/virtual-routers`, stop the config_api docker on the active controllers and re-run the playbook. 
   1. `ansible-playbook -i inventory -e config_file=/var/tmp/contrail_cluster/<cluster_id>/instances.yml playbooks/install_contrail.yml`

### Site Recovery

5. Boot up the failed nodes.
   1. Rerun the ansible-playbooks(`configure_instances`, `install_openstack` and `install_contrail`) with the the original instances.yml file. 
6. Shutdown the spare controller node. 

### References:

1. [Why Zookeeper runs on Odd number of nodes](https://www.corejavaguru.com/blog/bigdata/why-zookeeper-on-odd-number-nodes#:~:text=In%20ZooKeeper%2C%20an%20even%20number,(%3E4%2F2))
1. [Zookeeper Quorum](https://medium.com/@akashsingla19/zookeeper-quorum-44906bb17d74)
1. [Cassandra Calculator](https://www.ecyrd.com/cassandracalculator/)

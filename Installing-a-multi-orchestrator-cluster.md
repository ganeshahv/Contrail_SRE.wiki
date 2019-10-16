## Create a cluster running Command, Contrail-Controller, Openstack, k8s(non-nested) and Appformix

1]. Use the following file to first install Command, Contrail-Controller, Openstack and Appformix:


https://github.com/ganeshahv/Contrail_SRE/blob/master/instances_non_nested_k8s.yml

https://github.com/ganeshahv/Contrail_SRE/blob/master/command_servers.yml

2]. To install k8s in a non-nested mode, use atleast 3 new nodes/VMs, with one of them acting as k8s_master and the other 2 as k8s_nodes as in this file: 

https://github.com/ganeshahv/Contrail_SRE/blob/master/instances_combined.yml

3]. Inside the contrail_command docker, get into the ansible-deployer directory at the below location: 

> /usr/share/contrail/contrail-ansible-deployer

4]. The instances.yml is found in :

> /var/tmp/contrail_cluster/<cluster_id>

5]. Run the following playbooks to install k8s in non-nested mode:


> ansible-playbook -i inventory/ -e config_file=/var/tmp/contrail_cluster/<cluster_id>/instances.yml playbooks/provision_instances.yml

> ansible-playbook -i inventory/ -e config_file=/var/tmp/contrail_cluster/<cluster_id>/instances.yml -e orchestrator=kubernetes playbooks/install_k8s.yml

> ansible-playbook -i inventory/ -e config_file=/var/tmp/contrail_cluster/<cluster_id>/instances.yml -e orchestrator=kubernetes playbooks/install_contrail.yml

### Note: 

1]. When installing k8s in a non-nested mode, while running the ansible-playbooks, the orchestrator should be openstack only

2]. As of R1908, importing multi-orchestrator clusters into command is not supported. So, k8s objects cannot be created in the command. 

3]. Ensure the kubemanager is active on the k8s_master node and not on the controller for the pods to get launched successfully. 
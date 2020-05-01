## After command is deployed
```
docker exec -it contrail_command bash
cd /usr/share/contrail/<required_ansible_depolyer>
```
The instances.yml is found in :

`/var/tmp/contrail_cluster/<cluster_id>`

Run the correct playbook specifying the correct instances.yml

Ex: 
```
ansible-playbook -e config_file=<Absolute path of the instances.yml> -e orchestrator=<orchestrator>
playbooks/<correct_playbook>
```
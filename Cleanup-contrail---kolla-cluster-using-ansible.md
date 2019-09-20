This should work for cleanup from within the contrail-command container
## Openstack

cd /usr/share/contrail/contrail-kolla-ansible/ansible; ansible-playbook -i inventory/my_inventory -e ../etc/kolla/globals.yml -e ../etc/kolla/passwords.yml destroy.yml
## Contrail cleanup

cd /usr/share/contrail/contrail-ansible-deployer; ansible-playbook -i inventory/ -e config_file=/var/tmp/contrail_cluster/1517f072-ac6a-11e9-a538-f01fafe2324f/instances.yml -e orchestrator=openstack -e ansible_sudo_pass=contrail playbooks/contrail_destroy.yml
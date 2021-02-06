```sh
vi /etc/kolla/heat-engine/heat.conf
vi /etc/kolla/heat-api-cfn/heat.conf
vi /etc/kolla/heat-api/heat.conf
docker restart heat_api
docker restart heat_engine
docker restart heat_api_cfn
```

```sh
[DEFAULT]
debug = False
log_dir = /var/log/kolla/heat
plugin_dirs = /opt/plugin/site-packages/vnc_api/gen/heat/resources,/opt/plugin/site-packages/contrail_heat/resources
heat_metadata_server_url = http://10.204.216.140:8000
heat_waitcondition_server_url = http://10.204.216.140:8000/v1/waitcondition
heat_stack_user_role = heat_stack_user
stack_domain_admin = heat_domain_admin
stack_domain_admin_password = contrail123
stack_user_domain_name = heat_user_domain
num_engine_workers = 5
transport_url = rabbit://openstack:contrail123@10.204.216.103:5672,openstack:contrail123@10.204.216.96:5672,openstack:contrail123@10.204.216.95:5672//
region_name_for_services = RegionOne
server_keystone_endpoint_type = public

# These 4 are the ones that are required
max_json_body_size=8388608
max_template_size=8388608
max_request_body_size=8388608
max_resources_per_stack=50000
```

### Strategy
* Use one template file to render multiple files
* Use a parameter in template file like NUM_PER_FILE

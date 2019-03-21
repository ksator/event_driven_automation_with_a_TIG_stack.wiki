# About this repository

Junos devices (spines and leaves IP fabric)  
![topology.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/topology.png)  

One Ubuntu VM (16.04) with Docker containers: 
- Telegraf collects data from Junos devices. 
- The data collected is stored in Influxdb. 
- Grafana queries Influxdb and displays graphs.  
- Grafana is configured with alerts. When there is an alert, Grafana sends a webhook notification to SaltStack (http post with a json body)
- SaltStack reacts to this webhook, and creates a new ticket (or update an existing ticket) on request tracker. 

This repository provides a [docker-compose.yml](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/docker-compose.yml) file for: 
- telegraf 
- influxdb
- grafana
- SaltStack master
- SatStack minion 
- request tracker 

It also has: 
-  a python script [upgrade_junos.py](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/upgrade_junos.py) to upgrade Junos with `network-agent` and `openconfig` packages 
-  a python script [configure_junos.py](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/configure_junos.py) to configure Junos devices (IP Fabric with EBGP)
-  a python script [audit_junos.py](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/audit_junos.py) to audit BGP sessions state 
-  a python script [generate_telegraf_configuration.py](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/generate_telegraf_configuration.py) to generate Telegraf configuration files from templates.  
-  a python script [generate_saltstack_configuration.py](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/generate_saltstack_configuration.py) to generate SaltStack files from templates.  
-  a python script [start_saltstack.py](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/start_saltstack.py) to start Saltstack services (master and minion) and proxies (one daemon Junos device)

It has also a [Makefile](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/Makefile) to simplify the demo. 

This repository has been tested with an Ubuntu host running 16.04 release.

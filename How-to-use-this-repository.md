## clone the repository
```
git clone https://github.com/ksator/event_driven_automation_with_a_TIG_stack.git
cd event_driven_automation_with_a_TIG_stack
```

## Update the variables.yml file 

The [variables.yml](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/variables.yml) file defines devices ip address, credentials, .... 
```
vi variables.yml
```

## Junos 

### Upgrade Junos 

In this demo Telegraf will use Openconfig telemetry to collect data from Junos devices.  
In order to collect data from Junos using openconfig telemetry, the devices require the Junos packages `openconfig` and `network agent`  

Run this command to verify if your devices are using these packages:  
```
jcluser@vMX1> show version | match "Junos:|openconfig|na telemetry"
```

You can use the python script [upgrade_junos.py](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/upgrade_junos.py) to install these 2 packages on your Junos devices.  
- Download the Junos packages ```openconfig``` and ```network agent``` from http://download.juniper.net/ and save them in your `event_driven_automation_with_a_TIG_stack` directory  
- Execute the python script [upgrade_junos.py](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/upgrade_junos.py) `python ./upgrade_junos.py`

###  Configure Junos

Run these commands to configure the Junos devices (interfaces, BGP, grpc, snmp, ...)  

[junos.yml](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/junos_configuration/junos.yml) has the variables definition: 
```
more junos_configuration/junos.yml
```
[junos.j2](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/junos_configuration/junos.j2) is the template for Junos configuration:   
```
more junos_configuration/junos.j2
```
[configure_junos.py](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/configure_junos.py) is a python script to render the template [junos.j2](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/junos_configuration/junos.j2) with the variables [junos.yml](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/junos_configuration/junos.yml), and to load the generated configuration files on the devices:  
```
python configure_junos.py
```
[junos_configuration](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/junos_configuration) is the output directory:
```
ls junos_configuration
```

###  Audit BGP sessions state

Execute the python script [audit_junos.py](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/audit_junos.py) to audit BGP sessions state

```
python audit_junos.py
```

## next steps 

For the next steps you can use of one these differents workflows:
- [docker compose workflow](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/wiki/How-to-use-this-repository#docker-compose-workflow)
- [make workflow](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/wiki/How-to-use-this-repository#make-workflow) (it is the easiest workflow)

### docker compose workflow 

#### generate Telegraf configuration files

Run the script [generate_telegraf_configuration.py](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/tree/master/generate_telegraf_configuration.py) to generate Telegraf configuration files: 
```
python generate_telegraf_configuration.py
```
Verify the output in the directory [tig_configuration](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/tree/master/tig_configuration)
```
ls tig_configuration/
```

#### generate SaltStack files
Run the script [generate_saltstack_configuration.py](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/tree/master/generate_saltstack_configuration.py) to generate SaltStack files: 
```
python generate_saltstack_configuration.py
```
Verify the output in the directory [saltstack_configuration](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/tree/master/saltstack_configuration)
```
ls saltstack_configuration/
```

#### change permissions for the directory [grafana_database](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/tree/master/grafana_database) 

Run this command to change permissions for the directory [grafana_database](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/tree/master/grafana_database).  
This is required because the Grafana container will write its database to the local directory [grafana_database](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/tree/master/grafana_database)   
```
chmod -R 777 grafana_database
```

#### instantiate the containers 
Execute the [docker-compose.yml](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/tree/master/docker-compose.yml) file to instantiate the containers (grafana, influxdb, telegraf, request tracker, salt master, salt minion). 
```
docker-compose up -d
```
Run these commands to verify
```
docker images
docker-compose ps
docker ps
```

#### Use Grafana GUI

You can now use the Grafana GUI http://host_ip_address:9081.  
The default username and password are `admin` and `admin`, but we changed them to `jcluser` and `Juniper!1`  

You should these dashboards  

Fabric inventory (data pulled with SNMP)
![inventory.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/inventory.png)  

BGP (data pulled with SNMP)
![BGP.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/BGP.png)  

BGP (data pushed with Openconfig)
![EBGP_sessions_Openconfig.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/EBGP_sessions_Openconfig.png)  

BGP prefixes received (data pushed with Openconfig)
![BGP-prefixes-received.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/BGP-prefixes-received.png)  

BGP prefixes sent (data pushed with Openconfig)   
![BGP-prefixes-sent.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/BGP-prefixes-sent.png)  

You can create your own dashboards.

#### start Saltstack services (master and minion) and proxies (one daemon Junos device)
Run the script [start_saltstack.py](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/tree/master/start_saltstack.py) to start Saltstack services (master and minion) and proxies (one daemon Junos device)
```
python start_saltstack.py
```
Run these commands to verify
```
docker exec -it master salt-key -L
```
```
docker exec -it master salt minion1 test.ping
docker exec -it master salt "minion1" cmd.run "more /etc/salt/minion"
```
```
docker exec -it master salt 'vMX*' junos.cli 'show chassis hardware'
docker exec -it  master  salt 'vMX*' state.apply validate_running_bgp_sessions
```
#### watch saltstack the event bus 
run this command to start a shell session on the saltstack master
```
docker exec -it master bash
```
Salt provides a runner that displays events in real-time as they are received. Run this command on the saltstack master to watch the 0MQ event bus:
```
salt-run state.event pretty=True
```
run this command on the saltstack master to exit
```
exit
```

#### Break a BGP session 

Grafana is configured to send a webhook notification (HTTP POST with a JSON body) to SaltStack when one of the spine has less than 4 BGP sessions established.  
In this demo, Grafana is configured to delay the webhook notification by 2 minutes.    
SaltStack is configured to manage automatically tickets on Request Tracker.   

Break a BGP session.  

Example if the BGP session between the spine vMX1 and the leaf vMX5 is not anymore established.   
![BGP-issue-vMX1-vMX5.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/BGP-issue-vMX1-vMX5.png)  
![BGP-alert-vMX1-vMX5.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/BGP-alert-vMX1-vMX5.png)  
 
#### Use Request Tracker GUI 

Access Request Tracker GUI with http://host_ip_address:9080 in a browser.  
The default username and password are `root` and `password`  

SaltStack created a ticket on Request Tracker, and updated the ticket with some details.  
![RT-new-ticket.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/RT-new-ticket.png)  
![RT-ticket-details.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/RT-ticket-details.png)  

#### stop and remove the containers  

Run this command on the ubuntu host to stop and remove the containers 
```
docker-compose -f docker-compose.yml down
```
Verify
```
docker-compose ps
docker ps
docker ps -a
docker images
```

### make workflow 

There is a [Makefile](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/tree/master/Makefile) at the root of the repository 

#### generate Telegraf configuration files and saltstack files 

Run this command to generate Telegraf configuration files and saltstack files 
```
make generate-conf
```
Verify the output in the directory [tig_configuration](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/tree/master/tig_configuration) and in the directory [saltstack_configuration](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/tree/master/saltstack_configuration)
```
ls tig_configuration/
```
```
ls saltstack_configuration/
```
#### change permissions for the directory [grafana_database](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/tree/master/grafana_database)  

Run this command to change permissions for the directory [grafana_database](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/tree/master/grafana_database) 
This is required because the Grafana container will write its database to the local directory [grafana_database](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/tree/master/grafana_database) 
```
chmod -R 777 grafana_database
```

#### instanciate the docker network and docker containers, and to start SaltStack daemons

Run this command to instanciate the docker network and docker containers, and to start SaltStack daemons
```
make up
```
Run these commands to verify the containers
```
docker images
docker-compose ps
docker ps
```

Run these commands to verify saltstack
```
docker exec -it master salt-key -L
```
```
docker exec -it master salt minion1 test.ping
docker exec -it master salt "minion1" cmd.run "more /etc/salt/minion"
```
```
docker exec -it master salt 'vMX*' junos.cli 'show chassis hardware'
docker exec -it  master  salt 'vMX*' state.apply validate_running_bgp_sessions
```
#### Use Grafana GUI

You can now use the Grafana GUI http://host_ip_address:9081.  
The default username and password are `admin` and `admin`, but we changed them to `jcluser` and `Juniper!1`  

You should these dashboards  

Fabric inventory (data pulled with SNMP)
![inventory.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/inventory.png)  

BGP (data pulled with SNMP)
![BGP.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/BGP.png)  

BGP (data pushed with Openconfig)
![EBGP_sessions_Openconfig.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/EBGP_sessions_Openconfig.png)  

BGP prefixes received (data pushed with Openconfig)
![BGP-prefixes-received.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/BGP-prefixes-received.png)  

BGP prefixes sent (data pushed with Openconfig)   
![BGP-prefixes-sent.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/BGP-prefixes-sent.png)  

You can create your own dashboards.

#### watch saltstack the event bus 
run this command on the host to start a shell session on the saltstack master
```
make master-cli
```
Salt provides a runner that displays events in real-time as they are received. Run this command on the saltstack master to watch the 0MQ event bus:
```
salt-run state.event pretty=True
```
run this command on the saltstack master to exit
```
exit
```

#### Break a BGP session 

Grafana is configured to send a webhook notification (HTTP POST with a JSON body) to SaltStack when one of the spine has less than 4 BGP sessions established.  
In this demo, Grafana is configured to delay the webhook notification by 2 minutes.    
SaltStack is configured to manage automatically tickets on Request Tracker.   

Break a BGP session.  

Example if the BGP session between the spine vMX1 and the leaf vMX5 is not anymore established.   
![BGP-issue-vMX1-vMX5.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/BGP-issue-vMX1-vMX5.png)  
![BGP-alert-vMX1-vMX5.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/BGP-alert-vMX1-vMX5.png)  
 
#### Use Request Tracker GUI 

Access Request Tracker GUI with http://host_ip_address:9080 in a browser.  
The default username and password are `root` and `password`  

SaltStack created a ticket on Request Tracker, and updated the ticket with some details.  
![RT-new-ticket.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/RT-new-ticket.png)  
![RT-ticket-details.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/RT-ticket-details.png)  


#### stop and remove the containers   
Run this command to stop docker containers, remove docker containers, remove docker network
```
make down
```
Verify
```
docker-compose ps
docker ps
docker ps -a
docker images
```
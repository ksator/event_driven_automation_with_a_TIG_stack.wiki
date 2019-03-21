# How to use this repository

## clone the repository
```
git clone https://github.com/ksator/event_driven_automation_with_a_TIG_stack.git
cd event_driven_automation_with_a_TIG_stack
```

## Update the variables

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

You can use the python script [upgrade-junos.py](upgrade-junos.py) to install these 2 packages on your Junos devices.  
Download the Junos packages ```openconfig``` and ```network agent``` from ```http://download.juniper.net/``` and save them in the `event_driven_automation_with_a_TIG_stack` directory  
Execute the python script [upgrade-junos.py](upgrade-junos.py) `python ./upgrade-junos.py`

###  Configure Junos

Run these commands to configure the Junos devices (interfaces, BGP, grpc, snmp, ...)
```
more junos_configuration/junos.yml
more junos_configuration/junos.j2
python configure_junos.py
ls junos_configuration
```

###  Audit BGP sessions state

Run this command to audit BGP sessions state

```
python audit_junos.py
```



## Generate SaltStack files

Run this script to generate SaltStack files.  
It uses your variables to create saltstack files (pillars, minion and proxy configurartion files, ...)
```
python render.py
```

## run these commands to start the containers

```
docker-compose -f docker-compose.yml up -d
docker images
docker ps
```

## If you want to connect to a running container cli, run these commands:
```
docker exec -it master bash
exit
```
```
docker exec -it minion1 bash
exit
```

## Start the salt service
Run these commands to start the salt service
```
docker exec -it master service salt-master start
docker exec -it minion1 service salt-minion start
```
## Verify the setup works
```
docker exec -it master salt-key -L
```
```
docker exec -it master salt minion1 test.ping
docker exec -it master salt "minion1" cmd.run "pwd"
```
```
docker exec -it minion1 salt-proxy -d --proxyid=dc-vmx-3
docker exec -it master salt dc-vmx-3 junos.cli 'show chassis hardware'
```
```
docker exec -it minion1 salt-proxy -d --proxyid=dc-vmx-4
docker exec -it master salt dc-vmx-4 junos.cli 'show chassis hardware'
```
```
docker exec -it master salt-key -L
```

## Verify the junos syslog engine 
```
docker exec -it master salt 'dc-vmx-3' state.apply syslog
```
Connect to the master cli and watch the event bus:  
```
docker exec -it master bash
salt-run state.event pretty=True
```
ssh the junos device and commit a configuration change and watch the event bus on the master

## run these commands to stop the containers
```
docker-compose -f docker-compose.yml down
docker images
docker ps
docker ps -a
```

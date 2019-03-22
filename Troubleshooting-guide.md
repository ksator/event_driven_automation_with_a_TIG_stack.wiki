## Docker

Run this command to list Docker images 
```
$ docker image
```
Run this command to list running containers
```
$ docker ps
```
Run this command to list all containers
```
$ docker ps -a
```
Run this command to list containers
```
$ docker-compose ps
```
Run this command to list networks
```
$ docker network ls
```

## SNMP

### test SNMP from Ubuntu

```
$ sudo apt install snmp
```
Verify
```
$ snmpwalk --version
$ snmpwalk --help
```
Run this snmpwalk command to use the community public, snmp version 2c, ip 100.123.1.0, oid .1.3.6.1.2.1.2.2
```
$ snmpwalk -v 2c -c public 100.123.1.0 .1.3.6.1.2.1.2.2
```

### test SNMP from Junos
Run these commands to test oids on Junos devices: 
```
jcluser@vMX-addr-4> show snmp mib walk .1.3.6.1.2.1.15.3.1.7
bgpPeerRemoteAddr.192.168.1.2 = 192.168.1.2
bgpPeerRemoteAddr.192.168.2.2 = 192.168.2.2
bgpPeerRemoteAddr.192.168.3.2 = 192.168.3.2
```
```
jcluser@vMX-addr-4> show snmp mib walk .1.3.6.1.2.1.15.3.1.2
bgpPeerState.192.168.1.2 = 6
bgpPeerState.192.168.2.2 = 6
bgpPeerState.192.168.3.2 = 6
```
```
jcluser@vMX-addr-4> show snmp mib get bgpPeerState.192.168.1.2
bgpPeerState.192.168.1.2 = 6
```

## telegraf

### Openconfig telegraf container

for troubleshooting purposes you can run this command
```
$ docker logs telegraf-openconfig
```
start a shell session in the telegraf container
```
$ docker exec -it telegraf-openconfig bash
```
Run this command to print the telegraf version
```
# telegraf --version
```
verify the telegraf configuration file
```
# more /etc/telegraf/telegraf.conf
```
exit the telegraf container
```
# exit
```
### SNMP telegraf container

for troubleshooting purposes you can run this command
```
$ docker logs telegraf-snmp
```
start a shell session in the telegraf container
```
$ docker exec -it telegraf-snmp bash
```
Run this command to print the telegraf version
```
# telegraf --version
```
verify the telegraf configuration file
```
# more /etc/telegraf/telegraf.conf
```
The MIB are in the directory /usr/share/snmp/mibs. Run this command to verify:
```
# ls /usr/share/snmp/mibs
```
exit the telegraf container
```
# exit
```


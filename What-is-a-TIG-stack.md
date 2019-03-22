A TIG stack uses:
- Telegraf to collect data and to write the collected data in Influxdb
- Influxdb to store the data collected
- Grafana to visualize the data stored in Influxdb


Example with Junos devices  

Lab topology
![topology.png](https://github.com/ksator/event_driven_automation_with_a_TIG_stack/blob/master/resources/topology.png)  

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

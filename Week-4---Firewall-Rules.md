# vyOS firewalls

### Configuring zones to interfaces

`set zone-policy zone "example_zone" interface "example_eth0"` (no quotes)

### Show firewall information

`show firewall name LAN-to-WAN`


### Set firewall

lock firewall down with default drop directive and log violations of firewall rules


`set firewall name "WAN-to-DMZ-"default-action drop`

`set firewall name WAN-to-DMZ enable-default-log` 

### Assign firewall rules to interface communications

`set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ`


### Allow traffic

`set firewall name WAN-to-DMZ rule 10 action accept` Sets the firewall to be accepting specific traffic

`set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3` Destination address alllowed

`set firewall name WAN-to-DMZ rule 10 destination port 80` Destination port allowed

`set firewall name WAN-to-DMZ rule 10 protocol tcp` Protocol allowed

`set firewall name WAN-toDMZ rule 1- description "Allow WAN access to WEb01 HTTP"`

Things using TCP require connections initiated to exit the zone they entered due to having a continued connection. This is done with the following

`set firewall name DMZ-to-WAN rule 1 action accept`

`set firewall name DMZ-to-WAN rule 1 state established enable`

### Allow logging

`set firewall name DMZ-to-LAN rule 10 action accept`

`                                    set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10`

`                                     set firewall name DMZ-to-LAN rule 10 rule 10 destination port 514`

`                                     set firewall name DMZ-to-LAN rule 10 DMZ-to-LAN rule 10 protocol udp`

### Troubleshooting

I forgot to allow established connections on fwMGMT on LAn-to-MGMT firewall, which is required due to sustained TCP connections. I realized this by checking the logs folder and using grep with the TCP tag. 

`cat /var/log/messages | grep --color TCP`

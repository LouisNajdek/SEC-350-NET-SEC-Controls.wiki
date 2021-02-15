Configured WKS01 to LAN

## Add firewall rule to FW01 

`set nat source rule 15 description “NAT FROM LAN to WAN”`

`set nat source rule 15 outbound-interface eth0`

`set nat source rule 15 source address 172.16.150.0/24`

`set nat source rule 15 translation address masquerade`

commit save

` set service dns forwarding listen-address 172.16.150.2`

` set service dns forwarding allow-from 172.16.150.0/24`

commit save

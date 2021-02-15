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


## Config fw-mgmt

`set system host-name fw1-yourname`

`delete interfaces ethernet eth0 address dhcp`

`set interfaces ethernet eth0 address 172.16.150.3/24`

commit + save

`set interfaces ethernet eth0 description sec350-lan`

repeat for eth1 and 2

eth1 = 172.16.150.3/24

eth2= 172.16.200.2/28

gateway and dns

`set protocols static route 0.0.0.0./0 next-hop 172.16.150.2`

`set system name-server 172.16.150.2`

commit and save

`set nat source rule 10 description "NAT FROM MGMT TO LAN"

`set nat source rule 10 outbound-interface eth0`

`set nat source rule 10 source address 172.16.200.0/28`

`set nat source rule 10 translation address masquerade`

commit and save

`set service dns forwarding listen-address 172.16.200.2`

`set service dns forwarding allow-from 172.16.200.0/28`

commit and save

## Move log01 to MGMT network

change net adapter (shut server down)

`IP: 172.16.200.10/28
Gateway:  172.16.200.2
DNS: 172.16.200.2`	


## Logging updates

### web01

Change the /etc/rsyslog.d/sec350.conf file ip addresses to 172.16.200.10

### fw01

`set system syslog host 172.16.200.10 facility authpriv level info`

### fw-mgmt

`set system syslog host 172.16.200.10 facility authpriv level info`




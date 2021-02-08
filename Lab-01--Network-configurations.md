## rw01

`network adapter 1 = sec350-wan`

start machine

`adduser louis`

`usermod -aG sudo louis`

`hostnamectl set-hostname rw01-louis`

ip = 10.0.17.24, gateway/dns = 10.0.17.2
use gui to set ipv4 routes as address=`172.16.50.0`, netmask=`255.255.255.248`, gateway=`10.0.17.124`


## vyos 

`net adapt 1 = wan`

`net adapt 2= dmz`

`net adapt 3= lan`

`configure`

`set system host-name fw1-louis`

`commit`

`save`

`exit`

`delete interfaces ethernet eth0 address dhcp`

`set interfaces ethernet eth0 address 10.0.17.124`

commit + save

`set interfaces ethernet eth0 description sec350-wan`

repeat for eth1 and 2

`eth1 = 172.16.50.2/29`

`eth2= 172.16.150.2/24`

gateway and dns

`set protocols static route 0.0.0.0./0 next-hop 10.0.17.2`

`set system name-server 10.0.17.2`

commit and save

configure for NAT and dns forwarding

`set nat source rule 10 description “NAT FROM DMZ to WAN”`

`set nat source rule 10 outbound-interface eth0`

`set nat source rule 10 source address 172.16.50.0/29`

`set nat source rule 10 translation address masquerade`

test by `show nat source rule 10`

config dns forwarding

`dns forwarding listen-address 172.16.50.2`

`set service dns forwarding allow-from 172.16.50.0/29`

commit and save







## web01 and log01 initial configs

`network adapter 1 = dmz`
set hostname, add user (https://github.com/LouisNajdek/SEC-350-NET-SEC-Controls/wiki/centos-7-Commands)


edit network settings `/etc/sysconfig/network-scripts/ifcfg-eth0`

sample file editing https://github.com/LouisNajdek/GROUP3.2-Final-Project/blob/master/util/ifcfg-ens192

DMZ IS A /29 REMEMBER


gateway/dns = 172.16.50.2

`systemctl restart network`


## httpd on web01

`sudo yum install httpd` 

`sudo firewall-cmd --permanent --add-service=http`

`sudo firewall-cmd --permanent --add-service=https`

`sudo firewall-cmd --reload`

`sudo firewall-cmd --list-all`


## config rsyslog on log01

`firewall-cmd --zone=public --add-port=514/tcp --permanent`

^ repeat with udp instead of tcp

modify `/etc/rsyslog.conf` to uncomment lines UNDER `provides udp syslog reception ` and `provides tcp syslog reception`

## config rsyslog on web01

`Create the following file: /etc/rsyslog.d/sec350.conf and restart rsyslog on web01`

`user.notice @172.16.50.5`

On log01, tail -f the /var/log/messages file


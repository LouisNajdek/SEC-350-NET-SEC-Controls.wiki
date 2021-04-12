Add firewall rule

`firewall-cmd --zone=public --add-port=55555/tcp --permanent`

Set hostname

`hostnamectl set-hostname your-new-hostname`

Add user

`adduser username`

`passwd username`

Make user admin

`usermod -aG wheel username`

Network config folder

/etc/sysconfig/network-scripts/

sample edits

IPADDR=172.16.1.15

PREFIX=24

GATEWAY=172.16.1.2

DNS1=172.16.1.12

DOMAIN=final.local

using scp

to pull from a directory

sch louis@172.16.150.2:/root/cert/carequest.crl .

scp by port

scp -P 2022 fw01-louis.csr louis@172.16.200.12:
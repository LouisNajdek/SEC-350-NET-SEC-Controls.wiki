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


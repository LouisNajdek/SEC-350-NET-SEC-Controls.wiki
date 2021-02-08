We used a set config file from our professor in order to have structured directories for logs. By changing the initial logging config file, and setting the new config file to be the one downloaded from the course webserver. 

## Comment the lines in /etc/rsyslog.conf

`# Provides UDP syslog reception`

`#$ModLoad imudp`

`#$UDPServerRun 514`

`# Provides TCP syslog reception`

`#$ModLoap imtcp`

`#$InputTCPServerRun 514`

## Get copy of conf from sec350 webserver

`wget http://10.0.17.3/sec350/03-sec350.conf`

`cp sec350.conf /etc/rsyslog.d/sec350.conf`

Test logger from web01

`logger -t SEC350 test text indicating the test`

Back on log01, 

`ls -lR --color /var/log/remote-syslog/`

cat the file to be sure it worked

## web01 authpriv logging

add following line to /etc/rsyslog.d/sec350.conf

`authpriv.* @172.16.50.5`

Restart rsyslog

`systemctl restart syslog`

Test by sshing from rw01 to web01, do wrong password at least once, then check log01 logs

## fw01 authpriv config

`set system syslog host 172.16.50.5 facility authpriv level info`

commit and save

## on log 01

`yum install tree -y`

`tree /var/log/remote-syslog`

## download splunk from webserver

`wget -c http://10.0.17.3/sec350/splunk-8.0.5.rpm`

install splunk

`rpm -ivh splunk-8.0.5.rpm`

start splunk 

`cd /opt/splunk/bin`

`./splunk start --accept-license`

`./splunk enable boot-start`

## allow web port 8000/tcp  

`firewall-cmd --zone=public --add-port=8000/tcp --permanent`

restart firewalld

## Adding data to splunk

Settings → Data Inputs → Files and Directories → New Local File and Directory

File or Directory: `/var/log/remote-syslog`

Select a source type of of Operating System->linux_messages_syslog

Select segment 4 of the log path to be the host name example:  /var/log/remote-syslog/hostname.

Create a new index called remote-syslog

When prompted with "Automatic, Select, New", do `select`. in the dropdown pick `linux_messages_syslog`

App context `Apps browser`

Select `segment in path`, segment number `4` 

## Query 

`index="remote=syslog`

## Enable SSH login on fw01

`set service ssh listen-address 10.0.17.124`

commit and save, also change vyos password 

`set system login user [username] authentication plaintext-password [password]`

Generate some logs by sshing from the jump box to vyos, then to web01 from vyos, then send a log test. 





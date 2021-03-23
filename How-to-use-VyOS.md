
## Editing configs

configure


commit

save

# Add user

`vyos@vyos-rtr:~$ configure`

`vyos@vyos-rtr# set system login user jsmith full-name "John Smith"`

`vyos@vyos-rtr# set system login user jsmith authentication plaintext-password examplepassword`

## View stuff

show interfaces

show firewall name

show zones

## time zone (very important for logging) 

date

set system time zone America/New_York
A vyos firewall rule for port forwarding http will look like 

nat destination rule 10 {

         description "port forward"

         destination { port 80}

         inbound-interface eth0 (or whatever interface external traffic will come from)

         protocol tcp (if http)

         translation { address 10.0.5.100 (or what address for web server) }

}
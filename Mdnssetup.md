# Setting up an MDNS responder

Multicast DNS allows all devices on your network to broadcast network names on their own. Each computer can then be addressed using the MDNS name. In HexaBus, all devices can advertise their names. Client computers can resolve the names and map them to IPv6 adresses.

For the setup described on the [[Getting-started]] page, this means that an MDNS-Responder needs to be present in order to forward MDNS requests between the different networks. For an OpenWRT router, avahi is the way to go.

## Installing Avahi-daemon

As usual, the OpenWRT distribution provides you with a nice precompiled package. Use

    # opkg install avahi-daemon

to install the daemon. Edit ``/etc/avahi/avahi-daemon.conf`` and make sure it contains this:

    [server]                                                                                    
    #host-name=foo                                                                              
    domain-name=local                                                                           
    use-ipv4=no                                                                                 
    use-ipv6=yes                                                                                
    check-response-ttl=no                                                                       
    use-iff-running=no                                                                          
                                                                                            
    [publish]                                                                                   
    publish-addresses=yes                                                                       
    publish-hinfo=yes                                                                           
    publish-workstation=no                                                                      
    publish-domain=yes                                                                          
    publish-dns-servers=aaaa::1                                                                 
    #publish-resolv-conf-dns-servers=yes                                                        
                                                                                            
    [reflector]                                                                                 
    enable-reflector=yes                                                                        
    reflect-ipv=no                                                                              
                                                                                            
    [rlimits]                                                                                   
    #rlimit-as=                                                                                 
    rlimit-core=0                                                                               
    rlimit-data=4194304                                                                         
    rlimit-fsize=0                                                                              
    rlimit-nofile=30                                                                            
    rlimit-stack=4194304                                                                        
    rlimit-nproc=1 

Now, start the avahi daemon. On your computer, you should be able to ping directly a dns name:

    $ ping6 socket.local
    PING6(56=40+8+8 bytes) bbbb::f9b0:ab0d:658d:d1c --> aaaa::11:22ff:fe33:4411
    16 bytes from aaaa::11:22ff:fe33:4411, icmp_seq=0 hlim=127 time=76.389 ms

The same network name can be used with any other service, i.e. your web browser.
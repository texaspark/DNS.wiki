*************** DNS server for PCF ***************
1. Network interface configuration 
pivotal@ns1:/etc/network$ cat interfaces
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
auto ens160
iface ens160 inet static
        address 172.16.30.251
        netmask 255.255.255.0
        network 172.16.30.0
        broadcast 172.16.30.255
        gateway 172.16.30.1
        # dns-* options are implemented by the resolvconf package, if installed
        dns-nameservers 172.16.30.251
        dns-search cfpush.net

2. bind configuration 
pivotal@ns1:/etc/bind$ ls
bind.keys  db.empty    named.conf.default-zones  zones
db.0       db.local    named.conf.local          zones.rfc1918
db.127     db.root     named.conf.options
db.255     named.conf  rndc.key
pivotal@ns1:/etc/bind$ cat named.conf.local
//
// Do any local configuration here
//

// Consider adding the 1918 zones here, if they are not used in your
// organization
//include "/etc/bind/zones.rfc1918";

zone "cfpush.net" {
        type master;
        file "/etc/bind/zones/db.cfpush.net";
};

zone "pcf.sec.co.kr" {
        type master;
        file "/etc/bind/zones/db.pcf.sec.co.kr";
};

pivotal@ns1:/etc/bind$ ls
bind.keys  db.empty    named.conf.default-zones  zones
db.0       db.local    named.conf.local          zones.rfc1918
db.127     db.root     named.conf.options
db.255     named.conf  rndc.key

pivotal@ns1:/etc/bind$ cd zones
pivotal@ns1:/etc/bind/zones$ ls
db.16.172  db.cfpush.net  db.pcf.sec.co.kr
pivotal@ns1:/etc/bind/zones$

pivotal@ns1:/etc/bind/zones$ cat db.16.172
;
; BIND reverse data file for local loopback interface
;
$TTL    604800
@       IN      SOA     localhost. root.localhost. (
                              1         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      localhost.
1.0.0   IN      PTR     localhost.
pivotal@ns1:/etc/bind/zones$

pivotal@ns1:/etc/bind/zones$ cat db.cfpush.net
;
; BIND data file for local loopback interface
;
$TTL    604800
@       IN      SOA     ns1.cfpush.net. root.cfpush.net. (
                              2         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      ns1.cfpush.net.
@       IN      A       172.16.30.251
@       IN      AAAA    ::1

        IN MX  10 mail.cfpush.net.

ops             IN      A       172.16.30.250
ns1             IN      A       172.16.30.251

git             IN      A       172.16.31.90
jenkins         IN      A       172.16.31.91
nexus           IN      A       172.16.31.92
repo1           IN      A       172.16.31.93
mail            IN      A       172.16.20.25

*.system        IN      A       172.16.30.100
*.apps          IN      A       172.16.30.100

*.tcp           IN      A       172.16.30.240
pivotal@ns1:/etc/bind/zones$

pivotal@ns1:/etc/bind/zones$ cat db.pcf.sec.co.kr
;
; BIND data file for local loopback interface
;
$TTL    604800
@       IN      SOA     ns1.pcf.sec.co.kr. root.pcf.sec.co.kr. (
                              2         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      ns1.pcf.sec.co.kr.
@       IN      A       172.16.30.251
@       IN      AAAA    ::1

ns1             IN      A       172.16.30.251

vxrail          IN      A       172.16.20.10

loginsight      IN      A       172.16.20.18
psc             IN      A       172.16.20.19
vc              IN      A       172.16.20.20

esxi01          IN      A       172.16.20.21
esxi02          IN      A       172.16.20.22
esxi03          IN      A       172.16.20.23
esxi04          IN      A       172.16.20.24
pivotal@ns1:/etc/bind/zones$





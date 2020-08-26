# Juniper configuration

```
set protocols bgp group BGP-LS type external
set protocols bgp group BGP-LS family inet unicast
set protocols bgp group BGP-LS family traffic-engineering unicast
set protocols bgp group BGP-LS export TE
set protocols bgp group BGP-LS neighbor 172.16.0.2 peer-as 64512
```

# GoBGP configuration

```
lab@cpe:~/gobgp$ more gobgp.conf
[global.config]
  as = 64512
  router-id = "172.16.0.2"

[[neighbors]]
  [neighbors.config]
    neighbor-address = "172.16.0.1"
    peer-as = 25
    [[neighbors.afi-safis]]
        [neighbors.afi-safis.config]
        afi-safi-name = "ls"
    [[neighbors.afi-safis]]
        [neighbors.afi-safis.config]
        afi-safi-name = "ipv4-unicast"
```

# Run GoBGP

```
lab@cpe:~/gobgp$ sudo ./gobgpd -f gobgp.conf
{"level":"info","msg":"gobgpd started","time":"2020-08-26T16:01:47+01:00"}
{"Topic":"Config","level":"info","msg":"Finished reading the config file","time":"2020-08-26T16:01:47+01:00"}
{"level":"info","msg":"Peer 172.16.0.1 is added","time":"2020-08-26T16:01:47+01:00"}
{"Topic":"Peer","level":"info","msg":"Add a peer configuration for:172.16.0.1","time":"2020-08-26T16:01:47+01:00"}
{"Key":"172.16.0.1","State":"BGP_FSM_OPENCONFIRM","Topic":"Peer","level":"info","msg":"Peer Up","time":"2020-08-26T16:01:52+01:00"}
```

# LnetD - Topology 

You need to have RDNS for all the routers , depending on your BGP-LS vendor support ( sect 3.3.1.3.  Node Name TLV #rfc7752)
Links and Nodes are supported for now. 

Run the topology acquisition : 
```
lab@cpe:~/gobgp_src/gobgp/api$ python3 lnetd_bgp_ls.py

this is the final routers


This is the final lnetd_links ... writing to db now
           l_ip  metric         r_ip      source      target                       l_ip_r_ip
0     10.6.7.7      10     10.6.7.6   fr-p7-mrs   ke-p6-nbi        ('10.6.7.6', '10.6.7.7')
1     10.2.3.2    5000     10.2.3.3  ke-pe2-nbi  ke-pe3-nbi        ('10.2.3.2', '10.2.3.3')
2  10.22.33.22      10  10.22.33.33  ke-pe2-nbi  ke-pe3-nbi  ('10.22.33.22', '10.22.33.33')
3     10.2.6.6      10     10.2.6.2   ke-p6-nbi  ke-pe2-nbi        ('10.2.6.2', '10.2.6.6')
4     10.2.3.3    5000     10.2.3.2  ke-pe3-nbi  ke-pe2-nbi        ('10.2.3.2', '10.2.3.3')
5     10.6.7.6      10     10.6.7.7   ke-p6-nbi   fr-p7-mrs        ('10.6.7.6', '10.6.7.7')
6     10.2.6.2      10     10.2.6.6  ke-pe2-nbi   ke-p6-nbi        ('10.2.6.2', '10.2.6.6')
7  10.22.33.33      10  10.22.33.22  ke-pe3-nbi  ke-pe2-nbi  ('10.22.33.22', '10.22.33.33')

This is the final lnetd_routers ... writing to db now
          ip        name country
0  10.2.2.2  ke-pe2-nbi      ke
1  10.7.7.7   fr-p7-mrs      fr
2  10.6.6.6   ke-p6-nbi      ke
3  10.3.3.3  ke-pe3-nbi      ke
```

To update the web ui run the relevant output scripts 
```
cd /opt/lnetd/output && python3 to_db_links.py
cd /opt/lnetd/output && python3 to_db_routers.py
```
# Juniper configuration

```
set protocols bgp group BGP-LS family traffic-engineering unicast
set protocols bgp group BGP-LS export <x>
set protocols bgp group BGP-LS neighbor 172.16.0.2 peer-as 64512

set protocols mpls traffic-engineering database import policy <x>
set protocols mpls traffic-engineering database import bgp-ls-identifier <x>
set protocols mpls traffic-engineering database export policy <x>

```

# pmmactd configuration

```
lab@cpe:~/pmacct/src$ more bgp-ls.conf
bgp_daemon_msglog_file: /home/lab/pmacct/src/bgp_ls_log.json
bgp_table_dump_file: /home/lab/pmacct/src/bgp_ls_dump.json
bgp_table_dump_refresh_time: 60
```

# sudo ./pmbgpd -f bgp-ls.conf

```
INFO ( default/core ): waiting for BGP data on interface=all ip=:: port=179/tcp
INFO ( default/core ): [10.203.201.211] BGP peers usage: 1/4
INFO ( default/core ): [10.192.180.6] Capability: MultiProtocol [1] AFI [16388] SAFI [71]
INFO ( default/core ): [10.192.180.6] Capability: 4-bytes AS [65] ASN [65018]
INFO ( default/core ): [10.192.180.6] BGP_OPEN: Local AS: 65018 Remote AS: 65018 HoldTime: 90
INFO ( default/core ): *** Dumping BGP tables - START (PID: 247316 RID: 1) ***
INFO ( default/core ): *** Dumping BGP tables - END (PID: 247316 RID: 1 TABLES: 1 ENTRIES: 8 ET: 0) ***
```

# LnetD - Topology 

Run the topology acquisition : 
```
lab@cpe:~/pmacct/src$ python3 lnetd_parse_ls.py
This is the final lnetd_links ... writing to db now
        source      target          l_ip          r_ip  metric                         l_ip_r_ip
0   us-p2-nyc   us-p1-nyc  172.16.200.1  172.16.200.2  991000  ('172.16.200.1', '172.16.200.2')
1   us-p2-nyc   gb-p4-lon      10.2.4.2      10.2.4.4      10          ('10.2.4.2', '10.2.4.4')
2   gb-p4-lon   us-p1-nyc      10.1.4.2      10.1.4.1      10          ('10.1.4.1', '10.1.4.2')
3   gb-p4-lon  us-pe1-nyc      10.2.4.4      10.2.4.2      10          ('10.2.4.2', '10.2.4.4')

This is the final lnetd_routers ... writing to db now
          name            ip country
0   us-p1-nyc      10.1.1.1      us
1   us-p2-nyc      10.1.1.2      us
2   fr-p3-par      10.1.1.3      fr
3   nl-p5-ams      10.1.1.5      nl
4   gb-p4-lon      10.1.1.4      gb

```

To update the web ui run the relevant output scripts 
```
cd /opt/lnetd/output && python3 to_db_links.py
cd /opt/lnetd/output && python3 to_db_routers.py
```
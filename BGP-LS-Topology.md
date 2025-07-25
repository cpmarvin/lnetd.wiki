# Juniper configuration

```
set protocols bgp group BGP-LS family traffic-engineering unicast
set protocols bgp group BGP-LS export <x>
set protocols bgp group BGP-LS neighbor 172.16.0.2 peer-as 65018

set protocols mpls traffic-engineering database import policy <x>
set protocols mpls traffic-engineering database import bgp-ls-identifier <x>
set protocols mpls traffic-engineering database export policy <x>

```

# pmacct configuration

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

# Basic pmacct output parsing

```
import pandas as pd
from sqlalchemy import create_engine

with open("bgp_ls_dump.json","r") as f:
   t = f.readlines()

id_mapping = {}
lnetd_routers = []
lnetd_links = []
def parse_node_messages(input_info):
    entry_node = {}
    entry_node['name'] = input_info['attr_node_name']
    entry_node['ip'] = input_info['attr_v4_rid_local']
    entry_node['id'] = input_info['local_igp_rtr_id']
    id_mapping[entry_node['id']] = input_info['attr_node_name']
    return entry_node 
def parse_link_message(input_info):
    entry_link = {}
    print(input_info)
    entry_link['source'] = id_mapping[input_info['local_igp_rtr_id']]
    entry_link['target'] = id_mapping[input_info['remote_igp_rtr_id']]
    entry_link['l_ip'] = input_info['local_addr']
    entry_link['r_ip'] = input_info['neigh_addr']
    entry_link['metric'] = input_info['attr_igp_metric']
    return entry_link

#parse dump for router name and get id mapping 
for l in t:
   if l.get('nlri_type') == 'Node':
       lnetd_routers.append(parse_node_messages(l))

#parse dump for links and enrich with id_mapping
for l in t:
    if l.get('nlri_type') == 'Link':
        lnetd_links.append(parse_link_message(l))

#links to db 
df_links = pd.DataFrame(lnetd_links)
df_links.loc[:, 'l_ip_r_ip'] = pd.Series([tuple(sorted(each)) for each in list(
        zip(df_links.l_ip.values.tolist(), df_links.r_ip.values.tolist()))])
df_links['l_ip_r_ip'] = df_links['l_ip_r_ip'].astype(str)
print('\nThis is the final lnetd_links ... writing to db now \n',df_links)
  try:
    disk_engine = create_engine('sqlite:////opt/lnetd/web_app/database.db')
    df_links.to_sql('rpc_links', disk_engine, if_exists='replace')
  except Exception as e:
    print(e)

#routers to db
df_routers = pd.DataFrame(lnetd_routers)
df_routers.loc[:, 'country'] = df_routers['name'].str[0:2]
df_routers = df_routers.drop(['id'], axis=1)
df_routers = df_routers.fillna(0)
print('\nThis is the final lnetd_routers ... writing to db now \n',df_routers)
try:
    disk_engine = create_engine('sqlite:////opt/lnetd/web_app/database.db')
    df_routers.to_sql('rpc_routers', disk_engine, if_exists='replace')
except Exception as e:
    print(e)
```
# Static maps support

Static maps can be configured on the WEB APP. Once the table is save the external topology script needs to be run to update the traffic util. 

#external topology

`*/5 * * * * cd /opt/lnetd/inputs/external_topology && python3 generate_topology.py`

# International pops
International can be configured on the WEB APP. Once the table is save the International script needs to be run to update the traffic. 

#international pop

`*/5 * * * *  cd /opt/lnetd/inputs/international_pop && python3 generate_pop_capacity.py`

# PoP to PoP / Country to Country 
To support aggregated PoP to PoP / Country to Country , the following script needs to run. The app supports 1h aggregation. This data is needed for forecast traffic as well. 

#aggregate 1h

`0 * * * * cd /opt/lnetd/output/h_aggregated/ && python3 h_aggregate_influxdb.py`

# Traffic Report

`0 * * * * cd /opt/lnetd/output/h_aggregated/ && python3 transit_h_aggregate_influxdb.py`
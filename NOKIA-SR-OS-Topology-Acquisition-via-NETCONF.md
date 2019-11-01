# NOKIA SR OS Topology Acquisition

You need to have access to a NOKIA SR OS device ( v19.x tested). The ip, username and passwords are hard coded in the mutils.py script for all of the below: 

`cd /opt/lnetd/inputs/nokia_rpc`

modify `mutils.py` with your own device_ip, username and password

`python3 nokia_sr_topology.py`


Once you have the input info , to populate from input database to web app database run below.

There is config.ini that you select the input and also select if you have influxdb integration or you need dummy data for ifIndex,util,capacity. 

`cd /opt/lnetd/output`

modify config.ini to reflect influx or dummy 

`#statistics = dummy`

`statistics = influxdb`

Then run the following two scripts. At this stage prefixes are not supported on NOKIA SR OS.

`python3 to_db_links.py`

`python3 to_db_routers.py`

Once it's working you can schedule via crontab. 

### Crontab

`*/5 * * * *  cd /opt/lnetd/inputs/nokia_rpc && python3 nokia_sr_topology.py`


`*/5 * * * *  cd /opt/lnetd/output && python3 to_db_links.py`

`*/5 * * * *  cd /opt/lnetd/output && python3 to_db_routers.py`


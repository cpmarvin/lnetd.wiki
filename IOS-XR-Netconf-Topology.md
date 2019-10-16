# IOS Topology Acquisition

You need to have access to a XR device. The ip, username and passwords are hard coded in the mutils.py script for all of the below: 

`cd /opt/lnetd/inputs/xr_rpc`

modify `mutils.py` with your own device_ip, username and password

`python3 xr_rpc.py`


Once you have the input info , to populate from input database to web app database run below.

There is config.ini that you select the input and also select if you have influxdb integration or you need dummy data for ifIndex,util,capacity. 

`cd /opt/lnetd/output`

modify config.ini to reflect influx or dummy 

`#statistics = dummy`

`statistics = influxdb`

Then run the following two scripts. At this stage prefixes are not supported on XR.

`python3 to_db_prefixes.py`

`python3 to_db_routers.py`

Once it's working you can schedule via crontab. 

### Crontab

`*/5 * * * *  cd /opt/lnetd/inputs/xr_rpc && python3 xr_rpc.py`


`*/5 * * * *  cd /opt/lnetd/output && python3 to_db_links.py`

`*/5 * * * *  cd /opt/lnetd/output && python3 to_db_routers.py`


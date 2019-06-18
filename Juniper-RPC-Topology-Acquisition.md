# RPC Topology Acquisition

You need to have access to a juniper device. The ip, username and passwords are hard coded in the isis_get.py scripts for all of the below: 

`cd /opt/lnetd/inputs/`

`jnp_isis_links`

`jnp_isis_prefixes`

`jnp_isis_routers`

`python3 isis_get.py`


Once you have the input info , to populate from input database to web app database run below. There is config.ini that you select the input and also select if you have influxdb integration or you need dummy data for ifIndex,util,capacity. 

cd /opt/lnetd/output

python3 to_db_links.py

python3 to_db_prefixes.py

python3 to_db_routers.py

Once it's working you can schedule via crontab. 

### Crontab

`*/5 * * * *  cd /opt/lnetd/inputs/jnp_isis_prefixes && python3 isis_get.py`

`*/5 * * * *  cd /opt/lnetd/inputs/jnp_isis_links && python3 isis_get.py`

`*/5 * * * *  cd /opt/lnetd/inputs/jnp_isis_routers && python3 isis_get.py`

`*/5 * * * *  cd /opt/lnetd/output && python3 to_db_links.py`

`*/5 * * * *  cd /opt/lnetd/output && python3 to_db_routers.py`

`*/5 * * * *  cd /opt/lnetd/output && python3 to_db_prefixes.py`

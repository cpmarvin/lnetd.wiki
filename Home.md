Welcome to the LnetD wiki!

Demo link: http://demo.lnetd.co.uk/

LnetD overview:
* MPLS-TE topology acquisition from IGP information ( ISIS )
* Weather-map style link utilisation 
* IGP Routers and Prefixes
* Router information and inventory ( by using nornir/napalm/custom python parsers)
  
# Install: 
* you need python3.6

Note1 ; /opt/lnetd/... is hard coded so it will not work if installed in a different location

Note2 ; please allow the username that runs the app.py write access to DB. 

`cd /opt/`

`git clone https://github.com/cpmarvin/lnetd.git`

`pip install -r requirements.txt`

forecast module requires more dependencies,if you can't install fbprophet disable the forecast function.

`
cd /opt/
pip install -r requirements_forecast.txt` 

Configure the WEB_IP in the admin section of the app. 

### run /opt/lnetd/web_app
`cd /opt/lnetd/web_app`

`python3 app.py`

go to webserver port 8801 , username is lab password is lab123

For input you can use either isisd or rpc scripts.

For ISISd ( legacy )

`cd /opt/lnetd/inputs/isisd`

`sudo python2 lnetd.py`

For RPC via a juniper device

`cd /opt/lnetd/inputs/`

`jnp_isis_links`

`jnp_isis_prefixes`

`jnp_isis_routers`

`python3 isis_get.py`

Once you have the input info to move the info from input database to web app database run below . there is config.ini that you select the input

`cd /opt/lnetd/output`

`python3 to_db_links.py`

`python3 to_db_prefixes.py`

`python3 to_db_routers.py`

example for jnp_rpc below

### Crontab

`*/5 * * * *  cd /opt/lnetd/inputs/jnp_isis_prefixes && python isis_get.py`

`*/5 * * * *  cd /opt/lnetd/inputs/jnp_isis_links && python isis_get.py`

`*/5 * * * *  cd /opt/lnetd/inputs/jnp_isis_routers && python isis_get.py`

`*/5 * * * *  cd /opt/lnetd/output && python to_db_links.py`

`*/5 * * * *  cd /opt/lnetd/output && python to_db_routers.py`

`*/5 * * * *  cd /opt/lnetd/output && python to_db_prefixes.py`


#international pop

`*/5 * * * *  cd /opt/lnetd/inputs/international_pop && python generate_pop_capacity.py`

#external topology

`*/5 * * * * cd /opt/lnetd/inputs/external_topology && python generate_topology.py`

cd to pmacct/sbin directory and run ./nfacctd -f /opt/lnetd/pmacct/etc/netflow.conf

pmacct integration , to use netflow traffic as a demand you need pmacctd configured with sqlite3 support.

LnetD expect the db to be in /opt/lnetd/web_app/database.db and pmacct.db

To deploy traffic goto webapp > Data Presentation > What if Demand > make sure "Use Netflow Demands as well" is checked and click Deploy Demand. You can also deploy without Netflow using the input box for source/target/demand.


The database is formed of the following tables. 

`sqlite> .tables Links Prefixes isisd_prefixes rpc_routers Links_latency Routers isisd_routers Node_position User rpc_links Node_position_temp isisd_links rpc_prefixes`


The input module will write to either isisd_ or rpc_ while the output module will read from isisd_|rpc_ and write to Links,Prefixes or Routers

### Links:

`sqlite> select * from isisd_links limit 1;`

`index|l_ip|metric|r_ip|source|target|l_ip_r_ip`

`sqlite> select * from rpc_links limit 1;`

`index|source|target|metric|l_ip|r_ip|l_ip_r_ip`

`sqlite> select * from Links limit 1;`

`index|l_ip|metric|r_ip|source|target|l_ip_r_ip|l_int|util|capacity|errors`

### Prefixes:

`sqlite> select * from isisd_prefixes limit 1;`

`index|ip|name|country`

`sqlite> select * from rpc_prefixes limit 1;`

`index|name|ip|country`

`sqlite> select * from Prefixes limit 1;`

`index|ip|name|country|version`

### Routers:

`sqlite> select * from isisd_routers limit 1;`

`index|ip|name|country`

`sqlite> select * from rpc_routers limit 1;`

`index|name|ip|country`

`sqlite> select * from Routers limit 1;`

`index|ip|name|country|vendor|model|version`


### Device inventory 

To get sw/hw version of your devices you need to modify the nornir inventory list

`lab@cpe:/$ ls /opt/lnetd/inputs/nornir/inventory/`

`groups.yaml  hosts.yaml`

cd /opt/lnetd/inputs/nornir_

`get_model_number.py `<-- _Gets the model number for XR/JNP via Napalm get_facts and Huawei via screen parsing_.

`get_interfaces.py` <-- _Gets the interfaces for JNP via Napalm ( get_interfaces + get_optics) and XR via netmiko screen parsing. _

`get_inventory.py` <-- _Gets the card information for JNP via PyEZ , XR via netmiko + ntc-template , Huawei screen parser. 

All 3 adds some dummy devices , if not needed comment out that part.
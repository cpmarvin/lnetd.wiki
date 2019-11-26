# InfluxDB and Telegraf Integration

`wget https://dl.influxdata.com/influxdb/releases/influxdb_1.7.9_amd64.deb`

`sudo dpkg -i influxdb_1.7.9_amd64.deb`

`sudo service influxdb start`

`wget https://dl.influxdata.com/telegraf/releases/telegraf_1.12.6-1_amd64.deb`

`sudo dpkg -i telegraf_1.12.6-1_amd64.deb`

`sudo service telegraf start`

Once you have both influxdb and telegaf up and running you can configure snmp plugin. The below scripts assumes the network is already discovered as it takes the router_name and ip information from LnetD and creates the required telegraf configuration.

`cd /opt/lnetd/telegraf.d/`

Modify the two snmp templates : template_snmp_conf.js  template_snmp_if_address_conf.js

`sudo python3.7 generate_telegraf_config.py`

`sudo service telegraf restart`

The pooling interval is 5 minutes.You can check if data is populated by querying influxdb

```lab@lab-dev:/opt/lnetd/telegraf.d$ influx
Connected to http://localhost:8086 version 1.7.9
InfluxDB shell version: 1.7.9`
> use telegraf
Using database telegraf
> show measurements
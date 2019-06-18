# PMACCT Integration - Netflow demands

Sample pmacct configuration: /opt/lnetd/pmacct/etc/netflow.conf
Run nfacctd with : nfacctd -f /opt/lnetd/pmacct/etc/netflow.conf

LnetD expect the netflow database in /opt/lnetd/web_app/pmacct.db

To deploy traffic goto webapp > Data Presentation > What if Demand

make sure "Use Netflow Demands as well" is checked and click Deploy Demand. 

You can also deploy without Netflow using the input box for source/target/demand.

External Netflow depends on pmacct.db beeing available. 
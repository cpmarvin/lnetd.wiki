# Device inventory 

To get SW/HW version of your devices you need to modify the nornir inventory list

`lab@cpe:/$ ls /opt/lnetd/inputs/nornir/inventory/`

`groups.yaml  hosts.yaml`

cd /opt/lnetd/inputs/nornir

`get_model_number.py `<-- _Gets the model number for XR/JNP via Napalm get_facts and Huawei via screen parsing_.

`get_interfaces.py` <-- _Gets the interfaces for JNP via Napalm ( get_interfaces + get_optics) and XR via netmiko screen parsing. _

`get_inventory.py` <-- _Gets the card information for JNP via PyEZ , XR via netmiko + ntc-template , Huawei screen parser. 

All 3 adds some dummy devices , if not needed comment out that part.

Link Latency and Bgp inventory also depends on Nornir configuration. 

#get latency

`0 * * * * cd /opt/lnetd/inputs/nornir && python3 get_latency.py`

#get bgp peers

`0 * * * * cd /opt/lnetd/inputs/nornir && python3 get_bgp_peers.py`

#get bgp customers

`0 * * * * cd /opt/lnetd/inputs/ipt_cst && python3 get_ipt_cst.py`

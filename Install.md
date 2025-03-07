
LnetD 

* /opt/lnetd/... is hard coded so it will not work if installed in a different location
* allow the username that runs python3 app.py write access to DB directory
* Example below using : Ubuntu 24.04

`python3 -V`

`Python 3.12.3`

`cd /opt/`

`sudo git clone https://github.com/cpmarvin/lnetd.git`

`sudo chown <yourusername> lnetd/`

`cd lnetd/`

`sudo -H pip3 install -r requirements.txt`


Configure the WEB_IP in the admin section of the app. 

`cd /opt/lnetd/web_app`

`python3 app_v2.py`

go to webserver port 8801 , username is lab password is lab123.
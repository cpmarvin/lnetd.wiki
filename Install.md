
LnetD 

* you need python3.6
* /opt/lnetd/... is hard coded so it will not work if installed in a different location
* allow the username that runs python3 app.py write access to DB directory
* Example below using : Ubuntu 18.04.3 LTS

`python3 -V`

`Python 3.6.8`

`cd /opt/`

`sudo git clone https://github.com/cpmarvin/lnetd.git`

`sudo chown <yourusername> lnetd/`

`cd lnetd/`

`sudo -H pip3 install -r requirements.txt`

`sudo -H pip3 install -r requirements_forecast.txt`

forecast module requires more dependencies, if you can't install fbprophet disable the forecast function by editing web_app/api/mutils.py

`#from fbprophet import *`

delete existing generate_forecast and replace with an empty one:

`def generate_forecast(source,target):`
`    return {}`

Configure the WEB_IP in the admin section of the app. 

`cd /opt/lnetd/web_app`

`python3 app_v2.py`

go to webserver port 8801 , username is lab password is lab123.
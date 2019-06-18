
LnetD 

* you need python3.6
* /opt/lnetd/... is hard coded so it will not work if installed in a different location
* allow the username that runs python3 app.py write access to DB directory

`cd /opt/`

`git clone https://github.com/cpmarvin/lnetd.git`

`pip install -r requirements.txt`

forecast module requires more dependencies, if you can't install fbprophet disable the forecast function.
`web_app/api/mutils.py:
from fbprophet import * 
def generate_forecast(source,target)`

Configure the WEB_IP in the admin section of the app. 

`cd /opt/lnetd/web_app`

`python3 app.py`

go to webserver port 8801 , username is lab password is lab123. The password in the db are not encrypted at this stage. 
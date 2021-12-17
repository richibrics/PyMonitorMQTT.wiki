
#### Install Python

PyMonitorMQTT needs Python3.7 to run.
You can install it [here](https://www.python.org/downloads/).

#### Install PIP
To install required packages you need [pip](https://www.makeuseof.com/tag/install-pip-for-python/)

#### Dependencies
To install dependencies all together, you only have to type in your terminal
```
python3 -m pip install -r requirements.txt
```

In addition, to get CPU temperature from Windows you need:
* wmi (module from pip): `python3 -m pip install wmi`
* Open Hardware Monitor (external software). [Download it](https://openhardwaremonitor.org/downloads/)


## Run as a systemd daemon on linux

You can run this program in the background automatically on startup this way.

1. Edit PyMonitorMQTT.service
  
  - Change path on `ExecStart` line to point to main.py
    
  - Change user and group
    

2. Copy the unit file, than enable and start the daemon

```bash
sudo cp PyMonitorMQTT.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable PyMonitorMQTT.service
sudo systemctl start PyMonitorMQTT.service
```

3. Check if it's running correctly:

```bash
systemctl status PyMonitorMQTT.service
```

To check the logs:

```bash
sudo journalctl -u PyMonitorMQTT.service
```
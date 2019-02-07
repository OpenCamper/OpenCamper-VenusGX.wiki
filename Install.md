## First Steps
First we have to resize the disk:
```
/opt/victronenergy/swupdate-scripts/resize2fs.sh
```

## Install Softwares
### Install additional Python packages
```
opkg update
opkg install python-misc python-distutils python-numbers python-html python-ctypes python-pkgutil
opkg install python-unittest python-difflib python-compile gcc binutils python-dev python-unixadmin python-xmlrpc
```
#### Install setuptools
```
wget https://bootstrap.pypa.io/ez_setup.py
python ez_setup.py
```
#### Install Python-PIP
```
wget https://pypi.python.org/packages/source/p/pip/pip-6.0.7.tar.gz#md5=26fa8f4c0f9a78c6c96ccfbcf34f5c31
tar -xzvf pip-6.0.7.tar.gz
cd pip-6.0.7
python setup.py build
python setup.py install
```

### Other Packages
```
pip install paho-mqtt #Python MQTT
#pip install flux_led #Modul für LED Stripes
#pip install pybluez #Bluetooth Modul
pip install -U pymodbus #Modbus Library für BMS
pip install astral #Sonnenstand berechnen
pip install influx-client #Client für InfluxDB
```
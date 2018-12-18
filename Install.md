```
pip install flux_led
pip install pygatt
```

```
import pygatt
adapter = pygatt.BGAPIBackend()
adapter.start() #start your dongle
adapter.scan() #you will get a result of nearby ble devices
device = adapter.connect(’xx:xx:xx:xx:xx:xx’) #input the device address you want to connect to
```
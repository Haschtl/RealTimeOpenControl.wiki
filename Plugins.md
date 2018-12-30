To integrate a new device, you have to program your own plugin.

Some PlugIns are already available, these also serve as examples.

A plugin must be stored as a '.py' file in the RTOC-userfolder:

`~/Documents/devices/`

## Minimum

```
from LoggerPlugin import LoggerPlugin # contains all plugin-functions

class Plugin(LoggerPlugin):
	def __init__(self, stream=None, plot= None, event=None):
        super(Plugin, self).__init__(stream, plot, event))
```

The above lines **must** be copied exactly into the plugin!

The following example plugin sends data to RTOC every second and loads an empty GUI

# Template Plugin

```python
from LoggerPlugin import LoggerPlugin

import os
import sys
import time
from threading import Thread
import requests
from PyQt5 import uic
from PyQt5 import QtWidgets

devicename = "Template"

class Plugin(LoggerPlugin):
    def __init__(self, stream=None, plot= None, event=None):
        # Plugin setup
        super(Plugin, self).__init__(stream, plot, event)
        self.setDeviceName(devicename)
        self.smallGUI = True

        # Data-logger thread
        self.run = False  # False -> stops thread
        self.__updater = Thread(target=self.updateT)    # Actualize data
        # self.updater.start()

    def updateT(self):
        diff = 0
        while self.run:
            if diff < 1/self.samplerate:
                time.sleep(1/self.samplerate-diff)
            start_time = time.time()
            self.stream([0], "noName", self.devicename, [""]) # send data to RTOC

    def loadGUI(self): # Only needed for Plugin-GUI
        self.widget = QtWidgets.QWidget()
        uic.loadUi("plugins/Template/template.ui", self.widget)
        return self.widget



if __name__ == "__main__":
    os.chdir('..')
    app = QtWidgets.QApplication(sys.argv)
    myapp = QtWidgets.QMainWindow()
    widget = Plugin()
    widget.loadGUI()
    myapp.setCentralWidget(widget.widget)

    myapp.show()
    app.exec_()
    widget.run = False
    sys.exit()

```



| Plugin functions                                             |                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `self.setDeviceName("Example")`                              | Defines the device name used for signals.                    |
| `self.stream(y=[0], sname=["noName"], dname=self.devicename, unit=[""], x=[time.time()])` | Callback function that passes data to the logger. This function streams data, so it has to be executed more often to get a curve. <br /> y = [0,1, ...], each element of the list corresponds to its own signal <br /> `sname` = [' Signal0 ',' Signal1 ', ...], name for each signal <br /> `dname` = device name (default:` self.devicename`) <br /> `unit` = unit of signals: [' V ' , 'mA', ...] <br /> `x` = X data, if these are not to be generated automatically by the logger. If `x = None`, the logger will set X time` time.time () `. <br /> **Important: y, dname, unit, and x must be the same length when these arguments are set** |
| `self.plot(x=[],y=[], sname="noName", dname="noDevice", unit="", hold="off", autoResize = False)` | `x`= X-Values. If `x=None`, the indices of the Y-values serve as X-values<br />**Important: y and x must have the same length**. <br /> `hold='off'`: 'off' to override exiting signal, 'on' to append to existing signal, 'mergeX' to merge all x-values, 'mergeY' to merge all y-values<br />`autoResize=False`: Dis/Enable automatic resizing of recording length.|
| `self.event(text="", sname="", "dname", x=time.time(), priority=0)` | Creates a text event <br />`sname,dname` = signal and device name from which the event originates <br />`x`= time for event entry. If `x=None`, `time.time()` is set. <br /> `priority`= importance (0-2) |
| `QWidget = self.loadGUI(self)`                               | Define this function if you want this plugin to create a sub-GUI. The function must return a QWidget. |
| `self.createTCPClient(address='localhost')`                  | Opens a TCP connection, see [Client-Communication](Clientcommunication) |
| `self.sendTCP(*args, **kwargs)`                              | TCP-functions, see [Client-Communication](Clientcommunication) |

All functions and parameters of a PlugIn are available for scripts. To prevent them from being displayed in the Script Help, parameters and functions must begin with '_'.
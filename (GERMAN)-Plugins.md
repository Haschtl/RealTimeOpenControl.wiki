Um ein neues Gerät einzubinden, muss man dafür ein eigenes Plugin programmieren. 

Einige PlugIns sind schon vorhanden, diese dienen auch als Beispiele.

Ein Plugin muss als '.py'-Datei im Ordner /plugins abgelegt werden. 

## Minimum

```
from LoggerPlugin import LoggerPlugin # enthält alle Plugin-Funktionen

class Plugin(LoggerPlugin):
	def __init__(self, stream=None, plot= None, event=None):
        super(Plugin, self).__init__(stream, plot, event))
```

Die obigen Zeilen **müssen** exakt ins Plugin übernommen werden!

Das folgende Beispiel-Plugin sendet im Sekundentakt Daten an RTOC und lädt eine leere GUI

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



| Plugin Methoden                                              |                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `self.setDeviceName("Example")`                              | Definiert den Gerätenamen, der für Signale verwendet wird.   |
| `self.stream(y=[0], sname=["noName"], dname=self.devicename, unit=[""], x=[time.time()])` | Callback-Funktion, die Daten an den Logger weiterreicht. Diese Funktion streamt Daten, muss also öfter ausgeführt werden, um eine Kurve zu erhalten<br />y= [0,1,...], jedes Element der Liste entspricht einem eigenen Signal<br />`sname`= ['Signal0','Signal1',...], Namen für jedes Signal<br />`dname`= Gerätename (Standart: `self.devicename`)<br />`unit`= Einheit der Signale: ['V','mA',...]<br />`x`= X-Daten, falls diese nicht automatisch durch den Logger erzeugt werden sollen. Wenn `x=None`, wird vom Logger als X-Wert `time.time()` gesetzt.<br />**Wichtig: y, dname, unit und x müssen die selbe Länge haben, wenn diese Argumente gesetzt werden** |
| `self.plot(x=[],y=[], sname="noName", dname="noDevice", unit="", hold="off", autoResize = False)` | `x`= X-Daten. Wenn `x=None`, dienen die Indices der Y-Werte als X-Werte<br />**Wichtig: y und x müssen die selbe Länge haben** <br /> `hold='off'`: 'off' um bestehendes Signal zu überschreiben, 'on' um an bestehendes Signal anzufügen, 'mergeX' um an jedem X-Wert genau einen Y-Wert zu haben, 'mergeY' um an einem Y-Wert genau einen X-Wert zu haben<br />`autoResize=False`: Automatisches Ändern der Aufzeichnungsdauer.|
| `self.event(text="", sname="", "dname", x=time.time(), priority=0)`      | Erzeugt ein Text-Event <br />`sname,dname` = Signal- und Gerätenamen, von dem das Event ausgeht <br />`x`= Zeitpunkt für Event-Eintritt. Wenn `x=None`, wird `time.time()` gesetzt. <br /> `priority`= Wichtigkeit (0-2)|
| `QWidget = self.loadGUI(self)`                               | Definiere diese Funktion, wenn dieses Plugin eine Sub-GUI erzeugen soll. Die Funktion muss ein QWidget zurückgeben. |
| `self.smallGUI`                                              | True: GUI wird als DropDown-Menü am Gerätebutton angezeigt<br />False: GUI erhält eigenen Seitenbereich.<br />None: GUI in eigenem Fenster |

Alle Funktionen und Parameter eines PlugIns sind für Skripte verfügbar. Um zu verhindern, dass diese in der Script-Hilfe angezeigt werden, müssen Parameter und Funktionen mit '_' beginnen.
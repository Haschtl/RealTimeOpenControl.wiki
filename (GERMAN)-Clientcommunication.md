# Kommunikation über TCP

## TCP Standartport: 5050

Die TCP-Verbindung kann verschlüsselt werden. Dazu muss das zu sendende und empfangene JSON-Dict mit dem Passwort AES-verschlüsselt und entschlüsselt werden. Im unten aufgeführte Python-Beispiel ist dies integriert.

Der Logger erwartet über TCP an Port 5050 eine JSON-Datei (Python: dict) mit folgenden Keys (alle optional):

| `plot = False`                                               | `True`: x und y-Daten werden geplottet als ein Signal<br />`False`: x und y-Daten sind paarweise Signale |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `x = [0,1,2,3,4,5]`                                          | X-Daten, die gesendet werden sollen. Wird x nicht gesetzt, wird bei plot = False time.time() gesetzt. Bei plot = True werden die Indices der y-Daten verwendet |
| `y = [1,2,3,4,5,6]`                                          | Y-Daten, die gesendet werden sollen.                         |
| `sname = ["Signalname"]`                                     | Liste der Signalnamen bei plot = False, nur ein Element bei plot = True |
| `dname = "Gerätename"`                                       | Gerätename, der übermittelt werden soll.                     |
| `unit = "Einheit"`                                           | Signaleinheit                                                |
|                                                              |                                                              |
| `event = {text = "", dname='', sname='', x=clock, priority=0}` | Erzeuge ein Event. (siehe Plugin)                            |
|                                                              |                                                              |
| `getLatest= True`                                       | Wenn `getLatest=True`, gibt RTOC ein Dict der aktuellsten Messwerte zurück. Die Signalnamen sind dabei die Keys.|
| `getSignalList = True`                                       | Wenn `getSignalList=True`, gibt RTOC eine Liste der Signalnamen zurück. |
| `getEventList = True`                                       | Wenn `getEventList=True`, gibt RTOC eine Liste aller Events zurück. |
| `getPluginList = True`                                       | Wenn `getPluginList =True`, gibt RTOC ein Dict der Plugins zurück. Darin enthalten sind die Plugin-Funktionen, -Parameter und der Status des Plugins|
| `getEvent = ['Gerät.Signal',...]`                            | Server-Anfrage für die Events eines Signals                  |
| `getSignal = ['Gerät.Signal',...]`                           | Server-Anfrage für Signaldaten.                              |
|                                                              |                                                              |
| `plugin = {'Device1': {'start':True, 'get': ['PARAMETER', ...], 'FUNCTION()': [PARAMETERS], 'PARAMETER': VALUE}}` | TCP-Zugriff auf Plugins mit Dict. <br> Äußerste Dictebene: Keys entsprechen Plugin-Namen<br>Innere Dictebene: Alle Keys sind optional. <br>'start': Starten und beenden des Plugins (True/False)<br>'get': Lese aktuelle Parameterwerte für Parameter in Liste.<br>Alle weiteren Keys sind Geräte-Parameter oder Funktionen. Funktionen müssen mit '()' enden. Für Funktionen werden die Funktionsparameter in einer Liste angegeben. Empfängt eine Funktion keine Parameter, so ist die Liste leer.|
|                                                              |                                                              |
|`logger = {'clear': 'all', 'resize': 5000, 'export':['filename','filetype'], 'info'=True}`| RTOC-Standartfunktionen<br>'clear': Lösche Signale. 'all' = Alle Signale, ['Signal1',...] löscht ausgewählte Signale<br>'resize': Ändere die Aufzeichnungsdauer. (INT)<br>'export': Exportiere aktuellen Datensatz<br>'info': Erhalte Infos von RTOC                                                               |

Als Response liefert RTOC eine JSON mit folgenden Keys:

- Alle übermittelten Keys werden wieder zurückgeschickt. Zudem die Antworten auf die Anfragen:

| `error = False`   | Wenn True, ist ein Fehler in der Übertragung geschehen      |
| ----------------- | ----------------------------------------------------------- |
| `sent = False`    | Ist True, wenn Daten (x,y) an den Server übermittelt wurden |
| `signalList = []` | Enthält Liste mit Geräten, bei getSignalList-Request        |
| `pluginList= {}` | Dict mit Plugins, bei getPluginList-Request        |
| `signals = {}`    | Dict mit Signalen, bei getSignal-Request                   |
| `events = {}`     | Dict mit Events, bei getEvent-Request                      |
| `latest = {}`     | Dict mit aktuellsten Messwerten, bei getLatest-Request                      |


## Python Minimal - Beispiel

Dieses Beispiel benutzt die Datei jsonsocket.py. Diese kann übernommen werden.

```python
import jsonsocket

data = {'x':[0,1,2,3],'y':[1,2,3,4],'dname':'Test','sname':['T1,T2,T3,T4']}
sock = jsonsocket.Client()
sock.connect('127.0.0.1', 5050)
sock.send(data)
response = self.sock.recv()
self.sock.close()

print(response)
# {'error':False, 'sent':True}
```

## Python Beispiel mit LoggerPlugin.py

Folgende Funktionen vereinfachen den Zugriff über TCP und sind in LoggerPlugin.py enthalten:

```
import jsonsocket

class RtocClient():
    def __init__(self, address="localhost", password=None):
        self.tcpaddress = address
        self.sock = jsonsocket.Client()
        self.tcppassword = password
        if password != None:
            self.sock.setKeyword(password)

    def sendTCP(self, *args, **kwargs):
        dataY = kwargs.get('y', None)
        datanames = kwargs.get('sname', None)
        devicename = kwargs.get('dname', self.devicename)
        dataunits = kwargs.get('unit', None)
        dataX = kwargs.get('x', None)
        signals = kwargs.get('getSignal', None)
        latest = kwargs.get('getLatest', None)
        events = kwargs.get('getEvent', None)
        signallist = kwargs.get('getSignalList', False)
        eventlist = kwargs.get('getEventList', False)
        pluginlist = kwargs.get('getPluginList', False)
        plot = kwargs.get('plot', False)
        event = kwargs.get('event', None)
        remove = kwargs.get('remove', None)
        plugin = kwargs.get('plugin', None)
        logger = kwargs.get('logger', None)

        for idx, arg in enumerate(args):
            if idx == 0:
                dataY = arg
            if idx == 1:
                datanames = arg
            if idx == 2:
                devicename = arg
            if idx == 3:
                dataunits = arg
            if idx == 4:
                dataX = arg

        if dataX is None and dataY is not None and not plot:
            dataX = [time.time()]*len(dataY)
        dicti = {}
        if dataY is not None:
            dicti['plot'] = plot
            dicti['y'] = dataY
            dicti['x'] = dataX
            dicti['sname'] = datanames
            dicti['dname'] = devicename
            dicti['unit'] = dataunits
        if signallist:
            dicti['getSignalList'] = True
        if eventlist:
            dicti['getEventList'] = True
        if event is not None:
            dicti['event'] = event
        if events is not None:
            dicti['getEvent'] = events
        if signals is not None:
            dicti['getSignal'] = signals
        if latest is not None:
            dicti['getLatest'] = latest
        if remove is not None:
            dicti['remove'] = remove
        if plugin is not None:
            dicti['plugin'] = plugin
        if logger is not None:
            dicti['logger'] = logger
        if pluginlist:
            dicti['getPluginList'] = True
        #if self.tcppassword != '' and self.tcppassword != None:
            #hash_object = hashlib.sha256(self.tcppassword.encode('utf-8'))
            #hex_dig = hash_object.hexdigest()
            #dicti['password'] = hex_dig
        if self.sock:
            try:
                self.sock.connect(self.tcpaddress, 5050, self.tcppassword)
                self.sock.send(dicti)
                response = self.sock.recv()
                self.sock.close()
                if response == None:
                #if 'password' in response.keys():
                    print('passwordprotected')
                    return None
                else:
                    return response
            except ConnectionRefusedError:
                print('TCP Connection refused')
                try:
                    self.sock.close()
                except:
                    pass
                return False
            except:
                tb = traceback.format_exc()
                print(tb)
                print("Error sending over TCP")
                try:
                    self.sock.close()
                except:
                    pass
                self.sock = jsonsocket.Client()
                return False
        else:
            print("Please createTCPClient first")
            self.createTCPClient()
            return False

```
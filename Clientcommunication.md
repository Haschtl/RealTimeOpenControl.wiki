# Kommunikation über TCP

## TCP Standartport: 5050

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
| `getSignallist = True`                                       | Wenn `getSignallist=True`, gibt RTOC als TCP-Response eine Liste der Signalnamen zurück. |
| `getEvent = ['Gerät.Signal',...]`                            | Server-Anfrage für die Events eines Signals                  |
| `getSignal = ['Gerät.Signal',...]`                           | Server-Anfrage für Signaldaten.                              |
| `remove = ['Gerät.Signal',...]` `                            | Lösche ein Signal vom Server                                 |

Als Response liefert RTOC eine JSON mit folgenden Keys:

- Alle übermittelten Keys werden wieder zurückgeschickt

| `error = False`   | Wenn True, ist ein Fehler in der Übertragung geschehen      |
| ----------------- | ----------------------------------------------------------- |
| `sent = False`    | Ist True, wenn Daten (x,y) an den Server übermittelt wurden |
| `signallist = []` | Enthält Liste mit Geräten, bei getSignallist-Request        |
| `signals = []`    | Liste mit Signalen, bei getSignal-Request                   |
| `events = []`     | Liste mit Events, bei getEvent-Request                      |



## Python Beispiel

Dieses Beispiel benutzt die Datei jsonsocket.py. Diese können übernommen werden.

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
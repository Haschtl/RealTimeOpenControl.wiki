## Allgemeines

Eigene Skripte können während der Messungen :

- die Messdaten beeinflussen
- Parameter von Plugins anpassen und Funktionen aufrufen
- Neue Signale erzeugen
- Regeln, Steuern, ...

Allgemein gilt: Man schreibt ein Python Skript, wie jedes andere. Man kann Bibliotheken importieren, etc. Allerdings sollte man die Performance beachten.

[RTOC stellt eine Standart-Library bereit.](ScriptLibrary)

#### Trigger

Dieses Skript wird ausgeführt durch zwei Verschiedene Arten (kann über DropDown-Menü am "Start"-Button ausgewählt werden):

- Samplerate-Triggered: Skript wird in Samplerate ausgeführt
- Signal-Triggered: Skript wird ausgeführt, wenn bei einem ausgewählten Signal ein neuer Messwert ankommt. In diesem Fall kann der Messwert noch verändert werden.



| Standart-Funktionen                                          |                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `stream(y=[0], sname=["noName"], dname=self.devicename, unit=[""], x=[time.time()])` | Callback-Funktion, die Daten an den Logger weiterreicht. Diese Funktion streamt Daten, muss also öfter ausgeführt werden, um eine Kurve zu erhalten<br />y= [0,1,...], jedes Element der Liste entspricht einem eigenen Signal<br />`sname`= ['Signal0','Signal1',...], Namen für jedes Signal<br />`dname`= Gerätename (Standart: `self.devicename`)<br />`unit`= Einheit der Signale: ['V','mA',...]<br />`x`= X-Daten, falls diese nicht automatisch durch den Logger erzeugt werden sollen. Wenn `x=None`, wird vom Logger als X-Wert `time.time()` gesetzt.<br />**Wichtig: y, dname, unit und x müssen die selbe Länge haben, wenn diese Argumente gesetzt werden** |
| `plot(x=[],y=[], sname="noName", dname="noDevice", unit="", hold="off", autoResize = False)` | `x`= X-Daten. Wenn `x=None`, dienen die Indices der Y-Werte als X-Werte<br />**Wichtig: y und x müssen die selbe Länge haben** <br /> `hold='off'`: 'off' um bestehendes Signal zu überschreiben, 'on' um an bestehendes Signal anzufügen, 'mergeX' um an jedem X-Wert genau einen Y-Wert zu haben, 'mergeY' um an einem Y-Wert genau einen X-Wert zu haben<br />`autoResize=False`: Automatisches Ändern der Aufzeichnungsdauer.|
| `print("Text")`                                              | Gibt "Text" in der Konsole aus                               |
| `event(text="", sname="noName", dname = "noDevice", x=clock, priority=0)` | Erzeugt zum ansgeführten Zeitpunkt ein Event. Mit dem optionalen Parameter x kann ein manueller Zeitpunkt gesetzt werden. Priority gibt die Wichtigkeit an (0-2) |
| `trig CONDITION:`<br />         print("Triggered")           | Verwendung, wie `if CONDITION, nur dass der Code nur bei Änderung von False auf True ausgeführt wird und nicht bei jedem True. |
| `global VARNAME = 0`                                         | Initialisiert eine globale Variable, die nur beim ersten Aufruf initialisiert wird und daraufhin mit `global.VARNAME` im Skript zur Verfügung steht |
| `clearData()`                                                | Löscht alle Daten                                            |
| `exportData(Filetype="json",filename=AUTO)`                  | Exportiert die aktuellen Daten                               |

| Geräte referenzieren               |                                                              |
| ---------------------------------- | ------------------------------------------------------------ |
| `[x],[y] = Gerätename.Signalname`  | Entspricht dem Signal, also [x],[y]<br /> (kann gelesen und geschrieben werden!) |
| `[x] = Gerätename.Signalname.x`    | Entspricht den X-Werten des Signals                          |
| `[y] = Gerätename.Signalname.y`    | Entspricht den Y-Werten des Signals                          |
| `c = Gerätename.Signalname.latest` | Entspricht dem neuesten Y-Wert des Signals                   |
| `Gerätename.FUNCTION()`            | Entspricht einer im PlugIn definierten Funktion              |
| `Gerätename.PARAMETER`             | Entspricht einem Parameter des PlugIns                       |

| Standart-Streams |               |
| ---------------- | ------------- |
| `clock`          | = time.Time() |
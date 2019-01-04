RealTime OpenControl (RTOC) ist ein Programm zum Aufzeichnen von Messdaten verschiedenster Messgeräte. Es bietet folgende Möglichkeit: 

- Python-Skript in Echtzeit einbinden (numpy, scipy, math und RTOC-Bibliothek automatisch importiert)
- Daten aus anderen Prozessen oder über das Netzwerk mittels TCP empfangen
- RTOC-Instanz über das Netzwerk mit dem Plugin "NetWoRTOC" steuern.
- RTOC-Instanz mit Telegram-Bot steuern
- Geräteparameter in Echtzeit anpassen.
- Neue Signale in Echtzeit erzeugen (mit Skripten)
- Events plotten (Text und vertikale Linie)
- Daten speichern, laden
- Plot-Stile anpassen
- ...

Python-Skripte bieten einen flexiblen Weg mit unzähligen Möglichkeiten der Steuerung. Dadurch lässt sich zum Beispiel eine Heimautomation realisieren

Geschrieben in Python3 mit einer Oberfläche von PyQT5 und PyQtGraph stellt das Programm eine universelle Schnittstelle bereit, um Geräte damit zu verbinden, deren Sampleraten nicht zu hoch sind.

# FAQ

- [Wie beziehe ich Plugins von der RTOC-Community?](RTOC-Repo)
- [Wie importiere ich Daten aus CSV, Wave, Excel, ODF, Matlab?](RTOC_Import)
- [Wie binde ich ein neues Gerät ein?](PlugIns)
  - Wie erstelle ich eine Sub-GUI für ein Gerät?
- [Wie erstelle ich mein erstes Skript?](Skripte)
  - Was bedeutet der Trigger?
  - Welche Funktionen stehen zur Verfügung?
  - [RTOC-Library und Standartfunktionen für Skripte](ScriptLibrary)
- [Kann ich von jedem Gerät auf die Daten zugreifen?](Remote)
- [Wie benutze ich die graphische Oberfläche?](Gui)
- [Wie sende ich Messdaten aus einem anderen Prozess/ über das Netzwerk?](ClientCommunication)
- [Wie erzeuge ich einen Telegram-Bot?](telegram)
- [Wie steuere ich einen RTOC-Server über TCP im Netzwerk?](networtoc)
- [Wo finde ich Beispiele für Plugins, TCP und Skripte?](examples)
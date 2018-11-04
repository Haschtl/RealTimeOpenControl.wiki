RealTime OpenControl (RTOC) ist ein Programm zum Aufzeichnen von Messdaten verschiedenster Messgeräte. Es bietet folgende Möglichkeit: 

- Python-Skript in Echtzeit einbinden
- Daten aus anderen Prozessen oder über das Netzwerk mittels TCP empfangen
- Geräteparameter in Echtzeit anpassen.
- Neue Signale in Echtzeit erzeugen (mit Skripten)
- Events plotten (Text und vertikale Linie)
- Daten speichern, laden
- Plot-Stile anpassen
- ...

Python-Skripte bieten einen flexiblen Weg mit unzähligen Möglichkeiten der Steuerung. Dadurch lässt sich zum Beispiel eine Heimautomation realisieren

Geschrieben in Python3 mit einer Oberfläche von PyQT5 und PyQtGraph stellt das Programm eine universelle Schnittstelle bereit, um Geräte damit zu verbinden, deren Sampleraten nicht zu hoch sind.

# FAQ

- [Wie binde ich ein neues Gerät ein?](PlugIns)
  - Wie erstelle ich eine Sub-GUI für ein Gerät?
- [Wie erstelle ich mein erstes Skript?](Skripte)
  - Was bedeutet der Trigger?
  - Welche Funktionen stehen zur Verfügung?
  - [RTOC-Library und Standartfunktionen für Skripte](ScriptLibrary)
- [Wie benutze ich die graphische Oberfläche?](Gui)
- [Wie sende ich Messdaten aus einem anderen Prozess/ über das Netzwerk?](ClientCommunication)
- [Wo finde ich Beispiele für Plugins, TCP und Skripte?](examples)

# Nomenklatur

- Plugin: Ein Plugin, das Daten eines Messgeräts erfasst und an den Logger weiterleitet
- Signale: Ein Messdaten-Stream eines Plugins
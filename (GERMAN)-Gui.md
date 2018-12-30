![overview2](https://github.com/Haschtl/RealTimeOpenControl/blob/master/screenshots/overview2.png)
**TITLEBAR**

- **Aufzeichnungsdauer ändern*: Passe die Aufzeichnungsdauer an
- Daten löschen*: Löscht alle vorhandenen Daten
- Neues Plot-Fenster öffnen
- Systembar:
  - Datei:
    - Session laden, speichern
    - Daten importieren, exportieren
  - Geräte:
    - Geräte hinzufügen/entfernen : Lade Geräte-plugins aus der RTOC-Repository herunter
  - Netzwerk:
    - TCP-Server : TCP-Server starten, beenden und Passwort festlegen
    - HTML-Server : HTML-Server starten und beenden (läuft an Port 5006)
    - Telegram-Bot : Telegram-Bot aktivieren und Token eintragen
    - Minimize to SystemTray aktivieren/deaktivieren
    - Beenden
  - Fenster: Dockfenster ein/ausblenden
  - Sprache: Sprachauswahl
  - Hilfe: Info und Hilfe

**ROT**: Geräteübersicht (Liste aller PlugIns).

- Jedes Plugin ist per Klick startbar und stoppbar. 
- Falls das Gerät über eine GUI verfügt, findet sich dies entweder im Plugin-Dockfenster, am Pfeil des Plugin-Buttons oder in einem eigenen Fenster

**Dunkel BLAU**: Plugin-Dockfenster

**GRÜN**: Übersicht über empfangene Signale

- Klicken stellt ein ob Signal geplottet wird (Grün) oder ausgeblendet (Rot) ist.
- Rechts neben dem Signalbutton ist der aktuellste Wert. Wird orange, wenn seit 2 Sekunden (config.json) kein Wert kam
- Über das DropDownMenü kann der Plot verschoben, skaliert, gelöscht, umbenannt, angehalten und Stile angewandt werden
- Das ToolTip bei MouseOver zeigt Aufzeichnungsdauer, die geschätzte Gesamtdauer sowie die Anzahl der Messwerte an

**LILA**: Plotansicht (Plot ist zoombar und skalierbar)

- Mausklick auf Plotlinien zeigt Signalname an
- Tool-Button:
  - Rechteck: Erzeugt ein interaktives Rechteck-Messwerkzeug im Plot
  - *Crosshair*: Zeigt Werte an Mausposition an
  - Cut-Tool: Zwei verschiebbare vertikale Linien, um einen Bereich festzulegen, der dann als Schnittbereich für Signale dient
- Ansicht-Button
  - 
- *Plot pausieren*: Pausiert den Plot

**GELB**: Skriptbereich zum Bearbeiten und Ausführen von Skripten

- Skript-Laden Button zum Öffnen einer Skript-Datei
- Skript-Speichern (Strg+S) zum Speichern eines Skriptes
- Hilfe Button mit Übersicht über verfügbare Funktionen, Signale, Plugins (Klick auf Elemente fügt diese im Skripteingabebereich ein)
- Einmal-Start Button zum einmaligen ausführen des Skriptes
- Start/Stop Button zum Starten und Stoppen von Skripten
  - Im DropDown-Menü kann der Triggermodus geändert werden (siehe Unten)
- Darunter der Skripteingabebereich
- In der unteren Leiste kann mit "+" ein neues Dokument geöffnet werden (Rechtsklick: Schließen)

**HELL BLAU**: Event-Bereich

- Events von allen Signalen werden hier dargestellt
- Filterfunktion, um nach Text zu filtern, oder nach Event-Priorität (Mitteilung, Warnung, Fehler)

### Trigger Menü

![scriptWidget](https://github.com/Haschtl/RealTimeOpenControl/blob/master/screenshots/scriptWidget.png)
**Samplerate-Triggered**: Skript wird in angegebener Frequenz ausgeführt

**Signal-Triggered**: Skript wird ausgeführt, wenn ein neuer Wert in einem Signal, welches in der Liste ausgewählt werden kann, hinzugefügt wird (von PlugIns/Geräten).



### Signal Menü
![signalWidget](https://github.com/Haschtl/RealTimeOpenControl/blob/master/screenshots/signalWidget.png)
- Signal löschen
- Plot pausieren: Pausiert nur dieses Signal, es werden keine neuen Werte des Signals angezeigt
- als CSV exportieren: Exportiere dieses Signal als CSV-Datei
- Signal zuschneiden: Erzeuge eine zugeschnittene Kopie des Signals (funktioniert nur bei Tools->Cut-Tool aktiviert)
- Signal duplizieren
- Signal-Events ein/ausblenden
- Label ein/ausblenden: Label rechts neben der Plotlinie ein/ausblenden
- Zeitsignal: Aktiviert, wird von jedem X-Wert beim Plotten time.time() abgezogen
- Modifikationsbereich:
  - X,Y Offset und Skalierung
  - X-Y Werte vertauschen
  - Signal umbenennen
  - Änderungen werden erst angewendet, wenn auf "Anwenden" gedrückt wird.



### Plot anpassen
![plotView](https://github.com/Haschtl/RealTimeOpenControl/blob/master/screenshots/plotView.png)
- Grid anpassen
- Plotdarstellung invertieren
- Legende einblenden/ausblenden
- Blinkende Indikatoren für neue Signalwerte neben den Signalbuttons ein/ausblenden
- Signal-Labels rechts neben der Plotlinie ein/ausblenden
- Zeitachse: Ändert die Beschriftung der X-Achse von Sekunden, Minuten zu dezimal.
- Zeitsignal: Aktiviert, wird von jedem X-Wert beim Plotten time.time() abgezogen (kann auch individuell für Signale verändert werden)
- Global X-Offset: Globaler X-Versatz (z.B.: für alte Messreihen)
- Plot-Rate: Update-Rate des Plotfensters (maßgeblicher Performance-Faktor)



### Signalstil anpassen 
![plotStyleEdit](https://github.com/Haschtl/RealTimeOpenControl/blob/master/screenshots/plotStyleEdit.png)
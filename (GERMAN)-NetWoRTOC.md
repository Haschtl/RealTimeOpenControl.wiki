# RTOC - Remotesteuerung über TCP

RTOC eignet sich für embedded Systeme, da man remote auf eine RTOC-Instanz zugreifen kann.

## Servereinrichtung
Es ist möglich, RTOC ohne GUI (also nur TCP-Server) zu starten. Führe dazu `python3 RTOC.py -s` aus.

Dadurch benötigt RTOC wenig Systemressourcen und ist z.B. ohne Probleme auf einem RaspberryPi lauffähig.

## Clienteinrichtung
Die Verbindung eines Clients zum RTOC-Server geschieht mit dem Plugin 'NetWoRTOC'. 

Es wird empfohlen den Remote-Client direkt aus der Konsole zu starten. Dabei muss die IP/ der Hostname des RTOC-Servers bekannt sein: `python3 RTOC.py -r IP-ADRESSE`

NetWoRTOC kann aber auch ganz normal über die Geräteliste in RTOC gestartet werden.

NetWoRTOC umfasst vier Bereiche untereinander:
1. Verbindungseinstellungen
   - RTOC-Server Adresse und port einstellen
   - RTOC-Server im Netzwerk suchen (sehr langsam, GUI hängt währenddessen)
   - Verbinden: Falls der RTOC-Server passwort-geschützt ist, muss ein Passwort eingegeben werden und der Vorgang wiederholt werden
2. Signalübersicht mit Streaming-Optionen
   - Auswahl der Signale, die angezeigt werden sollen
   - Einstellen der Aktualisierungsrate
   - RTOC-Server Aufzeichnungsdauer ändern
   - Stream oder Einmal-Sende Button
   - Rechtsklick auf Signal, um Signal zu löschen
3. Geräteübersicht
   - Start/Stop der Geräte durch Klicken der Buttons
4. Geräteparameter und Gerätefunktionen
   - Mit Klick auf Parameter/Funktion können diese geändert/ausgeführt werden

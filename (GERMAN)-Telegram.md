## 1. Telegram-Bot erstellen
- Telegram muss am Smartphone/PC,... installiert sein
- Gehe mit dem Endgerät auf folgende Seite: [https://telegram.me/BotFather](https://telegram.me/BotFather)
- Klicke auf 'SEND MESSAGE' (Telegram sollte sich öffnen und einen neuen Kontakt 'BotFather' erzeugen)
- Erzeuge mit dem Kommando '/newbot' einen neuen Bot
- Gib einen Namen für den Bot ein
- Gib einen Nutzernamen für den Bot ein
- Du erhältst einen Token, der dann in RTOC eingegeben werden muss (sieht inetwa so aus: 123456789:AABBAABB66AA11_uGG22GH44AA55_3)

## 2. Bot mit RTOC verbinden
### Mithilfe der GUI
- Öffne RTOC
- Öffne das Menü 'Datei' in der Menüleiste
- Klicke unter 'Telegram-Bot' auf 'Telegram-Token'
- Gib den Token ein
- Klicke im selben Menü auf 'Aktivieren'
- Sende dem Bot eine Nachricht, um die Verbindung zu testen. (Buttons müssten erscheinen)
### Direkte Anpassung in config.json:
- Trage den Token beim Key 'telegram_token' ein
- Setze 'telegram_bot' auf `true`

Fertig! Der Telegram-Bot ist eingerichtet. 

## Telegram-GUIDE
Der Telegram-Bot ist sehr einfach gehalten. Die Bedienung findet über Menüs statt:

## Hauptmenü
- Event-Benachrichtigung festlegen
- Signale
- Geräte 
- Letzte Messwerte

### Event-Benachrichtigung festlegen
Es können Benachrichtungen vom RTOC-Server bei Events in Telegram empfangen werden.
Das Benachrichtigungslevel kann hier festgelegt werden. (Mittelungen, Warnungen, Fehler)

### Signale
Enthält Liste aller Signale. Durck Klicken auf ein Signal sendet der Bot einen Plot als Bild, sowie die aktuelle Anzahl an Messwerten, die Dauer und Samplerate.

- Signale löschen: Löscht alle Signal
- Aufzeichnungsdauer ändern: Ändere die Aufzeichnungsdauer des Servers

### Geräte 
Enthält Liste aller Geräte/Plugins, die am RTOc-Server gefunden wurden. (Siehe Untermenü: Gerät)

#### Gerät
- Gerät starten/stoppen
- Funktionen: Liste aller Gerätefunktionen. Ausführen durch Klick
- Parameter: Liste aller Geräteparameter: Bearbeiten durch Klick

### Letzte Messwerte
Zeigt von jedem Signal den aktuellsten Messwert an.
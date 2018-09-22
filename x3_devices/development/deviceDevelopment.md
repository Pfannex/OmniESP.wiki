

# **Entwicklung von eigenen Devices**

1. [Bestandteile der Software][1]  
2. [Zusätzlich benötigte Tools][2]
3. [Entwicklung eines Devices][3]
4. [Erstinstallation, Release und Update][4]
5. [Ein neues Device zu OmniESP beitragen][5]

***

# 1. Bestandteile der Software
[1]: #1-bestandteile-der-software

Wer die Firmware für ein Gerät entwickeln will, ist ein Device-Entwickler. Devices bedienen sich einzelner Module, welche vordefinierte wiederverwendbare Klassen für immer wieder anzutreffende Hardwarekomponenten sind. Modul-Entwickler entwickeln solche Module. Die einzelnen Bausteine sind in das OmniESP-Framework integriert. Entwickler, die am Framework selbst entwickeln, heißen Core-Entwickler.

Der OmniESP-Projektordner hat folgendes Layout, das danach strukturiert ist, ob ein Device, ein Modul oder der Core von OmniESP weiterentwickelt werden soll. Device-Entwickler brauchen lediglich eine Geräteklasse im Ordner `src/customDevice` zu entwickeln.

Ordner/Dateien | Inhalt | Entwickler-Level
-- | -- | --
`data/` | Finale Ordnerstruktur im SPIFFS, wird automatisch erzeugt. | nicht verändern
`data/customDevice/config.json`, `data/customDevice/dashboard.json`  | Gerätespezifische Dateien für das Webinterface | Device-Entwickler
`data/version.json` | OmniESPßVersionsinformation (Framework), wird durch `guip builfs` erzeugt | nicht verändern
`data/OmniESP.json` | OmniESP-Konfigurationsdatei (Framework), nicht im Repository | kann für die lokale Verwendung mit Konfigurationsparametern vorbelegt werden
`doc/` | Dokumentation zu OmniESP | Core-Entwickler
`html/` | Die Dateien des Webinterface. Aus diesen Dateien werden beim Bau des SPIFFS die Dateien in `data` erzeugt. Es werden die Javascript-Dateien zu einer einzigen Datei `omniesp.js` zusammengefasst und die HTML-Dateien werden komprimiert.  | Core-Entwickler (Web)
`lib/` | OmniESP-Libraries | Modul-Entwickler
`node_modules/` | Hier landen die Pakete aus dem node.js-Framework, die für die Benutzung von gulp beim Bau des SPIFFS benötigt werden. Die Dateien hierin sind nicht im Repository, da sie immer lokal vom Entwickler installiert werden. |
`src/customDevice/` | Gerätespezifischer Quellkode | Device-Entwickler
`src/framework/` | Quellkode des OmniESP-Framework | Core-Entwickler
`src/modules/` | Quellkode der Module, die für Geräte benutzt werden | Modul-Entwickler
`src/main.cpp` `src/Setup.h` | Quellkode des OmniESP-Hauptprogramms | Core-Entwickler
`tools/` | Tools für das Debugging, siehe README.txt dort | alle Entwickler
`update/` | Hier liegt die fertige Firmware. | alle Entwickler
`gulpfile.js` | Skript zum Bau des SPIFFS | Core-Entwickler
`pio_hooks.py` | Enthält den Befehl, `gulp buildfs` aufzurufen, bevor das SPIFFS gebaut und hochgeladen wird. | Core-Entwickler
`platformio.ini` | Im letzten gut dokumentierten Abschnitt werden die gerätespezifischen Einstellungen vorgenommen. | Device-Entwickler

[TOP](devicedevelopment#device-dokumentation)

***

# 2. Zusätzlich benötigte Tools
[2]: #2-zusätzlich-benötigte-tools

## gulp

Um die Dateien im SPIFFS und den Tarball zu erzeugen, wird das auf dem Framework node.js basierende Programm `gulp` verwendet sowie eine Reihe von Node-Paketen.

### Installation

#### Installation unter Windows

1. Von https://nodejs.org die aktuelle Version von NodeJS herunterladen (10.2.1) und mit Vorgabewerten installieren.
2. Kontrolle der Einträge in der Systemvariable PATH.  
Die Einstellungen sind unter: `Systemsteuerung/System und Sicherheit/System/Erweiterte Systemeinstellungen/Erweitert/Umgebungsvariablen/Systemvariablen/Path` zu finden.  
Folgende Pfade sind zu kontrollieren bzw. zu ergänzen:   
`C:\Program Files\nodejs\`  
`C:\Users\yourUsername\AppData\Roaming\npm`
3. Powershell oder CMD-Fenster im Wurzelverzeichnis von OmniESP öffnen.
4. Ausführen von `npm install -g gulp-cli`.
5. Ausführen von `npm install del gulp@4 gulp-clean-css gulp-gzip gulp-htmlmin gulp-if gulp-inline gulp-plumber gulp-uglify gulp-useref gulp-util yargs git-tools gulp-tar-path gulp-rename` zum Installieren aller erforderlichen Module in den Ordner `node_modules`. Das Verzeichnis `node_modules` wird von git ignoriert.
6. `gulp -v` sollte eine CLI-Version >= 2.0.1 und eine lokale Version >= 4.0.0 ausgeben.
7. Ausführen von `gulp versioninfo` zum Testen der Funktion.

#### Installation unter Linux

1. NodeJS mit dem Paketmanager der Linux-Distribution installieren. Da viele Distributionen zu alte Versionen der Node-Pakete mitliefern, sollten keine Node-Pakete mit dem Paketmanager der Linux-Distribution installiert werden. Stattdessen wird der der Node-Paketmanager `npm` verwendet.
2. Terminal öffnen und ins Wurzelverzeichnis von OmniESP gehen. Alternativ das Terminalfenster in PlatformIO öffnen.
3. Ausführen von `sudo npm install -g gulp-cli`, damit `gulp` global im Pfad installiert wird.
4. Ausführen von `npm install del gulp@4 gulp-clean-css gulp-gzip gulp-htmlmin gulp-if gulp-inline gulp-plumber gulp-uglify gulp-useref gulp-util yargs git-tools gulp-tar-path gulp-rename` zum Installieren aller erforderlichen Module in den Ordner `node_modules`. Das Verzeichnis `node_modules` wird von git ignoriert.
5. `gulp -v` sollte eine CLI-Version >= 2.0.1 und eine lokale Version >= 4.0.0 ausgeben.
6. Ausführen von `gulp versioninfo` zum Testen der Funktion.

### Verwendung von gulp auf der Kommandozeile.

gulp dient dazu, Schritte in der Entwicklung zu automatisieren. Ähnlich einem Makefile wird gulp mit `gulpfile.js` verwendet. Darin definiert sind u.a. die folgenden Targets, die mit `gulp <target>` aufgerufen werden:

Target | Erläuterung
-- | --
`cleanfs` | Löscht den Inhalt des Ordners `data/web`.
`buildfs` | Führt erst Target `cleanfs` aus, führt dann Target `versioninfo` aus, und erzeugt dann aus den Dateien im Ordner `html` die komprimierten und zusammengefassten Dateien im Ordner `data/web`.
`default` | Ohne Angabe eines Targets wird `buildfs` ausgeführt.
`tarball` | Erzeugt aus `DEVICETYPE` in `src/customDevice/customDevice.h` und der OmniESP-Versionformation einen Dateinamen für den Tarball, kopiert Firmware und SPIFFS in den Ordner `update`, kopiert die Firmware nach `data/firmware/firmware.bin`, erzeugt den Tarball im Ordner `update` und löscht danach `data/firmware/firmware.bin` wieder. So hat man im Ordner `update` die Firmware, das SPIFFS sowie einen Tarball für das OTA-Update. Die Firmware `data/firmware/firmware.bin` im Tarball wird beim OTA-Update nicht wie alle anderen Dateien ins Flash-Filesystem geschrieben sondern für das Firmware-Update in den Programmspeicher (siehe [4]).
`versioninfo` | Baut die Datei `data/version.json` mit der Versionsinformation für `data\web`.

Bevor das SPIFFS erzeugt wird, muss `gulp buildfs` gelaufen sein. Dies geschieht automatisch, wenn in PlatformIO das Build-Target `buildfs` aufgerufen wird (entweder mit `pio run -t buildfs` auf der Kommandozeile oder durch Aufruf aus der Benutzeroberfläche heraus mit `PIO Upload SPIFFS Image`). Hierzu enthält `pio_hooks.py` einen speziellen Aufruf.

Die Versionsinformation für das OmniESP-Framework wird aus dem Branch, dem zuletzt gesetzten Tag in diesem Branch, der Anzahl Commits seit diesem Tag, und dem Digest des aktuellen Commits erstellt.  Beispiel: `{"version":"master-alpha_V2-86-g06e6bd4","date":"2018-08-26T19:29:20.797Z","branch":"master","description":"alpha_V2-86-g06e6bd4"}`.

**Hinweis**: die Versionsnummer entsteht aus dem letzten Commit, das Flash-Filesystem ist aber auf dem Stand, der sich aus den lokalen Änderungen seit dem letzten Commit ergibt. Um eine Firmware für einen Release zu erzeugen, sind daher die Schritte unter [4] zu beachten.

[TOP](devicedevelopment#device-dokumentation)

***

# 3. Entwicklung eines Devices
[3]: #3-entwicklung-eines-devices

## Geräte-Klasse

In `src/customDevice/` wird in den Dateien `customDevice.h` und `customDevice.cpp` eine Klasse `customDevice` von der Klasse `Device` abgeleitet, welche die gerätespezifische Logik enthält.

Die folgenden Methoden müssen ausprogrammiert werden:

Methode | Beschreibung
-- | --
`customDevice(LOGGING &logging, TopicQueue &topicQueue, FFS &ffs);`| Konstruktor, dem die globalen Objekte zum Logging, zum Einstellen von Topics und für den Zugriff auf das Flash-Filesystem übergeben werden.
`void start();`| Diese Methode wird beim Start des Geräts aufgerufen. Gerätespezifische Initialisierungen können hier vorgenommen werden.
`void handle();`| Diese Methode wird zyklisch im Wechsel mit anderen Routinen im Framework so häufig wie irgendmöglich aufgerufen. In dieser Methode können Module gepollt und periodisch anfallende Arbeiten ausgeführt werden.
`String set(Topic &topic);`|In dieser Methode landen alle Topics der Form `<device_name>/set/device/...`. Rückgabewert ist ein String oder TOPIC_NO.
`String get(Topic &topic);`|In dieser Methode landen alle Topics der Form `<device_name>/get/device/...`. Rückgabewert ist ein String oder TOPIC_NO.
`void on_events(Topic &topic);`|In dieser Methode landen alle Topics der Form `<device_name>/events/...`. In dieser Methode kann auf irgendwelche Events aus dem Framework reagiert werden.

Ein Beispiel ist in `_customDevices/SWA1/src/customDevice/`.

## Gerätekonfiguration

Die Gerätekonfiguration kann in dieser Datei vorbelegt werden:
`data/customDevice/config.json`. Man kann über `ffs.deviceCFG` auf die Inhalte zugreifen.

Doxygen:
https://omniesp.4nv.eu/classFFS.html


## Dashboard

Das Dashboard im Webinterface wird über diese JSON-Datei konfiguriert:
`data/customDevice/dashboard.json`. Diese enthält ein Array von Widget-Objekten.

Näheres unter [Dashboard-Entwicklung](dashboardDevelopment).


## Einstellungen in platformio.ini

Am Ende von platformio.ini müssen gerätespezifische build_flags definiert
werden.

Als Minimum werden das Flash-Layout und die maximale MQTT-Paketgröße angegeben:

`build_flags = -Wl,-Teagle.flash.1m256.ld -O2 -DMQTT_MAX_PACKET_SIZE=2048 -DNO_OTA`

Folgende Flags werden häufig verwendet:

Flag | Bedeutung
-- | --
`-DNO_OTA` | definiert das Makro `NO_OTA`, das OTA-Updates verbietet (für Geräte mit zu wenig Flash-Speicher)
`-DDEBUG` | definiert das Makro `DEBUG`, das den Debug-Log-Kanal freischaltet
`-O2` | optimiert den Code auf Geschwindigkeit
`-Os` | minimiert die Codegröße
`-DNO_AUTH` | definiert das Makro `NO_AUTH`, welches die Authentifizierung des Anwenders in der Weboberfläche abschaltet


[TOP](devicedevelopment#device-dokumentation)

***

# 4. Erstinstallation, Release und Update
[4]: #4-erstinstallation-und-update

## Firmware erzeugen

Um die Firmware in Binärform zu erhalten, müssen zunächst die Firmware und das SPIFFS erzeugt werden. Dazu wird das PlatformIO-Terminal geöffnet, um die folgenden Befehle darin einzugeben.

Um einen sauberen Build zu erhalten, kann ein

`pio run -t clean`

vorausgeschickt werden. Dann werden die Firmware und das SPIFFS gebaut:

`pio run`

`pio run -t buildfs`

Im Ergebnis haben wir in `.pioenvs/d1_mini/` die Firmware und das SPIFFs liegen.

Anschließend wird aus dem Wurzelverzeichnis des Projekts heraus der Befehl `gulp tarball` aufgerufen. Dies erzeugt im Ordner `update` drei Dateien:

Datei | Beschreibung
-- | --
`<devicename>-<branchname>-<tag>-<commits>-<gist>.tar` | tarball für das OTA-Update
`firmware.bin` | Firmware (Programm)
`spiffs.bin` | Flash-Filesystem

## Release

Nachdem eine Firmware erfolgreich getestet wurde, wird sie ins Repository committet und getaggt. 
Danach wird mit `gulp buildfs` nochmal ein SPIFFS erzeugt, welches die Versionsnummer des aktuellen OmniESP beinhaltet, und mit `gulp tarball` daraus der Tarball.  Dadurch ist sicher gestellt, dass die Version in den erzeugten Dateien mit der Version im
Repository übereinstimmt. Die fertigen Dateien liegen im Ordner `update`.

## OmniESP auf das Gerät bringen

Man kann die Bordmittel von PlatformIO benutzen, um eine Firmware erstmalig auf ein Gerät zu bringen, oder die Dateien `firmware.bin` und `spiffs.bin` aus dem Ordner `update` mit einem Programmiertool der eigenen Wahl schreiben.

Wenn eine OmniESP-Firmware erst einmal auf einem Gerät läuft, geht das Update über das Webinterface (OTA-Update). In der Lasche _Configuration_ wird bei _OTA Update_ der Tarball im Ordner `update` ausgewählt und durch Klick auf den Knopf _Update_ hochgeladen.

<img src="3_devices/development/pics/OTA-update.png" width="60%" align="right"/>  

Beim OTA-Update wird der Tarball im SPIFFS des Geräts abgelegt. Dann werden die Dateien im SPIFFS ausgepackt und überschreiben oder ergänzen die dort bestehenden Dateien bis auf die Firmware, die nicht ausgepackt sondern in den Programmspeicher geschrieben wird. Damit dies funktioniert, müssen folgende Bedingungen erfüllt sein:
1. Das SPIFFS hat noch ausreichend Platz für den Tarball.
2. Die alte und die neue Firmware passen beide zusammen in den Programmspeicher (die neue Firmware wird ans obere Ende des Programmspeichers geschrieben und vom Bootloader beim nächsten Start des Geräts an Stelle der alten Firmware geschrieben, bevor die Firmware gestartet wird).

Bei Geräten mit nur 1 MB Speicherplatz sind diese Bedingungen i.d.R. nicht erfüllt. Entsprechende Firmware sollte daher mit dem Define `NO_OTA` kompiliert werden, um ein OTA-Update zu verhindern.

GGf. kommt es beim OTA-Update zu einem Fehler. Im Webinterface kann dann in der Lasche Log im Abschnitt Device Log nachgelesen werden, was los war. Ein häufiger Fehler ist eine falsche
Flash-Größe, also wenn das Flash-Layout in der platformio.ini nicht mit der tatsächlichen Größe im Gerät übereinstimmt.



[TOP](devicedevelopment#device-dokumentation)

***

# 5. Ein neues Device zu OmniESP beitragen
[5]: #5-ein-neues-device-zu-omniesp-beitragen

Am besten arbeitet man in einem eigenen Fork von OmniESP auf github.

Die fertigen Dateien werden in die Ordner unterhalb von `_customDevices` eingefügt. Für eine Geräteklasse Foobar sind die Ordner dann entsprechend `_customDevices/Foobar/data/customDevice`, `_customDevices/Foobar/doc` und `_customDevices/Foobar/src/customDevice` analog zu ihrer Lage im Layout des Projektverzeichnisses. Die entsprechenden Ordner `data/customDevice` und `src/customDevice` werden dank `.gitignore` nicht übertragen, damit sich verschiedene Device-Entwickler nicht in die Quere kommen.

Der Device-Entwickler startet dann einen Pull-Request zum Original-Repository von OmniESP: https://github.com/Pfannex/OmniESP/pulls

[TOP](devicedevelopment#entwicklung-von-eigenen-devices)

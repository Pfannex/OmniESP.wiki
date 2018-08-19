<img src="./././_pics/OmniESP.png" width="60%" align="right"/>  
<br />
<br />
<br />
<br />
<br />
<br />
<br />

# **Entwicklung von eigenen Devices**

1. [Bestandteile der Software][1]  
2. [Zusätzlich benötigte Tools][2]
3. [Entwicklung eines Devices][3]
4. [Update][4]
5. [Ein neues Device zu OmniESP beitragen][5]

***

# 1. Bestandteile der Software
[1]: #1-bestandteile-der-software

Firmware: Core, Modules, Devices, FFS; Layout des Projekts (src, html, data, platform.io, gulpfile)

[TOP](devicedevelopment#device-dokumentation)

***

# 2. Zusätzlich benötigte Tools
[2]: #2-zusätzlich-benötigte-tools

node.js

[TOP](devicedevelopment#device-dokumentation)

***

# 3. Entwicklung eines Devices
[3]: #3-entwicklung-eines-devices

Template, welche Klassen wie zu füllen sind, Programmlogik, Dashboard, device.json

## Einstellungen in platformio.ini

Am Ende von platformio.ini müssen gerätespezifische build_flags definiert
werden.

Als Minimum werden das Flash-Layout und die maximale MQTT-Paketgröße angegeben:

```build_flags = -Wl,-Teagle.flash.1m256.ld -O2 -DMQTT_MAX_PACKET_SIZE=2048 -DNO_OTA```

Folgende Flags werden häufig verwendet:

Flag | Bedeutung
-- | --
```-DNO_OTA``` | definiert das Makro ```NO_OTA```, das OTA-Updates verbietet (für Geräte mit zu wenig Flash-Speicher)
```-DDEBUG``` | definiert das Makro ```DEBUG```, das den Debug-Log-Kanal freischaltet
```-O2``` | optimiert den Code auf Geschwindigkeit
```-Os``` | minimiert die Codegröße
```-DNO_AUTH``` | definiert das Makro ```NO_AUTH```, welches die Authentifizierung des Anwenders in der Weboberfläche abschaltet


[TOP](devicedevelopment#device-dokumentation)

***

# 4. Update
[4]: #4-update

Um die Firmware in Binärform zu erhalten, müssen zunächst die Firmware und das SPIFFS erzeugt werden. Dazu wird das PlatformIO-Terminal geöffnet, um die folgenden Befehle darin einzugeben.

Um einen sauberen Build zu erhalten, kann ein

`pio run -t clean`

vorausgeschickt werden. Dann werden die Firmware und das SPIFFS gebaut:

`pio run`

`pio run -t buildfs`

Im Ergebnis haben wir in `.pioenvs/d1_mini/` die Firmware und das SPIFFs liegen.

Anschließend wird aus dem Wurzelverzeichnis des Projekts heraus der Befehl ```gulp tarball``` aufgerufen. Dies erzeugt im Ordner `update` drei Dateien:

Datei | Beschreibung
-- | --
```<devicename>-<branchname>-<tag>-<commits>-<gist>.tar``` | tarball für das OTA-Update
```firmware.bin``` | Firmware (Programm)
```spiffs.bin``` | Flash-Filesystem


Benutzung

Wann geht OTA nicht (Speicherbedingungen erläutern)

[TOP](devicedevelopment#device-dokumentation)

***

# 5. Ein neues Device zu OmniESP beitragen
[5]: #5-ein-neues-device-zu-omniesp-beitragen

bei _customDevices einfügen und pull request starten

[TOP](devicedevelopment#entwicklung-von-eigenen-devices)

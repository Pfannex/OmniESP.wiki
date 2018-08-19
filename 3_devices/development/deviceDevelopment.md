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

# 4. Erstinstallation und Update
[4]: #4-update

## Firmware erzeugen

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

## OmniESP auf das Gerät bringen

Man kann die Bordmittel von PlatformIO benutzen, um eine Firmware erstmalig auf ein Gerät zu bringen, oder die Dateien `firmware.bin` und `spiffs.bin` aus dem Ordner `update` mit einem Programmiertool der eigenen Wahl schreiben.

Wenn eine OmniESP-Firmware erst einmal auf einem Gerät läuft, geht das Update über das Webinterface (OTA-Update). In der Lasche _Configuration_ wird bei _OTA Update_ der Tarball im Ordner `update` ausgewählt und durch Klick auf den Knopf _Update_ hochgeladen.

Beim OTA-Update wird der Tarball im SPIFFS des Geräts abgelegt. Dann werden die Dateien im SPIFFS ausgepackt und überschreiben oder ergänzen die dort bestehenden Dateien bis auf die Firmware, die nicht ausgepackt sondern in den Programmspeicher geschrieben wird. Damit dies funktioniert, müssen folgende Bedingungen erfüllt sein:
1. Das SPIFFS hat noch ausreichend Platz für den Tarball.
2. Die alte und die neue Firmware passen beide zusammen in den Programmspeicher (die neue Firmware wird ans obere Ende des Programmspeichers geschrieben und vom Bootloader beim nächsten Start des Geräts an Stelle der alten Firmware geschrieben, bevor die Firmware gestartet wird).

Bei Geräten mit nur 1 MB Speicherplatz sind diese Bedingungen i.d.R. nicht erfüllt. Entsprechende Firmware sollte daher mit dem Define `NO_OTA` kompiliert werden, um ein OTA-Update zu verhindern.




[TOP](devicedevelopment#device-dokumentation)

***

# 5. Ein neues Device zu OmniESP beitragen
[5]: #5-ein-neues-device-zu-omniesp-beitragen

bei _customDevices einfügen und pull request starten

[TOP](devicedevelopment#entwicklung-von-eigenen-devices)

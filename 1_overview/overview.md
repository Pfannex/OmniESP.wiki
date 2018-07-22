<img src="././_pics/OmniESP.png" width="60%" align="right"/>  
<br />
<br />
<br />
<br />
<br />
<br />
<br />

# **Übersicht**
Was ist OmniESP und was macht es.....
***

## **Motivation**
Hausautomatisierung ist kein fester Zustand sondern eher eine Lebenseinstellung. Der Gedanke an eine vollständig fertige Hausautomatisierung dürfte wohl jedem ehrenhaften Bastler angst machen. Daher ist wie so oft der Weg das Ziel.  

In den letzten Jahren hat der ESP8266 sich als bewährt und ist bei der Entwicklung eigener kleiner Geräte zur Hausautomatisierung nicht mehr wegzudenken. Auch wenn der Stromverbrauch (noch) keine effizienten Akku betriebenen zu lässt ist der ESP8266 oft das Mittel zum Zweck. Um jetzt nicht bei jedem neuen Gerät mit neuen Anforderungen von vorne zu beginnen ist ein universelles Framework als Basis sehr hilfreich.  
Mit diesem Anspruch ist OmniESP entstanden und soll mit konsequenter Modularisierung die Basis für die Entwicklung und den Betrieb eigener Geräte sein.

[TOP](overview#Übersicht)

***

## **Features**  

- ESP8266 WiFi-Funktionalitäten
  - Event getriggerte StateMachine zum Handling von STATION- und ACCESS-POINT-Mode
  - WiFi-Network-Scan
  - MQTT-Unterstützung
  - FTP-Server für SPIFFS Zugriff
- Webinterface (UI)
  - Konfiguration
  - Authentifizierung
  - readings
  - logs
  - frei konfigurierbares Dashboard (auch zur Laufzeit!)
    - Button, Textbox, Checkbox, Radiobutton, Grid, ...
  - OTA Fileupload mit versioniertem Tarball
    - .bin kompilierte Firmware
    - Webinterface
    - Konfigurationsfiles
  - ~OTA AUTO-Update über Web-Space~
- ApplicationInterface (API)
  - Topic gestützte set/get/event-Struktur
  - Voller zugriff auf alle internen Funktionen über:
    - MQTT-Topics
    - HTML-Set/Get
- ~~_LAN-Anbindung über WizNet W5x00_~~
- SPIFFS Unterstüzung
  - vollständiges Handling der Configurations-Files
  - Unterstützung des JSON-File-Formates
- ESP-Tools für Logging-/ Debugging-Funktionalitäten
- Clocksystem mit NTP-Synchronisierung
- vollständig Modularer Aufbau des Core
  - Model
    - GPIO
    - oneWire
    - etc.
  - View
    - MQTT
    - WebServer
  - Controller
    - API-handler
    - Topic-Handler
- Device-Plug-In-System zum einfachen handling unterschiedlicher Devices  

[TOP](overview#Übersicht)

***

## **Handling**

Wer keine Programmiererfahrung hat kann die fertigen Devices als **fertig kompilierte** *.bin-Files auch per Flashtool "**[out of the Box](outOfTheBox)**" in den ESP8266 laden.

Wer die **fertigen Devices** für seine eigenen Zwecke **modifizieren** möchte kann die Programmierung mit der Kombination aus der ATOM IDE und PlatformIO nutzen.  
Auch das **Erstellen von eigenen Devices** für dieses Framework ist vorgesehen und ausdrücklich erwünscht.  

Die Schnittstelle zur Hardware stellen die Module dar. Ein Modul übernimmt die Kommunikation zur Außenwelt und wir in das Device "eingehängt". So übernehmen die Module beispielsweise die Kontrolle über die GPIOs des ESP8266 oder liefern Messdaten diversester I²C-Sensoren.  

Auch hier können entweder die bereits fertiggestellten Module genutzt werden oder eigene Module entwickelt und in das OmniESP-Framework eingebunden werden.  

Neu erstellte Devices oder Module können dann per Pull-Request Bestandteil des ständig wachsenden OmniESP-Frameworks werden.

[TOP](overview#Übersicht)

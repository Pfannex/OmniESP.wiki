<img src="./././pics/OmniESP.png" width="60%" align="right"/>  
<br />
<br />
<br />
<br />
<br />
<br />
<br />

# **QuickStart**
Der schnelle Weg zum Erfolg....
***

1. [Installation von ATOM und PlatformIO][1]  
2. [Clonen des OmniESP GitHub Repositories][2]    
3. [Vorbereitung des Devices][3]  
4. [OmniESP Setup (omniESP.json)][4]  
5. [Device Setup (config.json / customDeviceSetup.h)][5]  
6. [Projekt kompilieren][6]
7. [Flashen des ESP8266 (.bin & SPIFFS)][7]   
8. [Serial-Debug][8]
9. [Web-Interface][9]
10. [MQTT][10]
11. [Einrichten des FHEM-Devices][11]
12. [Update der Firmware über das Web-Interface][12]
13. [geschafft....][13]  

***

## **1. Installation von ATOM, PlatformIO und GitKraken**
[1]: #1-installation-von-atom-platformio_und_gitkraken

Das OmniESP-Framework wurde in der ATOM/PlatformIO-IDE entwickelt.  
Prinzipiell könnte man das OmniESP-Framework auch in der Arduino-IDE bearbeiten und kompilieren. Komfortabler übersichtlicher und bunter geht es aber in der ATOM/PlatformIO-IDE. Zum besseren Handling der GitHub-Funktionalitäten hat sich der GitKraken bewährt. Mit ihm wird das Handling der Branches und Repositories deutlich übersichtlicher.

<img src="./1_overview/QuickStart/pics/Atom.JPG" width="10%"/> &nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO.JPG" width="10%"/> &nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/GitKraken.JPG" width="11%"/>  

Download und Installation der notwendigen Softwarepakete.

  - [Install ATOM / PlatformIO](http://docs.platformio.org/en/latest/ide/atom.html#installation)
  - [Download GitKraken](https://www.gitkraken.com/download)

Hinweis: PlatformIO lässt sich unter Windows nicht installieren mit build 0.70.0 - die Installation hängt beim Holen der Atom-Dependencies. Daher bitte erst Atom installieren, dann von der Kommandozeile aus mit `apm install build@0.69.0` eine ältere Version von build installieren, dann platformio-ide installieren, dann build auf Version 0.70.0 aktualisieren.

Zusätzliche Informationen und Hinweise:
  - [PlatformIO Home](http://docs.platformio.org/en/latest/home/index.html)
  - [PlatformIO IDE](http://docs.platformio.org/en/latest/ide/pioide.html#pioide)
  - [Installationshinweise](http://www.s6z.de/cms/index.php/homeautomation-homecontrol/hardwareplattformen/esp8266/140-platformio-installation)  

[TOP](quickStart#quickstart)

***

## **2. Clonen des OmniESP GitHub Repositories**
[2]: #2-clonen-des-omniesp-github-repositories

Im GitKraken kann jetzt unter `File/Clone Repo` das OmniESP-Repositorie auf einen lokalen Speicherplatz geklont werden.

URL: https://github.com/Pfannex/OmniESP

<a href="./1_overview/QuickStart/pics/GitKraken_Clone.PNG">
<img src="./1_overview/QuickStart/pics/GitKraken_Clone.PNG" width="80%"/></a>

Im GitKraken ist jetzt der gesamte Verlauf des OmniESP-Projektes zu sehen.

<a href="./1_overview/QuickStart/pics/GitKraken_Uebersicht.PNG">
<img src="./1_overview/QuickStart/pics/GitKraken_Uebersicht.PNG" width="80%"/></a>

Im GitKraken kann jetzt der entsprechende tag oder der aktuelle branch ausgewählt werden. Hier empfiehlt es sich einen versionierten tag zu nutzen.

**Fork**  
cd child  
git remote add parent <parent-url>  
git pull parent  


[TOP](quickStart#quickstart)

***

## **3. Vorbereitung des Devices**
[3]: #3-vorbereitung-des-devices

Nach dem Clonen des OmniESP-Repositories kann das Verzeichnis in ATOM geöffnet werden.  
Mit `File/Open Folder..` kann das geklonte OmniESP-Repositorie geöffnet werden.  

<a href="./1_overview/QuickStart/pics/PlatformIO_repo.PNG">
<img src="./1_overview/QuickStart/pics/PlatformIO_repo.PNG" width="20%"/></a>

OmniESP wurde für die modulare Nutzung von unterschiedlichen Devices konzipiert.
Im Auslieferungszustand befindet sich noch kein Device im Source-Ordner (src)
und muss daher erst einmal "eingesteckt" werden.

Die Dateien des fertigen Devices befinden sich im Ordner `_customDevices` und  
brauchen nur in die entsprechenden Ordner kopiert (Plug-In) werden.

Zum Testen bietet sich das Device SimpleSwitch an, dieses besitzt einen GPIO-Input für einen Button zur Steuerung eines Relaisausganges, einen GPIO-Output für die Ansteuerung eines Relais und einen weiteren GPIO-Output zur Ansteuerung einer Status-LED.

Quelle | Ziel  
-- | --  
OmniESP\\_customDevice\\_DeviceName_\\**src**\customDevice\\\*.* | OmniESP\\**src**\customDevice  
OmniESP\\_customDevice\\_DeviceName_\\**data**\customDevice\\\*.* | OmniESP\\**data**\customDevice
OmniESP\\_customDevice\\_DeviceName_\\**firmware**\version.json | OmniESP\\**data**\version.json
OmniESP\\_customDevice\omniESP.json | OmniESP\\**data**\omniESP.json



<a href="./1_overview/QuickStart/pics/PlatformIO_customDevice.PNG">
<img src="./1_overview/QuickStart/pics/PlatformIO_customDevice.PNG" width="20%"/></a>
<a href="./1_overview/QuickStart/pics/PlatformIO_customDevice1.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_customDevice1.PNG" width="20%"/></a>
<a href="./1_overview/QuickStart/pics/PlatformIO_customDevice2.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_customDevice2.PNG" width="20%"/></a>

Im Ordner `\doc` befindet sich ggf. weiterführende Dokumentation.  

Alle notwenigen Files befinden sich jetzt im Projekt und können genutzt werden.  
**The Device is plugged in!**

Zum schnellen Wechsel (laden/sichern) der Devices kann auch der [Rapidloader](userManual#11-rapidloader) genutzt werden. 

[TOP](quickStart#quickstart)

***

## **4. OmniESP Setup (omniESP.json)**
[4]: #4-omniesp-setup-omniespjson

Die Grundeinstellungen des Devices werden im Konfigurationsfile `omniESP.json` vorgenommen. Vorsicht bei manueller Änderung der Filestruktur, der Inhalt ist im json-File-Format abgelegt und darf nur unter Einhaltung der json-Syntax verändert werden.
Fehlende Anführungszeichen oder Doppelpunkte etc. können dazu führen, dass der Konfigurationsfile nicht mehr gelesen werden kann.  
Das Device würde unter Umständen nicht mehr starten oder sporadisch abstürzen.  

```c++
{
  "device_name":            "",
  "device_username":        "admin",
  "device_password":        "admin",

  "wifi":                   "dhcp",
  "wifi_ssid":              "",
  "wifi_password":          "",
  "wifi_ip":                "",
  "wifi_netmask":           "",
  "wifi_gateway":           "",
  "wifi_dns":               "",

  "ap":                     "off",
  "ap_ssid":                "",
  "ap_password":            "admin",

  "lan":                    "off",
  "lan_ip":                 "",
  "lan_netmask":            "",
  "lan_gateway":            "",
  "lan_dns":                "",

  "ntp":                    "on",
  "ntp_serverip":           "europe.pool.ntp.org",

  "update_localpath":       "",
  "update":                 "manual",
  "update_remoteurl":       "",

  "mqtt":                   "off",
  "mqtt_ip":                "",
  "mqtt_port":              "",
  "mqtt_username":          "",
  "mqtt_password":          "",
  "mqtt_aliases":           "",

  "ftp":                    "off"
}
```
Alle Einstellungen in der `omniESP.json` können aber auch später aus dem Web-Interface heraus vorgenommen werden. Ohne gültige SSID für das Hauseigene WLAN-NETZ muss dann die Erstkonfiguration über das Web-Interface via Accesspoint erfolgen.

[TOP](quickStart#quickstart)

***

## **5. Device Setup (config.json / customDeviceSetup.h)**
[5]: #5-device-setup-config.json-customDeviceSetup-h

Neben der allgemeinen Konfiguration in der `omniESP.json` besitzt jedes Device noch zwei weitere Konfigurationsfiles `config.json` und `customDeviceSetup.h`.  
Die `config.json` bietet die Möglichkeit Device eigene Konfigurationseinstellungen im SPIFFS abzulegen.  
In der `customDeviceSetup.h` werden Codespezifische Zuweisungen abgelegt.  
Im Wesentlichen sind dies die Zuordnung der GPIOs oder aber auch Devicespezifische `#define` Zuweisungen z.B. von Timern oder Zeitkonstanten.

```c++
//###############################################################################
// ESP8266
//###############################################################################
/*
GPIO WeMos ESPpin Function  Connection
 2   D4    17               PullUp
 0   D3    18               PullUp
 4   D2    19     SDA
 5   D1    20     SCL
 3   RX    21
 1   TX    22
15   D8    16     SS        PullDown
13   D7     7     MOSI
12   D6     6     MISO
14   D5     5     SCK
16   D0     4     SLEEP!
ADC  A0     2     Analog
*/


//###############################################################################
// GPIO
//###############################################################################

#define PIN_BUTTON 13
#define PIN_LED 4
#define PIN_RELAY 5   
```

[TOP](quickStart#quickstart)

***

## **6. Projekt kompilieren**
[6]: #6-projekt-kompilieren

Nach dem Plug-In des Devices und der Konfiguration des WLAN-Zuganges kann jetzt der Erste Kompilationsdurchlauf gestartet werden.  
Die Kompilierung wird über den Buildbefehl `ATL+CMD+B` gestartet.  

<a href="./1_overview/QuickStart/pics/PlatformIO_compile.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_compile.PNG" width="10%"/></a>
<a href="./1_overview/QuickStart/pics/PlatformIO_compile1.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_compile1.PNG" width="80%"/></a>

**Der kompilierte Code ist jetzt bereit zum Flashen!**

[TOP](quickStart#quickstart)

***

## **7. Flashen des ESP8266 (.bin & SPIFFS)**
[7]: #7-flashen-des-esp8266-bin--spiffs  

Das Flashen des Devices erfolgt in ATOM in zwei Schritten.  
Im Ersten Schritt muss das **S**erial-**P**eripheral-**I**nterface-**F**lash-**F**ile-**S**ystem  oder kurz SPIFFS mit den Konfigurationsfiles und den Files für das Web-Interface beschrieben werden.  
Der Upload des `\data` Verzeichnisses geschieht über den Befehl `Alt+Cmd-T \ PIO Upload SPIFFS image`.  

<a href="./1_overview/QuickStart/pics/PlatformIO_spiffs.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_spiffs.PNG" width="10%"/></a>
<a href="./1_overview/QuickStart/pics/PlatformIO_spiffs1.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_spiffs1.PNG" width="60%"/></a>  

<a href="./1_overview/QuickStart/pics/PlatformIO_spiffs2.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_spiffs2.PNG" width="80%"/></a>  
<a href="./1_overview/QuickStart/pics/PlatformIO_spiffs3.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_spiffs3.PNG" width="81%"/></a>

Im zweiten Schritt muss jetzt die Firmware in den Flashspeicher des ESP8266 übertragen werden.  
Der Upload der Firmware erfolgt über den Befehl `Alt+Cmd+U`.  

<a href="./1_overview/QuickStart/pics/PlatformIO_fw.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_fw.PNG" width="10%"/></a>
<a href="./1_overview/QuickStart/pics/PlatformIO_fw1.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_fw1.PNG" width="80%"/></a>

**Das SPIFFS und die Firmware sind fertig geladen!**  
**Glückwunsch, das Device SimpleSwitch ist jetzt voll einsatzbereit!**  

**Nicht vergessen das Device nach dem seriellen Flaschen einmal von Spannung zu nehmen bzw. eine Reset durchzuführen, das beugt lästiger Fehlersuche vor!**

[TOP](quickStart#quickstart)

***

## **8. Serial-Debug**
[8]: #8-serial-debug

In PlatformIO ist ein Serial-Monitor integriert. Der serielle Monitor wird mit dem Befehl `SHIFT+CMD+M` gestartet. Bei angeschlossenem USB/RS232-Adapter oder eines WEMOS-D1-mini sollte der serielle Monitor den seriellen COM-Port anzeigen.

<a href="./1_overview/QuickStart/pics/PlatformIO_monitor.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_monitor.PNG" width="10%"/></a>
<a href="./1_overview/QuickStart/pics/PlatformIO_monitor1.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_monitor1.PNG" width="80%"/></a>

Um den vollständigen Startvorgang zu sehen muss das Device durch ein Reset neu gestartet werden.

<a href="./1_overview/QuickStart/pics/PlatformIO_monitor2.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_monitor2.PNG" width="80%"/></a>

Zum Debuggen kann in der `src\Setup.h` noch der Compilerschalter DEBUG auf 1 gesetzt werden. Danach plaudert das OmniESP munter vor sich hin.

```c++
//###############################################################################
// Debugging
//###############################################################################

#define DEBUG 1
#ifdef DEBUG
//  #define DEBUG_UPDATER Serial
//  #define NO_AUTH 1
  #define NO_AUTH 0
#else
  #define NO_AUTH 0
#endif
```

<a href="./1_overview/QuickStart/pics/PlatformIO_monitor3.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_monitor3.PNG" width="80%"/></a>  
<a href="./1_overview/QuickStart/pics/PlatformIO_monitor4.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_monitor4.PNG" width="80%"/></a>


[TOP](quickStart#quickstart)

***

## **9. Web-Interface**
[9]: #9-web-interface

Das Web-Interface ist sehr vielseitig.  

Unter dem Reiter **Configuration** Konfigurationsmöglichkeit können die notwendigen Grundeinstellungen des Devices vorgenommen werden.  

<a href="./1_overview/QuickStart/pics/PlatformIO_webif1.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_webif1.PNG" width="80%"/></a>  

Der Reiter **Log** liefert Informationen über die den Status der Device-Readings, zusätzlich werden die Events und das Device-Log angezeigt.

<a href="./1_overview/QuickStart/pics/PlatformIO_webif2.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_webif2.PNG" width="80%"/></a>  

Im **Dashboard** können API-Calls abgesetzt werden und devicespezifische Funktionen dargestellt und gesteuert werden.

<a href="./1_overview/QuickStart/pics/PlatformIO_webif.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_webif.PNG" width="80%"/></a>  

Das Dashboard kann im File `data\customDevice\dashboard.json` frei Konfiguriert werden!  

```c++
[

  {
    "type": "group",
    "name": "group1",
    "caption": "Simple Switch Leitstand",
    "data": [
      {
        "type": "text",
        "name": "clock",
        "caption": "Time",
        "readonly": 1,
        "event": "~/event/clock/time",
        "inputtype": "datetime"
      },
      {
        "type": "checkbox",
        "name": "led",
        "readonly": 1,
        "caption": "LED",
        "event": "~/event/device/led"
      },
      {
        "type": "group",
        "name": "subgroup",
        "caption": "Power Control",
        "data": [
          {
            "type": "controlgroup",
            "name": "power",
            "caption": "Power",
            "action": "~/set/device/power",
            "event": "~/event/device/power",
            "data": [{
                "label": "Off",
                "value": 0
              },
              {
                "label": "On",
                "value": 1
              }
            ]
          },
          {
            "type": "button",
            "name": "toggle",
            "caption": "Toggle",
            "action": "~/set/device/toggle"
          }
        ]
      },
      {
        "type": "group",
        "name": "group3",
        "caption": "Group in a Group",
        "data": [
              {
                "type": "grid",
                "name": "grid1",
                "data": [
                  [
                    { "type": "text", "name":"g11", "readonly": 1, "event": "~/event/device/power", "prefix":"Voltage A: ", "suffix":" V" },
                    { "type": "text", "name":"g12", "readonly": 1, "event": "~/event/device/led" },
                    { "type": "text", "name":"g13", "readonly": 1, "event": "~/event/device/relay" }
                  ],
                  [
                    { "type": "text", "name":"g21", "readonly": 1, "event": "~/event/device/button/idle", "prefix":"idle is " },
                    { "type": "text", "name":"g22", "readonly": 1, "suffix":" V"  },
                    { "type": "text", "name":"g23", "readonly": 1, "event": "~/event/device/button/state", "suffix":" is the state" }
                  ]
                ]
              }
        ]
      }
    ]
  },
{
  "type": "group",
  "name": "group2",
  "caption": "Non-functional demos",
  "data": [
    {
      "type": "controlgroup",
      "name": "controlgroup1",
      "caption": "vertical controlgroup",
      "direction": "vertical",
      "action": "~/set/device/radio",
      "event": "~/event/device/radio",
      "data": [{
          "label": "element 1",
          "value": 1
        },
        {
          "label": "element 2",
          "value": 2
        }
      ]
    },
    {
      "type": "text",
      "name": "text1",
      "caption": "number input/output",
      "action": "~/set/device/number1",
      "event": "~/event/device/number1",
      "inputtype": "number"
    },
    {
      "type": "slider",
      "name": "slider1",
      "caption": "slider",
      "min": 0,
      "max": 99,
      "action": "~/set/device/brightness",
      "event": "~/event/device/brightness"
    },
    {
      "type": "checkbox",
      "name": "cb1",
      "caption": "checkbox",
      "action": "~/set/device/checker",
      "event": "~/event/device/checker"
    }
  ]
}

]
```  

[TOP](quickStart#quickstart)

***

## **10. MQTT**
[10]: #10-mqtt

Alle devicespezifischen Funktionen und Events stehen als MQTT-Topics zur Verfügung.  
MQTT ist die Standardschnittstelle zur Außenwelt.

Screenshots MQTT-Spy:  

<a href="./1_overview/QuickStart/pics/PlatformIO_mqtt.PNG">&nbsp;&nbsp;
<img src="./1_overview/QuickStart/pics/PlatformIO_mqtt.PNG" width="80%"/></a>  

[TOP](quickStart#quickstart)

***

## **11. Einrichten des FHEM-Devices**
[11]: #11-einrichten-des-fhem-devices

[TOP](quickStart#quickstart)

***

## **12. Update der Firmware über das Web-Interface**
[12]: #12-update-der-firmware-über-das-web-interface

[TOP](quickStart#quickstart)

***

## **13. geschafft....**
[13]: #13-geschafft


[TOP](quickStart#quickstart)

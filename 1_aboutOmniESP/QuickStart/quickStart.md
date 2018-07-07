# **QuickStart**
Der schnelle Weg zum Erfolg....
***

1. [Installation von ATOM und PlatformIO][1]  
2. [Clonen des OmniESP GitHub Repositories][2]    
3. [Vorbereitung des Devices][3]  
4. [OmniESP Setup (omniESP.json)][4]  
5. [Device Setup (deviceCFG.json)][5]  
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

<img src="./1_aboutOmniESP/QuickStart/_pics/Atom.JPG" width="10%"/> &nbsp;&nbsp;
<img src="./1_aboutOmniESP/QuickStart/_pics/PlatformIO.JPG" width="10%"/> &nbsp;&nbsp;
<img src="./1_aboutOmniESP/QuickStart/_pics/GitKraken.JPG" width="11%"/>  

Download und Installation der notwendigen Softwarepakete.

  - [Install ATOM / PlatformIO](http://docs.platformio.org/en/latest/ide/atom.html#installation)
  - [Download GitKraken](https://www.gitkraken.com/download)

Zusätzliche Informationen und Hinweise:
  - [PlatformIO Home](http://docs.platformio.org/en/latest/home/index.html)
  - [PlatformIO IDE](http://docs.platformio.org/en/latest/ide/pioide.html#pioide)
  - [Installationshinweise](http://www.s6z.de/cms/index.php/homeautomation-homecontrol/hardwareplattformen/esp8266/140-platformio-installation)  


[TOP](quickStart#quickstart)

***

## **2. Clonen des OmniESP GitHub Repositories**
[2]: #2-clonen-des-omniesp-github-repositories

Im GitKraken kann jetzt unter `File/Clone` Repo das OmniESP-Repositorie auf einen lokalen Speicherplatz geklont werden.

URL: https://github.com/Pfannex/OmniESP

<a href="./1_aboutOmniESP/QuickStart/_pics/GitKraken_Clone.PNG">
<img src="./1_aboutOmniESP/QuickStart/_pics/GitKraken_Clone.PNG" width="80%"/></a>

Im GitKraken ist jetzt der gesamte Verlauf des OmniESP-Projektes zu sehen.

<a href="./1_aboutOmniESP/QuickStart/_pics/GitKraken_Uebersicht.PNG">
<img src="./1_aboutOmniESP/QuickStart/_pics/GitKraken_Uebersicht.PNG" width="80%"/></a>


[TOP](quickStart#quickstart)

***

## **3. Vorbereitung des Devices**
[3]: #3-vorbereitung-des-devices

Nach dem Clonen des OmniESP-Repositories kann das Verzeichnis in ATOM geöffnet werden.  
Mit `File/Open Folder..` kann das geklonte OmniESP-Repositorie geöffnet werden.  

<a href="./1_aboutOmniESP/QuickStart/_pics/PlatformIO_repo.PNG">
<img src="./1_aboutOmniESP/QuickStart/_pics/PlatformIO_repo.PNG" width="20%"/></a>

OmniESP wurde für die modulare Nutzung von unterschiedlichen Devices konzipiert.
Im Auslieferungszustand befindet sich noch kein Device im Source-Ordner (src)  
und muss daher erst einmal "eingesteckt" werden.

Die Dateien des fertigen Devices befinden sich im Ordner `_customDevices` und  
brauchen nur in die entsprechenden Ordner kopiert (Plug-In) werden.

Quelle | Ziel  
-- | --  
OmniESP\\_customDevice\\_DeviceName_\\**src**\customDevice\\\*.* | OmniESP\\**src**\customDevice  
OmniESP\\_customDevice\\_DeviceName_\\**data**\customDevice\\\*.* | OmniESP\\**data**\customDevice


<a href="./1_aboutOmniESP/QuickStart/_pics/PlatformIO_customDevice.PNG">
<img src="./1_aboutOmniESP/QuickStart/_pics/PlatformIO_customDevice.PNG" width="20%"/></a>
<a href="./1_aboutOmniESP/QuickStart/_pics/PlatformIO_customDevice1.PNG">&nbsp;&nbsp;
<img src="./1_aboutOmniESP/QuickStart/_pics/PlatformIO_customDevice1.PNG" width="20%"/></a>

Im Ordner `\doc` befindet sich ggf. weiterführende Dokumentation.  

Alle notwenigen Files befinden sich jetzt im Projekt und können genutzt werden.  

**The Device is plugged in!**

[TOP](quickStart#quickstart)

***

## **4. OmniESP Setup (omniESP.json)**
[4]: #4-omniesp-setup-omniespjson

[TOP](quickStart#quickstart)

***

## **5. Device Setup (deviceCFG.json)**
[5]: #5-device-setup-devicecfgjson

[TOP](quickStart#quickstart)

***

## **6. Projekt kompilieren**
[6]: #6-projekt-kompilieren

[TOP](quickStart#quickstart)

***

## **7. Flashen des ESP8266 (.bin & SPIFFS)**
[7]: #7-flashen-des-esp8266-bin--spiffs  

[TOP](quickStart#quickstart)

***

## **8. Serial-Debug**
[8]: #8-serial-debug

[TOP](quickStart#quickstart)

***

## **9. Web-Interface**
[9]: #9-web-interface

[TOP](quickStart#quickstart)

***

## **10. MQTT**
[10]: #10-mqtt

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

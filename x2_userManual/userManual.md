<img src="././pics/OmniESP.png" width="60%" align="right"/>  
<br />
<br />
<br />
<br />
<br />
<br />
<br />

# **user Manual**  
Bedienung, Web, Web-API, MQTT, event-Topics, set/get-topics

***

1. [Einleitung][1]  
  1.1 [Rapidloader][1.1]  

2. [framework/OmniESP][2]  
  2.1 [API][2.1]  
  2.2 [Controller][2.2]  
  2.3 [Device][2.3]  
  2.4 [Module][2.4]  
  2.5 [Topic][2.5]

1. [Topics][1]  
1. [Zugang][2]  
   1.1 [Webinterface][2.1]  
   1.2 [Authentisierung][2.1.1]
     - [Dashboard][2.1.2]
     - [Configuration][2.1.3]
     - [Events][2.1.4]
   - [Websocket][2.2]
   - [Web-API][2.3]
   - [MQTT][2.4]
   - [FTP][2.5]
3. [Events][3]
   - [Klassen][3.1]
1. [][4]
1. [][5]
1. [][6]

***

## 1. Einleitung
[1]: #1-einleitung

Das user Manual soll als Nachschlagewerk für die in OmniESP integrierten Funktionen und Abläufe dienen.  
Ein vollständiger Überblick über die Klassen des OmniESP-Framewoks ist hier zu finden: [CodeStruktur](https://omniesp.4nv.eu/index.html)

[TOP](userManual#user-manual)

***

### 1.1 Rapidloader
[1.1]: #11-rapidloader

Der Rapidloader (`rl.bat`) ist ein DOS-Batch-File mit folgenden Funktionen:

#### \[1\] load device from archive into framework (overwriting!) (Plug-In-Device)
Ein unter `_customDevices` abgelegtes Device wird aus dem Archiv in das Framework geladen.  
**ACHTUNG!** Das aktuelle Device in `src\customDevice` / `data\customDevice` wird überschrieben.

#### \[2\] save device from framework to archive (overwriting!)  
Das aktuelle Device in `src\customDevice` / `data\customDevice` wird in das Archive zurückgeschrieben.  
**ACHTUNG!** Das im Archive gesicherte Device wird überschrieben.

#### \[3\] copy new clean OmniESP.json (overwriting!)
Eine leere Konfigurationsdatei `OmniESP.json` wird in das Framework kopiert.  
**ACHTUNG!** Die aktuelle Konfiguration wird überschrieben.

***

#### \[4\] create NEW Device and load  
Unter `_customDevices` wird ein neues Device angelegt und automatisch in das Framework geladen.

#### \[5\] create NEW Module
Unter `src\modules` wird ein neues Modul angelegt.

***

#### \[6\] build bin-files and tarball  
Nach Abschluss der Devicebearbeitung können mit diesem Befehl:  

  - die \*.bin-Files  
  - der Tarball für das OTA-Update
  - und die `version.json`  
generiert werden.  

Die generierten Files werden im Ordner `update` abgelegt.

#### \[7\] save build to archive (overwriting!)  
Die unter Punkt 6. generierten Files werden unter `_customDevices` im Firmware-Verzeichnis des entsprechenden Devices abgelegt. Diese dienen dann der späteren Verwendung für das serielle- (\*.bin) bzw. das OTA-Update (\*.tar).  
**ACHTUNG!** Die im Archive gesicherte Firmware wird überschrieben.

***

#### Ausführen des RapidLoaders unter WINDOWS

Unter Windows kann der Rapidloader direkt im PlatformIO-Terminalfenster genutzt werden. Aufgerufen wird der Rapidloader mit `.\rl`.  

```
what to do?
-------------------------------------------------------------
  [1] load device from archive into framework (overwriting!)
  [2] save device from framework to archive   (overwriting!)
  [3] copy new clean OmniESP.json             (overwriting!)
  [4] create NEW Device and load
  [5] create NEW Module
-------------------------------------------------------------
  [6] build bin-files and tarball
  [7] save build to archive                   (overwriting!)
-------------------------------------------------------------
  [8] EXIT
```

***

#### Ausführen des RapidLoaders unter LINUX

Unter Linux muss hierfür [Wine](https://wiki.winehq.org/Download) installiert werden.

Unter Linux mit Wine wird der Kommandointerpreter mit `wine cmd.exe` gestartet. Man erhält dann eine Windows Command Shell und ein DOS-Prompt:

```
Microsoft Windows 6.1.7601 (3.6)  
H:\Development\OmniESP>
```

An diesem DOS-Prompt kann dann RapidLoader wie unter Windows benutzt werden. Beendet wird Wine durch Eingabe von `exit`.

Wer Wine nicht installieren möchte kann unter Linux das Bashscript `tools/copy-device.sh` nutzen. Aufgerufen wird das Script mit `copy-device.sh in|out devicename`.  

Bei Angabe von `in` wird das Device vom Archive ins Framework kopiert, bei Angabe von `out` vom Framework ins Archive. Ein fehlendes Archiv/Verzeichnis unter `_customDevices` wird beim Einkopieren als Fehler behandelt, beim Auskopieren aber automatisch angelegt.

Dies stellt jedoch nur einen vereinfachten Funktionsumfang für das Laden bzw. das Sichern eines Devices zur Verfügung.

[TOP](userManual#user-manual)

***

## 1. Topics
[1]: #1-topics

set, get, events Grundlagen, universelle Sprache in allen Kanälen

[TOP](userManual#user-manual)

***

## 2. Zugang
[2]: #2-zugang

[TOP](userManual#user-manual)

***

### 2.1 Webinterface
[2.1]: #21-webinterface

[TOP](userManual#user-manual)

***

#### 2.1.1 Authentisierung
[2.1.1]: #211-authentisierung

Kennwörter Web, FTP
Loginscreen
Alle Schwachstellen listen, damit der Anwender die Sicherheit einzuschätzen weiß

[TOP](userManual#user-manual)

***

#### 2.1.2 Dashboard
[2.1.2]: #212-dashboard

nur allgemeines, Verweis auf gerätespezifische Beschreibung

[TOP](userManual#user-manual)

***


#### 2.1.3 Configuration
[2.1.3]: #213-configuration

Jeden Bereich kurz beschreiben; sagen, was noch nicht geht (LAN, Remote Update, Automated)
Apply reicht nicht, Reset notwendig


[TOP](userManual#user-manual)

***


#### 2.1.4 Events
[2.1.4]: #214-events

[TOP](userManual#user-manual)

***

### 2.2 Websocket
[2.2]: #22-websocket

[TOP](userManual#user-manual)

***

### 2.3 Web-API
[2.3]: #23-web-api

[TOP](userManual#user-manual)

***

### 2.4 MQTT
[2.4]: #24-mqtt

[TOP](userManual#user-manual)

***

### 2.5 FTP
[2.5]: #25-ftp

[TOP](userManual#user-manual)

***

## 3. Events
[3]: #3-events

[TOP](userManual#user-manual)

***

### 3.1 Klassen
[3.1]: #31-klassen

nach den Klassen, die sie auslösen (clock, esp, ...)
Events vom device sind beim Devicetyp beschrieben

[TOP](userManual#user-manual)

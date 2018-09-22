<img src="././pics/OmniESP.png" width="60%" align="right"/>  
<br />
<br />
<br />
<br />
<br />
<br />
<br />

# **RapidLoader**  

***
## Ausführen des RapidLoaders unter WINDOWS

Unter Windows kann der Rapidloader direkt im PlatformIO-Terminalfenster genutzt werden. Aufgerufen wird der Rapidloader mit `.\rl`.  
Der Rapidloader `rl.bat` ist ein DOS-Batch-File mit folgenden Funktionen:

what to do?  
-------------------------------------------------------------  
  \[1\] [load device from archive into framework (overwriting!)][1]  
  \[2\] [save device from framework to archive   (overwriting!)][2]  
  \[3\] [copy new clean OmniESP.json             (overwriting!)][3]  
  \[4\] [create NEW Device and load][4]  
  \[5\] [create NEW Module][5]  
  \[6\] [build bin-files and tarball][6]  
  \[7\] [save build to archive                   (overwriting!)][7]  
  \[8\] [EXIT]  

[Ausführen des RapidLoaders unter LINUX](rapidloader#ausführen-des-rapidloaders-unter-linux)

***

### 1. load Device
[1]: #1-load-device
*load device from archive into framework (overwriting!)*  

Ein unter `_customDevices` abgelegtes Device wird aus dem Archiv in das Framework geladen.  
**ACHTUNG!** Das aktuelle Device in `src\customDevice` / `data\customDevice` wird überschrieben.

***

### 2. save Device
[2]: #2-save-device
*save device from framework to archive (overwriting!)*  

Das aktuelle Device in `src\customDevice` / `data\customDevice` wird in das Archive zurückgeschrieben.  
**ACHTUNG!** Das im Archive gesicherte Device wird überschrieben.

***

### 3. copy new OmniESP.json
[3]: #3-copy-new-omniespjson
*copy new clean OmniESP.json (overwriting!)*

Eine leere Konfigurationsdatei `OmniESP.json` wird in das Framework kopiert.  
**ACHTUNG!** Die aktuelle Konfiguration wird überschrieben.

***

### 4. create new Device
[4]: #4-create-new-device
*create NEW Device and load*  

Unter `_customDevices` wird ein neues Device angelegt und automatisch in das Framework geladen.

***

### 5. create new Module
[5]: #5-create-new-module
*create NEW Module*  

Unter `src\modules` wird ein neues Modul angelegt.

***

### 6. build \*.bin and Tarball
[6]: #6-build-bin-and-tarball
*build bin-files and tarball*  

Nach Abschluss der Devicebearbeitung können mit diesem Befehl:  

  - die \*.bin-Files  
  - der Tarball für das OTA-Update
  - und die `version.json`  
generiert werden.  

Die generierten Files werden im Ordner `update` abgelegt.

***

### 7. save build to archive
[7]: #7-save-build-to-archive
*save build to archive (overwriting!)*  

Die unter Punkt 6. generierten Files werden unter `_customDevices` im Firmware-Verzeichnis des entsprechenden Devices abgelegt. Diese dienen dann der späteren Verwendung für das serielle- (\*.bin) bzw. das OTA-Update (\*.tar).  
**ACHTUNG!** Die im Archive gesicherte Firmware wird überschrieben.

***

## Ausführen des RapidLoaders unter LINUX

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

[TOP](rapidloader#rapidloader)

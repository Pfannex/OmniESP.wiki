<img src="././pics/OmniESP.png" width="60%" align="right"/>  
<br />
<br />
<br />
<br />
<br />
<br />
<br />

# **Software**  
Installation der benötigten Softwarepakete
***

Das OmniESP-Framework wurde in der ATOM/PlatformIO-IDE entwickelt.  
Prinzipiell könnte man das OmniESP-Framework auch in der Arduino-IDE bearbeiten und kompilieren. Komfortabler, übersichtlicher und bunter geht es aber in der ATOM/PlatformIO-IDE. Um die Dateien im SPIFFS und den Tarball zu erzeugen, wird das auf dem Framework `node.js` basierende Programm `gulp` verwendet sowie eine Reihe von Node-Paketen.
Zum besseren Handling der GitHub-Funktionalitäten hat sich der GitKraken bewährt. Mit ihm wird das Handling der Branches und Repositories deutlich übersichtlicher.  

2.1 [ATOM / PlatformIO][2.1]  
2.2 [Node.js / Gulp][2.2]  
2.3 [GitKraken][2.3]  

***

## 2.1 ATOM / PlatformIO
[2.1]: software#21-atom--platformio
<img src="./2_software/pics/Atom.JPG" width="10%"/> &nbsp;&nbsp;<img src="./2_software/pics/PlatformIO.JPG" width="10%"/>  

1. Von http://docs.platformio.org/en/latest/ide/atom.html#installation die aktuelle Version von ATOM herunterladen und im weiteren Verlauf das PlatformIO-Paket sowie Clang gemäß Anleitung installieren.  

  Hinweis: PlatformIO lässt sich unter Windows nicht installieren mit build 0.70.0 - die Installation hängt beim Holen der Atom-Dependencies. Daher bitte erst Atom installieren, dann von der Kommandozeile aus mit `apm install build@0.69.0` eine ältere Version von build installieren, dann platformio-ide installieren, dann build auf Version 0.70.0 aktualisieren.

  Zusätzliche Informationen und Hinweise:
  - [PlatformIO Home](http://docs.platformio.org/en/latest/home/index.html)
  - [PlatformIO IDE](http://docs.platformio.org/en/latest/ide/pioide.html#pioide)
  - [Installationshinweise](http://www.s6z.de/cms/index.php/homeautomation-homecontrol/hardwareplattformen/esp8266/140-platformio-installation)  

  [TOP](software#software)

***

## 2.2 Node.js / Gulp
[2.2]: software#22-nodejs--gulp
<img src="./2_software/pics/nodejs.png" width="10%"/> &nbsp;&nbsp; <img src="./2_software/pics/Gulp.png" width="10%"/>  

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
8. Ggf. muss das Ausführen von Scripten unter Win10 noch freigegeben werden:  
Möchten Sie ein Powershell-Script unter Windows ausführen, müssen Sie die Blockierung zunächst aufheben:
Klicken Sie mit der rechten Maustaste auf die Powershell-Verknüpfung und wählen Sie "Als Administrator ausführen". Möglicherweise müssen Sie diesen Schritt bestätigen.
Führen Sie hier den Befehl "Set-ExecutionPolicy RemoteSigned" aus, damit die Scripts ausgeführt werden.
Hinweis: Durch diesen Befehl werden alle Scrips ausgeführt, wodurch ein Sicherheitsrisiko entstehen kann.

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

[TOP](software#software)

***

## 2.3 GitKraken
[2.3]: software#23-gitkraken
<img src="./2_software/pics/GitKraken.JPG" width="10%"/>  

1. Von https://www.gitkraken.com/download die aktuelle Version von GitKraken herunterladen und installieren.  


[TOP](software#software)

<img src="././pics/OmniESP.png" width="60%" align="right"/>  
<br />
<br />
<br />
<br />
<br />
<br />
<br />

# **Entwicklung von eigenen Modulen**

Eine Vorlage für ein Modul befindet sich in `src/modules/_template`.

Die folgenden Methoden müssen ausprogrammiert werden:

Methode | Beschreibung
-- | --
`void start(`) | Initialisierung des Moduls, wird beim Start des das Modul verwendenden Devices aufgerufen
`void handle()` | Diese Methode wird zyklisch vom Device so häufig wie irgendmöglich aufgerufen. In dieser Methode können das Modul gepollt und periodisch anfallende Arbeiten ausgeführt werden.
`String getVersion()` | liefert eine Versionsbezeichnung für das Modul zurück
***

[TOP](moduledevelopment#entwicklung-von-eigenen-modulen)

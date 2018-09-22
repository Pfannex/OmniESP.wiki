<img src="././pics/OmniESP.png" width="60%" align="right"/>  
<br />
<br />
<br />
<br />
<br />
<br />
<br />

# **User-Interface**  

Das User-Interface ist ein Webinterface, das unter der URL `http://<IP-Adresse>` aufgerufen wird. Statt der IP-Adresse des Gerätes kann auch dessen Hostname verwendet werden. Beispiel: `http://dose54.example.com`.

***

3.2 User-Interface  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [Authentifizierung][1]  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [Dashboard][2]  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [Configuration][3]  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [Events][4]

***

## Authentifizierung
[1]: #authentifizierung

Gelangt der Anwender zum ersten Mal auf das Webinterface, so muss er sich anmelden. In der Maske

<img src="3_userManual/ui/pics/loginscreen.png"/>

gibt der Anwender bei `Username` den Benutzernamen und bei `Password` das Kennwort ein, welches er auf der Seite **[Configuration](ui#configuration)** hinterlegt hat. Es gibt nur einen Benutzer pro Gerät, der aber beliebig benannt sein kann. Die vorbelegten Anmeldedaten sind `admin` und `admin` für Benutzername und Kennwort.

Die Sicherheit von OmniESP ist bescheiden:
- Die Übertragung findet unverschlüsselt per HTTP statt per HTTPS statt.
- Die Websocketverbindung lässt sich ohne Authentifizierung aufbauen.
- Eine Härtung oder Sicherheitstest haben nicht stattgefunden.
- Kennwörter werden im Klartext im Gerät gespeichert.

Es verbietet sich also von selbst, sicherheitskritische Infrastrukturen mit OmniESP zu steuern oder wertvolle Kennwörter zu verwenden. Wer höhere Sicherheit braucht, deaktiviert das Webinterface im Programmkode.

Erfolgt einige Minuten lang keine Interaktion des Anwenders mit dem Webinterface, so wird er automatisch ausgeloggt.

Das Webinterface zeigt in der Fußzeile den auf der Seite **[Configuration](ui#configuration)** konfigurierten Gerätenamen, die MAC-Adresse des WLAN-Adapters des ESP8266, die Versionsbezeichnung des Device und die Firmware-Version des OmniESP-Frameworks an. Diese ist aus dem Namen des Branch, dem jüngsten Tag, der Anzahl der Commits seit dem jüngsten Tag und dem Digest des Commits der Firmware aufgebaut, aus der OmniESP gebaut wurde. Das Webinterface zeigt im Titel der Webseite auch den konfigurierten Gerätenamen an.


[TOP](ui#user-interface)

***

## Dashboard
[2]: #dashboard

xx

[TOP](ui#user-interface)

***

## Configuration
[3]: #configuration

xx

[TOP](ui#user-interface)

***

## Events
[4]: #events

Vom Framework erzeugte Events werden ins Webinterface propagiert. Im folgenden steht wieder die Tilde `~` als Vertreter für den Namen des jeweiligen Geräts, dessen Webinterface der Anwender gerade vor sich hat.

Nachdem sich der Anwender am Webinterface angemeldet hat, baut dieses eine Websocket-Verbindung zum Gerät auf und lauscht auf dieser Websocketverbindung auf Events und auf Logeinträge. Die empfangenen Rohdaten werden auf der Seite **Log** dargestellt. Logeinträge landen im Fenster `Device log`:

<img src="3_userManual/ui/pics/devicelog.png"/>

Events landen im Fenster `Events`:

<img src="3_userManual/ui/pics/eventlog.png"/>

Beide Fenster scrollen automatisch. Es werden nur die letzten 100 Einträge angezeigt. Scrollt man zurück, hält das scrollen an, bis man wieder ganz zum Ende gescrollt hat.

Die Events werden ferner dekodiert und hierarchisch nach den einzelnen Items im Topic gruppiert im Abschnitt `Readings` dargestellt. Ein Eintrag besteht aus einer Zeile mit der Ankunftszeit im Webinterface, dem Item und dem Argument. Zeilen, die sich geändert haben, werden für ca. 2 Sekunden rot markiert:

<img src="3_userManual/ui/pics/readings.png"/>

In der Abbildung ist beispielsweise zu erkennen, dass das Event `~/event/clock/time 22.09.2018 18:40:15` gerade eingetroffen ist. Um 17:16:35 wurde der Taster kurz gedrückt, was das Event `~/event/device/button/click short` auslöste.

Jede empfangene Event wird ferner vom **[Dashboard](ui#dashboard)** gerätespezifisch ausgewertet und setzen dort die Widgets, welche vom Geräte-Entwickler so konfiguriert wurden, auf das jeweilige Event zu reagieren.



[TOP](ui#user-interface)

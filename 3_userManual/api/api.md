<img src="././pics/OmniESP.png" width="60%" align="right"/>  
<br />
<br />
<br />
<br />
<br />
<br />
<br />

# **Application-Interface**  

***

3.4 Application-Interface  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [Topics][1]  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [MQTT][2]  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [Webinterface][3]  

***

## Topics
[1]: #topics

Im Kapitel [Kommunikationsstruktur](omniesp#kommunikationsstruktur) wurde die Funktionsweise der Kommunikations-Topics bereits erklärt.

Das Application-Interface des OmniESP-Framework stellt standardmäßig folgende Topics zur Verfügung:

### set
```
Topic-Tree              <Argument>  Funktion
~/set  
   ├─clock  
   │  └─forceNTPUpdate            manueller Anstoß des NTP-Updates
   ├─esp  
   │  ├─restart                   Softwarereset
   │  └─update                    start OTA-Update
   ├─ffs  
   │  └─<fileObject>  
   │      ├─loadFile              reload FileObjet
   │      ├─saveFile              save FileObject
   │      ├─root                  schreiben FileObject root-jsonStrings    
   │      └─item  
   │         └─itemName <val>     schreiben eines einzelnen Items      
   ├─wifi           
   │  └─scan                      start WiFi-Scan
   └─device  
       └─<device specific>         Aufruf Device set-Funktionen
```

### get
```
Topic-Tree              <Argument>  Funktion
~/get  
   ├─clock  
   │  ├─root                      time root-String  
   │  ├─time                      Systemzeit   
   │  ├─date                      Systemdatum  
   │  ├─dateTime                  Systemdatum & Systemzeit  
   │  ├─uptime                    Zeit seit dem Devicestart  
   │  └─timezone                  aktuelle Zeitzone  
   ├─esp  
   │  └─chipId                    ESP8266 Chip-ID  
   ├─ffs  
   │   └─<fileObject>  
   │      ├─filePath              Pfad und Dateiname    
   │      ├─size                  Dateigröße]  
   │      ├─itemsCount            Anzahl der Elemente  
   │      ├─type                  Dateityp]  
   │      ├─root                  root-String]  
   │      └─item    
   │         └─itemName           lesen eines einzelnen Items     
   ├─wifi           
   │  ├─macAddress                WiFi MAC-Adresse  
   │  └─scanResult                Ergebinsstring des WiFi-Scans  
   └─device  
       └─<device specific>         Aufruf Device get-Funktionen  
```

### events
```
Topic-Tree                       <Argument>    Funktion
~/event  
   ├─clock  
   │  └─time                   <strDateTime> Zeit im Sekundentakt  
   ├─wifi  
   │  ├─start                                start der WiFi-Klasse  
   │  ├─wl_connected                         WiFi STA-Mode Verbindung aufgebaut  
   │  ├─wl_connect_failed                    WiFi STA-Mode Verbindung fehlgeschlagen  
   │  ├─no_ssid_avail                        WiFi STA-Mode SSID nicht erreichbar oder vorhanden  
   │  ├─ap_no_stations_connected             WiFi AP-Mode kein Client vebunden       
   │  ├─ap_stations_connected                WiFi AP-Mode >1 Client verbunden      
   │  └─scanResult             <result>      Result von ~/set/wifi/scan
   ├─lan    
   │  └─connected              <0,1>         LAN Verbindung  
   ├─net    
   │  └─connected              <0,1>         WiFi or LAN  
   ├─mqtt    
   │  └─reconnected                          MQTT erneuter Verbindungsaufbau wird versucht  
   ├─wifi  
   │  ├─1sUpdate                             interner Timer 1s (ist auskommentiert)       
   │  ├─shortUpdate                          interner Timer 5s (ist auskommentiert)  
   │  └─longUpdate                           interner Timer 1h (ist auskommentiert)  
   └─device  
      ├─led  
      │  └─setmode             <0,1,2,3>     Steuern der StatusLED  
      └─<device specific>                     Device generierte events  
 ```

[TOP](api#application-interface)

***

## MQTT
[2]: #mqtt

Da das OmniESP-Framework für MQTT-Topics entwickelt wurde, wird es an dieser Stelle einfach....
Die unter Topics aufgeführten Topics können direkt über einen MQTT-Client genutzt werden.

Das Device abonniert neben seinem Devicenamen `<Devicename>/#` auch alle in der Konfiguration angegebenen Aliase `<Alias>/#`.  So fungieren die Aliase als eine Gruppenfunktion.

[TOP](api#application-interface)

***

## Webinterface
[3]: #webinterface

Das Webinterface verfügt über eine direkte [Topic-Eingabemöglichkeit](ui#dashboard).  

Die Topics können aber auch als API-Call direkt in das URL-Feld des Browsers eingegeben werden. Hier muss nur auf die richtige Syntax geachtet werden. So ist z.B. für das Leerzeichen das Ascii-Zeichen `%20` zu verwenden.

`http://192.168.1.99/api.html?call=Foo/bar%201,2,3`

`http://192.168.1.99/api.html?call=~/get/esp/chipId`

[TOP](api#application-interface)

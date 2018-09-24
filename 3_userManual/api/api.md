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
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [WebIF][3]  

***

## Topics
[1]: #topics

Im Kapitel [Kommunikationsstruktur](omniesp#kommunikationsstruktur) wurde die Funktionsweise der Kommunikations-Topics bereits erklärt.

Das Application-Interface des OmniESP-Framework stellt standardmäßig folgende Topics zur Verfügung:

### set
```
~/set  
   ├─clock  
   │  └─forceNTPUpdate      [manueller Anstoß des NTP-Updates]
   ├─esp  
   │  ├─restart             [Softwarereset]
   │  └─update              [start OTA-Update]
   ├─ffs  
   │  └─<fileObject>  
   │      ├─loadFile        [reload FileObjet]
   │      ├─saveFile        [save FileObject]
   │      ├─root            [schreiben FileObject root-jsonStrings]    
   │      └─item  
   │         └─itemName     [schreiben eines einzelnen Items]      
   ├─wifi           
   │  └─scan                [start WiFi-Scan]
   └─device  
      └─<device specific>   [Aufruf der im Device programmierten set-Funktionen]
```
### get
```
~/get  
   ├─clock  
   │  ├─root                [time root-String]  
   │  ├─time                [Systemzeit]   
   │  ├─date                [Systemdatum]  
   │  ├─dateTime            [Systemdatum & Systemzeit]  
   │  ├─uptime              [Zeit seit dem Devicestart]  
   │  └─timezone            [aktuelle Zeitzone]  
   ├─esp  
   │  └─chipId              [ESP8266 Chip-ID]  
   ├─ffs  
   │   └─<fileObject>  
   │      ├─filePath        [Pfad und Dateiname]    
   │      ├─size            [Dateigröße]  
   │      ├─itemsCount      [Anzahl der Elemente]  
   │      ├─type            [Dateityp]  
   │      ├─root            [root-String]  
   │      └─item    
   │         └─itemName     [lesen eines einzelnen Items]     
   ├─wifi           
   │  ├─macAddress          [WiFi MAC-Adresse]  
   │  └─scanResult          [Ergebinsstring des WiFi-Scans]  
    └─device  
      └─<device specific>   [Aufruf der im Device programmierten get-Funktionen]  
```

### events

```
~/event  
   ├─clock  
   │  └─time  
   ├─wifi  
   │  ├─wl_connected    
   │  ├─wl_connect_failed        
   │  ├─no_ssid_avail    
   │  ├─on_ap_no_stations_connected           
   │  ├─ap_stations_connected           
   │  └─scanResult  
   ├─lan    
   │  └─connected  
   ├─net    
   │  └─connected  
   ├─mqtt    
   │  └─reconnected  
   ├─device    
   │  └─led  
   │     └─setmode  
   ├─wifi  
   │  ├─1sUpdate           
   │  ├─shortUpdate           
   │  └─longUpdate  
   └─device  
      ├─led  
      │  └─setmode  
      └─<device specific>  
 ```


Class|Topic|Argument|Beschreibung  
:--|:--|:--|:--  
clock|~/event/clock/time|strDateTime(now())|Zeit im Sekundentakt  
controller|~/event/wifi/start||start der WiFi-Klasse  
|~/event/wifi/wl_connected||WiFi STA-Mode Verbindung aufgebaut  
|~/event/wifi/wl_connect_failed||WiFi STA-Mode Verbindung fehlgeschlagen  
|~/event/wifi/no_ssid_avail||WiFi STA-Mode SSID nicht erreichbar oder vorhanden  
|~/event/wifi/on_ap_no_stations_connected||WiFi AP-Mode kein Client vebunden  
|~/event/wifi/ap_stations_connected||WiFi AP-Mode >1 Client verbunden  
|~/event/wifi/scanResult|ScanResult|Result von ~/set/wifi/scan  
|~/event/lan/connected| 0,1|LAN Verbindung getrennt, verbunden  
|~/event/net/connected| 0,1|Netzwerkverbindung (WiFi or LAN) getrennt, verbunden  
|~/event/device/led/setmode|0,1,2,3|Steuern der StatusLED on,off,blink1,blink2, wenn im Device vorhanden  
|~/event/mqtt/reconnect||MQTT erneuter Verbindungsaufbau wird versucht  
|~/event/timer/1sUpdate||interner Timer 1s (ist auskommentiert)  
|~/event/timer/shortUpdate||interner Timer 5s (ist auskommentiert)  
|~/event/timer/longUpdate||interner Timer 1h (ist auskommentiert)  

***

```c++
//...............................................................................
//  Clock SET
//...............................................................................

String Clock::set(Topic &topic) {
  /*
  ~/set
    └─clock
        └─forceNTPUpdate
  */

  if (topic.itemIs(3, "forceNTPUpdate")) {
    forceUpdate();
    return TOPIC_OK;
  } else {
    return TOPIC_NO;
  }
}

//...............................................................................
//  Clock GET
//...............................................................................

/*
~/set
  └─clock
      ├─root
      ├─time
      ├─date
      ├─dateTime
      ├─uptime
      └─timezone
*/
String Clock::get(Topic &topic) {
  if (topic.itemIs(3, "root")) {
    return root();
  } else if (topic.itemIs(3, "time")) {
    return SysUtils::strTime(now());
  } else if (topic.itemIs(3, "date")) {
    return SysUtils::strDate(now());
  } else if (topic.itemIs(3, "dateTime")) {
    return SysUtils::strDateTime(now());
    /*} else if (topic.itemIs(3, "dateTime_ms")) {
      return SysUtils::strDateTime_ms(now());*/
  } else if (topic.itemIs(3, "uptime")) {
    return SysUtils::uptimeStr(uptimeMillis());
  } else if (topic.itemIs(3, "timezone")) {
    return String(timezone(now()), DEC);
  } else {
    return TOPIC_NO;
  }
}
```

***

```c++
//...............................................................................
//  ESP_Tools SET
//...............................................................................

/*

~/set/
  └──esp
     └─restart
*/
String ESP_Tools::set(Topic &topic) {
  if (topic.itemIs(3, "restart")) {
    reboot();
    return TOPIC_OK;
  } else if (topic.itemIs(3, "update")) {
    // we need to set the updateRequest flag here only because we cannot
    // run the update from an asynchronous call like from the webserver,
    // the core would panic when calling yield()
    setDeviceDefaults= topic.argIs(0, "defaults");
    updateRequest= true;
    return TOPIC_OK;
  } else {
    return TOPIC_NO;
  }
}

//...............................................................................
//  ESP_Tools GET
//...............................................................................

/*

~/get/
  └──esp
     ├─chipId
     └─freeHeapSize
*/

String ESP_Tools::get(Topic &topic) {
  if (topic.itemIs(3, "chipId")) {
    return String(chipId());
  /*
  } else if (topic.itemIs(3, "freeHeapSize")) {
    return String(freeHeapSize());
  */
  } else {
    return TOPIC_NO;
  }
}

```

***

```c++
//...............................................................................
//  API SET
//...............................................................................
/*
ffs
  └─fileObject
      ├─loadFile
      ├─saveFile
      ├─root          [jsonString]    RW
      └─item
          └─itemName  [value]         RW
*/
String FFS::set(Topic &topic) {
  String str = "NIL";

  FFSjsonFile *tmpFile = NULL;
  if (topic.itemIs(3, "cfg")) {
    tmpFile = &cfg;
  } else if (topic.itemIs(3, "deviceCFG")) {
    tmpFile = &deviceCFG;
  } else if (topic.itemIs(3, "webCFG")) {
    tmpFile = &webCFG;
  } else if (topic.itemIs(3, "version")) {
    tmpFile = &vers;
  }

  if (tmpFile != NULL) {
    // LoadFile
    if (topic.itemIs(4, "loadFile")) {
      tmpFile->loadFile();
      return "OK";
      // SaveFile
    } else if (topic.itemIs(4, "saveFile")) {
      tmpFile->saveFile();
      return "OK";
      // write rootString
    } else if (topic.itemIs(4, "root")) {
      if (topic.getArgCount() > 0) {
        if (isValidJson(topic.getArg(0))) {
          tmpFile->root = topic.getArg(0);
          return "OK";
        } else {
          logging.error("no valid JSON string");
          return "no valid JSON string";
        }
      } else {
        logging.error("argument not found");
        return "argument not found!";
      }

      // writeItem
    } else if (topic.itemIs(4, "item")) {
      if (topic.getItemCount() > 5) {
        if(topic.getArgCount() > 0) {
          tmpFile->writeItem(topic.getItem(5), topic.getArg(0));
        } else {
          tmpFile->writeItem(topic.getItem(5), "");
        }
        return tmpFile->readItem(topic.getItem(5));
      } else {
        logging.error("no configuration item given");
        return "no configuration item given";
      }
    }
    // ERROR--------------------------------------------------
  } else {
    logging.error("no matching file found");
    return "no matching file found";
  }
}

//...............................................................................
//  API GET
//...............................................................................
/*
~/get/
ffs
  └─fileObject
     ├─filePath     R
     ├─size         R
     ├─itemsCount   R
     ├─type         R
     ├─root         RW
     └─item
         └─itemName RW
*/
String FFS::get(Topic &topic) {
  FFSjsonFile *tmpFile = NULL;
  if (topic.itemIs(3, "cfg")) {
    tmpFile = &cfg;
  } else if (topic.itemIs(3, "deviceCFG")) {
    tmpFile = &deviceCFG;
  } else if (topic.itemIs(3, "webCFG")) {
    tmpFile = &webCFG;
  } else if (topic.itemIs(3, "version")) {
    tmpFile = &vers;
  }

  if (tmpFile != NULL) {
    // filePath
    if (topic.itemIs(4, "filePath")) {
      return tmpFile->filePath;
      // FileSize
    } else if (topic.itemIs(4, "size")) {
      return String(tmpFile->size);
      // ItemsCount
    } else if (topic.itemIs(4, "itemsCount")) {
      return String(tmpFile->itemsCount);
      // Json Object Type
    } else if (topic.itemIs(4, "type")) {
      return String(tmpFile->type);
      // write rootString
    } else if (topic.itemIs(4, "root")) {
      return tmpFile->root;
      // readItem
    } else if (topic.itemIs(4, "item")) {
      return tmpFile->readItem(topic.getItem(5));
    } else {
      return TOPIC_NO;
    }
    // ERROR
  } else {
    logging.error("no matching file found");
    return "NIL";
  }
}

```

***

```c++
//...............................................................................
//  WiFi Set
//...............................................................................
/*
~/set
└─wifi              (level 2)
  └─scan            (level 3)
*/

String WIFI::set(Topic &topic) {

  if (topic.itemIs(3, "scan")) {
    return scanWifi();
  } else {
    return TOPIC_NO;
  }
}

//...............................................................................
//  WiFi Get
//...............................................................................
/*
~/get
└─wifi              (level 2)
  └─macAddress      (level 3)
  └─scanResult      (level 3)
*/

String WIFI::get(Topic &topic) {
  if (topic.itemIs(3, "macAddress")) {
    return macAddress();
  } else if (topic.itemIs(3, "scanResult")){
    return scanResult();
  } else {
    return TOPIC_NO;
  }
}

```

***

```c++
//...............................................................................
//  API
//...............................................................................

String Controller::call(Topic &topic) {

  // MQTT state information via API-call
  if (topic.modifyTopic(0) == "event/mqtt/connected"){
    if (topic.argIs(0, "1")){
      on_mqtt_connected();
    }else{
      on_mqtt_disconnected();
    }
  }

  // D("Controller: begin call");
  // set
  if (topic.itemIs(1, "set")) {
    if (topic.itemIs(2, "ffs")) {
      return ffs.set(topic);
    } else if (topic.itemIs(2, "clock")) {
      return clock.set(topic);
    } else if (topic.itemIs(2, "esp")) {
      return espTools.set(topic);
    } else if (topic.itemIs(2, "wifi")) {
      return wifi.set(topic);
    } else if (topic.itemIs(2, "device")) {
      return device.set(topic);
    } else {
      return TOPIC_NO;
    }
    // get
  } else if (topic.itemIs(1, "get")) {
    if (topic.itemIs(2, "ffs")) {
      return ffs.get(topic);
    } else if (topic.itemIs(2, "clock")) {
      return clock.get(topic);
    } else if (topic.itemIs(2, "esp")) {
      return espTools.get(topic);
    } else if (topic.itemIs(2, "wifi")) {
      return wifi.get(topic);
    } else if (topic.itemIs(2, "device")) {
      if(topic.itemIs(3, "version")) {
        return device.getVersion();
      } else if (topic.itemIs(3, "type")) {
        return device.getType();
      } else {
        return device.get(topic);
      }
    } else {
      return TOPIC_NO;
    }
  } else {
    return TOPIC_NO;
  }
  // D("Controller: end call");
}

```








[TOP](api#application-interface)

***

## MQTT
[2]: #mqtt

xx

[TOP](api#application-interface)

***

## WebIF
[3]: #webif

xx

[TOP](api#application-interface)

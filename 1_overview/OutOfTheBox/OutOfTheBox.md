<img src="./././_pics/OmniESP.png" width="60%" align="right"/>  
<br />
<br />
<br />
<br />
<br />
<br />
<br />

# **Out of the Box** <img
Flashen einer kompilierten Firmware
***

Wer nicht selber in die Programmierung einsteigen möchte, kann auch ohne Programmierkenntnisse ein bereits kompiliertes Device mit einem ESP-Flashtool in den ESP8266 einspielen.

1. [Download des Flashtools][1]  
2. [Auswahl der Firmwarefiles][2]
3. [Flashen der Firmwarefiles][3]
4. [erster Kontakt][4]

***

## **1. Download des Flashtools**
[1]: #1-download-des-flashtools

Zu einspielen der bereits kompilierten Firmware gibt es diverse ESP-Flashtools, hier wird das original Tool von ESPRESSIF genutzt.  

Das ESP-Flashtool (WIN) kann direkt bei [ESPRESSIF](https://www.espressif.com/en/support/download/other-tools) heruntergeladen werden.  
Es gibt noch diverse andere Flashtools, die alle ihren Zweck erfüllen.  
Ein [Python basiertes Tool](https://github.com/espressif/esptool) kann bei Git Hub herruntergeladen werden.

[TOP](OutOfTheBox#out-of-the-box)

***

## **2. Auswahl der Firmwarefiles**
[2]: #2-auswahl-der-firmwarefiles

Jedes im OmniESP-Repository vorhandene Device wird auch in kompilierter bereitgestellt. Hierzu gehören die Firmware `fimware.bin` und das Flash-File-System `spiffs.bin`.  
Die fertigen Files sind unter `_customDevice\DeviceName\firmware` abgelegt.

Diese Files können von dort aus mit dem Flashtool "out of the Box" in den ESP8266 übertragen werden.

[TOP](OutOfTheBox#out-of-the-box)

***

## **3. Flashen der Firmwarefiles**
[3]: #3-flashen-der-firmwarefiles

Das Tool braucht nach dem Download nicht installiert zu werden, das starten der `ESPFlashDownloadTool_v3.6.4.exe` reicht aus.
Im folgenden Dialog ist das `ESP8266 DownloadTool` auszuwählen.
Danach sind im sind im Flashtool die folgenden Einstellungen zu übernehmen und der Speicherort der beiden Firmwarefiles anzugeben. Die Einstellungen gelten für einen ESP8266 mit 4MB-Flashspeicher z.B. einem WEMOS D1 mini.

<a href="./1_overview/OutOfTheBox/_pics/FlashTool.PNG">
<img src="./1_overview/OutOfTheBox/_pics/FlashTool.PNG" width="70%"/></a>

[TOP](OutOfTheBox#out-of-the-box)

***

## **4. erster Kontakt**
[4]: #4-erster-kontakt

Da nach dem ersten Flashen keine gültige WLAN-SSID vorhanden ist öffnet das Device automatisch einen Accesspoint.  
Der Accesspoint ist unter der IP-Adresse `192.168.4.1` zu erreichen.

Weitere Informationen können dem Kapitel [Quick Start](quickStart#quickstart) entnommen werden.  

[TOP](OutOfTheBox#out-of-the-box)

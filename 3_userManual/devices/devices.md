<img src="././pics/OmniESP.png" width="60%" align="right"/>  
<br />
<br />
<br />
<br />
<br />
<br />
<br />

# **Übersicht der fertigen Devices**
***

[SWA1](1)  
[simpleSwitch](2)  
[lightSensor](3)  
[pressureSensor](4)  
[flora2](5)  
[drawerLight](6)  
[smartMeter](7)  

***

## SWA1
[1]: #swa1

<img src="pics/SWA1.jpg" width="50%" align="left"/>  
Der WiFi Smart Socket mit der Typenbezeichnung SWA1 wird immer mal wieder unter verschiedenen Marken von ostasiatischen Händlern zu Schnäppchenpreisen von unter 10 EUR vertrieben. Ab Werk ist das Gerät mit einer Firmware vorbelegt, die zwingend eine Registrierung beim Hersteller und die Nutzung von dessen Dienst erfordert. Das geht natürlich gar nicht.

Uns sind Varianten mit 1 MB und 2 MB Flash-Speicher bekannt (die 1-MB-Variante lässt sich mangels Speicher leider nicht per OmniESP-OTA aktualisieren). Das Gerät lässt sich leicht zerlegen und nach Auflöten einer Stiftleiste auf OmniESP flashen.

Der Schalter am Gerät schaltet es ein oder aus. Der Schalter kann auch verwendet werden, um das Gerät in den Konfigurationsmodus zu versetzen, d.h. um einen Access-Point zu öffnen und die Weboberfläche unter der IP-Adresse 192.168.4.1 verfügbar zu machen.

SWA1 kennt neben den standardmäßigen Topics folgende gerätespezifischen Topics:

Topic | Argumente | Bedeutung
-- | -- | --
tbd | tbd | tbd

Die Dokumentation zum Umbau befindet sich [bei den Quellen](https://github.com/Pfannex/OmniESP/tree/master/_customDevices/SWA1/doc).

[TOP](devices#Übersicht-der-fertigen-devices)
***

## simpleSwitch
[2]: #simpleswitch

simpleSwitch ist eine Firmware für einen smarten Schalter: über einen Schalter am Gerät kann ein Relais geschaltet werden. Eine LED signalisiert den Zustand. Dafür werden insgesamt drei GPIO-Pins des ESP8266 benötigt. Der Schalter kann auch verwendet werden, um das Gerät in den Konfigurationsmodus zu versetzen, d.h. um einen Access-Point zu öffnen und die Weboberfläche unter der IP-Adresse 192.168.4.1 verfügbar zu machen.

simpleSwitch kennt neben den standardmäßigen Topics folgende gerätespezifischen Topics:

Topic | Argumente | Bedeutung
-- | -- | --
tbd | tbd | tbd

Konfiguration...

[TOP](devices#Übersicht-der-fertigen-devices)
***

## lightSensor
[3]: #lightsensor

<img src="pics/BH1750.jpg" width="40%" align="left"/>

lightSensor ist eine Firmware, um damit die Beleuchtungsstärke in lux zu messen und zu übertragen. Dazu muss ein Sensor vom Typ BH1750 per I2C-Bus an den ESP8266 angeschlossen werden.

Topic | Argumente | Bedeutung
-- | -- | --
tbd | tbd | tbd

Konfiguration...

[TOP](devices#Übersicht-der-fertigen-devices)
***

## pressureSensor
[4]: #pressuresensor

<img src="pics/BPM280.jpg" width="30%" align="left"/>

pressureSensor ist eine Firmware, um damit den Luftdruck und die Temperatur zu messen und zu übertragen. Dazu muss ein Sensor vom Typ BPM280 per I2C-Bus an den ESP8266 angeschlossen werden.

Topic | Argumente | Bedeutung
-- | -- | --
tbd | tbd | tbd

Konfiguration...

[TOP](devices#Übersicht-der-fertigen-devices)
***

## flora2
[5]: #flora2

flora2 ist noch in Arbeit. Sie wird die Beleuchtungsstärke, den Luftdruck, die UV-A-Strahlung, den Füllstand einer Zisterne und die Bodenfeuchte messen und bis zu 8 Relais schalten können.

[TOP](devices#Übersicht-der-fertigen-devices)
***

## drawerLight
[6]: #drawerlight

drawerLight ist noch in Arbeit. Damit sollen Schubladen mit einer smarten Beleuchtung ausgestattet werden können.

[TOP](devices#Übersicht-der-fertigen-devices)
***

## smartMeter
[7]: #smartmeter

smartMeter ist nocht nicht entwickelt. Es ist die Firmware für eine smarte Steckdose analog zum SWA1, welche jedoch zusätzlich über eine hochpräzise Messung von Spannung, Strom, Wirk- und Blindleistung, Netzfrequenz, kumulierten Stromverbrauch und Kurvenform der Netzspannung verfügt. Dayu wird der Chip ADE7953 eingesetzt und das Gehäuse von einem SWA1 verwendet. Ein Vorläufer ist das [ADE7953_Breakoutboard](https://github.com/Pfannex/ADE7953_Breakoutboard).

[TOP](devices#Übersicht-der-fertigen-devices)

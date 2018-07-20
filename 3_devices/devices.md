<img src="././_pics/OmniESP.png" width="60%" align="right"/>  
<br />
<br />
<br />
<br />
<br />
<br />
<br />

# **Device-Dokumentation**

OmniESP stellt ein Framework für die Entwicklung der Firmware von verschiedenen
Geräten dar. Der Core von OmniESP braucht dabei nicht verändert zu werden.

Es muss lediglich im Ordner src/customDevice für das Gerät die von der
allgemeinen Geräteklasse Device abgeleitete Klasse customDevice auf den
speziellen Gerätetyp angepasst werden. Für einige Gerätetypen sind im Ordner
_customDevices bereits vorgefertige Klassen abgelegt.

Da häufig verschiedene Gerätetypen auf dieselben Hardwarekomponenten zugreifen,
z.B. digitale Eingänge und Ausgänge, Temperatur- und Drucksensoren, sind diese
als Klassen in separaten Modulen gekapselt. Eine Fülle von Modulen ist im
Ordner src/modules zur unmittelbaren Verwendung aus einer customDevice-Klasse
heraus hinterlegt.

[TOP](devices#device-dokumentation)

### Beispiel A
Im WebIF werden Änderungen vorgenommen, auch mehrere Felder auf einmal.
Mit "APPLY" werden die Configdaten in die Umgebungsvariable UND in das FFS übernommen.
Zur Aktivierung der neuen Konfiguration ist ein "RESTART" erforderlich.

Die Konfigurationdaten können über den kompletten JSON-File-String übertragen werden (optional).



***


Nehmen wir mal an, wir wollen die IP des MQTT-Brokers ändern.
Hierzu muss die neue IP in das FFS geschrieben werden und im Anschluss der MQTT-Client neu verbunden werden.

### Variante A:
Die API schreibt eigenständig die neue IP in das FFS und startet im Anschluss den MQTT-Client neu.
Einfach und effektiv, hat aber eine umfangreiche API zur Folge.

`API.set(Topic)  -> FSS&MQTT`

## Variante B:
Die MQTT-Class hat eine Funktion die die Änderungen der IP durchführt 
und eigenständig in das FFS schreibt und sich neu verbindet.
Jede Klasse könnte dann eine eigene interne API-Schnittstelle erhalten.
So bleibt das API schlank und die Funktionen werden dort geregelt wo sie hingehören.

`API.set(Topic)  -> MQTT.set(Topic) -> FFS`

## Variante C:
Die API gibt den Befehl an die MQTT-Klasse, die MQTT-Klasse führt die Änderungen im FFS über das API durch.
Damit wird die API zu einer Art Eventhändler.

`API.set(Topic)  -> MQTT.set(Topic) -> API.set(Topic) -> FFS.set(Topic)`


Bei den Varianten Class.set(Topic) wird das enpfangene und vorgefilterte Topic an die entsprechende Class zur Bearbeitung durchgereicht.




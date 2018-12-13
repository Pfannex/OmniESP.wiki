<img src="././pics/OmniESP.png" width="60%" align="right"/>  
<br />
<br />
<br />
<br />
<br />
<br />
<br />

# **Entwicklung eines Dashboards**

## Übersicht und Einleitung

Die erste Seite im Webinterface enthält neben Header, Footer und Frontend für API-Aufrufe einen frei konfigurierbaren Dashboard-Bereich.

Das Dashboard besteht aus Widgets, die sich auch gruppieren lassen. Jedes Widget kann einen API-Call erzeugen oder auf ein Event-Topic reagieren.

Die Widgets werden über JSON-notierte Objekte in `data/customDevice/dashboard.json` definiert.

***
### Dashboard Widgets  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [Aufbau][1]  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [group][2]  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [grid][3]  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [controlgroup][4]  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [text][5]  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [button][6]  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [checkbox][7]  
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- [slider][8]  

***

Hier ein Beispiel für ein so definiertes Dashboard:

```
[

  {
    "type": "group",
    "name": "group1",
    "caption": "Simple Switch Leitstand",
    "data": [
      {
        "type": "text",
        "name": "clock",
        "caption": "Time",
        "readonly": 1,
        "event": "~/event/clock/time",
        "inputtype": "datetime"
      },
      {
        "type": "checkbox",
        "name": "led",
        "readonly": 1,
        "caption": "LED",
        "event": "~/event/device/led"
      },
      {
        "type": "group",
        "name": "subgroup",
        "caption": "Power Control",
        "data": [
          {
            "type": "controlgroup",
            "name": "power",
            "caption": "Power",
            "action": "~/set/device/power",
            "event": "~/event/device/power",
            "data": [{
                "label": "Off",
                "value": 0
              },
              {
                "label": "On",
                "value": 1
              }
            ]
          },
          {
            "type": "button",
            "name": "toggle",
            "caption": "Toggle",
            "action": "~/set/device/toggle"
          }
        ]
      },
      {
        "type": "group",
        "name": "group3",
        "caption": "Group in a Group",
        "data": [
              {
                "type": "grid",
                "name": "grid1",
                "data": [
                  [
                    { "type": "text", "name":"g11", "readonly": 1, "event": "~/event/device/power", "prefix":"Voltage A: ", "suffix":" V" },
                    { "type": "text", "name":"g12", "readonly": 1, "event": "~/event/device/led" },
                    { "type": "text", "name":"g13", "readonly": 1, "event": "~/event/device/relay" }
                  ],
                  [
                    { "type": "text", "name":"g21", "readonly": 1, "event": "~/event/device/button/idle", "prefix":"idle is " },
                    { "type": "text", "name":"g22", "readonly": 1, "suffix":" V"  },
                    { "type": "text", "name":"g23", "readonly": 1, "event": "~/event/device/button/state", "suffix":" is the state" }
                  ]
                ]
              }
        ]
      }
    ]
  },
{
  "type": "group",
  "name": "group2",
  "caption": "more demos",
  "data": [
    {
      "type": "controlgroup",
      "name": "controlgroup1",
      "caption": "vertical controlgroup",
      "direction": "vertical",
      "action": "~/set/device/radio",
      "event": "~/event/device/radio",
      "data": [{
          "label": "element 1",
          "value": 1
        },
        {
          "label": "element 2",
          "value": 2
        }
      ]
    },
    {
      "type": "text",
      "name": "text1",
      "caption": "number input/output",
      "action": "~/set/device/number1",
      "event": "~/event/device/number1",
      "inputtype": "number"
    },
    {
      "type": "slider",
      "name": "slider1",
      "caption": "slider",
      "min": 0,
      "max": 99,
      "action": "~/set/device/brightness",
      "event": "~/event/device/brightness"
    },
    {
      "type": "checkbox",
      "name": "cb1",
      "caption": "checkbox",
      "action": "~/set/device/checker",
      "event": "~/event/device/checker"
    }
  ]
}

]

```
[TOP](dashboarddevelopment#entwicklung-eines-dashboards)

***

## Aufbau eines Widgets
[1]: #aufbau-eines-widgets

Widgets werden als Objekte `{ ... }` im JSON-Format notiert. Beispiel:

```json
    {
        "type": "text",
        "name": "clock",
        "caption": "Time",
        "readonly": 1,
        "event": "~/event/clock/time",
        "inputtype": "datetime"
    }
```

Das Dashboard ist ein JSON-Array `[ ... ]` von Widget-Objekten. Aus dieser Beschreibung generiert die Funktion `dashboardBuild()` in `html/dashboard.js` den HTML-Code des Widgets und hängt diesen an das HTML-Element mit der ID `dashboard` auf der Webseite in `html/ui.html` ein.

Die einzelnen Widgets werden durch die Funktion `dashboardGetWidget()` in HTML-Code gewandelt. Widgets haben im allgemeinen die folgenden Properties:

Property | Bedeutung
--|--
`type`|Typ des Widgets, z.B. `text` oder `slider`
`name`|beliebiger Name für das erzeugte HTML-Element, muss eindeutig im Dashboard sein
`action`|Topic für das set- oder get-Command, das bei Betätigung des Steuerelements ausgelöst wird (nur Widgets, die das unterstützen)
`event`|Topic des Events, auf welches das Steuerelement reagiert (nur Widgets, die das unterstützen)

Die ID oder IDs für das erzeugte HTML-Element wird bzw. werden aus dem `name`erzeugt.

[TOP](dashboarddevelopment#entwicklung-eines-dashboards)

***

# Liste aller Widgets

Es folgt eine Liste aller Widgets mit ihren speziellen Properties.

## group
[2]: #group

Gruppiert Widgets in eine Rubrik, die ein- und ausgeklappt werden kann. Verschachtelung möglich.

Property | Bedeutung
--|--
`type`|`group`
`caption`|Überschrift der Rubrik
`data`|Array `[ ... ]` der Widgets in der Gruppe

Keine `action`, kein `event`.

[TOP](dashboarddevelopment#entwicklung-eines-dashboards)

***
## grid
[3]: #grid

Formiert ein Raster von Widgets in Zeilen und Spalten. Verschachtelung möglich.

Property | Bedeutung
--|--
`type`|`grid`
`data`|Array von Arrays `[ [ ... ], [ ... ], ... ]` von Widgets im Raster. Jedes innere Array stellt eine Zeile dar.

Keine `action`, kein `event`.

[TOP](dashboarddevelopment#entwicklung-eines-dashboards)

***
## controlgroup
[4]: #controlgroup

Eine Gruppe von Radioknöpfen, von denen jeweils genau einer angeschaltet sein kann.

Property | Bedeutung
--|--
`type`|`controlgroup`
`direction`| Anordnung: `horizontal` (Vorgabe) oder `vertical`
`data`|Array von `[ { ... }, ... ]` von Objekten. Jedes Objekt ist stellt eine auswählbare Option mit den Properties `label` für die Beschriftung und `value` für den zurückgelieferten Wert dar.

Unterstützt `action` und `event`. Die Zuordnung zwischen Radioknopf und Argument von `action` bzw. `event` erfolgt über die Property `value`.

[TOP](dashboarddevelopment#entwicklung-eines-dashboards)

***
## text
[5]: #text

Textfeld für Anzeigen und/oder Eingaben.

Property | Bedeutung
--|--
`type`|`text`
`inputtype`|HTML-Eingabetyp, z.B. `text` oder `datetime`
`readonly`| `0` oder `1`, gibt an, ob das Textfeld nur Events anzeigt oder auch Eingaben erlaubt.
`prefix`| Text, der der Ausgabe vorangestellt wird
`suffix`| Text, der der Ausgabe angefügt wird

Unterstützt `action`, falls `readonly` auf `0` gesetzt ist; der eingegebene Wert wird als Argument des get- oder set-Commands versendet. Unterstützt `event`; das Argument des Events wird im Textfeld angezeigt.

[TOP](dashboarddevelopment#entwicklung-eines-dashboards)

***
## button
[6]: #button

Ein Taster zum Auslösen von Kommandos.

Property | Bedeutung
--|--
`type`|`button`

Löst bei Betätigung eine `action` aus. Benötigt das get- oder set-Command ein Argument, kann dieses in der `action`-Property mitgegeben werden. Kein `event`.

[TOP](dashboarddevelopment#entwicklung-eines-dashboards)

***
## checkbox
[7]: #checkbox

Eine Checkbox, die entweder ein oder aus sein kann.

Property | Bedeutung
--|--
`type`|`checkbox`
`readonly`| `0` oder `1`, gibt an, ob die Checkbox nur Events anzeigt oder auch Ein- und Ausschalten erlaubt.

Unterstützt `action`, falls `readonly` auf `0` gesetzt ist; als Argument des get- oder set-Commands wird `0` oder `1` versendet, je nachdem, ob die Checkbox aus- oder eingeschaltet wurde. Unterstützt `event`; die Checkbox wird aus- oder eingeschaltet, je nachdem, ob das Event `0` oder `1` als Argument enthält.

[TOP](dashboarddevelopment#entwicklung-eines-dashboards)

***
## slider
[8]: #slider


Schieberegler zum Setzen und/oder Anzeigen von Werten.

Property | Bedeutung
--|--
`type`|`slider`
`min`|Untere Grenze für die Einstellung/Anzeige
`max`|Obere Grenze für die Einstellung/Anzeige

Unterstützt `action` und `event`. Der eingestellte Wert wird als Argument empfangen bzw. versendet.

[TOP](dashboarddevelopment#entwicklung-eines-dashboards)

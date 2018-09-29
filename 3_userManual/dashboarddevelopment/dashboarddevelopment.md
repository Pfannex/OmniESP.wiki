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

## Widgets

### Aufbau eines Widgets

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

Die einzelnen Widgets werden durch die Funktion `dashboardGetWidget()` in HTML-Code gewandelt. Alle Widgets haben die folgenden verpflichtenden Properties:

Property | Bedeutung
--|--
type|Typ des Widgets, z.B. text oder slider
name|beliebiger Name für das erzeugte HTML-Element
id|ID für das erzeugte HTML-Element, muss eindeutig im Dashboard sein

### Liste aller Widgets

Es folgt eine Liste aller Widgets mit ihren speziellen Properties.

#### Group



[TOP](dashboarddevelopment#entwicklung-eines-dashboards)

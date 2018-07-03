#ToDo

- **Hardware**

- **Firmware**
  - alle Variablen in die customDevice/config.json aufnehmen
  - Clock: Zeitzone konfigurierbar machen
  - FTP-Server: falscher User oder falsches Passwort crasht ESP

- **API**
  - Abfrage von langen Strings (z.B. json.root) aus dem WebIF crasht. Zur Zeit sind API.last.CMD und API.LastResult disabled

- **UI**
  - API Call Abfrage rootString sporadisch Absturz ggf. json zu lang (sie API)
  - Abfrage ob AP UND STA auf OFF gesetzt werden!
  - Zugriff auf Websocket nur nach Authentisierung
  - nur SHA1 Hash des Passworts übertragen

- **Devices**
  - SimpleSwitch (auf Stand bringen)
  - DEMOS
    - DEMO_GPIO  (auf Stand bringen)
    - DEMO_I2C_OW  (auf Stand bringen)

- **Modules**
  - MCP23017
    - IRQ not working

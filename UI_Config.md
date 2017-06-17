- Device
  - device_name     | ESP_{chipID}
  - device_username | admin
  - device_password |admin
- WiFi
  - wifi | on | on/off
  - wifi_ssid
  - wifi_password
  - wifi_dhcp
  - 

|section	|subsection	 |id	         |name	         |default	 |description|
|:---	        |:---            |:---           |:---           |:---           |:---       |
|Device		|                |device_name	 |device_name	 |ESP_{chipID}   |           |
|	        |                |device_username|device_username|admin	         |           |
|	        ||device_password |device_password|admin	         |               |           |
|WiFi		|                |wifi	         |wifi	         |on	         |on|off     |
|	        |                |wifi_ssid	 |wifi_ssid	 |               |           |
|               |	         |wifi_password  |wifi_password	 |               |           |
|		| 		 |wifi_dhcp	 |wifi_dhcp	 |on	         |on|off     |
|		|                |wifi_ip	 |wifi_ip	 |	
|		|                |wifi_netmask	 |wifi_netmask	 |	
|		|                |wifi_gateway	 |wifi_gateway	 |	
|LAN		|                |lan	         |lan	         |off	         |on|off
|		||lan_dhcp	|lan_dhcp	|on	|on|off
|		||lan_ip	|lan_ip		
|		||lan_netmask	|lan_netmask		
|		||lan_gateway	|lan_gateway		
|Network Time		||ntp	|ntp	|off	|on|off
|		||ntp_serverip	|ntp_serverip		
|OTA Update	|Local Update	|update_localpath	|update_localpath		
|	|Remote Update	|update_auto	|update_auto	|off	|on|off
|		||update_ip	|update_ip		
|		||update_remoteurl	|update_remoteurl		|URL with JSON data on available version
|MQTT		||mqtt	|mqtt	|off	|on|off
|		||mqtt_ip	|mqtt_ip		
|		||mqtt_port	|mqtt_port	|1883	
|		||mqtt_username	|mqtt_username		
|		||mqtt_password	|mqtt_password		

Beispiel:

Setzen eines Wertes im Config-File: `"Node52/set/ffs/cfg/item/webUser , newUserName"`  
Setzen des root-Strings im Config-File: `"Node52/set/ffs/cfg/root , {jsonString}"`  
Abfrage der Systemzeit: `"Node52/get/sysUtils/clock/time"`  
Abfrage des root-Strings des Config-Files: `"Node52/get/cfg/root"` 


***

# ffs/set
```c++
ffs  
  └─fileObject  
      ├─loadFile  
      ├─saveFile  
      ├─root          [jsonString]    RW  
      └─item  
          └─itemName  [value]         RW  
```
# ffs/get
```c++
ffs
  └─fileObject
     ├─filePath     R
     ├─size         R
     ├─itemsCount   R
     ├─type         R
     ├─root         RW
     └─Item
         └─ItemName RW
```

# sysUtils/set
```c++
sysUtils
  ├──esp
  │   └─restart
  └─clock
      └─forceNTP
```

# sysUtils/get
```c++
sysUtils
  ├──esp
  │   └─freeHeapSize
  └─clock
      ├─root
      ├─time
      ├─date
      ├─dateTime
      └─dateTime_ms
```




De Python library kan gebruikt worden voor bijvoorbeeld een Raspberry Pi,
het is 1 bestand.  

### **addReading(id, value)**  
Voegt een meting toe aan de database.
`id` is het ID van de sensor.
`value` is de gemeten waarde.

### **getReading(id)**  
Haalt de meest recente meting van een sensor op uit de database.
`id` is het ID van de sensor.
Retourneerd een integer.

### `ip`  
het IP addres van de server.
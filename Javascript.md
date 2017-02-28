De Javascript library/API zorgt ervoor dat je makkelijk Smartschool in je website kunt implementeren.
# Classes #
## Sensor #
De sensor class gebruik je om een sensor te definieren.
### Velden #
* **id** type: `Number`  
Het ID van een sensor is uniek, elke sensor heeft zijn eigen ID.
Het ID hoef je zelf niet in te stellen,  
dat gebeurt automatisch als de sensor aan de database wordt toegevoegd.  
* **reading** type: `SmSc.Reading`  
De huidige waarde van de sensor, deze is van het type `SmSc.Reading`,
als je hem set als number, dan wordt een reading met die waarde toegevoegd.  
dus; `sensor.reading = 10;` is hetzelfde als `sensor.reading = new SmSc.Reading(sensor, 10, null);`  
* **location** type: `String`  
De locatie van de sensor.  

### Methodes #
* `insert(callback)` returns:`null`  
Voegt de sensor aan de database toe en stelt het ID in.  
**Argumenten**  
**callback** type:`Function`  
De callback wordt uitgevoerd zodra de HTTP-request voltooid is.  
De callback krijgt twee argumenten aangegeven `sensor` en `error`.  
Callback is niet verplicht.  

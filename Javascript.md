De Javascript library/API zorgt ervoor dat je makkelijk Smartschool in je website kunt implementeren.
# Classes #
## SmSc.Sensor #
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
* `insert(callback)`  
Voegt de sensor aan de database toe en stelt het ID in.  
**Argumenten**  
**callback** type:`Function`  
De callback wordt uitgevoerd zodra de HTTP-request voltooid is.  
De callback krijgt twee argumenten aangegeven `sensor` en `error`.  
Callback is niet verplicht.  

### Voorbeeld  
```javascript
// Maak een nieuwe sensor
var sensor = new SmSc.Sensor(null, 'school', 'thermometer');

// Voeg de sensor aan de database toe
sensor.Insert();
```
## SmSc.Reading  
De reading class gebruik je om nieuwe readings aan te maken, deze class is meestal niet nodig.  
### Velden  
* **sensor** type: `SmSc.Sensor`  
De sensor waar deze reading bij behoort.  
* **value** type: `Number`  
De meting die deze reading aangeeft.  
* **dateTime** type: `Number`  
De UNIX tijdstempel voor het moment dat deze meting is genomen.  

### Methodes #
* `insert(callback)`
Voegt de reading aan de database toe en stelt de tijdstempel in.  
**Argumenten**  
**callback** type:`Function`  
De callback wordt uitgevoerd zodra de HTTP-request voltooid is.  
De callback krijgt twee argumenten aangegeven `reading` en `error`.  
Callback is niet verplicht.  

### Voorbeeld  
```javascript
// 'sensor' is de sensor uit het vorige voorbeeld
// Stel de meting van de sensor in
sensor.reading = 3;
```

## SmSc.Credentials  
De credentials class wordt gebruikt voor authenticatie,
dit wordt grotendeels automatisch gedaan.
Je hoeft alleen `SmSc.credentials` in te stellen.

### Velden  
* **username** type: `String`  
De gebruikersnaam van de gebruiker.
* **password** type: `String`  
Het wachtwoord van de gebruiker.
* **role** type: `String`  
De rol van de gebruiker.

### Methodes  
* **verify**  
Verifieer het wachtwoord en stel de rol van de gebruiker in.
**Argumenten**  
**callback** type:`Function`  
De callback wordt uitgevoerd zodra de HTTP-request voltooid is.  
De callback krijgt twee argumenten aangegeven `valid` en `error`.  
Callback is niet verplicht.  

### Voorbeeld
```javascript
// Maak een nieuwe set logingegevens
var credentials = new SmSc.Credentials('baconman', 'ILikeBacon');

// Controlleer het wachtwoord
credentials.Verify(function(valid, err) {
    // Zet in de console of het wachtwoord klopt
    console.log(valid);
})
```  

# Methodes #
## getSensors(callback)  
Haal een lijst met alle sensoren op uit de database.
Callback krijgt twee argumenten, `sensors` en `error`.

# Velden #
## SmSc.url type: `String`  
De URL van de server.

## SmSc.credentials type: `SmSc.Credentials`  
De logingegevens van de gebruiker.  
__Pas op! De naam is hoofdletter gevoelig!  
`SmSc.credentials` is anders dan `SmSc.Credentials`!__

## SmSc.displayTypes type: `Object`  
De display types, zie [deze pagina](https://github.com/Lyceumlab/smartschool/wiki/Datatypes).  
Als je nieuwe types wil toevoegen, voeg dan een functie aan `SmSc.displayTypes` toe.  
### Voorbeeld
```javascript
SmSc.displayTypes.timer = function(sensor) {
return new Date(sensor.reading.value * 1000);
}
```
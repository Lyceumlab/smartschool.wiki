Alle metingen worden als integers opgeslagen in de database, maar ze worden niet allemaal op dezelfde manier weergegeven op de webpagina, als het datatype niet herkent wordt, dan wordt de waarde in integers weergegeven.

* `thermometer`  

```mathematica
value / 10
```

* `lock`  

Case | Outcome
--- | ---
`value > 0` | 🔒 
`not value > 0` | 🔓 

* `barometer`  

```mathematica
value / 10
```
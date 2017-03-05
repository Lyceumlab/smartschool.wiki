# Server  
## Benodigdheden
* Appache web server
* PHP 7 of hoger
* MySQL

### Optioneel
* PhpMyAdmin

## Installatie
1. Download het bestand `server.zip` uit de nieuwste release.
[zie releases](https://github.com/Lyceumlab/smartschool/releases)
2. Open het zip bestand.
3. Pak de inhoud van de map `smartschool-release` uit in de map waar je Smartschool wil installeren.
4. Maak de database `smartschool` aan.
5. Maak de tabel `sensors` aan.
6. Voeg de kolom `id` toe aan `sensors` met het type `int` en auto-increment.  
Voeg de kolom `sensorType` toe aan `sensors` met het type `text`.  
Voeg de kolom `location` toe aan `sensors` met het type `text`.
7. Maak de tabel `readings` aan.
8. Voeg de kolom `id` toe aan `readings` met het type `int`.  
Voeg de kolom `reading` toe aan `readings` met het type `int`.  
Voeg de kolom `datetime` toe aan `readings` met het type `int`.
9. Maak de tabel `users` aan.
10. Voeg de kolom `username` toe aan `users` met het type `text` stel deze kolom als primary index in.  
Voeg de kolom `hash` toe aan `users` met het type `text`.  
Voeg de kolom `role` toe aan `users` met het type `text`.
11. Maak de tabel `roles` aan.
12. Voeg de kolom `name` toe aan `roles` met het type `text`.  
Voeg de kolom `level` toe aan `roles` met het type `int`.
13. Voeg een nieuwe rij toe aan `roles` met `name` als `admin` en `level` als `0`.
14. Maak de tabel `controls` aan.
15. Voeg de kolom `id` toe aan `controls` met het type `int` en auto-increment.  
Voeg de kolom `type` toe aan `controls` met het type `text`.  
Voeg de kolom `location` toe aan `controls` met het type `text`.  
Voeg de kolom `ip` toe aan `controls` met het type `text`.
16. Maak de tabel `states` aan.
17. Voeg de kolom `id` toe aan `states` met het type `int`.  
Voeg de kolom `state` toe aan `states` met het type `int`.
Voeg de kolom `datetime` toe aan `states` met het type `int`.
18. Zorg ervoor dat in je database de gebruiker `root` geen wachtwoord heeft.
19. Ga naar de webpagina van Smartschool.
20. Registreer een nieuwe gebruiker.
21. Ga naar phpmyadmin.
22. In de tabel `users` stel je eigen rol in als `admin`.
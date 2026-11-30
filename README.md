#1. Inleiding

In dit project bouwen we een zelfrijdende auto met behulp van een Arduino. De Arduino vormt het brein van de auto en stuurt de motoren aan. Door de verschillende onderdelen correct te monteren en aan te sluiten, maken we een auto die zelfstandig kan rijden.

In deze handleiding leggen we stap voor stap uit hoe je de auto opbouwt. De handleiding is bedoeld voor mensen die nog nooit met Arduino of een zelfrijdende auto hebben gewerkt.

2. Benodigdheden
Voor het bouwen van de auto heb je de volgende onderdelen nodig:

Arduino
Autochassis (onderstel van de auto)
Twee wielen
DC-motor(en)
H-brug (motor driver)
Batterijen
Batterijhouder
Verbindingsdraden (jumper wires)
Schroeven en bevestigingsmateriaal
USB-kabel voor de Arduino
Computer met Arduino IDE
3. Stappenplan
Stap 1 – De Arduino-code maken
Voordat we de auto kunnen laten rijden, moeten we de Arduino programmeren.

Open de Arduino IDE op je computer.
Sluit de Arduino met een USB-kabel aan op je computer.
Open een nieuw Arduino-project.
Schrijf de code die nodig is om de motoren aan te sturen.
Controleer of de juiste Arduino geselecteerd is bij 'Tools'.
Selecteer de juiste COM-poort.
Klik op 'Verify' om te controleren of de code fouten bevat.
Upload de code naar de Arduino.
Controle: Als de code zonder fouten wordt geüpload, is de Arduino klaar om de instructies uit te voeren.

Stap 2 – De Arduino op de auto aansluiten
Nu gaan we de Arduino op het chassis van de auto bevestigen.

Neem het chassis van de auto.
Zoek een geschikte plaats waar de Arduino kan worden bevestigd.
Plaats de Arduino op deze plaats.
Bevestig de Arduino stevig met geschikt bevestigingsmateriaal.
Zorg ervoor dat de USB-aansluiting bereikbaar blijft.
Controleer of de Arduino niet loszit.
Zorg ervoor dat er geen metalen onderdelen tegen de elektronische aansluitingen komen.
Controle: De Arduino zit stevig op het chassis en de aansluitingen zijn bereikbaar.

#Stap 3 – Het tweede wiel aansluiten
Nu zorgen we ervoor dat de auto twee aangedreven wielen heeft.

Neem het tweede wiel en de bijbehorende motor.
Controleer of de motor stevig op het chassis bevestigd is.
Plaats het wiel op de motoras.
Bevestig het wiel volgens de bevestigingsmethode van de motor.
Controleer of het wiel niet loskomt.
Controleer of beide wielen vrij kunnen draaien wanneer de motoren niet worden aangestuurd.
Controle: Beide wielen zijn correct gemonteerd en kunnen vrij draaien.

Stap 4 – Alle batterijen toevoegen
De batterijen zorgen voor de elektrische voeding van de auto.

Neem de batterijhouder.
Controleer hoeveel batterijen erin moeten.
Controleer de plus- en mintekens in de batterijhouder.
Plaats de batterijen volgens de aangegeven polariteit.
Controleer of alle batterijen correct geplaatst zijn.
Laat de batterijhouder voorlopig losgekoppeld van de elektronica totdat alle bedrading gecontroleerd is.
Controle: Alle batterijen zitten correct in de batterijhouder.

Stap 5 – De H-brug verbinden
De H-brug is een motorsturing. Hiermee kan de Arduino de motoren aansturen.

Zoek de H-brug op.
Bekijk de aansluitingen op de H-brug.
Zoek de aansluitingen voor de motoren.
Zoek de aansluitingen voor de Arduino-besturing.
Zoek de voedingsaansluitingen.
Verbind de motoren en de Arduino volgens het aansluitschema van de gebruikte H-brug.
Controleer of de positieve en negatieve voedingsaansluitingen correct zitten.
Controleer alle draden voordat je de batterijvoeding aansluit.
Controle: Alle verbindingen zitten op de juiste plaats en er zijn geen losse draden.

Stap 6 – De auto voorbereiden
Nu controleren we of de volledige auto mechanisch klaar is.

Neem het chassis met de gemonteerde onderdelen.
Controleer of de Arduino stevig vastzit.
Controleer of beide wielen goed bevestigd zijn.
Controleer of de motoren niet loszitten.
Controleer of de H-brug stevig bevestigd is.
Zorg ervoor dat de bedrading niet tussen de wielen kan komen.
Controleer of de batterijhouder goed bevestigd is.
Controle: Alle onderdelen zitten stevig vast en niets kan de beweging van de wielen hinderen.

Stap 7 – De wielen vastmaken
Als laatste controleren en bevestigen we de wielen.

Controleer of beide wielen op de juiste motoras zitten.
Bevestig de wielen met het bijbehorende bevestigingsmateriaal.
Draai de bevestigingen voldoende vast volgens de instructies van de onderdelen.
Controleer of de wielen recht staan.
Draai de wielen voorzichtig met de hand om te controleren of ze niet vastlopen.
Controle: De wielen zitten stevig vast en kunnen vrij bewegen.

4. Eindcontrole
Voordat we de auto testen, controleren we alles nog een laatste keer.


Arduino is correct bevestigd.

Arduino-code is geüpload.

Beide wielen zijn gemonteerd.

Motoren zijn correct aangesloten.

H-brug is aangesloten.

Batterijen zijn correct geplaatst.

Alle elektrische verbindingen zijn gecontroleerd.

Geen enkele draad kan tussen de wielen komen.
Schakel de voeding pas in nadat alle aansluitingen gecontroleerd zijn.

5. Testen van de auto
Zet de auto op een vrije, vlakke ondergrond.
Zorg ervoor dat niemand de draaiende wielen aanraakt.
Schakel de voeding in.
Controleer of de Arduino opstart.
Test de motoren eerst op lage snelheid en controleer of ze in de juiste richting draaien.
Schakel de voeding uit als een motor verkeerd draait of als er iets abnormaals gebeurt.
Controleer de aansluitingen voordat je opnieuw test.
6. Besluit
Na het uitvoeren van alle stappen is de basis van de zelfrijdende auto opgebouwd. De Arduino kan via de H-brug de motoren aansturen.




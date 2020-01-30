# Algemeen

Ovmlog is een systeem voor het loggen van incidenten, werkzaamheden en incidenten in een verkeerscentrale. Het is oorspronkelijke ontwikkeld door Gemeente Den Haag voor gebruik in de eigen verkeerscentrale. Het systeem is ontworpen om gezamenlijk gebruikt te worden door wegverkeersleiders en operationeel verkeerskundigen als een gedeelde kennisbank.

# Hoofdscherm
Het hoofdscherm biedt een overzicht van alle actuele incidenten, actuele wegwerkzaamheden en evenementen, en geplande wegwerkzaamheden en evenementen. Hierdoor is in één oogopslag duidelijk wat er op dit moment gaande is en wat er binnenkort aan staat te komen. De lijsten met wegwerkzaamheden en evenementen fungeren gelijktijdig als tracker voor de scenarioworkflow. Vanuit de hoofdpagina is door te klikken naar de historie van de verschillende onderdelen.

## Actuele incidenten
Incidenten zijn actueel zolang ze niet zijn gesloten. Gesloten incidenten worden niet op de hoofdpagina weergegeven. Van openstaande incidenten is direct de locatie en de vastgelegde informatie zichtbaar. Door op een incident te klikken wordt de incident-bewerk weergave geopend waarbij nieuwe informatie aan het incident kan worden toegevoegd of bestaande informatie gewijzigd.

## Actuele werkzaamheden en evenementen
Dit zijn werkzaamheden en evenementen waarvan de startdatum in het verleden ligt en de einddatum in de toekomst.

Er zijn de volgende kolommen:
* type (weergegeven met een pictogram)
* startdatum en -tijd
* einddatum en -tijd
* locatie werkzaamheden of naam project/evenement (locatie wordt weergegeven als geen naam is opgegeven); door hier op te klikken wordt de detailpagina van het item weergegeven.
* reserve; als het een reserve-periode betreft wordt "ja" weergegeven, anders blijft het veld leeg.
* scenario; status van de scenarioworkflow

Op basis van de scenarioworkflow worden rijen in een afwijkende kleur weergegeven:
* lichter gekleurd als geen scenario wordt ingezet
* met een lichtrode achtergrond als de scenarioworkflow niet compleet is

## Toekomstige werkzaamheden en evenementen
Dit zijn werkzaamheden en evenementen waarvan de startdatum in de toekomst ligt.

Voor de weergegeven kolommen geldt hetzelfde als bij actuele werkzaamheden en evenementen. Er is nog een derde afwijkende rijkleur:
* met een lichtgrijze achtergrond als de begindatum en -tijd binnen twee weken vanaf nu ligt
* de lichtrode achtergrond voor incomplete scenarioworkflow geldt alleen voor begindatums en -tijden binnen twee weken vanaf nu.

# Detailpagina werkzaamheden en evenementen
De detailpagina is in lees- en bewerkmodus vrijwel gelijk. Standaard wordt na het doorklikken op een item eerst de leesmodus getoond. Hier bestaat een link om de bewerkmodus te openen en een link om het item te dupliceren.

Velden (standaardwaarde geldt alleen bij nieuwe items):
* Type: werkzaamheden of evenement. Standaard werkzaamheden.
* Datumtijd van: met kalenderselectie. Tijd is standaard 21:00 uur.
* Datumtijd tot: met kalenderselectie. Tijd is standaard 06:00 uur.
* Reserve nee/ja. Standaard nee.
* Wegnummer
* Locatie
* Naam
* Scenario status: dropdown. Standaard ntb.
* Scenario naam
* Beschrijving (tekstvak)

## Speciale features
* Wanneer een numerieke waarde wordt ingevuld als scenarionaam, wordt een scenario-id uit de scenariobrowser verondersteld en wordt het nummer in de leesmodus als link naar het scenario met dat id in de scenariobrowser weergegeven.
* Knop _opslaan en ga verder_ slaat het huidige item op en maakt een nieuw item in bewerkmodus met de informatie van het vorige aangemaakte item alvast ingevuld.
* In de bewerkmodus wordt een verklaring van de scenariostatus weergegeven.
* Er wordt gelogd en weergegeven welke gebruiker een item heeft aangemaakt en (als dit afwijkt) welke gebruiker het item voor het laatst gewijzigd heeft.

## Verklaring scenario status:
### Fase 1
* Nieuw 	= er moet een nieuw scenario gemaakt worden
* Hergebruik 	= er is al een scenario in de scenariobrowser dat misschien nog een beetje aangepast moet worden
* Nee 	= er is geen scenario nodig
* Reserve 	= Een reserve-datum
* Ntb 	= nader te bepalen of een scenario nodig is, alleen als je het echt niet weet
### Fase 2
* Voorbereid 	= Een scenario is voorbereid in de scenariobrowser, maar staat nog niet in MM
### Fase 3
* Geprogrammeerd 	= Staat gereed in MM om geactiveerd te worden
### Fase 4
* Geactiveerd 	= Is geactiveerd in MM
* DVM-exchange 	= Staat in MM en DVM-Exchange service is beschikbaar gesteld aan RWS om ingezet te worden door RWS
* PZH-Deelscenario	= Deelscenario voor PZH. Staat in MM en kan door PZH ingezet worden
* Handmatig 	= Staat in MM en wordt handmatig door WVL in/uitgeschakeld

## Wensen
* Scenarionaam aan scenariobrowser linken op basis van naam. Hiervoor kan de open data API van de scenariobrowser gebruikt worden om eerst te matchen op scenarionaam en in tweede instantie op schakelingnaam.
* Kunnen toevoegen van bijlagen aan items.
* Bijhouden van volledige wijzigingsgeschiedenis van een item.

# KCE printweergave
Vanuit het hoofdscherm is de optie "KCE printweergave" beschikbaar. Met dit onderdeel kan een overzicht worden gegenereerd dat gebruikt wordt voor evaluatie-overleggen. Standaard wordt twee weken terug en twee weken vooruit gekeken, maar begin- en einddatums voor terugkijken en voor vooruitkijken zijn instelbaar. De uitvoer is printvriendelijk en bevat de volgende onderdelen:
* Lijst incidenten afgelopen periode, met de volgende kolommen
    * datum
    * tijd
    * wegnummer - locatie
    * scenario: naam van scenario of "maatwerk" wanneer een vinkje is gezet
    * evaluatie: "ja" wanneer een vinkje is gezet, anders leeg
* Details incidenten: per incident waarvoor "maatwerk" of "evaluatie" is aangevinkt in de afgelopen periode, een uitdraai van de detailweergave van deze incidenten.
    * De weergave is hetzelfde als de weergave van de detailpagina van een incident in leesmodus.
* Lijst werkzaamheden/evenementen afgelopen periode.
    * Inhoud lijst is op basis van geselecteerde periode, waarbij getoond worden de werkzaamheden/evenementen met een einddatum in de terugkijkperiode.
    * De weergave is hetzelfde als op de hoofdpagina.
* Lijst werkzaamheden/evenementen aankomende periode.
    * Inhoud lijst is op basis van geselecteerde periode, waarbij getoond worden de werkzaamheden/evenementen die in looptijd op enige manier overlappen met de vooruitkijkperiode.
    * De weergave is hetzelfde als op de hoofdpagina.
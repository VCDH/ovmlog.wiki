# Algemeen
Ovmlog is een systeem voor het loggen van incidenten, werkzaamheden en incidenten in een verkeerscentrale. Het is oorspronkelijke ontwikkeld door Gemeente Den Haag voor gebruik in de eigen verkeerscentrale. Het systeem is ontworpen om gezamenlijk gebruikt te worden door wegverkeersleiders en operationeel verkeerskundigen als een gedeeld informatiesysteem.

# Hoofdscherm
Het hoofdscherm biedt een overzicht van alle actuele incidenten, actuele wegwerkzaamheden en evenementen, en geplande wegwerkzaamheden en evenementen. Hierdoor is in één oogopslag duidelijk wat er op dit moment gaande is en wat er binnenkort aan staat te komen. De lijsten met wegwerkzaamheden en evenementen fungeren gelijktijdig als tracker voor de scenarioworkflow. Vanuit de hoofdpagina is door te klikken naar de historie van de verschillende onderdelen.

## OVK van Dienst en Piket
Bovenaan het hoofdscherm staan twee vrij in te vullen velden: OVK van Dienst en Piket. Hierin kan de wegverkeersleider aangeven wie (naam) vandaag beschikbaar zijn als OVK van Dienst en wie beschikbaar is voor Piket. De velden worden bij wisseling van de dag automatisch leeg gemaakt.

## Daglogging
De daglogging is bedoeld voor het vastleggen van bijzonderheden gedurende de dag die niet gerelateerd zijn aan een incident (hiervoor wordt de incident logging gebruikt, zie de volgende alinea). De daglogging wordt gevuld door het invoeren van een vrije tekstregel. Bij iedere logregel wordt automatisch het huidige tijdstip gelogd. Dit tijdstip is voor het opslaan van de logregel handmatig te wijzigen. Bij iedere logregel wordt de naam van de gebruiker vastgelegd die de logregel heeft opgeslagen. Op het hoofdscherm worden standaard de vijf meest recente logregels getoond, aangevuld met logregels die door de gebruiker zijn vastgezet. Voordat een logregel wordt opgeslagen, kan worden aangegeven dat deze meteen moet worden vastgezet. 

## Actuele incidenten
Incidenten zijn actueel zolang ze niet zijn gesloten. Gesloten incidenten worden niet op de hoofdpagina weergegeven. Van openstaande incidenten is direct de datum, locatie en de vastgelegde informatie met bijbehorende tijdstippen zichtbaar. Door op een incident te klikken wordt de incident-bewerk weergave geopend waarbij nieuwe informatie aan het incident kan worden toegevoegd of bestaande informatie gewijzigd. Op de hoofdpagina is een link om een nieuw incident aan te maken.

## Actuele werkzaamheden en evenementen
Dit zijn werkzaamheden en evenementen waarvan de startdatum in het verleden ligt en de einddatum in de toekomst.

Er zijn de volgende kolommen:
* type (weergegeven met een pictogram)
* startdatum en -tijd
* einddatum en -tijd
* locatie werkzaamheden of naam project/evenement (locatie wordt weergegeven als geen naam is opgegeven); door hier op te klikken wordt de detailpagina van het item weergegeven.
* toegewezen aan; geeft bij wie dit item in behandeling is.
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

Op de hoofdpagina is een link om een nieuw wegwerkzaamheid/evenement toe te voegen.

# Detailpagina incidenten
De detailpagina is in lees- en bewerkmodus vrijwel gelijk. Bij doorklikken vanuit een openstaand incident wordt standaard de bewerkmodus geopend. Een gesloten incident opent in leesmodus. In leesmodus bestaat een link om de bewerkmodus te openen.

Algemene velden (standaardwaarde geldt alleen bij nieuwe items):
* Datum (standaard: huidige datum)
* Wegnummer
* Scenario
* Locatie
* Checkbox maatwerk
* Checkbox evaluatie
* Checkbox regelaanpak

Vervolgens zijn er een set velden die zich steeds herhalen, om meerdere tijdstippen en meerdere acties die bij een incident horen vast te leggen:
* Tijd (standaard: huidige tijd)
* Beschrijving; multiline tekstvak
* Gesproken met

Bij een nieuw incident is één set herhaalvelden aanwezig. Er is een knop om steeds een extra set velden toe te voegen. Bij het openen van een openstaand incident wordt automatisch één nieuwe set herhaalvelden toegevoegd.

Er is verder een checkbox om het incident te sluiten. Het tijdstip van sluiten wordt hierbij geregistreerd. Er bestaat de mogelijkheid om een gesloten incident te heropenen. Een gesloten incident kan worden bewerkt zonder het te hoeven heropenen.

Verborgen features:
* Wegnummer, scenario en gesproken met beschikken over autocomplete suggesties die gevoed worden vanuit de database.
* Bij het aanklikken van de checkbox maatwerk, vervalt de mogelijkheid tot het invullen van een scenarionaam en wordt de niet-bewerkbare tekst "maatwerk" weergegeven in het scenarioveld.
* Datum en tijd zijn volledig vrij aanpasbaar. Vooral voor de tijdvelden is dit belangrijk, omdat loggen moet wachten tot na de inzet van verkeersmanagementmaatregelen.

## Wensen
* Kunnen bijvoegen van bijlagen aan incidenten
* Kunnen invoegen van inline afbeeldingen in de beschrijving-velden. Er moet geplakt kunnen worden vanaf het klembord en geselecteerd vanuit een bestand.
* Support voor incidenten die over de daggrens heen gaan. Nu wordt geen datum geregistreerd bij iedere beschrijving, waardoor in voorkomende gevallen niet juist gesorteerd kan worden. Sorteren op volgorde van invoeren is onjuist, omdat altijd een tussenliggend tijdstip ingevoegd moet kunnen worden.
* Het veld Gesproken met moet eigenlijk "informatiebron" heten.

# Historie daglogging
Van de daglogging is een historisch overzicht opvraagbaar. Hierbij worden per dag de logregels van die dag getoond. De inhoud van logregels kan door alle gebruikers worden gewijzigd. Het tijdstip en de gebruiker die de logregel heeft aangemaakt kunnen niet worden gewijzigd. Tevens kunnen logregels worden vastgemaakt en/of worden gemarkeerd voor evaluatie. Logregels die worden vastgemaakt worden altijd op de hoofdpagina getoond. Vastgezette logregels kunnen vanaf de hoofdpagina worden losgemaakt. Logregels die gemarkeerd worden voor evaluatie, worden automatisch opgenomen in de KCE printweergave.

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
* Toegewezen aan: dropdown met alle gebruikers, standaard is de eigen gebruikersnaam geselecteerd.

## Speciale features
* Wanneer een numerieke waarde wordt ingevuld als scenarionaam, wordt een scenario-id uit de scenariobrowser verondersteld en wordt het nummer in de leesmodus als link naar het scenario met dat id in de scenariobrowser weergegeven.
* Knop _opslaan en ga verder_ slaat het huidige item op en maakt een nieuw item in bewerkmodus met de informatie van het vorige aangemaakte item alvast ingevuld.
* In de bewerkmodus wordt een verklaring van de scenariostatus weergegeven.
* Er wordt gelogd en weergegeven welke gebruiker een item heeft aangemaakt en (als dit afwijkt) welke gebruiker het item voor het laatst gewijzigd heeft.
* Het is mogelijk om werkzaamheden of een evenement op te slaan zonder begin- en einddatum, omdat deze niet altijd bekend is. Items zonder datum worden op de hoofdpagina bovenaan de lijst weergegeven en in de KCE printweergave aan het eind van de lijst voor de aankomende periode.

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
* Voor evaluatie gemarkeerde regels uit de daglogging van de afgelopen periode.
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

# Wensen voor doorontwikkeling
Grootste behoefte voor doorontwikkeling is zogenaamde "monitoringsverzoeken". Dit zijn verzoeken van collega's aan wegverkeersleiders om specifieke situaties in de gaten te houden voor een bepaalde periode. Hiervoor bestaan de volgende ideeën over hoe het ongeveer zou moeten werken. Een monitoringsverzoek kan worden aangemaakt waarbij een begin- en eindtijdstip wordt opgegeven. Alleen binnen deze periode is het verzoek zichtbaar op de hoofdpagina. Op de hoofdpagina wordt om clutter te voorkomen alleen de titel van het verzoek weergegeven. Door hier op te klikken wordt de detailpagina van het monitoringsverzoek geopend. Hierop is een specifieke omschrijving van het monitoringsverzoek zichtbaar. Verder werkt het zoals de herhaalvelden van een incident. Bij het openen van een openstaand monitoringsverzoek wordt een nieuwe set velden gegeven met datumtijd (standaard ingevuld) een vrij in te vullen tekstvak (met mogelijkheid tot inline afbeeldingen en bijlagen) en een veld informatiebron.
Om het helemaal fancy te maken moet een monitoringsverzoek door instelbare e-mailontvangers gemonitord kunnen worden, d.w.z. een email kunnen ontvangen zodra een nieuwe entry aan een monitoringsverzoek is toegevoegd, een daily digest er van kunnen ontvangen en/of een volledig afschrift kunnen ontvangen zodra het monitoringsverzoek afloop.
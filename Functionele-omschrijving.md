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
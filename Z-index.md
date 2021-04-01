# Z-index

## Wat en waarom
Z-index is een handige truc. Het wordt veel gebruikt tijdens het maken van websites, omdat het een sterke en solide methode is. Z-index geeft eigenlijk een laag aan een element. Een element met een hogere z-index staat hoger op een website dan een element met een lage z-index. Deze sterke property wordt veel gebruikt bij navigatiebalken, knoppen die over teksten moeten hoveren, en andere gave layouts waar gebruik wordt gemaakt van veel overflowing.

## Het probleem van z-index
Z-index wordt veel gebruikt, maar daar zit ook meteen het probleem in. Wanneer je veel elementen hebt die een z-index bevatten kan een project al snel onoverzichtelijk worden. Wanneer je een element wilt toevoegen wordt het gokken naar een passende z-index, want het moet onder de navigatie komen te staan maar boven die mooie afbeelding waarvan je de z-index niet meer weet. Dit probleem kan gemakkelijk worden aangepakt, waardoor je code overzichtelijker wordt, en ook heel makkelijk aan te passen is.

## CSS variabelen
Iedereen heeft vast wel ergens gehoord van of gewerkt met CSS variabelen. Het zijn properties die je in je CSS kan aanmaken en later in je code kan gebruiken. Dit verbetert consistentie tussen verschillende elementen, omdat je het bijvoorbeeld dezelfde box-shadow kan geven en/of dezelfde kleur. Met deze CSS variabelen is het ook makkelijk om een z-index te definiëren. Wat je dan kan doen is verschillende CSS variabelen aanmaken, met namen als "nav" en "image", en deze dan aanroepen bij je elementen.

## Voorbeeld van versimpelde Z-index

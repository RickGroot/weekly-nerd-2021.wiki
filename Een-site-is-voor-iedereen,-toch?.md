# Een site is voor iedereen, toch?

## Ik weet wat mijn gebruiker doet
Designen voor iedereen. Het lijkt vrij simpel, maar dat is het niet altijd. Misschien kom je het zelf wel eens tegen, bijvoorbeeld wanneer je maar 1 hand beschikbaar hebt. Wanneer je dan een notificatie krijgt is het scherm eigenlijk net wat te groot om erop te klikken aan de bovenkant van je scherm. Gebruikers zijn onvoorspelbaar, niemand gebruikt een device precies waar deze voor is bedoeld. Je kan nooit alle soorten hindernissen opvangen in een goed ontwerp, maar er zijn zeker wel een aantal punten waar veel verbeterd kan worden.

## Beperkingen op het web
Er zijn veel verschillende manieren waarop een gebruiker beperkt kan worden, en het is aan de applicatie om deze dingen op te vangen. Sommige mensen kunne geen gebruik maken van JavaScript, omdat dit misschien niet mag via werk zoals bij meerdere overheidsinstellingen. Of misschien kan de gebruiker niet goed tegen bewegingen, en wil hij geen animaties zien op de website omdat dat misselijkmakend is. Ook heb je nog een hele groep kleurenblinden, hoe ga je daar het best mee om? 

## Wees semantisch
Een goed begin is het halve werk, ook in dit vakgebied. Begin met een goede structuur in de HTML. Hierdoor is het beter leesbaar voor screenreaders. Gebruik h1 en h2 elementen op de correcte manier, waardoor er hiërarchie in de site komt voor blinden met screenreader. Vermijd div elementen, gebruik deze alleen voor styling. Geef links een passende tekst enzovoorts. Daarnaast is het ook verstandig om alles te laten werken in alleen HTML. Bouw geen grote features waardoor de site niet meer werkt zonder javascript. Gebruik CSS als styling en JS als interactie, gebruik dus geen .style in je JavaScript bestanden maar een classList.add. Hierdoor houd je alles gescheiden, wordt het dus overzichtelijker, en het verbeterd ook nog de performance.

## Kleuren
Kleuren zijn vaak een groot onderdeel van een website. Dit is prima zolang het maar op de goede manier wordt toegepast. Mensen met kleurenblindheid hebben het vaak moeilijk met het lezen van sommige teksten op een pagina, en dat komt vooral door een gebrek aan contrast. Donkerrood en zwart vallen niet goed op wanneer ze over elkaar worden gebruikt, en zo geld dat ook voor veel andere kleuren combinaties. In de dev tools van Chrome staat onder het kopje rendering een mogelijkheid om de site te bekijken met verschillende kleurenblindheden, zeker een goed idee om naar te kijken wanneer er veel kleurgebruik aanwezig is.

## Test, test, test
Als je echt wilt weten hoe gebruikers met een site omgaan is het slim om te testen. Door met je eigen ogen te zien hoe een gebruiker door jou site heen navigeert leer je heel veel, en kan je veel verbeterpunten aankaarten. 
Zelf is het ook mogelijk om een aantal dingen te testen. Zo kun je heel gemakkelijk zelf een screenreader aanzetten en luisteren naar die experience. Ook kan je eens proberen de site te navigeren met alleen een toetsenbord, of met een hand op een mobile device. Door deze kleine dingen zelf te doen is het al mogelijk om veel te verbeteren aan een website, en word het al een stuk toegankelijker. 
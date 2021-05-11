# BIA sketches
> Presentatie van **Frenna de Wilde**, van bedrijf **Build in Amsterdam**, case study: **Mammut Expedition Baikal**.

## Wat doet BIA
BIA maakt vooral commercial websites. Ze zorgen voor zogenaamde "emotional clicks", waardoor de UX verbeterd wordt. Mammut is een outdoors merk uit Zwitserland, en BIA moest daar een website voor maken. Mammut had hele gave content voor op de website, door een recente expeditie. BIA wil de gebruiker deel laten uitmaken van de expeditie, en rondom deze instelling de website in elkaar zetten. Voor dit project waren maar 6 weken, dus het waren stressvolle weken. Met Next.js, Contentful en Vercel is de site in elkaar gezet.

## Scroll animaties
BIA gebruikt vaak scroll animaties. Op deze manier wordt de gebruiker meer naar de website toe getrokken, en vormt er meer een band met het merk/website. Door de animaties komt het verhaal ook veel meer tot leven, en kan er een echt verhaal worden verteld. 

## Key principles
Om performance hoog en stabiel te houden heeft BIA een aantal principes opgesteld. Gebruik alleen transform of opacity wanneer dit mogelijk is. Zet styling apart, zodat je reflow vermindert. Animeer in een rafloop, dit is requestAnimationFrame in JS, en zorgt voor maar een enkele paint. Stop alles buiten view, pauzeer video's en animaties wanneer je ze niet ziet.

# Triple sketches
Presentatie door **Shyanta Vleugel** en **Chanel Mepschen**, van Triple, case stydy: **Ajax & NLZIET**.

## Het webteam
Het webteam maakt websites... Voornamelijk met React. Ze zijn ook bezig met standaarden opzetten, en het makkelijker maken van de workflow doormiddel van handige extensies en plugins. Door grote projecten en veel plugins zijn kunnen error messages moeilijk te vinden zijn, Triple heeft een aantal methodes voor het opsporen van een bug en het debuggen.

## Complexe situaties
Soms kom je complexe situaties tegen binnen dit werkveld. Lees de documentatie. Hier worden vaak problemen opgelost op een manier waar jij nog niet aan had gedacht. Door je kennis te verbreden in de mogelijkheden is het makkelijker om te kiezen wat er mogelijk is en wat er het best bij jouw use case past. Wanneer je gewoon van het internet kopieert heb je deze kennis niet en ben je misschien aan het werken met een minder goede of outdated oplossing. Door code uit te commenten kun je makkelijk debuggen en het probleem vinden. Door telkens te controleren of iets wel of niet werkt kom je vanzelf bij het element wat problemen veroorzaakt. Ook de dev tools zijn gemakkelijk te gebruiken bij het vinden van verschillende problemen. 

## Z-index
Het gebruik van z-index is ingewikkeld. Wanneer je te veel z-index gebruikt wordt alles onoverzichtelijk. Dit is gemakkelijk toe te passen met CSS variabelen. Hierin is het mogelijk om verschillende variabelen te definiëren die alleen een z-index bevatten. Op deze manier blijft alles overzichtelijk en is het makkelijker om alles op een eigen laag te zetten. Ook is het super makkelijk om aan te passen, omdat je het bijvoorbeeld in een eigen `z-indexes.css` kan zetten. Hier is meer informatie [over de z-index approach](https://medium.com/hackernoon/my-approach-to-using-z-index-eca67feb079c).

***
# Hoe zit het met inclusive design op websites?
Inclusive design is iets waar meer aandacht voor moet komen binnen dit vakgebied. Er zijn veel websites die bijvoorbeeld niet bruikbaar zijn met alleen een toetsenbord, of minder toegankelijk zijn met 1 hand op mobiel. Door vanaf het begin van je website op bepaalde onderwerpen te letten is het vrij makkelijk om je website inclusiever te maken. Over het inclusiever maken van een website heb ik ook een [artikel](https://rickgroot.github.io/weekly-nerd-2021/accessibility.html) geschreven wat hier dieper op in gaat.
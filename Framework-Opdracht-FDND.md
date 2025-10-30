In deze wiki schrijf ik over de opdracht van FDND die gaat over het gebruik maken van drie frameworks. In deze opdracht heb ik van de volgende frameworks gebruik gemaakt:

- React/next.js
- 11ty
- Astro

Om deze frameworks goed te beoordelen bekijk ik de drie invalshoeken die nodig zijn bij het gebruiken hiervan. 

1. User Experience (UX)
2. Developer Experience (DX)
3. Content Management Experience (CX)

## User Experience

### 11ty
De 11ty gebruikers willen nieuwsartikelen op hun telefoon lezen. Zij willen een niet al te bepakte website die content aan hun geeft. Waar dit ideaal voor is bij deze gebruikers is dat zelfs bij trage internetsnelheden zij de website zonder al te veel moeite kunnen zien.

De randvoorwaarden voor de apparaten zijn: weinig javascript nodig, moet met trage verbinding kunnen inladen en de pagina moet te gebruiken zijn met traag internet 

### Astro
De gebruikers van een Astro website zijn mensen die op content gedreven websites zitten. Zij willen websites die gedreven zijn op content op hun grotere apparaten, maar ook mobiel. Deze websites staan vol met content.

randvoorwaarden: weinig javascript nodig, pagina moet opgebouwd kunnen worden met minimale bouwtijd en moet bruikbaar zijn voor mobiele gebruikers en desktop gebruikers.

## Developer Experience

### React/next.js
Voor de react/next.js workshop hebben we klassikaal Next.js geïnstalleerd. Ik heb de tutorial gevolgd die op de officiële website staat. 

Met alle eerlijkheid vond ik het zoveel moeite. Ik vond dit niet een makkelijke manier om websites op te bouwen en ik merkte dat ik niet een fijne houding had bij het maken van deze pagina's. Je moet bij alles een return geven, omdat React werkt met Javascript. Ook wat ik niet logisch vind is dat je een lege opening ```<>``` en sluiting ```</>``` hebt om überhaupt aan de slag te kunnen.

### Astro
Ik heb de Astro tutorial gevolgd, want ik denk dat tutorials altijd de basis laten zien en dat is wat je nodig hebt. Wat ik dus heb gedaan is het maken van een website die een blog-, een blog overzicht-, een over mij- en homepagina hebben. 

Ik vond dit vrij makkelijk om te maken. Niet alleen omdat Astro makkelijk is om mee te werken, maar ook, omdat ik niet al te veel Javascript hoef te implementeren. Pagina's, layouts, globale styles en blogs zijn makkelijk te maken. 

Al je pagina's staan in je ```src/pages```, al je layouts staan in ```src/layouts``` en al je components staan in ```src/components```. Oftwel al je unieke eilandjes op één plek die je kan verbinden met een ```import```.

## Content Management Experience

### Strapi
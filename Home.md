# friidrott.niklassons.net

Som en liten hobby har jag samlat ihop/implementerat lite webapplikationer för att hjälpa mig och andra med friidrottsrelaterade saker.

På sidan [https://friidrott.niklassons.net](https://friidrott.niklassons.net) finns för närvarande 3 olika appikationer:

* [Mångkamp](https://friidrott-dev.niklassons.net/multi/)
* [Hämta tävlingsresultat](https://friidrott-dev.niklassons.net/index.html)
* [SprintKalkylator](https://friidrott-dev.niklassons.net/sprint_calc.html)

## Mångkamp

Här har jag försökt skapa en webapplikation för att hålla koll på poängen under en mångkampstävling.
Jag har själv haft problem att veta hur de tävlande ligger till och hur många poäng som skiljer de tävlande åt.
Många gånger dröjer det ett bra tag innan resultat kommer upp på Webben eller fysiska resultatlistor.

### Användarmanual
![Hanviken](https://github.com/p-niklasson-private/athletics-sweden/blob/master/images/hanviken-rund.jpg)

### Grenar
jag har försökt att skapa tabeller för alla de olika varianter av mångkamp som existerar idag.
Jag har valt att ta med de som bygger på den internationella mångkampstabellen, vilket innebär från 14 års ålder och äldre:

* Män Castorama
* Män 10-kamp
* Män 7-kamp inomhus
* P17 10-kamp
* P17 7-kamp inomhus
* P15 8-kamp
* P15 7-kamp inomhus
***
* Kvinnor Castorama
* Kvinnor 7-kamp
* Kvinnor 5-kamp inomhus
* F17 5-kamp inomhus
* F15 6-kamp

### Teknik
All data som sparas i webapplikationen ligger i en lokal databas i browsern i något som heter 'indexedDB'.
Det betyder att det inte finns någon central information lagrad någonstans. 
Det som man sparat i sin mobil finns bara där. Man kan exportera och importera data om man vill, och det är beskrivet längre ner på sidan.

### 

## Sprinkalkylator
En enkel kalkylator för att förutsäga/räkna ut sprinttider på olika distanser med hjälp av tider från andra distanser.
Formlerna bygger på data från en artikel av Frank W. Dick:
['Development of Maximum Sprinting Speed'](https://docs.google.com/viewerng/viewer?url=http://elitetrack.com/article_files/maximumspeed.pdf)

## Hämta resultat




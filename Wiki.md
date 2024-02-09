# 5 Februari 2024
## Analyseren
Voor het begin van sprint 7 hebben we een nieuwe deeltaak gekregen namelijk: Redesign je visitekaartje met Node en data uit de [whois.fdnd.nl](https://whois.fdnd.nl/) API.

Door het gebruik van Node.js en het uploaden naar Cyclic is het ook mogelijk om server-side aanpassingen te doen.

In deze wiki laat ik de opbouw en progressie van deze zien door middel van de verschillende fases van de development-life-cycle en op basis van datum.

### Aantekeningen over Node

Op maandag heb ik verschillende aantekeningen gemaakt deze heb ik hieronder ingevoegd:

<img src="https://github.com/DamianR2004/connect-your-tribe-profile-card/assets/144007686/a81b921f-3846-4be7-82d3-f6cff6ce2f45" width="300">


## Bouwen

### Installatie Node.js 

Ook heb ik deze dag nog node.js op mijn laptop geinstalleerd. Daarna heb ik deze leertaak geforked zodat ik het ook voor dit project kon installeren. Tenslotte moest ik in de terminal van Vscode nog ```npm install``` invoeren en toen werden alle packages opgehaald en geïnstalleerd.

### Opdracht 1: Haal oude visitekaartje op

Daarnaast heb ik ook nog mijn oude visite kaartje opgehaald en onderverdeeld in de 3 ejs bestanden die we hebben gekregen. 

Namelijk:
1. ```head.ejs``` hier komen alle 'meta' bestanden van de HTML in. Zoals het openen van de html en body maar ook het linken van verschillende CSS bestanden of scripts van JS. 

2. ```index.ejs``` in dit bestand komt alle 'platte' HTML in te staan zoals alle divjes en andere elementen die daarbij horen.

3. ```foot.ejs``` tenslotte is er ook nog de foot.ejs hier komt enkel het afsluiten van de body en html in te staan.

Alle andere assets zoals images en gedownloade lettertypes komen in de public folder terecht. 

## Testen

Tenslotte heb ik ook nog even getest of de server daadwerkelijk wilt opstarten. Door in de terminal het command ```npm start``` in te voeren start de server op en kon ik definitief aan de slag.

<img width="500" alt="Scherm­afbeelding 2024-02-08 om 21 25 45" src="https://github.com/DamianR2004/connect-your-tribe-profile-card/assets/144007686/b1ab1198-2554-4ec5-95f7-41ba3debc590">


# 6 Februari 2024
## Ontwerpen

Op deze dinsdag ben ik begonnen met het ontwerpen van een nieuw visitekaartje. Voor de allereerste sprint maakte ik gebruik van een kaartje dat van kant flipte mocht er overheen gehoverd worden. Echter was dit niet responsive en ben ik opnieuw begonnen met het designen. Waar ik deze keer de focus op wou leggen was het maken van een custom cursor op de site omdat dit erg leuk eruitzag bij het inspiratie opdoen. Ook had ik na wat andere designs van verschillende sites een kleurpallet gemaakt die ik ging gebruiken. Deze heb ik hieronder ingevoegd:



### Kleurpallet

<img width="500" alt="Scherm­afbeelding 2024-02-08 om 21 43 03" src="https://github.com/DamianR2004/connect-your-tribe-profile-card/assets/144007686/0a12c5c3-9cb4-47ee-9f83-64449857f56b">

### 4 schetsen

Nadat ik wat inspiratie had opgedaan kwam ik al snel uit op een design. Deze heb ik heel snel geschetst, hieronder heb ik er een plaatje van ingevoegd:

<img src="https://github.com/DamianR2004/connect-your-tribe-profile-card/assets/144007686/676a9328-ec49-42ca-9278-dce7907ce29a"  width="400">
<img src="https://github.com/DamianR2004/connect-your-tribe-profile-card/assets/144007686/eacc154c-027b-4e63-8bfc-090fb59b1daa"  width="400">

### Breakdown schets

Daarnaast heb ik ook nog een breakdown schets gemaakt. Ik heb zowel HTML als CSS elementen hiervoor gebruikt (CSS is met oranje aangegeven) omdat ik dit heb gemaakt had ik zelf al een goede basis liggen voor wat ik ging maken en wat ik ervoor nodig had. Hieronder heb ik een plaatje ingevoegd:

<img src="https://github.com/DamianR2004/connect-your-tribe-profile-card/assets/144007686/432ba526-3614-4d29-bfba-4bb155799c4a"  width="400">


### Ontwerp in Figma

Tenslotte heb ik ook nog het ontwerp in Figma gemaakt zodat ik het me beter in kon beelden. Ik heb zowel gekozen als een darkmode als lightmode versie die ik wil gaan toepassen. Hieronder heb ik ook nog een plaatje en een link ingevoegd:

<img width="500" alt="Scherm­afbeelding 2024-02-08 om 21 42 57" src="https://github.com/DamianR2004/connect-your-tribe-profile-card/assets/144007686/0cf001f3-a82e-41ad-a299-9b2c9b3c2284">


[Ontwerp in Figma Sprint 7](https://www.figma.com/file/ZbgQAaT74u7NEfjiNOJxJv/Untitled?type=design&node-id=0%3A1&mode=design&t=buL8TZ06iNrXAidj-1)


# 7 Februari 2024
## Analyseren

### Aantekeningen over values, types en operators.
Ook kregen we verschillende aantekeningen over values, types en operators. Deze aantekeningen heb ik hieronder ingevoegd:


<img width="200" alt="Scherm­afbeelding 2024-02-08 om 21 42 57" src="https://github.com/DamianR2004/connect-your-tribe-profile-card/assets/144007686/7be45e96-a838-4668-808a-5e7b4dd53121">

<img width="200" alt="Scherm­afbeelding 2024-02-08 om 21 42 57" src="https://github.com/DamianR2004/connect-your-tribe-profile-card/assets/144007686/b1513325-bd7b-4f03-a5d2-c50eb7c1f956">

<img width="200" alt="Scherm­afbeelding 2024-02-08 om 21 42 57" src="https://github.com/DamianR2004/connect-your-tribe-profile-card/assets/144007686/f831bdb3-3bc8-411c-9f68-8bb553b0dd73">


## Integreren

Daarnaast heb ik ook nog mijn site live gezet door middel van cyclic.sh. Wat ik moest doen was een account aanmaken door in te loggen via GitHub. Daarna kon ik mijn repo linken en werd er een link voor mij gegenereerd deze is: [Cyclic Link](https://amused-gold-hospital-gown.cyclic.app) 

<img width="500" alt="Scherm­afbeelding 2024-02-08 om 20 43 19" src="https://github.com/DamianR2004/connect-your-tribe-profile-card/assets/144007686/3f49b45b-a5ab-469d-a041-386ad3c8d60c">




## Bouwen

Op deze dag ben ik begonnen met het bouwen van het nieuwe kaartje. Ik heb eerst mijn HTML uitgeschreven en toen ben ik begonnen met mijn CSS. Er was een probleem met het positioneren van verschillende elementen om mijn achtergrond werkend te krijgen maar na wat hulp is het gelukt om alles responsive en werkend te krijgen. 


# 8 Februari 2024

## Bouwen

Op donderdag ben ik begonnen met het positioneren en animeren van de elementen binnen mijn kaart. Daarna heb ik ook nog geprobeerd om een darkmode versie voor mijn site te maken. Alleen liep ik hier tegen een paar problemen aan omdat het alleen werkte op basis van OS. Ik had nog geprobeerd om een knop in mijn site toe te voegen zodat gebruikers konden wisselen tussen dark en lichtmode maar dit kreeg ik helaas niet werkend. Ik heb hier een issue over ingeschoten.

## Testen

### Lighthouse Test

Om de accessibility te testen heb ik ook nog via Chrome een test laten lopen via Lighthouse. Ik heb er erg op gefocust om mijn site accessible te maken. Toen ik hem had getest kwam er een score van 100 uit dus daar was ik heel erg blij mee. Hieronder heb ik een screenshot ingevoegd:
<img width="500" alt="Scherm­afbeelding 2024-02-08 om 20 42 40" src="https://github.com/DamianR2004/connect-your-tribe-profile-card/assets/144007686/03d13ec5-be43-48bf-887e-0ab859496508">




### W3C Validator 

Ook heb ik nog een test in w3c gedaan. Hier kreeg ik een aantal errors omdat ik gebruik heb gemaakt van ejs en de html in 3 delen heb verdeeld. Hieronder heb ik een image ingevoegd:


<img width="500" alt="Scherm­afbeelding 2024-02-08 om 20 42 34" src="https://github.com/DamianR2004/connect-your-tribe-profile-card/assets/144007686/e9629a97-fff8-46d8-9359-1721f78cf7fa">


###  Resultaat

Uiteindelijk heb ik mijn kaartje afgekregen en daar ben ik erg blij mee. Ik had het helaas niet erin kunnen doen omdat ik problemen had met de darkmode maar over het algemeen is het erg goed gelukt omdat alles functioneel, responsive en toegankelijk is. Hieronder heb ik een foto van mijn kaartje ingevoegd samen met een live-link:

<img width="500" alt="Scherm­afbeelding 2024-02-09 om 08 42 33" src="https://github.com/DamianR2004/connect-your-tribe-profile-card/assets/144007686/8f065c35-cfc8-4daa-a1e1-ed50ae189002">


[Visitekaartje Node Damian Romeijn](https://amused-gold-hospital-gown.cyclic.app)



# 9 Februari 2024

## Testen
### Tips en tops eindresultaat
Deze keer hebben we tips en tops gekregen op ons eindresultaat. Hieronder heb ik de foto's ingevoegd:

<img src="https://github.com/DamianR2004/connect-your-tribe-profile-card/assets/144007686/36e6da76-e9e6-4a81-b905-49a608c63045" width="300">

<img src="https://github.com/DamianR2004/connect-your-tribe-profile-card/assets/144007686/dad2c19a-cac5-4977-82e9-2336535d6dfc" width="300">

### Bekijk site van 3 medestudenten

Voor deze opdracht moesten we van 3 verschillende studenten de HTML, CSS en javascript bekijken en hier eventueel issues over inschieten. de 3 die ik heb gekozen zijn:



1. Patrick

HTML: Eerst heb ik even de HTML doorlopen en met hulp van de W3C validator heb ik verschillende issues ingeschoten namelijk:

1. Gebruik eerst een heading voordat de P komt. Anders is het niet toegankelijk

https://github.com/Patrickkhr/connect-your-tribe-profile-card/issues/1

2. Geef de section die je gebruikt een naam of vervang hem met iets anders

https://github.com/Patrickkhr/connect-your-tribe-profile-card/issues/3

CSS:

Ook heb ik nog even de CSS bekeken, dit zag er allemaal goed uit. Alles was erg goed genest en er is een duidelijk structuur aanwezig. Hierover heb ik een top als issue ingeschoten:

https://github.com/Patrickkhr/connect-your-tribe-profile-card/issues/2
 
JS:

Ik kon helaas nog niks over de Javascript zeggen omdat dit niet aanwezig was.






2. Ronaldo

HTML: Ook bij Ronaldo heb ik de HTML bekeken een een issue ingeschoten namelijk:

1. Button binnen een a element is niet mogelijk/legaal. 

https://github.com/Ronabundy1/connect-your-tribe-profile-card/issues/4

CSS:

Ook bij Ronaldo zag de css er allemaal goed uit. Hier heb ik ook nog een top gegeven omdat het gebruik van de achtergrond kleuren heel fijn/accessible is. 

https://github.com/Ronabundy1/connect-your-tribe-profile-card/issues/5

JS:

De javascript zag er ook goed uit, alles was goed gelinkt en werkte ook.






3. Lemuel

HTML: Tenslotte heb ik ook nog bij Lemuel even gekeken in zijn html en een test doorlopen met de HTML validator:

1. Button binnen een a element is niet mogelijk/legaal. 

https://github.com/Ronabundy1/connect-your-tribe-profile-card/issues/4

CSS:

Ook bij Ronaldo zag de css er allemaal goed uit. Hier heb ik ook nog een top gegeven omdat het gebruik van de achtergrond kleuren heel fijn/accessible is. 

https://github.com/Ronabundy1/connect-your-tribe-profile-card/issues/5

JS:

De javascript zag er ook goed uit, alles was goed gelinkt en werkte ook.

### Code Review 2e-jaars

Ook heb ik nog een code review van een tweede-jaars gehad we hebben even de site en de code doorgenomen. Hier kreeg ik een paar tips(issues) en tops namelijk:

Tips

1. Kijk nog even naar de volgorde van de CSS 

https://github.com/DamianR2004/connect-your-tribe-profile-card/issues/10



2. Je kan door middel van SVGOMG korter svgs schrijven. Dit scheelt weer wat regels!

https://github.com/DamianR2004/connect-your-tribe-profile-card/issues/9

3. Je script van JS staat moet je naar de head.ejs verhuizen


Tops:

1. Data wordt correct opgehaald en er is goed begrip van de werking van deze functie!

2. Er is goed begrip van de functionaliteit van partials en deze worden ook correct toegepast.

3. Er is goed begrip van de functionaliteit van de public map, hier zijn de images, script en stylesheet uit opgehaald. Snapt het verschil tussen statische client side rendering en server side rendering.

https://github.com/DamianR2004/connect-your-tribe-profile-card/issues/8

4. Geen problemen in de W3C validator en een 100 score in lighthouse

5. Site ziet er goed uit!





# Opdracht:
Onderzoek minimaal twee features. Dat betekent uitvogelen wat het voor impact heeft op de sites die je kent en normaal gebruikt. Zoek uit hoe je de feature kan testen. Kies sites in je directe omgeving: van je werkgever, lokale vereniging, de cafetaria om de hoek, en/of eerdere projecten die je zelf gedaan hebt. Onderzoek de problemen, cijfers en/of meningen. Bedenk ook hoe je de problemen zou kunnen oplossen.

## Criteria:
- Elke student onderzoekt 2 features
- Zoek uit welke problemen de features kunnen veroorzaken (verzamel cijfers, meningen, ervaringen)
- Zoek uit hoe je dit kunt testen (hoe kun je een feature ‘uitzetten’)
- Vind een aantal sites waar dit ook problemen oplevert (uit je directe omgeving)
- Beschrijf hoe je dit kan fiksen

**De 2 gekozen features:**
- [Afbeeldingen uitzetten](#Afbeeldingen-)
- [Muis/trackpad werkt niet](#Muistrackpad-)

# Afbeeldingen 🖼
Afbeeldingen kun je makkelijk uitzetten, en er zijn mensen die dit met opzet doen. Maar er kunnen ook andere problemen zijn waardoor een afbeelding niet zou kunnen laden. Misschien door trage internetverbinding of omdat die persoon blind is of slecht zicht heeft. Ik ga testen wat er gebeurt als je de afbeeldingen disabled. Tegen welke problemen je dan aanloopt en hoe je dit kunt oplossen.

## Wat voor problemen veroorzaakt het uitzetten van afbeeldingen?
Er zijn verschillende redenen waarom mensen het uitzetten, dit kan zijn door religie, omdat ze niet willen dat kinderen bepaalde afbeeldingen kunnen zien of omdat het afleidend is ([Wikipedia](https://en.wikipedia.org/wiki/Help:Options_to_hide_an_image)). Ook zijn er mensen die dit uitzetten in emails, omdat je anders meer spam krijgt door spammers ([Why would someone block images in email?](https://security.stackexchange.com/questions/7489/why-would-someone-want-to-block-images-in-email)). En je hebt natuurlijk mensen met slecht of geen zicht die gebruik maken van een screenreader.

Waar lopen deze mensen dan tegenaan? Vaak zijn afbeeldingen een ondersteuning van een tekst en snap je het zonder de afbeelding minder. Soms is vergeten om alt tekst te vullen en zie je helemaal geen beschrijving, dit betekent ook dat de screenreader het niet kan lezen, normaal kunnen die de alt tekst zien. 

## Hoe test je dit?
Ik gebruik voor het uitzetten van de afbeeldingen een extension van chrome: *Web Developer*

<img width="700" alt="extension" src="https://user-images.githubusercontent.com/60745348/110779946-6f440000-8264-11eb-83b6-572db2305a07.png">

<img width="700" alt="disable images" src="https://user-images.githubusercontent.com/60745348/110780113-9e5a7180-8264-11eb-9455-ab35834096c7.png">

## Testen op sites

### Van Dis:

Site: [Restaurant Van Dis Hoogkarspel](https://vandishoogkarspel.nl/home)

Op deze website als ik de afbeeldingen uitzet staat er wel bij de meeste afbeeldingen ALT tekst dat van belang is. 

<img width="700" alt="home" src="https://user-images.githubusercontent.com/60745348/110788569-1463d600-826f-11eb-9707-5e2157ba7451.png">

Ik zag wel dat de achtergronden waar ze ook ALT tekst bij hebben staan wegvalt achter de navigatiebar dus dit zie je niet op de pagina. Ik kon dit pas zien wanneer ik op het hamburger menu inklap, en dan gaat het onder de ALT tekst van het logo:

<img width="600" alt="alt tekst background images " src="https://user-images.githubusercontent.com/60745348/110788559-129a1280-826f-11eb-9183-254f7994f684.png">

<img width="600" alt="zoomed in alt tekst" src="https://user-images.githubusercontent.com/60745348/110788573-162d9980-826f-11eb-87fe-06277b89dcb1.png">

Dit staat al automatisch uitgeklapt als je op de website komt.

Bij afhalen pagina hebben ze voor het menu afbeeldingen gebruikt, dat is wel jammer want de ALT tekst ervan is cryptisch dus ik keek eerst zonder afbeeldingen en wist niet wat je op die pagina kon doen:

<img width="600" alt="afhalen alt tekst" src="https://user-images.githubusercontent.com/60745348/110788547-0f068b80-826f-11eb-9cf8-99a79164b044.png">

als ik het weer aanzetten zag je dit:

<img width="500" alt="afhalen wel met afbeeldingen aan" src="https://user-images.githubusercontent.com/60745348/110788553-10d04f00-826f-11eb-95d6-9c3ee742e7eb.png">

Ze hadden dit makkelijk als gewoon articles in html met h1 en paragraaf kunnen maken, dit is onnodig om als afbeelding erin te zetten. Dit is natuurlijk pas in de corona tijd toegevoegd misschien ook vandaar.

### Pinterest:

Site: [Pinterest](https://nl.pinterest.com/)

Pinterest is een app die eigenlijk alleen afbeeldingen laat zien. Maar hierbij hebben ze totaal geen ALT tekst dus zodra je afbeeldingen uitzetten heb je er niks aan, de beschrijvingen onder de foto's zijn vaak niet een hele goede beschrijving van de foto en missen soms ook. Kort gezegd is Pinterest niet functioneel zonder afbeeldingen. 

<img width="800" alt="pinterest" src="https://user-images.githubusercontent.com/60745348/110789365-14b0a100-8270-11eb-8384-e6801e691d7e.png">

Vanuit Pinterest is het ook de bedoeling dat de gebruiker zelf alt tekst kan toevoegen aan een pin. Alleen vaak weten gebruikers niet wat dat is en vandaar dat bij weinig afbeeldingen alt tekst staat. 

<img width="600" alt="alt tekst toepassen" src="https://user-images.githubusercontent.com/60745348/110791201-3a3eaa00-8272-11eb-8cb5-03ec4369aa1d.png">

## Hoe zorg je ervoor dat het wel goed te zien is voor de gebruiker?
Als eerst moet je goed nadenken of een afbeelding op je website **decoratief** is of echt van belang is voor de gebruiker en de tekst ondersteunt. Als het **decoratief** is kan je de alt tekst leeg laten. Als het wel **belangrijk** is moet je een goede beschrijving geven in de alt tekst, binnen 125 karakters. 

Er staan een aantal tips op [WebAIM](https://webaim.org/techniques/alttext/) over hoe je goede ALT tekst schrijft:
- Begin de alt tekst niet met 'een afbeelding van...' of iets dergelijks, meteen to the point.
- Het moet niet dezelfde tekst bevat als de tekst waar de afbeelding bij hoort.
- Belangrijk is na te denken wat de **functie** is van de afbeelding en de **context**, en wees dus accurate.
- Hou het kort, niet meer dan een aantal woorden om het te beschrijven.

Belangrijk is als een afbeelding een link is, dat de alt tekst ook binnen de link zit, zodat de gebruiker kan zien dat je erop kan drukken voor meer informatie.

# Muis/trackpad 🖱
Soms werkt een muis of trackpad niet meer of tijdelijk niet en moet de gebruiker met een toetsenbord een website gebruiken. Ik ga testen hoe je alleen met toetsenbord door een website kunt en wat voor problemen dit opbrengt, en hoe je dit zo goed mogelijk kunt oplossen.

## Wat voor problemen veroorzaakt het gebruik van keyboard?
irritaties, cases van andere gebruikers die dit alleen kunnen gebruiken.
eindeloos klikken op tab omdat er 60 links zitten in de navigatie alleen, kost veel tijd.

## Hoe test je dit?

## Testen op sites

### Jumbo:

Site: [Jumbo]()
...

### Welkoop:

Site: [Welkoop]()
...

## Hoe los je deze problemen op?
Focus met tab bij links
Voorbeeld van een goede website
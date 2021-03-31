# Testen op features
Ik heb bepaalde dingen uitgezet op de features te testen:

## cookies
Ik heb hiermee de feature localstorage getest, om te checken dat als cookies uit staan mijn script ook aangeeft in console dat de cookies uit staan. Wanneer cookies uitstaan en je refreshed terwijl er iets in je form stond dan is dat weer leeg. 

<img width="900" alt="Screenshot 2021-03-31 at 11 47 09" src="https://user-images.githubusercontent.com/60745348/113130342-420fbf80-921c-11eb-9ba7-d8885599c2a9.png">

In dev tool:
voor het testen geeft ook aan dat cookies uit staan.

<img width="900" alt="Screenshot 2021-03-31 at 12 27 08" src="https://user-images.githubusercontent.com/60745348/113130601-8a2ee200-921c-11eb-8e35-13a7a45bc58c.png">

Na refreshen:

<img width="900" alt="Screenshot 2021-03-31 at 11 47 15" src="https://user-images.githubusercontent.com/60745348/113130346-43d98300-921c-11eb-996b-6b6ad6f4c926.png">

## Afbeeldingen
Omdat ik afbeeldingen had heb ik dit ook gestest met de web developer extension en afbeeldingen uitgezet. 
Resultaat:

<img width="900" alt="Screenshot 2021-03-31 at 11 46 04" src="https://user-images.githubusercontent.com/60745348/113130805-c2cebb80-921c-11eb-91a9-de69672b30ae.png">

<img width="900" alt="Screenshot 2021-03-31 at 11 46 16" src="https://user-images.githubusercontent.com/60745348/113130814-c4987f00-921c-11eb-85d8-e5d3fc64fd2b.png">


Ik heb goed gebruik gemaakt van alt en duidelijke omschrijving van de logos zodat het voor de gebruiker duidelijk is wat voor visuele afbeelding het is.

## javascript
Ik heb ook getest op javascript uitzetten:

<img width="900" alt="Screenshot 2021-03-31 at 11 45 18" src="https://user-images.githubusercontent.com/60745348/113131184-2fe25100-921d-11eb-9f98-b527430aa3bb.png">

Als de javascript uitstaat dan zie je geen svg shirt omdat live updaten dan niet werkt, dus dat is de fallback als js uitstaat.
Daarnaast werkt dan de local storage ook niet. Maar de belangrijkste functies werken nog wel. En ook form validatie werkt nog, omdat dat server side is gedaan.

Daarnaast kan de gebruiker alsnog zien wat het resultaat is op de volgende pagina om te checken.

<img width="900" alt="Screenshot 2021-03-31 at 11 45 55" src="https://user-images.githubusercontent.com/60745348/113131285-4ee0e300-921d-11eb-9b23-826c32fe7e44.png">

## toetsenbord

Ik heb in chrome en firefox toetsenbord getest. Op chrome kan je door de hele pagina met toetsenbord. Ik liep alleen bij firefox er tegen aan meteen op de beginpagina, firefox ziet geen links als je met tab erdoorheen gaat. Daarvoor heb ik de oplossing om een klein form te maken met de button die dan naar de volgende pagina gaat, verder doet het form niks maar ik heb het zo gefaked dat de button een link lijkt. Nu kun je wel op firefox door de hele website met toetsenbord.

<img width="900" alt="Screenshot 2021-03-30 at 23 02 41" src="https://user-images.githubusercontent.com/60745348/113061213-02ac8900-91b2-11eb-96df-46b7faf3a904.png">


# Gekozen use Case:

## Nerdy T-shirt 🤓 

"Ik wil mijn eigen t-shirt-met-nerdy-tekst kunnen ontwerpen, opslaan, bestellen, en een volgende keer dat ik de site bezoek kunnen gebruiken."

### Vereisten 📋
- Gegevens maker (naam, telefoon of email)
- Kleur t-shirt
- Tekst t-shirt
- Maat t-shirt
- M/V
- Verder gaan waar je gebleven bent/ontwerp herzien
- Validatie: alles moet zijn ingevuld. Geef duidelijke foutmeldingen
- Gebruiker moet meerdere t-shirts kunnen maken en herzien, en moet dus een overzichtspagina hebben.
- Bestel pagina om een ontwerp kopen en laten maken

# Stappen voor nu ✏️:
- Schets eerst een wireflow en/of breakdown-schets met hoe de demo moet gaan werken en hoe het eruit komt te zien. 
- Bepaal de functional/reliable, usable en pleasurable laag - Progressive enhancement, werk volgens de 3 lagen.
   - Functional/reliable laag (1): kijk naar semantische HTML elementen
   - Usable laag (2): kijk naar gebruiksvriendelijkheid en de design patterns hoe je die kunt toepassen
   - Pleasurable laag (3): is super gaaf en prettig te gerbuiken, maakt het een hele ervaring.
- Gebruik als enhancement een [Browser Technologie](https://platform.html5.org/) die je gaat onderzoeken op functionaliteit, toegankelijkheid en (browser) ondersteuning. Zoek dit uit.

## Wireflow:

<img width="900" alt="wireflow 1" src="https://user-images.githubusercontent.com/60745348/111474931-db26dc80-872c-11eb-9f19-ab32c5bdaf95.png">

<img width="900" alt="wireflow1 1" src="https://user-images.githubusercontent.com/60745348/111474937-dcf0a000-872c-11eb-9f03-f007e03bcb08.png">

schermen toevoegen:
+ bestel scherm, met meer gegevens om te bestellen.
+ bevestiging scherm erbij met: bedankt voor je bestelling en naar je gemaild wat je bestelling is.

## De 3 lagen:

### 1. Functional/reliable
Wat sowieso moet werken, belangrijkste context in use case, core functionaliteiten:
- Een **form** om te kunnen **invullen** om t shirt te maken en bestellen: 
   - Fieldset - form - label - input - checkbox/radio button
   - Button element, om te kunnen submitten
- SVG, het shirt, product wat de user wilt kopen en bewerken
- Data/formulier kunnen **opslaan** en later weer bekijken 
- **form validatie**, of alles wel is ingevuld
- **Meerdere** T-shirt maken -> en alle shirts kunnen bekijken in een **overzichtsscherm**
- **Bevestiging** met alle gegevens op een scherm

### 2. Usable
Denk hier aan principles hoe verbeterd het ux
- Opmaak van links en buttons, **principle:** appearance follows behaviour
- UI, form validation, geef aan alle errors, ik overschrijf hiermee de ingebouwde html errors omdat die er 1 per keer geeft

### 3. Pleasurable
- local storage - tussen door sessie opslaan, valt dit weg dan terug vallen naar, opslaan in server? in script checken of het available is zo ja, sla dan formulier op in een session storage. Is het niet available dan opslaan in een file met node en ophalen when requested van gebruiker. 
- Live update shirt wanneer je kleur en tekst kiest.

## Browser technology:
Web api - web storage

Dit lijkt me wel interessant, nog nooit eerder mee gewerkt en kijken hoe ik dit oplos als het wegvalt.

[Session storage](https://html.spec.whatwg.org/multipage/webstorage.html#webstorage)

Als session storage wegvalt hoe vang je dat op? 

## Testen in 4 browsers:

- Chrome (laptop)
- Firefox (laptop)
- Safari IOS (op Iphone)
- Chrome (op android telefoon) 

## 2 enhancements:
- Live veranderen van het Shirt
- stylen van form

## nieuwe wireflow, nieuw plan:

![](https://user-images.githubusercontent.com/60745348/112509718-05ae1080-8d91-11eb-8ca9-c49333c56346.png)
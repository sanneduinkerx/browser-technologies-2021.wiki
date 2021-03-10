# College - Peter Paul
**Notes:**
![](https://user-images.githubusercontent.com/60745348/110623352-05145800-819d-11eb-858d-abcb85eff665.png)
![](https://user-images.githubusercontent.com/60745348/110623356-06de1b80-819d-11eb-8759-c29909cff2f1.png)

# Opdracht 1: 
**Team Roodbots A2**

- Werk samen in een clubje van 3 of 4 studenten (half team)
- Leg in eigen woorden uit wat Progressive Enancement is en geef voorbeelden
- Visualiseer Progressive Enhancement met een eigen metafoor. (geen skateboard, roltrap of M&M)
- Presenteer je onderzoek op een webpagina op Github
- Neem bronnen die je hebt gebruikt op in de pagina (footer?)

## Progressive Enhancement 
*via [Lisa oude Elferink](https://github.com/lisaoude/browser-technologies-2021/wiki/Progressive-Enhancement):*

Progressive enhancement is de techniek waarbij op de eerste plaats op de content en de structuur wordt gefocust. Door progressive enhancement toe te passen, wordt ervoor gezorgd dat de website toegankelijk is voor iedereen. Zo wordt er voor gezorgd dat mensen die bijvoorbeeld een oudere versie van een browser, die geen CSS en/of JavaScript ondersteund, de hoofdfunctionaliteiten op de website alsnog kunnen gebruiken.

Zo wordt allereerst alleen HTML aan de gebruiker getoond, waardoor echt alleen de hoofdfunctionaliteiten op de website beschikbaar zijn. De website is nu puur functioneel, zonder enige andere toevoegingen. Vervolgens wordt er een laagje CSS aan toegevoegd, waardoor het geheel beter bruikbaar wordt. Zo kan de lay-out duidelijker worden en het geheel aantrekkelijker wordt.
Als laatste komt er een laagje JavaScript overheen. Deze laag zorgt ervoor dat het geheel prettig wordt om te gebruiken.
Hierdoor wordt, volgens Aarron Walter, de gebruikerservaring per laag verbeterd.

## Extra onderzoek en leesmateriaal:

### Wat is Progressive Enhancement (PE)?:

Progressive enhancement is een methode die web developers gebruiken om een zo goed mogelijke website te bouwen en maken dat zo goed mogelijk werkt op alle browsers. Zelfs als er bepaalde alerts zijn of iets niet werkt, zoals wanneer de javascript niet eens aankomt door een error. De gebruiker moet nog steeds zijn/haar taak kunnen voltooien. 

Het is een principe waarbij je begint met een rock-solid foundation, HTML in dit punt, en daarna opbouwt (enhance) met CSS en Javascript waarvan je weet dat het werkt op de browser en de gebruiksvriendelijkheid verbeterd. Je bouwt van simpel naar complexiteit, in lagen ([Smashing Magazine](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)).

Met PE denk je van te voren na welke basis web technologie je in het project gebruikt en waar je op terug valt als iets wegvalt binnen het project. 

### Understanding Progressive Enhancement - Aaron Gustafson:

-----
*graceful degradation (las het meerdere keren in articles)*

"Graceful degradation is the ability of a computer, machine, electronic system or network to maintain limited functionality even when a large portion of it has been destroyed or rendered inoperative. The purpose of graceful degradation is to prevent catastrophic failure. Ideally, even the simultaneous loss of multiple components does not cause downtime in a system with this feature. In graceful degradation, the operating efficiency or speed declines gradually as an increasing number of components fail." ([TechTarget - SearchNetworking](https://searchnetworking.techtarget.com/definition/graceful-degradation#:~:text=Graceful%20degradation%20is%20the%20ability,is%20to%20prevent%20catastrophic%20failure.))

----

Er is een verschil in perspectief en focus tussen graceful degradation en progressive enhancement.

Graceful degradation kijkt naar het maken van websites voor de meest gevorderde en bekwame browsers, en pas later in proces naar oudere versies met een kleine fix.

Bij Progressive enhancement wordt er gefocust op de content, ook de reden waarom websites gemaakt worden. 

*Hoe werkt het?*

Je begint vanuit de content, als eerste laag en is daarbij de basis. Vaak wordt als voorbeeld gebruik gemaakt van de M&M: 
![](https://alistapart.com/wp-content/uploads/2012/07/m-m.jpg?w=960)

De content is ookwel de HTML, dan een laag met CSS voor de presentation en als laatste de Javascript.

**De content (de pinda)**

Sommige mensen houden niet van de andere lagen en komen alleen voor de content. Andere mensen zijn misschien niet in staan om de andere lagen te kunnen zien door oudere browsers of een mobile device.

Content is dus de belangrijkste laag en de basis ervaring voor de gebruiker.

**De look (chocolade laagje):**

Dan komt de CSS. De styling van de website, en de mensen die hiervan houden hebben de CSS support maar misschien niet JS support. 

**De laatste laag:**

Als laatste de Javascript. Met de interactie die erbij komt, de kers op de taart. De gehele gebruikerservaring is dan maximaal.

### Is progressive Enhancement Dead Yet? - Heydon Pickering:

Je kan PE helaas niet installeren met NPM. 

Als voorbeeld het skateboard:
Stel je hebt 2 skateboards:
1. Je hebt een normaal skateboard (dit is dan de oude browsers)
2. En een skateboard waarop je een stuur monteert en wordt daarmee een scooter (dit zijn de nieuwe browsers met het stuur als een feature, progressive enhanced)

Het oude skateboard zonder stuur werkt nog steeds. 

(type=module werkt niet bij oude browsers)

Let op: enhancement is niet alleen javascript toepassen, het zijn bepaalde features toepassen. En zonder de javascript als dat niet werkt nog steeds de website te gebruiken is.
PE betekent minder code en minder effort. En gebruik JS alleen waar het voor gebruikt is. 

## Link naar website over Progressive enhancement met metafoor
[https://bvictorb.github.io/progressive-enhancement/](https://bvictorb.github.io/progressive-enhancement/)

### Bronnen:
- [Aarron Walters Hierarchy of User Needs](https://www.nngroup.com/articles/theory-user-delight/)
- [Smashing Magazine - Progressive Enhancement: What It Is, And How To Use It?](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)
- [Understanding Progressive Enhancement - Aaron Gustafson](https://alistapart.com/article/understandingprogressiveenhancement)
- [Is progressive enhancement dead yet? - Heydon Pickering](https://briefs.video/videos/is-progressive-enhancement-dead-yet/)
- [TechTarget - SearchNetworking](https://searchnetworking.techtarget.com/definition/graceful-degradation#:~:text=Graceful%20degradation%20is%20the%20ability,is%20to%20prevent%20catastrophic%20failure.)

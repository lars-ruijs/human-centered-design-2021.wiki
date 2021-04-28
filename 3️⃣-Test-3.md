# Gebruikerstest week 3
Dit is de laatste test die we met Marijn kunnen doen voordat het eind prototype wordt beoordeeld. Dit is ons geval de tweede test met Marijn en dus de eerste keer dat Marijn iets test van wat we individueel hebben gemaakt.

## Werkwijze
Door de test met Vasilis van vorige week werd duidelijk dat het prototype eigenlijk nog simpeler kan. De manier waarop Marijn de reisplanner zal gebruiken, zal voor een groot gedeelte eenzelfde patroon zijn. Iets wat nu nog steeds handmatig moet worden ingevuld bij de NS, elke keer als je opnieuw een reis plant. De twee standaard reizen die Marijn maakt zijn: van Werk naar Huis (altijd zo snel mogelijk) en van Huis naar Werk (altijd de volgende ochtend). 

Voor mijn derde prototype heb ik deze twee defaults zichtbaar gemaakt als knoppen, zodat Marijn in een keer naar de NS site kan om te zien welke treinen er rijden. Voor de andere situaties, heb ik een knop gemaakt met de tekst “een ander avontuur”. Een druk op deze knop gaat naar een planner pagina waarvandaan je een ander type treinreis kan inplannen, bijvoorbeeld naar een andere bestemming of andere tijden. 

Bij de planner pagina heb ik extra nonsens toegevoegd die past bij de drang van Marijn om onze prototypes te slopen :). Ik geef Marijn drie levens, iedere keer als hij iets probeert stuk te maken dan gaat er een leven weg. Wanneer alle levens op zijn dan laat ik de website exploderen. Marijn heeft het prototype dan succesvol stukgemaakt. Ik realiseer me dat ik hier eigenlijk de gebruiker afstraf als hij iets fout doet, maar in het geval van Marijn verwacht ik wel dat ik er mee weg kan komen. 

Op deze planner pagina heb ik nog een andere variatie gemaakt waarbij de elementen in plaats van naast elkaar, onder elkaar staan. Ik ben namelijk benieuwd of Marijn het prettiger/makkelijker vind om de flow van het plannen van een reis te voltooien wanneer alle elementen onder bij elkaar in de buurt staan. 

### Vragen aan Marijn
- Zijn de knoppen met defaults makkelijk te gebruiken?
- Voor het kiezen van een dag heb ik de komende zeven dagen neergezet, is dat voldoende?
- Welke lay-out werkt fijner (onder elkaar of naast elkaar)?
- Is het handig om je huidige locatie te gebruiken bij het inplannen van een reis?
- Gebruikt Marijn tijdens de test liever de muis of het toetsenbord?

## Digitaal prototype 
Het digitale prototype bevat eerst een pagina met linkjes naar de twee variaties op de test. De eerste test bevat een set aan knoppen met defaults voor de reizen die Marijn het vaakst maakt. De laatste knop brengt hem naar een pagina waar vandaan hij eventueel een ander type reis kan plannen. Hier kan Marijn een vertrek en aankomststation selecteren en vervolgens aangeven wanneer hij wil gaan. Dit staat standaard op “zo snel mogelijk”. Als Marijn wil dan kan hij ook een andere dag en tijdstip opgeven. In mijn code controleer ik of er bijvoorbeeld hetzelfde vertrek- en aankomststation wordt geselecteerd, zodat ik dit kan corrigeren. Tevens controleer ik of Marijn in de tijd-input wel daadwerkelijk nummers invult. Wanneer Marijn dit vaak genoeg probeert, verliest hij een leven. Wanneer alle levens op zijn, is er een explosie zichtbaar. Deze eerste test is zowel met de muis als met de HJKL toetsen te besturen. De tweede test is een variatie op deze eerste test, maar dan staan inputs onder elkaar. 

<img src="https://user-images.githubusercontent.com/60745347/116405728-3e2d8800-a830-11eb-9d97-92f3e54db498.png" width="50%" />
<img src="https://user-images.githubusercontent.com/60745347/116405684-3241c600-a830-11eb-91a8-8e90cc7369f1.png" width="50%" />
<img src="https://user-images.githubusercontent.com/60745347/116424806-1b0bd400-a842-11eb-9a69-563c8b4fc461.png" width="50%" />

<br>
<br>

Het prototype van deze test is [hier](https://elastic-lewin-ef1d4c.netlify.app/test3/) te bekijken. 

## Bevindingen test
### Situatie
Deze keer was Marijn er gelukkig wel, wat dus ook betekende dat we specifieke vragen aan Marijn konden stellen. Marijn zat weer achter zijn werkplek met zijn drie beeldschermen. Onze prototypes opende Marijn op zijn MacBook beeldscherm. 

### Algemene inzichten
- Marijn begint direct met het feit dat hij niet al om 8 uur ‘s ochtends de trein neemt ;);
- Grote elementen en elementen die dicht bij elkaar staan zijn goed;
- Met twee vingers swipen is onmogelijk voor Marijn. Hij kan op zijn trackpad maximaal één vinger gebruiken;
- Het boeken van reisassistentie zou met één knop kunnen. Marijn heeft eenmalig zijn benodigde hulpmiddelen ingesteld en zal daar verder niet snel iets aan wijzigen als hij een reis boekt;
- Van trackpad naar keyboard kost tijd, dus daarom probeert Marijn eerst de trackpad te gebruiken en als dat niet lukt gebruikt hij eventueel het toetsenbord;
- Huidige locatie gebruiken kan als gevolg hebben dat er een kleiner station dichter in de buurt is. Er bestaat een kans dat dit station geen reisassistentie biedt of alleen op bepaalde tijden. Marijn kent de medewerkers op de centrale stations, waardoor hij liever daar naartoe gaat. Zij kunnen dan helpen als er iets niet goed gaat. 

### Inzichten van mijn test
- Knoppen met de defaults werken goed. Marijn kan ze gemakkelijk gebruiken.
- Marijn vind het leuk dat ik werk en thuis heb gedaan als labels en dat ik deze bovenaan in de dropdown lijst heb gezet. Marijn vroeg of ik alle stations handmatig heb overgetypt. Toen gaf ik aan dat ik deze heb overgenomen van een lijst van NS stations met reisassistentie. Dat vond Marijn “helemaal goed!”;
- Heb je een voorkeur voor de manier waarop je de stations staan gesorteerd? Als je de lijst vaker gebruikt kan het handig zijn om de laatst geselecteerde variant bovenaan te zetten. Tevens is het handig om te herkennen als iemand meerdere keren achter elkaar naar bijv. Utrecht gaat om deze dan ook een hogere plaats te geven. Vergelijkbaar met het sorteren van pasjes in een portemonnee. 
- Bij het kiezen van een datum heb ik de komende 7 dagen neergezet. Is dit voldoende? Je kunt wel weken vooruit boeken maar er is niemand die dit doet. Marijn heeft het dan ook niet nodig. 
- Aan het einde van de eerste test wees ik Marijn erop dat hij een drietal levens krijgt. Als hij het prototype probeert stuk te maken dan verliest hij een leven en als alle levens op zijn dan laat ik de website ontploffen. Marijn reageerde heel positief. Hij vond het erg leuk en grappig dat het gebeurde. 
- Daarna wees ik Marijn op mijn tweede test. Wat eigenlijk een variatie is op de eerste test voor het invullen van een ander station en tijdstip. Hierbij heb ik de velden onder elkaar gezet in plaats van naast elkaar. De vraag was dan ook of Marijn onder elkaar fijner vind dan naast elkaar. Marijn gaf aan dat dit een goede vraag is. Hij heeft het liever onder elkaar. Hij wees erop dat het op zijn trackpad makkelijker is om van boven naar onder te bewegen dan naar links of rechts. Dit gedeelte is ook korter, waardoor de muis sneller op het punt is waar het moet zijn. 

## Conclusie
Het was erg leuk om dit keer de individuele prototypes met Marijn te kunnen testen. Het was goed om te zien dat de default knoppen fijn werken voor Marijn om snel een reis te plannen, het scheelt duidelijk extra moeite in vergelijking met het zelf moeten invullen van de opties. Het plannen van een andere reis verliep ook zonder problemen, maar er zijn nog wel optimalisaties mogelijk. Zo bleek uit de test dat Marijn het fijner vind dat input elementen onder elkaar staan in plaats van naast elkaar. Ook is het handig om het kiezen van een andere dag/tijd standaard al te tonen, in plaats van het eerst te verbergen en pas te tonen nadat je op de optie hebt geklikt. Dit scheelt weer een onnodige klik en muisbeweging. De nonsens die ik had toegevoegd in de vorm van levens vond Marijn erg leuk en hij moest er dan ook goed om lachen toen hij het prototype liet exploderen. Uit de testen van anderen heb ik ook een aantal goede inzichten kunnen halen. Bijvoorbeeld het gebruik van een trackpad vs toetsenbord. Tijdens mijn test gebruikte Marijn alleen het trackpad, maar wellicht wil hij soms ook het toetsenbord kunnen gebruiken. Het is daarom dus belangrijk dat dit ook kan. Een ander inzicht ging over het toevoegen van een “gebruik mijn locatie” optie. Ik dacht er eerst ook aan om dit als extra toe te voegen, maar uit de feedback van Marijn op een ander prototype werd duidelijk dat dit voor hem ook juist erg onhandig kan zijn.

### Vervolgstappen 
Het startscherm van de app met de standaard opties beviel goed. Voor het tweede scherm, waarbij Marijn een ander type reis kan plannen, dien ik de lay-out te veranderen. Het is belangrijk dat alle opties onder elkaar staan. Ook wil ik de extra klik voor het kiezen van een andere dag/tijd weghalen. Momenteel heb ik als nonsens een spelelement met levens die kan eindigen in een exploderende website. Als dit gebeurt gaat de explosie alleen niet meer weg. Het lijkt me goed om dit wel te doen :). 


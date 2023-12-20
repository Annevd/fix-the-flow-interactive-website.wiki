## Code/design review 📆 4-12-2023
Ik heb met een tweedejaars mijn wireflow besproken. Zij zei dat het duidelijk getekend was en wat de interactie was. 

Iets wat ik nog zou kunnen toevoegen volgens haar is een extra wireframe voor een hover op de buttons in de popup. Deze heb ik daarna verwerkt en toegevoegd aan de Ontwerpen pagina bij 2.1.

## Code/design review 📆 6-12-2023

Vandaag heb ik opnieuw feedback gekregen van een tweedejaars. Deze heb ik verwerkt en en mijn nieuwe ontwerp in de wiki gezet.

**Tips**

- De optie van een boek verwijderen, misschien een popup melding aangeven dat het boek is verwijderd of een animatie zodat de gebruiker begrijpt dat het boek is verwijderd.

- De userstory erbij schrijven.

**Tops**
- Mooie schets goed dat je met kleuren aangeeft waar de gebruiker interactie heeft.

## HTML Validator 📆 6-12-2023

Ik heb op elke pagina van mijn website een html validator uitgevoerd en de problemen opgelost.

**Deze meldingen kreeg ik bij het testen van mijn pagina:**

![image](https://github.com/Annevd/fix-the-flow-interactive-website/assets/144004647/f9ec1764-801d-4141-ab79-aaf801baa4bd)

Dit heb ik opgelost door de ```<p>``` te veranderen in een ```<span>``` en de ```<section>``` in een ```<div>```.

## User test 📆 15-12-2023

### 1. Maak een lijst met taken die je wilt testen

1. Een boek van je leeslijst verwijderen.

### 2. Verander de taken in scenario's

Je zit thuis en wil graag een nieuw boek lezen. Je gaat je leeslijsten op jouw OBA account doorkijken om te beslissen welk boek je wilt lezen. Je ziet een boek op de leeslijst die jouw interesse _niet_ meer heeft. Je verwijdert het boek van je leeslijst. 

### 3. Proef-test de scenario's

Ik heb mijn scenario laten lezen en testen door een medestudent. Het was voor haar duidelijk te volgen en het werkte zoals het hoort.

### 4. Test met gebruikers

Tot slot heb ik mijn scenario laten testen door een gebruiker, een tweedejaars student. Ik heb haar aangemoedigd hardop te denken, dit waren de **resultaten:**

Ten eerste zei ze dat ze overweldigd was na het voor het eerst zien van mijn pagina, waarom precies kon ze niet plaatsen. Ze wist echter wel meteen wat ze moest doen na het lezen van mijn scenario en kon daarna ook snel de verwijderknop van een boek vinden. Na het klikken van de verwijderknop was het duidelijk dat ze op "Ja, verwijderen" moest klikken. Na het klikken van deze knop was het ook duidelijk dat ze op het kruisje moest klikken om het venster weer te verlaten. 

**Conclusie:**
De pagina is misschien een beetje druk en overweldigend, maar de interactie werkte goed en was makkelijk om te vinden en gebruiken. Mijn geschreven scenario was duidelijk en ze wist meteen wat ze moest doen.

## User Interface Design 📆 18-12-2023

![Feedforward](https://github.com/Annevd/fix-the-flow-interactive-website/assets/144004647/1a17750a-57fe-4b37-be06-231df6d6bcda)

_**Feedforward:**_

Ik heb meerdere feedforwards in mijn interactie. Om te beginnen het prullenbakje. Dit laat de gebruiker weten dat als ze op deze knop drukken, ze iets kunnen verwijderen. Vervolgens de knoppen "Ja, verwijderen" en "Nee, annuleren". Als de gebruiker op ja drukt, kun je verwachten dat je boek wordt verwijderd en als je op nee drukt, dat je terug gaat naar de homepagina. Tot slot het kruisje. De gebruiker kan hier verwachten dat als je op het kruisje drukt, je het venster verlaat.

_**Feedback:**_

Nadat de gebruiker op "Ja, verwijderen" klikt krijgt de gebruiker feedback dat de actie gelukt is.

_**Progressive disclosure:**_

Nadat de gebruiker op het prullenbakje klikt, verschijnt er een popup waarin de gebruiker kan kiezen tussen twee opties. De achtergrond wordt donker en alleen nodige informatie wordt getoond.

### Feedback medestudent

"Dit is duidelijk beeldmateriaal over jouw interactie met een goede uitleg over de feedforward en feedback. Ook is het goede uitleg wat de progressive disclosure. Ik geef dit een dikke 10! Helemaal top, doe je goed!"

Deze opdracht heeft mij geholpen beter in te zien wat feedback en feedforward nou eigenlijk inhoudt en hoe belangrijk het is om dit duidelijk te hebben. Dit ga ik meenemen in het vervolg.

## Lighthouse test 📆 19-12-2023

Op elke pagina heb ik een lighthouse test uitgevoerd waar allemaal hetzelfde resultaat uitkwam. Namelijk dat veel buttons nog geen accessible name hadden. Om dit op te lossen en de score naar 100 te maken heb ik alle knoppen een toepasselijke ```aria-label: ...;``` gegeven. Nu komt de score uit op 100.

![image](https://github.com/Annevd/fix-the-flow-interactive-website/assets/144004647/6c02334b-88c4-4da8-85f8-9f26ebe0c5d3)
![image](https://github.com/Annevd/fix-the-flow-interactive-website/assets/144004647/f1d3d967-79b2-4215-b8c2-4f55bb551679)

## Opdracht: Zero state 📆 20-12-2023

_**1. Wat is er?**_

De OBA website waar je een lijst heb met opgeslagen boeken kan zien. Je kan zoeken naar boeken en de boeken sorteren. Je bent ingelogd op een account waar je kan zien hoelang je al lid bent van de OBA. Ook is er een navigatie om te navigeren naar andere pagina's. Er zijn knoppen om een boek toe te voegen aan een lijst en om een boek te verwijderen van een lijst. Ook is er een pagination om naar een volgende pagina te wisselen en om dark mode toe te passen.

_**2. Waar ben je?**_

Ik ben op de OBA website in een leeslijst en ik kan als ik wil terug naar een algemeen scherm met mijn lijsten.

_**3. Waar kan je naartoe?**_

_Je kan naar:_

* een overzicht van al mijn lijsten
* de volgende of vorige pagina
* de pagina van elk individueel boek
* een navigatie menu
* een venster  om een boek te verwijderen
* een boek toevoegen aan een lijst 
* een venster met meer boeken van de auteur

_**4. Feedback tweedejaars**_

Over de micro interactie heb ik geen feedback gekregen. Echter over de rest van mijn design heb ik een aantal punten feedback gekregen die we samen uitgetekend hebben.

* Op groot scherm het menu vast open zetten aan de linkerkant, op mobiel scherm wel nog steeds hamburgermenu.
* Op groot scherm de pagina meer margin links en rechts geven en centreren, ook de navigatie. (zie [bol.com](bol.com) als voorbeeld)
* Het OBA logo in de navigatiebar
* I.p.v. "terug naar mijn lijsten", duidelijker zoals "mijn lijsten/**lijst 1**"
* De plus knop minder primair maken, dus meer zoals een link en minder als een grote knop.
* Het prullenbakje links uitlijnen zodat hij ín het hokje van het boek valt.
* Wat als er nog geen boeken op de lijst staan? (zero state): donkergrijze vakjes die toekomstige boeken moeten voorstellen met in het eerste vakje een plus met daaronder de tekst "voeg boek toe".

![IMG_8813](https://github.com/Annevd/fix-the-flow-interactive-website/assets/144004647/64dbe310-12b0-413d-902f-ced9dc44f490)
![IMG_8814](https://github.com/Annevd/fix-the-flow-interactive-website/assets/144004647/359dcdd2-6f3d-433b-bf66-f48578d07792)


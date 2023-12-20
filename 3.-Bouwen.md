# Conventies

Ik werk aan de hand van 5 gekozen code conventions uit [deze bron](https://google.github.io/styleguide/htmlcssguide.html). Daarnaast gebruik ik standaard een indentation van één tab.

## 3.1.4 Multimedia Fallback:

"For images that means use of meaningful alternative text (alt) and for video and audio transcripts and captions, if available."

![Schermafbeelding 2023-10-09 104836](https://github.com/Annevd/the-client-website/assets/144004647/d582627b-e5f8-43af-8e2a-9901ba980ff8)

## 3.2.1 General Formatting:

"Use a new line for every block, list, or table element, and indent every such child element."

![Schermafbeelding 2023-10-09 105127](https://github.com/Annevd/the-client-website/assets/144004647/e1cf6feb-094d-48dc-b33f-5aaa506b8a51)

## 3.2.3 HTML Quotation Marks:

"When quoting attributes values, use double quotation marks."

![Schermafbeelding 2023-10-09 104836](https://github.com/Annevd/the-client-website/assets/144004647/7e1fabf7-e897-4fba-8a07-c46a112952f7)

## 4.1.10 Leading 0's:

"Put 0s in front of values or lengths between -1 and 1."

![Schermafbeelding 2023-10-09 105525](https://github.com/Annevd/the-client-website/assets/144004647/37f1e9f2-cfe5-40e2-9de3-0c04aa4b2cc7)

## 4.2.6 Selector and Declaration Separation:

"Always start a new line for each selector and declaration."

![Schermafbeelding 2023-10-09 105725](https://github.com/Annevd/the-client-website/assets/144004647/0fa36650-7aef-487c-83e9-4e149caf994d)

# Process

### 📆 6 december 2023

Vandaag ben ik begonnen met het coderen van een user interaction. De bedoeling is dat als een gebruiker op de prullenbak klikt om een boek te verwijderen, dat de gebruiker eerst een waarschuwing krijgt om hier mee door te gaan of de actie te annuleren. Aan de hand van addEventListener, querySelector, classList en getElementById  heb ik mijn javascript code geschreven. 

In de code heb ik uitgelegd wat elk stukje code doet.

**De code gaat als volgt:**
```JS
// Hier definieer ik mijn variabelen waarmee ik de javascript code kan gaan schrijven

const showButton = document.getElementById("button");    // hiermee selecteer ik de prullenbak waar je op kan klikken om de popup te openen
const dialog = document.querySelector("dialog");    // hiermee selecteer ik de eerste popup/dialog
const closeButton = document.getElementById("popup-close");    // hiermee selecteer ik de knop met "nee, annuleren" om uit de eerste popup te gaan
const deleteButton = document.getElementById("popup-delete");    // hiermee selecteer ik de knop met "ja, verwijderen" om naar de volgende popup te gaan
const dialogSuccess = document.getElementById("dialog-success");    // hiermee selecteer ik de volgende popup/dialog (succes melding)
const closeButtonSuccess = document.getElementById("success-close");    // hiermee selecteer ik het kruisje om uit de popup te gaan




// Opent de waarchuwing popup
showButton.addEventListener("click", () => {
  dialog.showModal(); //opent de popup als je op de prullenbak klikt
  document.querySelector("body").classList.add("dont-scroll"); //toggled de class dat ervoor zorgt dat je in de popup niet kan scrollen
});


// Sluit de waarschuwing popup als gebruiker op nee klikt
closeButton.addEventListener("click", () => {
  dialog.close();
  document.querySelector("body").classList.remove("dont-scroll"); // verwijderd de classlist zodat je weer kan scrollen
});


// Opent succesvolle melding als gebruiker op ja klikt
deleteButton.addEventListener("click", () => {
  dialog.close(); // sluit eerste popup
  dialogSuccess.showModal(); // opent tweede popup
} )


// Sluit de succes melding als de gebruiker op het kruisje klikt
closeButtonSuccess.addEventListener("click", () => {
  dialogSuccess.close();
  document.querySelector("body").classList.remove("dont-scroll"); // verwijderd de classlist zodat je weer kan scrollen
})
```

**De popup ziet er vervolgens zo uit:**

![Schermafbeelding 2023-12-06 161912](https://github.com/Annevd/fix-the-flow-interactive-website/assets/144004647/ae90461a-6ec4-4e1b-a857-6f994a92d6c0)


**Bronnen die ik voor deze code gebruikt heb:**
* Tutorial [if you only know one thing about JavaScript, this is what I would recommend](https://css-tricks.com/video-screencasts/150-hey-designers-know-one-thing-javascript-recommend/)
* [MDN ClassList](https://developer.mozilla.org/en-US/docs/Web/API/Element/classList)
* [MDN QuerySelector](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector)
* [MDN addEventListener](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)


### 📆 7 december 2023

De javascript die ik gister had geschreven werkte maar alleen voor de eerste delete button. 
Nu heb ik ervoor gezorgd dat je door middel van een forEach loop op elke delete knop kan klikken. 

Ik heb als eerste de variabele die die knop selecteert veranderd van een getElementById naar een document.querySelectorAll met de class name van de knop. Vervolgende heb ik het eerste stukje code om de popup te openen veranderd naar een forEach loop zodat je op alle knoppen kan klikken.

```JS
const showButton = document.querySelectorAll(".delete-btn"); // hiermee selecteer ik alle 6 buttons
const dialog = document.querySelector("dialog"); // hiermee selecteer ik de eerste popup/dialog
const closeButton = document.getElementById("popup-close"); // hiermee selecteer ik de knop met "nee, annuleren" om uit de eerste popup te gaan
const deleteButton = document.getElementById("popup-delete"); // hiermee selecteer ik de knop met "ja, verwijderen" om naar de volgende popup te gaan
const dialogSuccess = document.getElementById("dialog-success"); // hiermee selecteer ik de volgende popup/dialog (succes melding)
const closeButtonSuccess = document.getElementById("success-close"); // hiermee selecteer ik het kruisje om uit de popup te gaan


// Openen waarchuwing popup
showButton.forEach((button) => // forEach zorgt ervoor dat het door elke button met de class .delete-btn loopt zodat je op alle 6 prullenbakjes kan klikken
button.addEventListener("click", () => {
  dialog.showModal(); //opent de popup als je op de prullenbak klikt
  document.querySelector("body").classList.add("dont-scroll"); //toggled de class dat ervoor zorgt dat je in de popup niet kan scrollen
})
);
```

Daarnaast heb ik een issue verwerkt over de consistentie van de leeslijst knoppen. Deze heb ik nu gelijk aan de rest gemaakt.

**Before/after:**

![image](https://github.com/Annevd/fix-the-flow-interactive-website/assets/144004647/563d0992-4386-414c-8582-d899c5792143)
![image](https://github.com/Annevd/fix-the-flow-interactive-website/assets/144004647/29e88ca2-742f-4913-8f80-0cd076192b97)

Ook heb ik de rode kleur van alle hovers veranderd naar twee andere secundaire kleuren:

```CSS
    --primary-color: #2C8EC2;
    --secundary-color: #2A9077;
```

Tot slot heb ik het stukje tekst waar het aantal boeken dat op je leeslijst staat veranderd naar onder de aanbevolen boeken in plaats van in de knop zelf.

![image](https://github.com/Annevd/fix-the-flow-interactive-website/assets/144004647/ba28e036-0925-4cce-ad4f-e124b824972d)

### 📆 12 december 2023

Vandaag heb ik naar aanleiding van de feedback een homepagina gemaakt voor de leeslijsten. Vanaf hier kan je naar specifieke lijsten navigeren.
Op mobile heb ik 4 leeslijst knoppen onder elkaar gezet met ```display: flex;``` en ```flex-direction: column```. Op grotere schermen heb ik met een ```display: grid;``` d.m.v 2 columns en 2 rijen de knoppen naast en onder elkaar gezet.

![Schermafbeelding 2023-12-12 1441372](https://github.com/Annevd/fix-the-flow-interactive-website/assets/144004647/2644c460-810d-4eb2-a975-dc5c4c2a6afa)
![Schermafbeelding 2023-12-12 144052](https://github.com/Annevd/fix-the-flow-interactive-website/assets/144004647/c979c506-0d33-4827-9af5-9f34c1436862)

### 📆 14 december 2023

Ik ben gaan proberen om al mijn CSS popups te veranderen naar ```<dialog>``` met Javascript. Omdat ik best veel overlap met class names heb en meerdere popups heb die net iets anders zijn ben ik begonnen het te maken in codepen. Dit was goed gelukt, minus de styling.
De HTML en CSS zijn vrijwel hetzelfde behalve dat het in plaats van een ```<div>``` een ```<dialog>``` is en op een paar andere dingen na. De Javascript werkt ook precies hetzelfde als bij de verwijderen interactie.

Zie [hier](https://codepen.io/Annevd/pen/bGzyqbB) de link naar mijn codepen.

Ik heb geprobeerd dit ook zo te bouwen in mijn daadwerkelijke code maar tot nu toe is dat nog niet gelukt. Ik krijg de styling niet voor elkaar en sommige dingen overlappen. Omdat ik heel veel regels code heb en ook best veel dubbele dingen vind ik het lastig om dit goed te optimaliseren. Mocht het deze sprint niet meer lukken, weet ik in ieder geval voor een volgende keer hoe ik wél een goede popup kan maken met ```<dialog>``` en Javascript in plaats van een ```<div>``` met CSS en Id's.


### 📆 18 december 2023

Ik heb op basis van feedback van een tweedejaars die zei dat de leeslijstpagina een beetje druk was, de leeslijst knoppen boven de boeken weggehaald. Deze waren toch een beetje overbodig omdat deze knoppen al op de leeslijst homepage te vinden zijn. Zo oogt de pagina al iets rustiger.

_**Before:**_

![image](https://github.com/Annevd/fix-the-flow-interactive-website/assets/144004647/392c2c59-ecfc-4bdf-8c03-54638c7333b0)

_**After:**_

![image](https://github.com/Annevd/fix-the-flow-interactive-website/assets/144004647/47a41a9c-305a-4562-97f5-3d96f4c9be69)

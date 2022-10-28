# All Human - WCAG Audit

Ik voer de audit test uit op www.bibelebon.nl.

Ik heb Lighthouse de website laten scannen op Accessibility. Daaruit is een rating van **90** gekomen.


<img width="1080" alt="Screenshot 2022-10-26 at 10 21 15" src="https://user-images.githubusercontent.com/64197688/197973388-a03ff929-eb4d-4da7-bbbb-dcc2ff2705a4.png">


## Geanalyseerde data van Lighthouse

* Background and foreground colors do not have a sufficient contrast ratio.
   * Low-contrast tekst is slecht of onmogelijk te lezen voor veel gebruikers. 
   * Zorg dat het contrast een minimale ratio heeft van 4.5:1 voor kleine tekst, en 3:1 voor grote tekst.

* `[id]` attributes on active, focusable elements are not unique.
   * Alle focusbare elementen moeten een unieke`id` hebben zodat ze zichtbaar zijn voor assisterende technologiën.

* Links do not have a descernible name
   * Linktekst (en alternatieve tekst voor afbeeldingen, indien gebruikt als links) die duidelijk, uniek en scherp is, verbetert de navigatie-ervaring 
     voor gebruikers van schermlezers.


## Handmatige check

### Keyboard check

* Tabben gaat volgens de visuele volgorde. 
* Er is een focus indicator, een white dotted outline. Het contrast is alleen erg matig.
* Dropdown tabbing werkt prima, de dropdown valt open en er blijft ook focus op waar de gebruikers zich in de tabjes bevindt. 

### Screenreader check

* Alle links bevatten een beschrijving van de link.
* De images bevatten een alt-text.
* Er is een enkele image die een `alt` bevat, alleen wordt deze niet opgenomen in de screenreader omdat het niet gedefinieert staat als `alt=" " `.

### Interactieve elementen checken - (links & buttons)

* De dropdown menu's worden gehighlight met een donkere kleur wanneer de gebruiker er overheen hovered.
* De cursor verandert wanneer de gebruikbaar een interactieve actie kan initializeren.

### Headings & landmarks

* Er is een goede HTML hiërarchie te zien.
* Er is een div met een class="header", dit is volgens mij niet helemaal goede semantiek binnen de HTML.









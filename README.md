# Homepage Groen & Zo

Homepage gebouwd met alleen HTML en CSS. Geen framework of JavaScript.

- `index.html` - header, menu, hero en bestsellers
- `styles.css` - mobile first met één media query (1000 px)
- `images/` - foto's

## Keuzes

- Semantische HTML: `header`, `nav`, `main`, `section`, `article`, één `h1` en echte links.
- Kleuren, font en zijmarge staan als variabelen in `:root`.
  Van de variabelen verandert op desktop alleen `--side-margin`, zodat de zijmarges overal meegaan.
- Alles wat alleen op mobiel of alleen op desktop te zien is, heeft de klasse `mobile-only` of `desktop-only`.
- De kerstactie is een flexbox-kolom. Op mobiel staat de tekst boven de foto.
  Op desktop zet `order: -1` de foto bovenaan.
- Geen vaste hoogtes voor foto's: ze schalen mee via `aspect-ratio` en `object-fit: cover`.

## Met meer tijd

### Verschillen met het ontwerp

- **Foto's op mobiel:** het ontwerp toont de hele pot met sneeuwvlokken en meer van de Monstera en de Ficus.
  Nu gebruik ik overal de krappere uitsneden van desktop. Met `<picture>` zou ik, als ik meer tijd had, op mobiel een eigen uitsnede laden.
- **Tussenmaten:** het ontwerp is er voor 390 en 1440 px. Daartussen werkt de pagina, maar is die nog niet verfijnd. Op tablet is de kerstfoto erg groot, en op heel smalle telefoons (320 px) zijn de drie kaarten krap.

### Functionaliteit

- **Menu:** het hamburgermenu linkt nu naar een aparte pagina. Ik zou het laten openklappen met het HTML-attribuut `popover`, zonder JavaScript.
- **Zoeken:** het zoekveld doet nog niets. Ik zou er een formulier met een resultatenpagina van maken, en zoeken ook op mobiel toevoegen in het hamburgermenu.
- **Winkelmand:** het aantal (2) staat vast in de HTML. Ik zou het laten meetellen met wat er echt in de mand zit.
- **Maat kiezen:** "Kies maat" zou de beschikbare maten en prijzen tonen, zodat je een plant direct kunt toevoegen.
- **Pagina's:** de meeste links verwijzen naar pagina's die nog niet bestaan.

### Afwerking

- Duidelijke `hover`- en `focus`-stijlen voor knoppen, links en kaarten.
- Scherpere foto's voor schermen met een hoge resolutie.
- Testen op echte telefoons, in meerdere browsers en met een screenreader.
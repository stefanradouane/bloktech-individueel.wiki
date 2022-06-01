# 💬 Text Editor

Als code editor gebruik ik 'Visual Studio Code'. In deze editor werk ik aan verschillende bestands extenties. Ik vind Visual Studio Code een handige app waar je veel thema's en extenties kunt toevoegen. Ik heb onderzoek gedaan naar verschillende thema's, en naar een aantal extenties.

## Thema

Ik heb alle standaard thema's die Visual Studio Code heeft te bieden geprobeerd, en gekeken wat ik er van vond. Uiteindelijk heb ik er toch voor gekozen, om het thema te houden die standaard stond ingesteld, dit is he thema: Dark+ (default dark). Ik heb gekozen voor dit thema, omdat ik het al een tijdje gebruik en anders weer opnieuw moet wennen aan de verschillende kleuren die de editor geeft aan bijvoorbeeld een functie of een variabel.

### Mijn huidige thema

<img width="537" alt="Schermafbeelding 2022-05-09 om 10 04 25" src="https://user-images.githubusercontent.com/94455025/171413042-8fd32f3b-9906-4433-a784-048f1fe2e642.png">

### Thema's die ik heb geprobeert

<img width="49%" alt="Schermafbeelding 2022-05-09 om 10 09 06" src="https://user-images.githubusercontent.com/94455025/171413075-135abaf6-8777-4b66-b5a3-7204f9da82e5.png">
<img width="49%" alt="Schermafbeelding 2022-05-09 om 10 09 36" src="https://user-images.githubusercontent.com/94455025/171413092-fb6bf350-683b-4d38-919c-0f8b61338146.png">

## Font

Ik heb niks gedaan met de instellingen van het font, ik heb de instellingen doorgenomen vond het wel prima zo.

<img width="400" alt="Schermafbeelding 2022-05-09 om 10 15 11" src="https://user-images.githubusercontent.com/94455025/171413161-65f7f750-7a43-483b-82a1-b369a9664ebe.png">

### Brackets

Bij dit standaard thema zijn ook alle brackets ({[]}) dezelfde kleur wit. Dit vond ik niet heel overzichtelijk, daarom heb ik een extentie gedownload in Visual Studio Code, die 'Bracket Pair Colorizer 2' heet. Om deze extentie te laten werken, moet je wel een klein beetje code in het settings.json van Visual Studio Code toevoegen. Dit kan ook via de instellingen. Ik heb zelf de kleuren van de brackets veranderd, naar opvallende kleuren, zodat ik duidelijk overzicht heb wat de verschillende scopes zijn.

```JSON
"bracket-pair-colorizer-2.colorMode":"Consecutive",
"bracket-pair-colorizer-2.depreciation-notice": false,
"bracket-pair-colorizer-2.colors": [
    "Orange",
    "Orchid",
    "Green"
],
"bracket-pair-colorizer-2.showBracketsInGutter": true,
"bracket-pair-colorizer-2.showBracketsInRuler": true
```

<img width="428" alt="image" src="https://user-images.githubusercontent.com/94455025/171413581-ab413da1-764f-415f-8b1e-b719bde068fb.png">

## Extenties

Daarnaast heb ik een aantal andere extenties geinstalleerd. Dit zijn:

1. Bracket Pair Colorizer 2 // Uitgelegd bij het thema hierboven.
2. Prettier // Ik heb Prettier gebruikt, dit leg ik verder uit bij [Linters & Formatters](https://github.com/stefanradouane/bloktech-individueel/wiki/linters).
3. Live Server // Met deze extentie kun je een 'live server' maken van de html pagina bijvoorbeeld. Ik heb deze extentie tijdens dit project niet gebruikt, omdat ik zelf een server heb gemaakt met node.js. Deze extentie gebruik ik, zodat ik een localhost server kan gebruiken en ik niet de bestandsextentie hoef op te zoeken in de browser.

---

## Bronnen

-   Bron: [Bracket Pair Colorizer 2](https://marketplace.visualstudio.com/items?itemName=CoenraadS.bracket-pair-colorizer-2)
-   Bron: [Prettier](https://prettier.io/)
-   Bron: [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)

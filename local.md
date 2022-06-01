# Text Editor

Als code editor gebruik ik 'Visual Studio Code'. In deze editor werk ik aan verschillende bestands extenties. Ik vind Visual Studio Code een handige app waar je veel thema's en extenties kunt toevoegen. Ik heb onderzoek gedaan naar verschillende thema's, en naar een aantal extenties.

## Thema

Ik heb alle standaard thema's die Visual Studio Code heeft te bieden geprobeerd, en gekeken wat ik er van vond. Uiteindelijk heb ik er toch voor gekozen, om het thema te houden die standaard stond ingesteld, dit is he thema: Dark+ (default dark). Ik heb gekozen voor dit thema, omdat ik het al een tijdje gebruik en anders weer opnieuw moet wennen aan de verschillende kleuren die de editor geeft aan bijvoorbeeld een functie of een variabel.

### Mijn huidige thema

![image](https://user-images.githubusercontent.com/94455025/171412386-c652464b-989e-4bc8-a827-7a28e1306619.png)

### Thema's die ik heb geprobeert

![image](https://user-images.githubusercontent.com/94455025/171412413-629f4c16-904a-4f65-8b5d-527cfe54ff28.png)
![image](https://user-images.githubusercontent.com/94455025/171412431-ca8e815f-6616-4d12-b8f8-8d63dfd4d164.png)

## Font

Ik heb niks gedaan met de instellingen van het font, ik heb de instellingen doorgenomen vond het wel prima zo.

![image](https://user-images.githubusercontent.com/94455025/171412782-30c22cb9-6e69-46b4-a7b3-917565df435d.png)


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

SS editor before & after brackets

## Extenties

Daarnaast heb ik nog een aantal andere extenties geinstalleerd. Dit zijn:

1. Bracket Pair Colorizer 2 // Uitgelegd bij het thema hierboven.
2. Prettier // Ik heb Prettier gebruikt, dit leg ik verder uit bij [Linters & Formatters](https://github.com/stefanradouane/bloktech-individueel/wiki/linters).
3. Live Server // Met deze extentie kun je een 'live server' maken van de html pagina bijvoorbeeld. Ik heb deze extentie tijdens dit project niet gebruikt, omdat ik zelf een server heb gemaakt met node.js. Deze extentie gebruik ik, zodat ik een localhost server kan gebruiken en ik niet de bestandsextentie hoef op te zoeken in de browser.

-   What code editor do you use and why? Tried any different editor?
-   What themes and fonts are you using and why?
-   Do you use any specific extensions that you find handy?
-   Did you tweak your settings.json in your code editor do enable / disable features?
-   Do you have any custom dotfiles?
-   Did you change your CLI (shell), change your prompt, create aliases?

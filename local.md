# Test Editor

Als code editor gebruik ik 'Visual Studio Code'. In deze editor werk ik aan verschillende bestands extenties. Ik vind Visual Studio Code een handige app waar je veel thema's en extenties kunt toevoegen. Ik heb onderzoek gedaan naar verschillende thema's, en naar een aantal extenties.

## Thema

Ik heb alle standaard thema's die Visual Studio Code heeft te bieden geprobeerd, en gekeken wat ik er van vond. Uiteindelijk heb ik er toch voor gekozen, om het thema te houden die standaard stond ingesteld, dit is he thema: Dark+ (default dark). Ik heb gekozen voor dit thema, omdat ik het al een tijdje gebruik en anders weer opnieuw moet wennen aan de verschillende kleuren die de editor geeft aan bijvoorbeeld een functie of een variabel.

### Brackets

Bij dit standaard thema zijn ook alle brackets ({[]}) dezelfde kleur wit. Dit vond ik niet heel overzichtelijk, daarom heb ik een extentie gedownload in Visual Studio Code, die 'Bracket Pair Colorizer 2' heet. Om deze extentie te laten werken, moet je wel een klein beetje code in het settings.json van Visual Studio Code toevoegen. Dit kan ook via de instellingen. Ik heb zelf de kleuren van de brackets veranderd, naar opvallende kleuren, zodat ik duidelijk overzicht heb wat de verschillende scopes zijn.

```
// settings.json file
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

<!-- SS editor before & after -->

## Extenties

Daarnaast heb ik nog een aantal andere extenties geinstalleerd. Dit zijn:

1. Bracket Pair Colorizer 2 // Uitgelegd bij het thema hierboven.
2. ESLint // Ik heb ESLint gebruikt, dit leg ik verder uit bij [Linters & Formatters](https://github.com/stefanradouane/bloktech-individueel/wiki/linters).
3. Prettier // Ik heb Prettier gebruikt, dit leg ik verder uit bij [Linters & Formatters](https://github.com/stefanradouane/bloktech-individueel/wiki/linters).
4. Live Server // Met deze extentie kun je een 'live server' maken van de html pagina bijvoorbeeld. Ik heb deze extentie tijdens dit project niet gebruikt, omdat ik zelf een server heb gemaakt met node.js. Deze extentie gebruik ik, zodat ik een localhost server kan gebruiken en ik niet de bestandsextentie hoef op te zoeken in de browser.

-   What code editor do you use and why? Tried any different editor?
-   What themes and fonts are you using and why?
-   Do you use any specific extensions that you find handy?
-   Did you tweak your settings.json in your code editor do enable / disable features?
-   Do you have any custom dotfiles?
-   Did you change your CLI (shell), change your prompt, create aliases?

# 🎗️ Linters & Formatters

Linters zijn er om je code te verbeteren, een linter analyseert de broncode en is op zoek naar problemen. Het voordeel van een linter is dat je minder fouten maakt & leesbare code schrijft. Linters werken goed samen met formatters, een formatter maakt je code consistent en duidelijk leesbaar het veranderd bijvoorbeeld alle spaties hetzelfde of het maakt alle quotes hetzelfde.

## Linter

### ESLint

Ik heb deze linter gedownload met npm. Ik heb het opgeslagen als devDependency, omdat je ESLint alleen maar gebruikt om de code te analyseren.

```zsh
npm install eslint --save-dev
```

Om ESLint te configureren heb ik twee bestanden aangemaakt, dit zijn .eslintignore & .eslintrc.json.

#### .eslintignore

Dit bestand maak je om te zorgen dat dat eslint niet ik elke node_module en map gaat kijken en je niet 7000 errors terug krijgt. Ik heb de volgende regels aan dit bestand toegevoegd:

```
// .eslintignore file
/node_modules
```

#### .eslintrc.json

In dit bestand heb ik de regels van ESLint bepaald. Deze zijn regels zijn bijvoorbeeld alleen maar dubbele quotes & altijd alinea's. Ik heb hieronder de volledige code uit dit bestand toegevoegd.

```JSON
{
    "env": {
        "browser": true,
        "commonjs": true,
        "es2021": true
    },
    "extends": "eslint:recommended",
    "parserOptions": {
        "ecmaVersion": "latest"
    },
    "rules": {
        "indent": [
            "error",
            "tab"
        ],
        "linebreak-style": [
            "error",
            "unix"
        ],
        "quotes": [
            "error",
            "double"
        ],
        "semi": [
            "error",
            "always"
        ]
    }
}
```

#### Gebruik ESLint

Om daadwerkelijk ESLint ook te kunnen gebruiken heb ik in het package.json bestand een lint script toegevoegd. Dit kun je uitvoeren door `npm run lint` in de terminal te typen. De code wat ik aan het package.json bestand heb toegevoegd is:

```json
{
	"scripts": {
		"lint": "eslint --fix ./"
	}
}
```

> Omdat ik --fix heb toegevoegd aan het script worden automatisch de foutmeldingen opgelost.

### JSHint

Naast ESLint heb ik ook JSHint onderzocht en mijn mening is gevormd na het lezen van een artikel op testim. In dit artikel wordt beschreven dat ESlint gemakkelijker in te stellen is, en dat de foutmeldingen gemakkelijker te begrijpen zijn en dat je de foutberichten van JSHint moet ontleden. ESLint maakt duidelijk welke problemen het heeft met je code, en het is gemakkelijker in te stellen. ESLint is ook de meest populaire bibliotheek voor codelinting binnen de bredere JavaScript-gemeenschap. Meer projecten vertrouwen erop en veel meer mensen downloaden het per week dan JSHint aldus testim

## Formatters

Een formatter maakt je code dus consistent en duidelijk leesbaar, ik heb op [Text Editor](https://github.com/stefanradouane/bloktech-individueel/wiki/build) al geschreven dat ik 'Prettier' heb gebruikt als formatter. Ik heb naast 'Prettier' ook 'Beatify' gedownload, alleen vind ik dat prettier fijner werkt. Je kan makkelijk in het settings.json bestand van 'Visual Studio Code' aangeven welke instellingen je wilt gebruiken voor de formatter. Dit is daarom ook de reden dat ik 'Prettier' fijner vind werken. De volgende regels code in het settings.json bestand zorgt ervoor dat de code automatisch wordt geformatteerd als je de pagina opslaat.

```JSON
{
    "editor.formatOnSave": true,
    "prettier.tabWidth": 4,
    "prettier.useTabs": true
}
```

Naast de instellingen in het settings.json bestand kan je ook een .prettierrc bestand maken. Dit bestand zorgt ervoor dat iedereen die ook prettier gebruikt en werkt aan mijn project, dezelfde instellingen overneemt van prettier. De volgende regels code staan in dit bestand:

```JSON
{
  "tabWidth": 4,
  "useTabs": true
}
```

---

## Bronnen

-   Bron: [What is a linter and why your team should use it?](https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it)
-   Bron: [Why neem code formatters](http://www.newforms-tech.com/products/jindent/why-code-formatters)
-   Bron: [ESLint vs JSHint](https://testim.io/blog/eslint-vs-jshint/)
-   Bron: [ESLint](https://eslint.org/)
-   Bron: [JSHint](https://jshint.com/)
-   Bron: [Prettier](https://prettier.io/)
-   Bron: [Beatify](https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify)

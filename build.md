# 🏗️ Build Tools

In dit project heb ik geleerd over SCSS en dat je dit kan omzetten met een build tool naar een css bestand. Ik heb voor mijn project de css geschreven in een .scss bestand en heb dit met **_gulp_** omgezet naar een css bestand. Om dit te laten werken heb ik een gulpfile.js gemaakt. In dit bestand heb ik een functie geschreven die style.scss omzet in css bestand en dat constant aan het checken is of er een 'save' wordt gemaakt.

## .SCSS omzetten in .CSS

Om hiermee te starten heb je eerst globaal gulp nodig, zodat dat je `gulp` kan gebruiken in de terminal. Dit doe je door met het volgende command:

```zsh
npm install gulp -g
```

Om een SCSS om te zetten in CSS heb ik nog een aantal node_modules moeten installeren. Ik heb deze modules geinstalleerd met het volgende command in de terminal:

```zsh
npm install gulp gulp-sass sass gulp-autoprefixer gulp-clean-css --save-dev
```

Met dit command worden er vijf devDependencies aangemaakt. Vervolgens kun je deze in het gulpfile.js requiren.

```javascript
// gulpfile.js file
const { src, series, dest, watch } = require("gulp");
const sass = require("gulp-sass")(require("sass"));
const prefix = require("gulp-autoprefixer");
const minify = require("gulp-clean-css");
```

Nadat ik deze devDependencies heb gerequired heb ik twee variabelen gemaakt, van de paths naar de juiste mappen.

```javascript
// De map waar het .scss bestand in zit
const styleSrc = "./public/scss/*.scss";
```

```javascript
// De map waar het .css bestand naartoe wordt verplaatst
const styleDist = "./public/dist/css";
```

Na het maken van de variabelen kon ik de functie schrijven dat het .SCSS bestand moet omzetten in een .CSS bestand.

```javascript
function style() {
	return src(styleSrc)
		.pipe(sass())
		.pipe(prefix("last 2 versions"))
		.pipe(minify())
		.pipe(dest(styleDist));
}
```

Ik kan nu deze functie exporteren zodat ik het kan aanroepen met `gulp style` dit doe je door onderaan het document `exports.style = style` te zetten. Op het moment dat je nu `gulp style` intypt in de terminal wordt het SCSS bestand omgezet in een minified CSS bestand, dit betekend dat alle regels CSS op regel 1 van het CSS bestand staan. Dit is sneller door de browser gelezen.

## Maken van een 'watch' functie

Op dit moment zou je elke keer dat je een verandering hebt gemaakt in het SCSS bestand opnieuw `gulp style` moeten typen, om het bestand om te zetten in een CSS bestand. Dit kan geautomatiseerd worden met de 'watch' functie gulp. Deze functie heb ik gemaakt door het volgende stuk code toe te voegen aan gulpfile.js:

```javascript
function watchTask() {
	watch(["public/scss/**/*.scss"], style);
}
```

Deze functie doet nu nog vrij weinig omdat hij nog niet wordt uitgevoerd. Dit komt omdat de functie nog niet wordt geëxporteerd. Dit doe je met het volgende stukje code:

```javascript
exports.default = series(style, watchTask);
```

exports.default betekend dat het wordt toegevoegd aan het default command van gulp dit is `gulp`. Series combineert functies tot een grote functie die achter elkaar worden uitgevoerd. Als je nu het gulpfile.js opslaat en `gulp` in de terminal typt zal gulp het style.scss bestand gaan 'watchen' op veranderingen en automatisch opslaan als style.css.

---

## Bronnen

-   Bron: [gulp](https://gulpjs.com/)
-   Bron: [sass](https://sass-lang.com/)
-   Bron: [gulp-sass](https://www.npmjs.com/package/gulp-sass)
-   Bron: [gulp-autoprefixer](https://www.npmjs.com/package/gulp-autoprefixer)
-   Bron: [gulp-clean-css](https://www.npmjs.com/package/gulp-clean-css)
-   Bron: [Video gulpfile](https://www.youtube.com/watch?v=5Qm1awYyVtI)

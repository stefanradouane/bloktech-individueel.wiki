# 🧮 Terminal

De terminal is een CLI (command-line-interface) dit is een interface dat volledig bestaat uit tekst, je vult er commands in en die bevatten opdrachten. Elke computer heeft een terminal, daarnaast kan de terminal ook een losse app zijn, bijvoorbeeld in de Visual Studio Code zit een ingebouwde terminal. Ik gebruik deze terminal zelf ook, omdat je zo gemakkelijk de terminal naast de code hebt.

## Thema

Je kan de terminal ook stylen, dit kan je doen via een .zshrc bestand, dit bestand kan je zelf configureren. Voor het thema heb ik Oh My ZSH gedownload, dit is een framework om mijn zsh gemakkelijk te kunnen configureren. Ik heb het thema ingesteld op 'fino'. Ik vind dit een mooi en overzichtelijk thema.

```
// .zshrc file
ZSH_THEME="fino"
```

### Oude style terminal
<img width="572" alt="Schermafbeelding 2022-05-09 om 16 34 10" src="https://user-images.githubusercontent.com/94455025/171462494-6292da87-7c3d-400b-8ea9-d1f3124614eb.png"><br>

### Nieuwe style terminal
<img width="572" alt="Schermafbeelding 2022-05-10 om 12 31 54" src="https://user-images.githubusercontent.com/94455025/171462508-3f27f338-4106-4963-aa77-3970e0056423.png">


## Commands

### Commands om dingen te doen met de mappen en bestanden die op je computer staan.

-   `cd` // Dit command gebruik je om de huidige map te veranderen.
-   `cd ..` // Je gebruikt de twee punten '..', om een map omhoog te gaan in de mappenstructuur.
-   `cd ~` // je gebruikt de '~', om de huidige map te veranderen naar de 'home directory' van de gebruiker.
-   `pwd` // Dit command geeft de huidige route van de map waar de terminal zich in bevind.
-   `ls -ls` // je krijgt een lijst met alle bestanden en mappen die er in die map zitten.
-   `touch` // Met dit command kun je een bestand aanmaken.
-   `mkdir` // Met dit command kun je een map aanmaken.
-   `rm` // Met dit command kun je een bestand of map verwijderen.

### Commands om git te gebruiken:

-   `git clone <url>` // Dit command gebruik je om een github repository te downloaden naar de huidige map waar de terminal zich in bevind.
-   `git add .` // Dit command gebruik je om een bestand toe te voegen, of in een keer alles wanneer je een '.' gebruikt inplaats van de bestand naam.
-   `git commit -m "bericht"` // Dit command gebruik je om een commit in github te maken. Bij een commit zet je ook een message, dit is meestal een logische naam van wat je daadwerkelijk hebt veranderd.
-   `git push` // Dit command gebruik je om alles naar github te versturen, en het opslaan te voltooien.
-   `git status` // Dit command geeft je een status wat er gebeurd is met bestanden.

### Commands om NPM en node.js te gebruiken:

-   `npm install` // Dit command installeert alle node_modules van de dependencies en devDependencies die zijn vermeld in het package.json bestand.

-   `npm install <node_module>` // Dit command installeert een node_module en slaat deze op als normale dependency.

-   `npm install <node_module> -g` // Dit command installeert een node_module en slaat deze globaal op je computer op.

-   `npm install <node_module> --save-dev` // Dit command installeert een node_module en slaat deze op als developer dependency.

-   `npm start` // Dit command voert het "start" script uit, in mijn geval is dit "node server.js". Om dit command te laten werken moet er wel een start script worden toegevoegd aan het package.json bestand.

```JSON
"scripts": {
    "start": "node server.js"
    }
```

-   `npm run dev` // Dit command voert het script uit met de developer opties, in mijn geval is dat nodemon dit is een node_module die de server automatisch opnieuw opstart na een 'save' die je maakt. Om dit command te laten werken moet er wel een dev script worden toegevoegd aan het package.json bestand.

```JSON
"scripts": {
    "dev": "nodemon server.js"
    }
```

-   `npm run lint` // Dit command voert eslint uit dit command heb ik gebruikt mijn javascript bestanden dezelfde stijl te geven, daarnaast heb ik aan dit command meegegeven dat hij automatisch alles moet gaan opruimen. Om dit command te laten werken moet er wel een lint script worden toegevoegd aan het package.json bestand. Hoe ik eslint volledig heb gebruikt leg ik later uit bij [Linters & Formatters](https://github.com/stefanradouane/bloktech-individueel/wiki/linters).

```JSON
"scripts": {
    "lint": "eslint --fix ./"
    }
```

-   `npm run gulp` // Dit command voert mijn gulpfile.js uit, in dit bestand heb ik geprogrammeerd dat mijn style.scss wordt veranderd in een style.css bestand. Om dit command te laten werken moet er wel een gulp script worden toegevoegd aan het package.json bestand. Hoe ik gulp volledig heb gebruikt leg ik later uit bij [Build Tools](https://github.com/stefanradouane/bloktech-individueel/wiki/build).

```JSON
"scripts": {
    "gulp": "gulp"
    }
```

---

## Bronnen

-   Bron: [Oh My ZSH](https://ohmyz.sh/)
-   Bron: [Torurial: Setup Oh My ZSH](https://www.youtube.com/watch?v=Lq5Sg-n6G6U&t=320s)
-   Bron: [Terminal commands](https://www.techrepublic.com/article/16-terminal-commands-every-user-should-know/)
-   Bron: [NPM Cheatsheet](https://www.freecodecamp.org/news/npm-cheat-sheet-most-common-commands-and-nvm/)

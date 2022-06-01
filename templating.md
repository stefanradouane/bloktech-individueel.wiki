# Templating

Write about your templating engine.

Nu ik de express server werkend heb is het de bedoeling dat ik dynamische html pagina's ga maken samen met een templating engine. Ik heb gekeken naar template engines: PUG & EJS. Ik zal hier nu mijn uiteidelijke keuze toelichten.

## PUG

| Voordelen                                           | Nadelen                                 |
| --------------------------------------------------- | --------------------------------------- |
| De syntax is goed leesbaar                          | Heeft een volledig eigen syntax         |
| Je kan templates hergebruiken in andere programma's | De documentatie is moeilijk begrijpbaar |
| Snelle template engine                              | Fout gevoelig                           |

## EJS

| Voordelen                                | Nadelen                                                   |
| ---------------------------------------- | --------------------------------------------------------- |
| Gebruikt dezelfde syntaxt als javascript | Code schrijf je met <% %> dit maakt code onoverzichtelijk |
| EJS heeft goede foutmeldingen            | Lasting voor mensen die geen javascript kennen            |
| Snelle template engine                   |                                                           |
| Makkelijk te leren                       |                                                           |

## Keuze

Mijn keuze gaat naar EJS. Ik kies EJS, omdat de syntax op javascript lijkt en het gemakkelijk is om te leren. Ik vond daarnaast ook [een super handige guide](https://www.digitalocean.com/community/tutorials/how-to-use-ejs-to-template-your-node-application#step-1-configuring-with-server-js) voor EJS die ik heb gebruikt bij het maken van de pagina's.

## Bronnen

bron super handige guide https://www.digitalocean.com/community/tutorials/how-to-use-ejs-to-template-your-node-application#step-1-configuring-with-server-js
bron pro's en con's EJS https://www.slant.co/options/184/~ejs-review
bron pro's en con's EJS vs PUG https://www.saashub.com/compare-ejs-vs-pug

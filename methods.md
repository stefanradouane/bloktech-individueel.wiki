# 🌐 HTTP methods

Er zijn verschillende HTTP methods die je kunt gebruiken om informatie naar de server toe te sturen. Ik heb van deze methoden een aantal gebruikt, dit zijn: **POST**, **GET** & **DELETE**. Je kunt met al deze methods een verzoek doen, ik zal alle verzoeken bespreken.

## 1. POST

Met een POST request plaats je gegevens in de database.

### Registreren

De eerste keer dat een **POST** request wordt verstuurd is op het moment dat een account wordt geregistreerd. In de collection 'gebruikers' wordt de gebruiker die zich heeft geregistreerd toegevoegd. Het opject van de gebruiker ziet er nu als volgt uit.

```json
[
	{
		"_id": ObjectId("62936142ab54e60f363680aa"),
		"name": "test",
		"email": "test@test.nl",
		"password": "$2b$10$dY8KAI8T2MSECTSlAaIAIeE8uQypg03JlN353eQVPReO/ZkbFLXgG"
	}
]
```

Er worden vier propertys toegevoegd aan de gebruiker. Hiervan zijn het \_id & password opvallend, omdat het \_id wordt automatisch gegenereerd bij elke gebruiker en het password is encrypted. Om het password te encrypten heb ik de node*module \*\*\_bcrypt*\*\* gebruikt, dit is een module dat automatisch een wachtwoord encrypt. Dit encrypte wachtwoord kun je later vergelijken met

```javascript
const check = await bcrypt.compare(inputPassword, databasePassword); // check == true/false
```

### Inloggen

Bij het inloggen wordt er ook een **POST** request verstuurd. Dit verzoek komt eerst langs een authenticate function, in deze functie worden de ingevulde gegevens in het formulier gecheckt met gegevens uit de database. Eerst wordt het ingevulde email adres gecheckt of dat in de database staat. Is dit het geval dan wordt het wachtwoord gecheckt met bcrypt. Mocht het zo zijn dat de gegevens overeenkoment dan wordt het volgende uitgevoerd `succesRedirect: "/"`, komen de gegevens niet overeen dan wordt er een error message verstuurd naar de template engine. De volgende code laat de error message verschijnen.

```javascript
// login.ejs file
<% if (messages.error) {%>
<p><%= messages.error%> <%}%></p>
```

### Categorieen toevoegen

Om de gekozen categorieen toe te voegen aan de database wordt er ook een **POST** request verstuurd. Er wordt een property van categorie toegevoegd met een waarde van een array, omdat er hoogstwaarschijnlijk meerdere categorieen worden toegevoegd. Het object van de gebruiker ziet er nu als volgt uit:

```json
[
	{
		"_id": ObjectId("62936142ab54e60f363680aa"),
		"name": "test",
		"email": "test@test.nl",
		"password": "$2b$10$dY8KAI8T2MSECTSlAaIAIeE8uQypg03JlN353eQVPReO/ZkbFLXgG",
		"categorie": ["toplists", "mood", "chill"] // Array van categorie id's
	}
]
```

### Nummer liken/disliken

Om een nummer te liken of disliken wordt er ook een **POST** request verstuurd. Er wordt een property van like of dislike toegevoegd met een waarde van een array, omdat er hoogstwaarschijnlijk meerdere nummers gaan worden toegevoegd. Het object van de gebruiker ziet er nu als volgt uit:

```json
[
	{
		"_id": ObjectId("62936142ab54e60f363680aa"),
		"name": "test",
		"email": "test@test.nl",
		"password": "$2b$10$dY8KAI8T2MSECTSlAaIAIeE8uQypg03JlN353eQVPReO/ZkbFLXgG",
		"categorie": ["toplists", "mood", "chill"],
		"like": ["nummerID, NummerID, NUmmerID"],
		"dislike": ["nummerID, NummerID, NUmmerID"]
	}
]
```

### Nummer ontliken/ontdisliken

Om een nummer te ontliken of ontdisliken wordt er ook een **POST** request verstuurd. De array van de property van like of dislike wordt bewerkt. Het ID van het nummer wordt uit de array verwijderd.

## 2. GET

Op elk route wordt de **GET** methode gebruikt op een route beschikbaar te maken als URL. Daarnaast bevat bijna elke **GET** request een verzoek naar de database dit wordt gedaan, zodat de server hier gegevens over de gebruiker kan ophalen. Wanneer een gebruiker niet is ingelogt zijn de enige routes beschikbaar /login & /registreer. Als de gebruiker is ingelogt wordt zijn ObjectId opgeslagen in een session passport. Dit id kun je dan ophalen met `req.session.passport.user`. Als je dit id hebt dan kan je dat gebruiken om een query te maken op je verzoek naar de database:

```javascript
const query = { _id: ObjectId(req.session.passport.user) };
const user = await db.collection(myDatabase).findOne(query, {});
```

> Om dit te laten werken heb je de node_module mongodb nodig en moet je de variabelen MongoClient & ObjectId requiren in de server.

```javascript
const { MongoClient, ObjectId } = require("mongodb");
```

## 3. DELETE

Tot slot heb je een **DELETE** request. Ik gebruik dit maar één keer en om dit te gebruiken heb ik de node_module method-override nodig. Het is vanuit de HTML niet mogelijk om een **DELETE** request te versturen. Om uit te loggen heb je een DELETE request nodig, om de gebruiker te verwijderen uit de session. Deze node_module zorgt ervoor dat je de formulier method kan wijzigen van POST naar DELETE. Dit formulier ziet er nu zo uit in de HTML:

```html
<form action="/logout?_method=DELETE" method="POST"></form>
```

Om dit ook echt te laten werken moet je in de server method-override configureren dit doe je als volgt:

```javascript
const methodOverride = require("method-override");
app.use(methodOverride("_method"));
```

Op dit moment kun je de route van delete maken. Dit ziet er volgt uit:

```javascript
app.delete("/logout", function (req, res, next) {
	req.logout(function (err) {
		if (err) {
			return next(err);
		}
		res.redirect("/login");
	});
});
```

Het is nu mogelijk om uit te loggen met de methode delete.

---

## Bronnen

-   Bron: [HTTP methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
-   Bron: [Video passport.js en method-override](https://www.youtube.com/watch?v=-RCnNyD0L-s)

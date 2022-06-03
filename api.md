# 🔌 API's

Voor de app is het de bedoeling dat je 1 web API gebruikt en 1 third party API. Ik heb de Web Notification API & de third party Spotify API gebruikt.

## Web API

Voor mijn Web API heb ik de Notification API gebruikt met deze API kan je vanaf de website een notificatie sturen naar de gebruiker. Om deze API te gebruiken heb je in mijn app drie onderdelen nodig. Het eerste onderdeel is het controleren of notificaties sturen vanaf de website toegang heeft. Dit heb ik gedaan met de volgende code:

```javascript
function checkNotificationOn() {
	if ("Notification" in window) {
		if (Notification.permission === "granted") {
			makeListener();
		} else {
			Notification.requestPermission()
				.then(function (result) {
					if (result === "granted") {
						makeListener();
					}
				})
				.catch((err) => {
					console.log(err);
				});
		}
	}
}
```

Als er toegang is tot notificaties dan wordt de functie 'makeListeners' uitgevoerd. Als er geen toegang is dan wordt er een melding verstuurd om toegang te verlenen. Verleen je de website toegang dan wordt de functie 'makeListeners' ook uitgevoerd. De functie makeListeners ziet er als volgt uit:

```javascript
// Ontdek pagina
function makeListener() {
	const submitLike = document.querySelector("input.submit.like");
	submitLike.addEventListener("click", showNotification);
	const submitDislike = document.querySelector("input.submit.dislike");
	submitDislike.addEventListener("click", showNotification);
}
```

```javascript
// Like / dislike pagina
function makeListener() {
	const inputDel = document.querySelectorAll("input.delete");
	inputDel.forEach((input) => {
		input.addEventListener("click", showNotification);
	});
}
```

Zoals is zien zijn er twee versies van deze functie. De eerste functie staat op de ontdek pagina, en zorgt er voor dat er een notificatie wordt gestuurd als je een liedje liked of disliked. De tweede functie staat op de likes en dislikes pagina's, en stuurt een notificatie als je een nummer verwijderd uit de lijst. Alle eventlisteners sturen de functie 'showNotification' aan. Deze functie ziet er als volgt uit:

```javascript
// Notificatie nummer toegevoegd aan likes of dislikes.
function showNotification(e) {
	let method = "";
	if (e.target.value == "Like") {
		method = "likes";
	} else if (e.target.value == "Dislike") {
		method = "dislikes";
	}
	console.log(track);
	let title = `Nummer toegevoegd aan ${method}`;
	let option = {
		body: `${track.name} van ${track.artists[0].name}`,
		icon: `${track.album.images[2].url}`,
	};
	let n = new Notification(title, option);

	setTimeout(n.close.bind(n), 5000);
}
```

```javascript
function showNotification(e) {
	const titel = e.path[2].children[0].innerText;
	const artiest = e.path[2].children[1].innerText;
	const image = e.path[3].children[1].children[0].currentSrc;
	let title = `Nummer verwijderd uit likes/dislikes`;
	let option = {
		body: `${titel} van ${artiest}`,
		icon: `${image}`,
	};
	let n = new Notification(title, option);

	setTimeout(n.close.bind(n), 5000);
}
```

Tot slot zijn er ook twee verschillende 'showNotification' functies. Beide functies lijken op elkaar maar werkt net iets anders. Op de ontdek pagina staat 1 nummer waardoor je track kan gebruiken om alle variabelen in te vullen en zo een melding te versturen. De tweede 'showNotification' functie staat op de pagina van likes en dislikes. Op deze pagina staan meer dan 1 track, hierom kan ik track niet gebruiken om alle variabelen in te vullen en moet ik de gegevens halen uit het event van de klik. De notificaties zien er als volgt uit:

**Notificatie van nummer toevoegen aan likes/dislikes:**<br>
<img width="350" alt="Schermafbeelding 2022-06-04 om 00 30 11" src="https://user-images.githubusercontent.com/94455025/171963216-89550a8b-45e8-47bf-962d-d368220cc11f.png">
<img width="350" alt="Schermafbeelding 2022-06-04 om 00 30 20" src="https://user-images.githubusercontent.com/94455025/171963220-677c59ca-2f0e-4a8e-a411-419cde75737b.png">


**Notificatie van nummer verwijderen uit likes/dislikes**<br>
<img width="350" alt="Schermafbeelding 2022-06-04 om 00 30 57" src="https://user-images.githubusercontent.com/94455025/171963240-a6de4521-4d1b-458f-8f73-70068a6824e2.png">
<img width="350" alt="Schermafbeelding 2022-06-04 om 00 31 33" src="https://user-images.githubusercontent.com/94455025/171963243-473557ff-12d0-4352-8577-80224a8d1418.png">



## Third party API

Voor mijn third party API heb ik de API van spotfiy gebruikt. Om deze API te gebruiken heb je een access_token nodig. Om deze op te vragen van spotfiy heb een ClientId en een ClientSecret nodig. Ik heb in het readme.md bestand volledig uitgelegd hoe je het ClientId en ClientSecret kunt opvragen bij spotify. Tot slot heb je de node_module fetch nodig om de verzoeken uit te voeren. Fetch kun je installeren via npm met het command `npm install fetch`. Als je het ClientId & ClientSecret hebt opgevraagt en fetch hebt geinstalleerd, dan heb je de volgende code nodig om de access_token op te vragen:

```javascript
const clientId = "abcd1234";
const clientSecret = "1234abcd";

async function GetToken() {
	const result = await fetch("https://accounts.spotify.com/api/token", {
		method: "POST",
		headers: {
			"Content-Type": "application/x-www-form-urlencoded",
			Authorization: "Basic " + btoa(clientId + ":" + clientSecret),
		},
		body: "grant_type=client_credentials",
	});
	const log = await result.json();
	const token = log.access_token;
	console.log(token); // Token
}

GetToken();
```

Vervolgens kun je met deze token veel dingen van spotify opvragen, in mijn app gebruik ik deze token om categorieën, playlists & tracks op te halen. Deze verzoeken zijn allemaal hetzelfde opgebouwd maar met een andere url waar naar toe gefetched wordt. Dit is de code waarmee ik categorieën, playlists & tracks ophaal:

```javascript
const URL = "api request endpoint"

async function GetItem{
    const result = await fetch(URL, {
			method: "GET",
			headers: {
				Authorization: "Bearer " + token,
			},
		}
	);
	const data = await result.json();
    console.log(data); // Items die je hebt opgevraagd.
}

GetItem()
```

---

## Bronnen

-   Bron: [Notification API](https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API)
-   Bron: [Video Notification API](https://www.youtube.com/watch?v=Jncoj-Gvh9o)
-   Bron: [Documentatie Spotify API](https://developer.spotify.com/documentation/web-api/)
-   Bron: [Video Spotify API](https://www.youtube.com/watch?v=0dmS0He_czs&t=563s)

# API's

Voor de app is het de bedoeling dat je 1 web API gebruikt en 1 third party API. Ik heb de Web Audio API & de third party Spotify API gebruikt.

## Web API

Voor mijn Web API heb ik de Web Audio API gebruikt.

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

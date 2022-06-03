# 🍰 Progressive Enhancement

Wat is progressive enhanchement? Progressive enhancement is het gradueel toevoegen van functionaliteiten, een voorbeeld hiervan is een roltrap. Wanneer de roltrap is uitgeschakeld is het nogsteeds een trap. Progressive enhancement gebruik je door eerst na te denken hoe iets zo minimaal mogelijk kan werken om het vervolgens verder uit te breiden.

## Hoe ga ik progressive enhanchement toepassen

### Altijd resultaten

De app haalt met de Spotify API in de front-end tracks op, maar stel dat een gebruiker javascript heeft uitgeschakeld dan is de complete app kapot. Daarom haalt de app via de back-end voor de zekerheid alleen 1 toplijst op en slaat deze op in de database. Iedere keer dat een gebruiker de app opent wordt de lijst verniewd.

### Categorieen uitgeschakeld

Dus als javascript is uitgeschakeld dan wordt alleen de toplijst uit de database opgehaald. De categorieen zijn op dit moment niet met beschikbaar, omdat er wel ik de footer een knop is naar de categorieen heb ik deze knop uitgeschakeld. Ik heb dit op twee manieren gedaan, ik heb een <noscript> tag toegevoegd aan de head van de pagina, en ik heb de 'href' van de a niet een link gegeven, maar ik heb de href veranderd in een onclick functie:

```HTML
<a onclick="document.location.href='/start'" class="noJs">
```

<img width="116" alt="Schermafbeelding 2022-06-04 om 00 33 15" src="https://user-images.githubusercontent.com/94455025/171962968-aea5b01a-eb19-4b3b-92ed-fba222fa573a.png">


Als javascript nu uitgeschakeld is dan doet de link niks.

## Toevoegen van een <noscript>

Ik heb dus ook een <noscript> toegevoegd in deze tag heb ik een <style> aangemaakt. De style in dit script zorgt ervoor dat de a van categorieen ook lijkt alsof het niet mogelijk is om hierop te klikken. Daarnaast maakt het ook een section ontzichtbaar op de ontdek pagina. In deze sectie verschijnt de track die opgehaald wordt van de Spotify API, maar javascript staat uit dus er wordt geen track opgehaald. Deze sectie wordt dus onzichtbaar gemaakt.

```HTML
<noscript>
    <style>
        a.noJs {
            background-color: #111111;
            color: #222222;
        }

        a.noJs>svg.noJs {
            fill: #222222;
        }

        main.muziekLijst>section.figure {
            display: none;
        }
    </style>
</noscript>
```

## Audio tag

Op de ontdek pagina staat een <audio> als javascript niet beschikbaar, dan wordt de <source> ingevuld door het 'preview_url' dat uit de database wordt opgehaald. Mocht javascript wel beschikbaar zijn dan wordt er een complete custom player getoont. De custom player ziet er zo uit naast de normale player:

<img width="400" alt="Schermafbeelding 2022-06-04 om 00 34 26" src="https://user-images.githubusercontent.com/94455025/171963018-a81f85ab-641e-497d-8095-ede4952997bf.png">

<img width="400" alt="Schermafbeelding 2022-06-04 om 00 34 03" src="https://user-images.githubusercontent.com/94455025/171963008-bab6482e-71d3-42ee-8d90-1bf7e085c1e2.png">


Dit is de code van de custom player:

```javascript
const audio = new Audio(track.preview_url);

var btn = document.querySelector(".buttons");
var pauze = document.querySelector(".pauze");
var play = document.querySelector(".play");
var audiobox = document.querySelector(".audio-box");

var volumeSlide = document.querySelector("input.volume");
var mute = document.querySelector(".mute");
var getal = document.querySelector(".getal");
var groot = document.querySelector(".big");
var svgMute = document.querySelector(".mute");

var tijdMomi = document.querySelector(".tijdmoment");

// Video geladen -> tijd van de video updaten
audio.onloadedmetadata = function () {
	tijdMomi.textContent =
		myTime(audio.currentTime) + "/" + myTime(audio.duration);
};

////////////////////////////////
// Volume van de video aanpassen
volumeSlide.addEventListener("input", volumeChange);

function volumeChange() {
	var volumeGetal = volumeSlide.value;
	var volumeDec = volumeGetal / 100;
	audio.volume = volumeDec;
	const toggleTypeBig =
		volumeDec >= 0.01 && volumeDec <= 0.5 ? "add" : "remove";
	groot.classList[toggleTypeBig]("hide");
	const toggleMute = volumeDec == 0 ? "add" : "remove";
	svgMute.classList[toggleMute]("stil");
}

////////////////
// Volume dempen
mute.addEventListener("click", volumeMute);

function volumeMute() {
	var geluid = volumeSlide.value;
	var volumeBack = geluid / 100;
	if (audio.volume >= 0.01) {
		getal.textContent = volumeBack;
		var volumeGetal = 0;
		audio.volume = volumeGetal;
		volumeSlide.value = volumeGetal;
		svgMute.classList.add("stil");
	} else if (volumeSlide.value == 0) {
		var volumeOld = getal.innerHTML;
		audio.volume = volumeOld;
		var value = volumeOld * 100;
		volumeSlide.value = value;
		svgMute.classList.remove("stil");
	}
}

// Tijd updaten op de balk
var tijd = document.querySelector("input.time");

audio.addEventListener("timeupdate", function () {
	var juicePos = audio.currentTime / audio.duration;
	var schaal = juicePos * 100;
	tijd.value = schaal;
});

// Tijd veranderen op de balk
tijd.addEventListener("input", scrub);

function scrub() {
	audio.pause();
	var minuut = tijd.value;
	var delingMin = minuut / 100;
	var deling = audio.duration * delingMin;
	audio.currentTime = deling;
	play.classList.remove("hide");
	pauze.classList.add("hide");
	timer = setInterval(update, 100);
}

// Tijd veranderd via de balk
tijd.addEventListener("mouseup", noklik);

function noklik() {
	speelAf();
}

// Tijd update
function update() {
	tijdMomi.textContent =
		myTime(audio.currentTime) + "/" + myTime(audio.duration);
}

// Functie van seconde naar minuut
function myTime(time) {
	var uur = ~~(time / 3600);
	var min = ~~(time / 3600 / 60);
	var sec = time % 60;
	var secMin = "";
	if (uur > 0) {
		secMin += "" + uur + ":" + (min < 10 ? "0" : "");
	}
	secMin += "" + min + ":" + (sec < 9.5 ? "0" : "");
	secMin += "" + Math.round(sec);
	return secMin;
}

// Check of de video afspleelt
audio.addEventListener("timeupdate", videomotion);

function videomotion() {
	if (audio.ended) {
		pauze.classList.add("hide");
		play.classList.remove("hide");
		clearInterval(timer);
		audiobox.classList.remove("playing");
	} else if (audio.paused) {
		audiobox.classList.remove("playing");
		audiobox.classList.remove("hover");
	} else if (audio.play) {
		audiobox.classList.add("playing");
	}
}

audio.addEventListener("click", speelAf);
btn.addEventListener("click", speelAf);

function speelAf() {
	// Check of video afspeelt.
	const manier = audio.paused ? "play" : "pause";
	// Speel af of pauzeer video.
	audio[manier]();
	if (manier == "play") {
		play.classList.add("hide");
		pauze.classList.remove("hide");

		timer = setInterval(update, 100);
	} else {
		play.classList.remove("hide");
		pauze.classList.add("hide");

		clearInterval(timer);
	}
}

document.addEventListener("keydown", keycheck);

function keycheck(e) {
	// console.log(e)
	if (e.keyCode === 32) {
		speelAf();
		e.preventDefault();
	}
}

// Functie notificatie

function checkNotificationOn() {
	if ("Notification" in window) {
		if (Notification.permission === "granted") {
			// notify()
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

checkNotificationOn();

function makeListener() {
	const submitLike = document.querySelector("input.submit.like");
	submitLike.addEventListener("click", showNotification);
	const submitDislike = document.querySelector("input.submit.dislike");
	submitDislike.addEventListener("click", showNotification);
}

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

## Notificaties

Tot slot is de laatste enhancement de notificatie, ik gebruik hier voor de 'Notification API', hoe ik deze API gebruik leg ik uit bij [API's research](https://github.com/stefanradouane/bloktech-individueel/wiki/api). De enhancement van deze API is dat er een extra form van feedback wordt gestuurd naar de gebruiker. Mocht je spotify uitgeschakeld hebben werkt de app nogsteeds, alleen krijg je geen notificaties.

<img width="384" alt="Schermafbeelding 2022-06-04 om 00 30 11" src="https://user-images.githubusercontent.com/94455025/171963081-76396b28-202b-4caa-a69f-3c836cbb57f1.png">

---

## Bronnen

-   Bron: [Documentatie Spotify API](https://developer.spotify.com/documentation/web-api/)
-   Bron: [Video Spotify API](https://www.youtube.com/watch?v=0dmS0He_czs&t=563s)
-   Bron: [Wat is Progressive Enhancement](https://medium.com/no-divide/the-power-of-progressive-enhancement-98738766b009)
-   Bron: [HTML <noscript> tag](https://www.w3schools.com/tags/tag_noscript.asp)
-   Bron: [Noscript disable anchor tag behavior](https://stackoverflow.com/questions/5733913/noscript-disable-anchor-tag-behavior)
-   Bron: [Audio Element](https://developer.mozilla.org/en-US/docs/Web/API/HTMLAudioElement/Audio)
-   Bron: [Mijn eigen website](https://stefanradouane.nl/project.html)
-   Bron: [Notification API](https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API)
-   Bron: [Video Notification API](https://www.youtube.com/watch?v=Jncoj-Gvh9o)

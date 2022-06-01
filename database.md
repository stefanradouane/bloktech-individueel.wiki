# ⚙️ Database Structure

Om gegevens te kunnen opslaan uit de app ga ik mijn applicatie koppelen aan een database. Tijdens het vak Back-End Development is mij aangeraden om MongoDB te gebruiken. In het readme.md document leg ik volledig uit hoe je de database kunt koppelen aan de applicatie. In mijn applicatie heb ik een database gemaakt met de naam 'sounder'. Binnen deze database heb ik twee collections gemaakt met de naam 'gebruikers' & 'toplijst'. Een database bestaat eigenlijk uit 1 groot .JSON object.

## Collection 'gebruikers'

De structuur van de gebruikers bestaat uit een aantal properties dit zijn er maximaal 7 totaal. Het object van de gebruiker ziet met alle 7 deze properties zo uit:

```JSON
[
    {
        "_id": ObjectId("62936142ab54e60f363680aa"),
        "name": "test",
        "email": "test@test.nl",
        "password": "$2b$10$dY8KAI8T2MSECTSlAaIAIeE8uQypg03JlN353eQVPReO/ZkbFLXgG",
        "categorie": ["toplists","mood","chill"],
        "like": ["nummerID", "NummerID", "NUmmerID"],
        "dislike": ["nummerID", "NummerID", "NUmmerID"],
        "noscriptlike": [{}, {}, {}],
        "noscriptdislike": [{}, {}, {}]
    }
]
```

## Collection 'toplijst'

De structuur van deze database is 1 object van de huidige toplijst. Deze collection is er voor in het geval dat javacript uitgeschakeld is, en er geen verzoek gemaakt kan worden naar de front-end api. Dit is een vorm van progressive enhancement, ik zal dit verder uitleggen bij [Progressive enhancement](https://github.com/stefanradouane/bloktech-individueel/wiki/enhancement). Het object van de toplijst ziet er als volgt uit:

```JSON
[
    {
        "_id": ObjectId("62936142ab54e60f363680aa"),
        "myTracks": [{}, {}, {}, {}, {}],
        "name": "toplist"
    }
]
```

---

## Bronnen

-   Bron: [MongoDB](https://www.mongodb.com/)
-   Bron: [MongoDB Node Driver Documentation](https://www.mongodb.com/docs/drivers/node/current/)

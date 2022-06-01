# Database Structure

Om gegevens te kunnen opslaan uit de app ga ik mijn applicatie koppelen aan een database. Tijdens het vak Back-End Development is mij aangeraden om MongoDB te gebruiken. In het readme.md document leg ik volledig uit hoe je de database kunt koppelen aan de applicatie. In mijn applicatie heb ik een database gemaakt met de naam 'sounder'. Binnen deze database heb ik een collection gemaakt met de naam 'gebruikers'. De database bestaat eigenlijk uit 1 groot .JSON object.

## Collection

De structuur van de gebruikers bestaat uit een aantal properties dit zijn er maximaal 7 totaal. Het object van de gebruiker ziet met alle 7 deze properties zo uit:

```
[
    {
        "_id": ObjectId("62936142ab54e60f363680aa"),
        "name": "test",
        "email": "test@test.nl",
        "password": "$2b$10$dY8KAI8T2MSECTSlAaIAIeE8uQypg03JlN353eQVPReO/ZkbFLXgG",
        "categorie": ["toplists","mood","chill"],
        "like": ["nummerID, NummerID, NUmmerID"],
        "dislike": ["nummerID, NummerID, NUmmerID"],
    }
]
```

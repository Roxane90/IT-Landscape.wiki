##  Wat is CI/CD?

**CI/CD** is een verzamelnaam voor moderne technieken die softwareontwikkeling sneller, betrouwbaarder en meer geautomatiseerd maken.

CI/CD staat voor:

- **Continuous Integration (CI)** – continue integratie
- **Continuous Delivery / Deployment (CD)** – continue levering of uitrol

---

### Waarop is CI/CD een antwoord?

In klassieke softwareprojecten kwamen ontwikkelteams vaak dezelfde problemen tegen:

- Code werkte op de computer van de ontwikkelaar, maar niet op de server.
- Handmatige deploys leidden tot fouten.
- Bugs werden laat ontdekt, soms pas tijdens productie.
- Verschillende developers werkten op verschillende versies van de code.
- Releases waren stressvolle momenten.

CI/CD is ontwikkeld om deze problemen structureel op te lossen.

---

## 🔁 Wat doet CI/CD?

### ✅ Continuous Integration (CI)

Telkens wanneer een ontwikkelaar code toevoegt aan de repository:

- Wordt de code automatisch getest (bijv. met unit tests).
- Wordt de applicatie opnieuw gebouwd (build).
- Krijgen ontwikkelaars meteen feedback als er iets fout zit.

### 🚀 Continuous Delivery / Deployment (CD)

Na het succesvol bouwen:

- **Delivery**: de code is automatisch klaar om uitgerold te worden (bijv. als Docker image).
- **Deployment**: de code wordt automatisch live gezet op de server of cloudomgeving.

---

## 💡 Waarom is CI/CD belangrijk?

| Zonder CI/CD                       | Met CI/CD                                |
|------------------------------------|-------------------------------------------|
| Handmatige en foutgevoelige deploys | Geautomatiseerde en veilige deploys       |
| Trage feedback                     | Snelle feedback bij elke wijziging        |
| Code-integratie is moeizaam       | Samenwerken is eenvoudig en betrouwbaar   |
| Bugs verschijnen pas laat         | Problemen worden vroeg opgevangen         |
| Releases zijn stressmomenten      | Releases zijn routine en vaak automatisch |

---

CI/CD zorgt voor betrouwbaardere software en een soepelere workflow — essentieel voor moderne softwareteams.


## Screenshots toepassing CI/CD 

Ik heb een eenvoudige Node.js applicatie gebruikt (zie [Docker Get Started Guide](https://docs.docker.com/get-started/02_our_app/)).

De code staat op GitHub, inclusief een Dockerfile en een GitHub Actions workflow.

### Stap 1: maak de mappen en bestanden aan

Open een terminal, maak de map aan, ga in die map staan en open Visual Studio Code met 
mkdir itl-app
cd itl-app
code .

![image](https://github.com/user-attachments/assets/ad690df7-6f8b-4383-8060-17edd02eb997)


Maak hierin drie bestanden aan:
* package.json
* server.js
* Dockerfile

![image](https://github.com/user-attachments/assets/d224186e-bf8c-4f4c-9204-da0f6ba1fed7)

### Stap 2: zet het project op GitHub

* Log je in op github.com en maak een nieuwe repository aan, bijvoorbeeld 'IT-Landscape'.
* Initialiseer git in de terminal met de volgende code (aangepast aan jouw gebruikersnaam en repositorynaam: 
git init
git remote add origin https://github.com/Roxane90/IT-Landscape.git
git add .
git commit -m "Eerste commit"
git push -u origin master

![image](https://github.com/user-attachments/assets/abc41611-98cf-45d3-a938-0427e33c62c6)

### Stap 3: Voeg GitHub Action toe

GitHub Actions gaat in je repository zoeken naar een specifieke folderstructuur:
.your-project/
├── .github/
│   └── workflows/
│       └── docker-publish.yml


De volgende stap is om deze structuur lokaal toe te voegen, in de terminal of bijvoorbeeld in Visual Studio Code. Wanneer je hierna wijzigingen pusht naar GitHub, weet GitHub dat het een workflow moet uitvoeren.

* Maak de map aan met 'mkdir -p .github/workflows'

![image](https://github.com/user-attachments/assets/d8fab436-f98a-4da0-af2a-3ec38c6038c0)

* Maak in die map een bestand aan en voeg hier de correcte YAML-inhoud aan toe.

![image](https://github.com/user-attachments/assets/31942e6a-914b-4641-89d8-0cd49b5f8e45)

Dus, elke keer dat je iets pusht naar de master branch, gaat GitHub automatisch deze actie (docker-publish.yml) uitvoeren


### Stap 4: alles committen en pushen

Met de volgende code in de terminal:

git add .github/workflows/docker-publish.yml
git commit -m "GitHub Action toegevoegd voor CI/CD"
git push

![image](https://github.com/user-attachments/assets/754ac021-ec1b-42f7-bbf6-6c73b77282fa)

### Stap 5: Controleer op GitHub in het tabblad 'Actions' of de action werd uitgevoerd

![image](https://github.com/user-attachments/assets/c74e7515-f422-491d-aa96-27b7d94852cd)

Tip: pas je repository instellingen aan onder Settings - Actions - General - Workflow permissions en zorg dat Read and write permissions aanstaat.

![image](https://github.com/user-attachments/assets/7bb98beb-114d-41c7-8bac-02479eaeaebd)









### 📁 Repository structuur

/mijn-app
├── server.js
├── package.json
├── Dockerfile
└── .github/
└── workflows/
└── docker-publish.yml

### 🧪 GitHub Actions Workflow

De workflow (`docker-publish.yml`) doet het volgende:

1. Checkt de code uit.
2. Logt in op GitHub Container Registry (GHCR).
3. Bouwt een Docker image.
4. Publiceert de image naar GitHub Packages.

```yaml
on:
  push:
    branches:
      - master
...

📸 Screenshots
GitHub Actions die succesvol draait
Voeg hier een screenshot toe van een groene checkmark bij de Actions-tab.

Gepubliceerde Docker image bij Packages
Screenshot van jouw image in het “Packages” tabblad op GitHub.

📦 Resultaat
Mijn image is gepubliceerd op:
ghcr.io/<gebruikersnaam>/<repo>:latest

Elke wijziging in de repository triggert automatisch een nieuwe build en publish.

📸 Screenshots
GitHub Actions die succesvol draait
Voeg hier een screenshot toe van een groene checkmark bij de Actions-tab.

Gepubliceerde Docker image bij Packages
Screenshot van jouw image in het “Packages” tabblad op GitHub.

📦 Resultaat
Mijn image is gepubliceerd op:
ghcr.io/<gebruikersnaam>/<repo>:latest

Elke wijziging in de repository triggert automatisch een nieuwe build en publish.









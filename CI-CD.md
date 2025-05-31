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









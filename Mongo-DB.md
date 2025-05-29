# Mongo DB

## 1. Wat is een Mongo Database?

Er zijn twee soorten databases. Enerzijds zijn er traditionele _SQL databases_, zoals MySQL of PostgreSQL. Hiernaast zijn er __NoSQL databases, zoals MongoDB.

SQL databases slaan gegevens op in tabellen. MongoDB gebruikt collecties. SQL databases gebruiken rijen, waar MongoDB documenten gebruikt. 

Ieder document wordt opgeslaan in het formaat BSON (binary JSON), dat eruitziet zoals JSON.

## 2. Waarvoor gebruik je een MongoDB?

Verschillende soorten databases zijn gepast voor verschillende situaties en noden. Een MongoDB is aan te raden wanneer er flexibel omgesprongen moet worden met data, en/of deze mogelijk opgeschaald zal worden. Bovendien kan het nodig zijn dat de database compatibel is met verschillende programmeertalen.

* MongoDB is flexibel. Het laat je alle velden die je wilt toevoegen in documenten. Je hoeft niet op voorhand een schema vast te leggen.
* MongoDB is makkelijk op te schalen. Het is ontworpen voor grote datasets en hoge toegankelijkheid.
* MongoDB is makkelijk om mee te werken voor ontwikkelaars: doordat de data wordt opgeslagen in een formaat dat eruitziet als JSON, kan ermee gewerkt worden met de meeste programmeertalen.

## 3. Een Mongo Database opzetten met Docker Compose

### Stap 1: Docker installatie
Om te beginnen heb je Docker nodig. Dit kan je hier gratis afhalen en installeren: https://www.docker.com/products/docker-desktop . Je hebt ook Docker Compose nodig, dat is inbegrepen bij Docker Desktop.

Open de terminal en voer de volgende commando's uit om te verifiëren dat Docker correct geïnstalleerd is:
docker --version
docker-compose --version

![image](https://github.com/user-attachments/assets/f4fcc4a6-ae4b-4863-aa05-174f81f7b8eb)

### Stap 2: Creëer een folder voor je Docker files 
Gebruik hiervoor de volgende commando's in de terminal:
mkdir naamFolder
cd naamFolder

Zo maak je de folder en open je deze.

![image](https://github.com/user-attachments/assets/ce11ecaa-247c-4bc4-bdcb-4c7ad59e392a)


### Stap 3: Maak de compose.yaml aan

Gebruik het commando 'Code .' om Video Code Studio te openen in de juiste folder. Maak het compose.yaml-bestand aan. 

![image](https://github.com/user-attachments/assets/b344d887-2a81-46bc-9f8c-07dcc4fdcf78)

Je creëert dus een service, met een bepaalde naam, hier 'mongo'. 
imaga: mongo:latest zorgt dat de meest recente MongoDB image van Docker Hub wordt gebruikt.
container_name is de naam die je geeft aan je MongoDB container.
ports bepaalt op welke poort je kunt connecteren met de MongoDB?
volumes slaat de MongoDB op, zodat deze persisteert na het stoppen van de container.

### Stap 4: start je MongoDB

Voer dit commando uit in dezelfde map: 'docker-compose up -d'

![image](https://github.com/user-attachments/assets/38111360-30ca-45ae-a006-699347d274de)


### Stap 5: test je verbinding

Installeer de Mongo Shell via https://www.mongodb.com/try/download/shell .
Open de Mongo Shell en gebruik het commando 'mongosh' .

![image](https://github.com/user-attachments/assets/6c3a9dff-b1f7-4c0f-ace1-aa2f1e5d1b1b)

Met 'show dbs' kan je de bestaande databases zien

![image](https://github.com/user-attachments/assets/49ec7491-0064-418e-ad7d-e9844014e3a3)


### Stap 6: sluit de verbinding af en verwijder de container

Dit doe je met het commando docker-compose down. De data wordt bijgehouden in de volume.

![image](https://github.com/user-attachments/assets/cf2bf921-9bc6-435f-939f-0e9989f51aca)






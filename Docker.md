
# 1. Inleiding tot Docker

## Wat is Docker?

Docker is een platform dat gebruikt wordt door ontwikkelaars en systeembeheerders om _containers_ te bouwen, uit te voeren en te beheren. 

Een Docker container bevat alles om een applicatie te laten draaien: code, bibliotheken, configuratiebestanden en meer. Het bijzondere aan een container is dat het lichtgewicht en geïsoleerd is, wat tal van voordelen oplevert. 

**Waarom zou je Docker gebruiken?**

* platform-onafhankelijk: Docker containers werken onafhankelijk van het onderliggende besturingssysteem. De applicatie draait hierdoor overal op dezelfde manier, ongeacht de computer of het besturingssysteem, doordat de omgeving in de container zelf zit. 
* Compact en lichtgewicht: ze hebben geen extra besturingssysteem nodig, in tegendeel tot virtuele machines (zie verder). Ze hebben ook een kleiner opslagformaat.
* Efficiënt: de containers maken gebruik van gedeelde resources van het host-besturingssysteem. Hierdoor hebben ze veel minder overhead dan traditionele virtuele machines (zie verder).
* Geautomatiseerd: Minder en simpelere beveiligingsupgrades.
* Geïsoleerd: containers zijn geïsoleerd van elkaar, wat zorgt voor betere beveiliging.
* Minder IT-beheer nodig
* Minder code nodig voor verplaatsing en migratie.

Docker containers zijn dus ideaal voor softwareontwikkeling, omdat het toelaat flexibel en snel te werken.


## Historische context

### Het ontstaan van Docker

_DotCloud_ heeft Docker gelanceerd in 2013. Ze heetten oorspronkelijk Platform as a Service (PaaS). Ze ontwikkelden het Docker project, dat zo succesvol was dat ze besloten zich uitsluitend hier nog mee bezig te houden. Ze veranderden zelfs hun naam naar _Docker Inc_. 

![image](https://github.com/user-attachments/assets/5d0734c9-fe89-41e8-8305-6b4d5e175156)

Let wel: containers werden niet uitgevonden door dotCloud/Docker Inc. Reeds in de vroege jaren 2000 werkten bedrijven zoals Google en de Linux Foundation rond containers. Docker Inc maakte containers echter toegankelijker en gebruiksvriendelijker, door het definiëren van een standaard en het aanbieden van een uniforme interface. 

In 2013 werd Docker door critici nog bestempeld als een hype, maar intussen heeft het haar plaats verworven als standaardtool binnen softwareontwikkeling. Docker wordt intussen ondersteund door grote bedrijven zoals Google, Microsoft en Amazon en is geïntegreerd in hun cloudplatformen.

Om helemaal te begrijpen wat de toegevoegde waarde is van containers, is het handig om te kijken naar hoe het hiervoor was.

### Virtuele Machines
Een Virtuele Machine (VM) wordt gebruikt om taken uit te voeren die risicovol kunnen zijn op een fysieke computer. Omdat een VM geïsoleerd is van de rest van het systeem, kan software binnen de VM geen schade toebrengen aan de hostcomputer. Daarom worden VM's vaak gebruikt voor het testen van nieuwe besturingssystemen of voor het openen van mogelijk schadelijke bestanden.

Een VM is in feite een softwarematige computer die binnen een fysieke computer draait. Een hostcomputer kan meerdere VM's tegelijkertijd uitvoeren. Elke VM heeft zijn eigen virtuele hardware, zoals CPU's, geheugen, netwerkinterfaces en harde schijven.

Soorten Virtuele Machines:

Systeem-VM: Hiermee kunnen meerdere VM’s op een fysiek systeem draaien, elk met een eigen besturingssysteem. Een hypervisor beheert deze virtualisatie.

Proces-VM: Zorgt voor een platformonafhankelijke omgeving waarin programma’s overal hetzelfde werken, ongeacht de onderliggende hardware en het besturingssysteem.

Hoewel VM's nuttig zijn, hebben ze ook nadelen. Ze nemen veel systeembronnen in beslag en hebben een langere opstarttijd. Containertechnologie, zoals Docker, biedt een efficiënter alternatief.


### Kiezen voor Docker of een Virtuele Machine

Voordat er containers werden gebruikt, moesten ontwikkelaars en beheerders dus verschillende stappen doorlopen om een applicatie publiek te stellen:
* een fysieke server kopen of een virtuele machine (VM) opzetten,
* het juiste besturingssysteem installeren en configureren,
* alle dependencies en softwarecomponenten handmatig installeren en
* het deployment-proces handmatig beheren en updaten.

Dit proces was zwaar, traag, gevoelig voor fouten en moeilijk om op te schalen en uit te breiden. Containers plaatsen applicaties samen met hun afhankelijkheden in een geïsoleerde omgeving die je gemakkelijk op verschillende besturingssystemen kan repliceren en beheren. Wat betekent dit in de praktijk? Door de flexibiliteit en schaalbaarheid van containers kunnen ontwikkelaars snel applicaties bouwen, testen en uitrollen in een omgeving en het bijvoorbeeld delen met en collega in een andere omgeving, zonder compatibiliteitsproblemen. Het enige dat wel nodig is, is dat Docker ondersteund wordt. De container kan dan kant-en-klaar uitgerold worden.

![image](https://github.com/user-attachments/assets/bfd69ef7-f7f8-4579-b55e-db70a2ea1fd2)

_Bron afbeelding: https://www.learnovita.com/ gedownload op 23/03/2025_

## Toepassingen van Docker
Docker wordt voor veel dingen gebruikt. Enkele voorbeelden zijn:

* Softwareontwikkeling en testen
Ontwikkelaars gebruiken Docker om applicaties in een geïsoleerde omgeving te bouwen en testen. Het grote voordeel is, zoals al benoemd, dat het overal hetzelfde zal werken, ongeacht het besturingssysteem van de ontwikkelaar.

* Deployment en opschalen
Bedrijven gebruiken Docker om applicaties snel en efficiënt op servers te plaatsen. De containers zijn licht om plaatsen en starten snel op. Ze kunnen bovendien eenvoudig opgeschaald worden als er op termijn (veel) meer gebruikers zijn.

* Microservices
Grote applicaties worden soms met Docker opgesplitst in kleine onderdelen, die apart draaien in Docker-containers. Op deze manier is de applicatie flexibeler en makkelijker te onderhouden.

* Cloud computing
Docker wordt gebruikt door AWS, Google Cloud en Microsoft Azure om applicaties snel op verschillende servers te laten draaien. Dankzij Docker is de applicatie minder afhankelijk van een specifieke hardware of een bepaalde cloudprovider.

* Databases
Je kunt een database zoals MySQL of PostgreSQL in een container draaien. Zo heb je snel een werkende database, zonder dat je je eigen systeem hoeft aan te passen.

# 2. Installatie van Docker

Docker beginnen gebruiken is eenvoudig en gratis. Je moet eerst en vooral Docker Desktop downloaden en installeren. 
1. Surf naar https://docs.docker.com/desktop/
2. Scroll naar beneden tot je 'Install Docker Desktop' tegenkomt. 
3. Kies de juiste versie: Mac, Windows of Linux en volg de instructies.
4. Controleer of de installatie correct is verlopen door Docker Desktop op te starten en het commando docker --version uit te voeren in een terminal. Je zou het volgende resultaat te zien moeten krijgen:

![image](https://github.com/user-attachments/assets/3fb6a3a0-5fd2-4f69-8291-a51c6bba57c2)

Klaar!

# 3. Basiscommando's in Docker

!!uitleg en screenshots

docker run <image> | Start een container met een specifieke image.
docker ps | Toon actieve containers.
docker ps -a | Toon alle containers, ook gestopte.
docker stop <container_id> | Stop een actieve container.
docker rm <container_id> | Verwijder een container.
docker images | Toon de lokaal beschikbare images.
docker rmi <image_id> | Verwijder een image.

# 4. Dockerfile

!!aanvullen

Een Dockerfile is een scriptbestand met instructies om een Docker-image te bouwen. Voorbeeld:
!!screenshot


Om een image te bouwen uit deze Dockerfile gebruik je het volgende commando: _docker build -t naam-van-je-app_

# 5. Docker Compose

Docker Compose is een tool waarmee je meerdere containers kunt beheren met een enkel configuratiebestand (docker-compose.yml).

Voorbeeld van een eenvoudige docker-compose.yml:
!!screenshot

Om de containers op te starten gebruik je het commando _docker-compose up -d_ . 
!!uitleg detached mode

Om ze te stoppen, gebruik je het commando _docker-compose down_ .


# Inleiding

## Waarom koos ik Joomla?

Ik koos Joomla om een nieuw Content Management Systeem (hierna CMS) te leren kennen. Wordpress gebruikte ik op het werk en Drupal leerde ik vorig jaar kennen bij het vak Content Management Systemen.

## Wat is Joomla?

![image](https://github.com/user-attachments/assets/4e434fef-babe-4cc7-98e7-b973cfca99c2)
Bron: https://docs.joomla.org/Joomla:Brand_Identity_Elements/Official_Logo op 02/04/2025

Joomla is een open-source CMS dat je met weinig programmeerkennis kunt gebruiken, dankzij de gebruiksvriendelijke grafische interface. Het wordt gebruikt voor meer dan 2 miljoen websites, waaronder: 
* Bepaalde afdelingen van Harvard University
* Lipton Ice Tea
* Interne systemen van Ikea 
* Linux.com

## Wat is het verschil met Wordpress en Drupal?

De drie grote spelers in CMS zijn Joomla, Wordpress en Drupal. Welke je het beste kiest is afhankelijk van je programmeerkennis en de noden van je website.

Wordpress helpt je snel en eenvoudig een website op te starten, maar het is niet erg flexibel. Er zijn veel gratis templates en plugins beschikbaar om je op weg te helpen. Joomla biedt meer controle dan WordPress, maar je hoeft er geen programmeur voor te zijn. Voor meer gevorderd maatwerk kies je best Drupal. Om hier ten volle gebruik van te maken, heb je meer geavanceerde ervaring met programmeren nodig. 

## Editor

Standaard wordt op Jooma-websites met de TinyMCE-editor gewerkt, hiermee kan je eenvoudig tekst en afbeeldingen toevoegen. Wil je meer controle en opties, dan kan je andere editors installeren via een _plugin_ (zie verder), zoals JCE. Met JCE kan je bijvoorbeeld makkelijker afbeeldingen toevoegen, heb je meer opmaakmogelijkheden en snellere toegang tot bestandsbeheer.

## Programmeertaal
Joomla is gebouwd met PHP en maakt gebruik van een MySQL-database om gegevens op te slaan. Je hoeft geen PHP te kennen om Joomla te gebruiken. Echter, als je meer dan eenvoudige aanpassingen wilt maken is kennis van PHP, HTML, CSS en MySQL een voordeel.

## Structuur
Joomla volgt het Model-View-Controller (MVC)-patroon. Dit is een manier om software te organiseren en gestructureerd te houden:

* **Model** – Bevat de data en logica van de applicatie
* **View** – Bepaalt hoe de informatie wordt weergegeven aan de gebruiker
* **Controller** – Verwerkt de input van de gebruiker en verbindt het model en de view

Dankzij dit systeem kunnen ontwikkelaars eenvoudig uitbreidingen en aanpassingen maken zonder de kerncode van Joomla aan te passen.

## Componenten
Met componenten voeg je grote functies toe aan je website. Enkele veelgebruikte componenten zijn:

* **Com_content** (een hele belangrijke) voor het aanmaken en beheren van artikelen en pagina’s.
* **JoomGallery** voor het organiseren en weergeven van afbeeldingen.
* **VirtueMart** voor e-commerce websites.

## Modules
Modules zijn kleine blokken die je op verschillende plekken op je website kunt tonen, bijvoorbeeld:
* **Mod_menu** voor menu’s.
* **Mod_breadcrumbs** als hulp bij navigatie. 
* **Mod_latestnews** om de meest recente berichten weer te geven.

## Plugins
Plugins zijn dan weer uitbreidingen die een bepaalde functionaliteit toevoegen die nog niet/anders beschikbaar is in het basispakket. Bijvoorbeeld:

* **Akeeba Backup** voor het back-uppen van je website.
* **ReCaptcha ** om toe te voegen aan een formulier om spam tegen te houden.
* **SH404SEF** voor SEO of _Search Engine Optimalisation_.

## Templates
CMS'en gebruiken templates om je website snel en eenvoudig op te maken. Er bestaan gratis en betalende versies, die je in meer of mindere mate kan aanpassen. 

Een paar veelgebruikte gratis templates zijn Helix Ultimate en JA Purity. 

![image](https://github.com/user-attachments/assets/5379980d-dee5-4574-acbf-30015268c546)
Bron: https://ltheme.com/project/lt-stable-onepage-free-responsive-one-page-business-professional-joomla-template/ op 02/04/2025

![image](https://github.com/user-attachments/assets/63ba62f6-6d84-495d-b3f3-3dfac20f615f)
Bron: https://www.joomlart.com/joomla/templates/ja-purity-iv op 02/04/2025


##  Opstartinstructies met Docker

Er zijn twee manieren om een Joomla website te starten met Docker: met of zonder Docker Compose. Met Docker Compose gaat het gemakkelijker, maar ik overloop hier beide opties.

Bij problemen kan je 
* De officiële Joomla documentatie raadplegen op https://docs.joomla.org .
* Je vraag stellen aan de Joomla community op https://forum.joomla.org .
* Het officiële Joomla! kanaal op Youtube bezoeken, of een van de vele andere tutorials op dit platform uitproberen.
* Je kan natuurlijk ook altijd een kijkje nemen op Stack Overflow: https://stackoverflow.com/questions/tagged/joomla of daar zelf je vraag stellen.
* Er is ook een Joomla Docker Hub: https://hub.docker.com/_/joomla .

### Optie 1: Opstartinstructies zonder Docker Compose

Om van start te gaan heb je 
* een lopende instantie van Ubuntu Server
* en Docker Desktop nodig. 

**1. Voeg je gebruiker toe aan de docker groep met het volgende commando in Ubuntu **

sudo usermod -aG docker $USER

![image](https://github.com/user-attachments/assets/a126506c-026d-4641-a4f1-45a3c87be955)

**2. Breng je systeem op de hoogte van de nieuwe groep met **

newgrp docker

**3. Maak een Docker netwerk voor Joomla**

docker network create joomla-network

![image](https://github.com/user-attachments/assets/61287095-0c56-4612-8cdd-ff3194c107e8)


**4. Haal de Joomla en MySQL images binnen met **

docker pull mysql:5.7
docker pull joomla

![image](https://github.com/user-attachments/assets/cc555dd5-f4b5-42b0-b81a-ad495ad13abf)

**5. Maak een volume voor de database**

docker volume create mysql-data

![image](https://github.com/user-attachments/assets/47e5d531-983c-425c-a5b3-c084429f915f)


**6. Deploy de database (vervang password door je wachtwoord)**

docker run -d --name joomladb  -v mysql-data:/var/lib/mysql --network joomla-network -e "MYSQL_ROOT_PASSWORD=password" -e MYSQL_USER=joomla -e "MYSQL_PASSWORD=password" -e "MYSQL_DATABASE=joomla" mysql:5.7

![image](https://github.com/user-attachments/assets/42f21787-9b90-4ff6-8eab-c86bf2717357)

**7. Creëer een volume voor de Joomla data**

docker volume create joomla-data

![image](https://github.com/user-attachments/assets/42807da7-be54-4756-9729-d1442882a32e)


**8. Deploy Joomla (vervang password door jouw wachtwoord)**

docker run -d --name joomla -p 80:80 -v joomla-data:/var/www/html --network joomla-network -e JOOMLA_DB_HOST=joomladb -e JOOMLA_DB_USER=joomla -e JOOMLA_DB_PASSWORD=password joomla

**9. Vervolledig in de browser**

Ga naar [http://SERVER:PORT], waar SERVER het IP adres of domein is van de host server en PORT de externe port die je eerder toewees, bijvoorbeeld 80. Dit kan er bijvoorbeeld uitzien als http://localhost:80.

Nu komt de web-based installer, waarmee je de installatie kan afronden. Je kiest de naam van je website, je gebruikersnaam, je wachtwoord, enzoverder.

![image](https://github.com/user-attachments/assets/7a0375b7-8c7f-4c10-8523-18799ef810af)

![image](https://github.com/user-attachments/assets/1c0222af-4944-4ae3-ae21-61b4920d691b)

![image](https://github.com/user-attachments/assets/cb18bc48-ba76-4700-be4a-bb2ad34131c1)

![image](https://github.com/user-attachments/assets/d6d4fb4a-28b5-48fc-a839-dde229eed050)


### Optie 2: Opstartinstructies met Docker Compose

Deze manier zou ik aanraden: je kan hierbij een heleboel stappen overslaan.

Om van start te gaan heb je 
* Docker
* en Docker Compose nodig. 

**1. Ga naar hub.docker.com/_joomla en scroll naar beneden naar 'via docker compose'. Kopieer de code die daar staat voor de compose.yaml file voor joomla**

![image](https://github.com/user-attachments/assets/1504b342-15f0-4e63-9cee-adab2610d8bf)

**2. Ga in je verkenner naar de map waar je de website wilt aanmaken. Open hier de terminal en geef het commando 'code .' in. Hiermee open je de juiste map in Visual Studio Code.**

![image](https://github.com/user-attachments/assets/1ca756a2-ca6e-4cb9-8aa6-ee06d23094d5)

**3. Maak een bestand 'compose.yaml' aan en plak de code die je kopieerde hierin.**

![image](https://github.com/user-attachments/assets/c9c0b6c3-7fa8-4fc0-8caa-a612dcdd595f)

**4. In de terminal zet je nu het commando 'docker compose up --detach'. **
![image](https://github.com/user-attachments/assets/232e67d9-ed6d-45ae-a699-af4c55609c1b)

**5. Surf naar localhost:8080 om je website te zien.**

![image](https://github.com/user-attachments/assets/9e6af8ce-3d94-4900-9f41-b2efb66998dc)

**6. Surf naar localhost:8080/administrator om je in te loggen als beheerder.**

![image](https://github.com/user-attachments/assets/a1a3e890-ebe8-427f-a89a-751b302f4199)
![image](https://github.com/user-attachments/assets/0c5adaac-9769-43f4-8f45-06a5b429337f)


 De administrator username en admin password vind je in het compose.yaml bestand. Dat is standaard joomla en joomla@secured. Verander dit eens je ingelogd bent.

![image](https://github.com/user-attachments/assets/2d084872-6d53-452e-8b5d-bfbb5457d6dd)

Nu kan je beginnen bouwen!

![image](https://github.com/user-attachments/assets/a08409f9-1b04-4804-a265-5e6a3a7039f7)



## Mijn CV pagina

### Screenshots eindresultaat

**Startpagina (Over mij)**

![image](https://github.com/user-attachments/assets/652b1092-67dd-41c6-ab66-1f479a964e6a)

**Vaardigheden**

![image](https://github.com/user-attachments/assets/61cd10a7-ae36-4acd-ad9b-fa50d3bf92b4)

**Werkervaring**

![image](https://github.com/user-attachments/assets/c12ddc32-293f-47b7-a998-1952743b66a3)

**Diploma's**

![image](https://github.com/user-attachments/assets/100ceade-830b-449e-acfe-ae9fd3663c71)

**Contact**

![image](https://github.com/user-attachments/assets/5e324719-466b-4cb2-83a2-c62d11e6c82a)


### Stap 1: aanmaken pagina's

Ik gebruikte mijn CV om de website te structureren, die bestaat uit vier delen: over mij, vaardigheden, werkervaring en diploma's. Per deel maakte ik een artikel aan. Dit deed ik via Content - Articles - New

![image](https://github.com/user-attachments/assets/89ce54b5-cf67-407a-88c9-8ecbb5590e0d)

### Stap 2: creëren menu

Hierna koppelde ik ieder artikel aan een menu-item via Menus - Main Menu - New - Type: Single Article

![image](https://github.com/user-attachments/assets/21586855-1036-46c7-aa1f-3b87242c1494)

### Stap 3: contactpagina

Ik maakte ook een contactformulier aan. Hiervoor moest ik eerst een contactpersoon aanmaken via Components - Contacts - New .
Daarna koppelde ik dit aan het menu via Menus - Main Menu - New - Type: Single contact.

![image](https://github.com/user-attachments/assets/eddbdd9b-8278-459e-83ec-d08959175214)

De labels voor de in te vullen velden stonden oorspronkelijk ingesteld in het Engels. Dat heb ik aangepast naar het Nederlands via System - Languages - Overrides .

### Stap 4: opmaak 

1. Ik wou ten eerste graag de Cassiopeia header verwijderen. Hiervoor ging ik naar System - Site Templates - Cassiopeia - Editor tab .
In de map css creëerde ik het bestand user.css . Om te weten hoe de banner heette (dit bleek de klasse site-title te zijn) gebruikte ik 'inspect' in mijn browser. Ik zette display op none.

2. Hiernaast had ik ook het probleem dat mijn foto op de contactpagina veel te groot was. Die grootte pastte ik ook aan. Ik centreerde de foto ook en maakte de hoeken afgerond.

3. Tot slot wou ik ook de kleuren aanpassen, die waren vooral zichtbaar in de knoppen.

![image](https://github.com/user-attachments/assets/b720d903-9673-49c4-9e32-1b1d319064cf)


### Stap 5: verwijderen details artikels

De pagina's zagen er ook een beetje gek uit, doordat bovenaan iedere pagina een aantal gegevens stonden over het 'artikel', die niet relevant waren. Zo stond er een categorie, publish date, hits, auteur, enzoverder. Dit verborg ik via Content - Articles - Options.

![image](https://github.com/user-attachments/assets/a80fc22c-3fba-4d9d-b7b1-409e9409c960)

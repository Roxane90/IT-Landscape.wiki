# Inleiding

## Waarom koos ik Joomla?

Ik koos Joomla, omdat ik op deze manier een nieuwe Content Management Systeem (hierna CMS) kan leren kennen. Wordpress gebruikte ik al (op amateuristische wijze) op het werk en Drupal leerde ik vorig jaar kennen bij het vak Content Management Systemen.

## Wat is Joomla?

![Logo Joomla]("C:\Users\roxan\Documents\Graduaat\01_IT_Landscape\Opdrachten\Joomla logo.png")

Joomla is een open-source CMS dat je zonder diepgaande programmeerkennis kunt gebruiken, dankzij de grafische interface om pagina’s te bewerken en beheren. Het wordt gebruikt voor meer dan 2 miljoen websites, waaronder: 
* Bepaalde afdelingen van Harvard University
* Lipton Ice Tea
* Interne systemen van Ikea 
* Linux.com

## Wat is het verschil met Wordpress en Drupal?

De drie grote spelers in CMS zijn Joomla, Wordpress en Drupal. Afhankelijk van je programmerkennis en de noden van je website, kan het ene gepaster zijn dan het andere. 

1. Wordpress: deze is het meest eenvoudige in gebruik. Dit is geschikt voor beginners, zoals bloggers en kleine bedrijven.
2. Joomla: dit is iets moeilijker en is aan te raden voor iets verder gevorderde beginners.
3. Drupal: voor het gebruik van Drupal heb je geavanceerdere voorkennis nodig, hier kan je dan ook complexe websites mee bouwen.

Met andere woorden: Wordpress helpt je snel en eenvoudig een website op te starten, maar het is niet erg flexibel. Er zijn veel gratis templates en plugins beschikbaar om je op weg te helpen. Joomla biedt meer controle dan WordPress, maar je hoeft er geen programmeur voor te zijn. Voor maatwerk kies je best Drupal. Om hier ten volle gebruik van te maken, heb je ervaring met programmeren nodig. 

## Editor

Standaard wordt met de TinyMCE-editor gewerkt, hiermee kan je eenvoudig tekst en afbeeldingen toevoegen. Wil je meer controle en opties, dan kan je andere editors installeren, zoals JCE. Hiermee kan je bijvoorbeeld makkelijker afbeeldingen toevoegen, heb je meer opmaakmogelijkheden en snellere toegang tot bestandsbeheer. JCE kan je gratis installeren via de extensiebeheerder.

## Programmeertaal
Joomla is gebouwd met PHP en maakt gebruik van een MySQL-database om gegevens op te slaan. Je hoeft geen PHP te kennen om Joomla te gebruiken. Echter, als je geavanceerde aanpassingen wilt doen, dan is kennis van PHP, HTML, CSS en MySQL een voordeel.

## Structuur
Joomla volgt het Model-View-Controller (MVC)-patroon. Dit is een manier om software te organiseren en gestructureerd te houden:

* Model – Bevat de data en logica van de applicatie
* View – Bepaalt hoe de informatie wordt weergegeven aan de gebruiker
* Controller – Verwerkt de input van de gebruiker en verbindt het model en de view

Dankzij dit systeem kunnen ontwikkelaars eenvoudig uitbreidingen en aanpassingen maken zonder de kerncode van Joomla aan te passen.

## Componenten
Met componenten voeg je grote functies toe aan je website. Enkele veelgebruikte componenten zijn:

* **Com_content** (een hele belangrijke) voor het aanmaken en beheren van artikelen en pagina’s.
* **JoomGallery** voor het organiseren en weergeven van afbeeldingen.
* **Kunena** om een forum toe te voegen en te beheren.
* **VirtueMart** voor e-commerce websites.

## Modules
Modules zijn kleine blokken die je op verschillende plekken op je website kunt tonen, bijvoorbeeld:
* **Mod_menu** voor menu’s.
* **Mod_breadcrumbs** als hulp bij navigatie. 
* **Mod_latestnews** om de meest recente berichten weer te geven.
* **Mod_login** voor een inlogformulier.
* **Mod_custom** om wijzigingen aan te brengen met HTML of tekst. 

## Plugins
Plugins zijn dan weer uitbreidingen die een bepaalde functionaliteit toevoegen die nog niet/anders beschikbaar is in het basispakket. Bijvoorbeeld:

* **JCE Editor** voor extra editor functies.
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


# Opstartinstructies met Docker

Om van start te gaan heb je 
* een lopende instantie van Ubuntu Server
* en Docker nodig. 

1. Voeg je gebruiker toe aan de docker groep met het volgende commando in Ubuntu 

sudo usermod -aG docker $USER

2. Breng je systeem op de hoogte van de nieuwe groep met 

newgrp docker

3. Maak een Docker netwerk voor Joomla

docker network create joomla-network

4. Haal de Joomla en MySQL images binnen met 

docker pull mysql:5.7
docker pull joomla

5. Maak een volume voor de database

docker volume create mysql-data

6. Deploy de database (vervang PWORD door je wachtwoord)

docker run -d --name joomladb  -v mysql-data:/var/lib/mysql --network joomla-network -e "MYSQL_ROOT_PASSWORD=PWORD" -e MYSQL_USER=joomla -e "MYSQL_PASSWORD=PWORD" -e "MYSQL_DATABASE=joomla" mysql:5.7

7. Creëer een volume voor de Joomla data

docker volume create joomla-data

8. Deploy Joomla (vervang PWORD door jouw wachtwoord)

docker run -d --name joomla -p 80:80 -v joomla-data:/var/www/html --network joomla-network -e JOOMLA_DB_HOST=joomladb -e JOOMLA_DB_USER=joomla -e JOOMLA_DB_PASSWORD=PWORD joomla

9. Vervolledig in de browser

Ga naar [http://SERVER:PORT], waar SERVER het IP adres of domein is van de host server en PORT de externe port die je eerder toewees, bijvoorbeeld 80. Nu komt de web-based installer, waarmee je de installatie kan afronden. 



4.	Opstart-instructies (met eigen screenshots):
5.	Stapsgewijze instructies voor het opstarten van jouw gekozen CMS via Docker.
6.	Verwijzing naar bronnen waar je hulp kan vinden als ze problemen ondervinden bij het opstartproces.
7.	 Jouw cv pagina:
8.	Beschrijf welke stappen je ondernomen hebt om jouw cv pagina te maken.
9.	Voeg screenshots toe waarbij je de stappen aantoont.
10.	Voeg ook een screenshot toe met het eindresultaat.
Gebruik de correcte formattering voor alle onderdelen: Codeblokken, lijsten, links, screenshots.

# Intro
La plupart de mes choix se base sur les connaissances/compétences acquises lors de la session (Render,Github,Docker) mais aussi la simplicité de ses services et de leurs avantages (Aiven, Neon)

# Justification des choix technologiques

## Neon — PostgreSQL

J'ai choisi Neon puisqu'il permet d'héberger une base de données PostgreSQL gratuitement sans avoir à installer et configurer un serveur. Il permet également d'héberger la base de données sur un serveur distinct du service d'authentification. 

Pourquoi ne pas avoir choisi Render tandis qu'il le supporte ?
Je n'ai pas choisi Render du a l'expiration des base de donnée au bout de 30 jours et aussi pour découvrir un nouveau service qui c'est révéler hyper simple d'utilisation

## Aiven — MySQL

J'ai choisi Aiven puisqu'il permet d'héberger une base de données MySQL accessible à distance. Il est compatible avec MySQL Workbench, ce qui facilite la gestion de la base de données.
J'ai utilisé la période d'essai gratuite afin de réaliser le déploiement sans frais. Le principal inconvénient est que cette solution n'est pas gratuite à long terme (50$ de crédits running cost et/ou 30 jour pour le trial). Mais faire runner la base de données pour 3 jours n'a couté que 0.5$ donc on est large pour les 30 jours.

## Render — Serveur d'authentification

J'ai choisi Render puisqu'il permet de déployer directement une application Python à partir d'un dépôt GitHub. Il prend en charge l'installation des dépendances, l'exécution de l'application et la gestion du HTTPS.
Cela m'évite d'avoir à configurer et maintenir une machine virtuelle ou d'utiliser celle fourni par le Cegep et donc de pouvoir le faire a la maison.

## Render — Serveur web

J'ai également choisi Render pour le serveur web puisqu'il permet de déployer une image Docker provenant de Docker Hub. Cela me permet de respecter l'obligation d'utiliser Docker pour le serveur web sans avoir à gérer moi-même un serveur.
L'inconvénient de l'offre gratuite de Render est que les services peuvent se mettre en veille après une période d'inactivité et donc créer un lancement ralenti.

## Docker

J'ai utilisé Docker pour regrouper le serveur web, ses dépendances et l'installateur dans une seule image. Cela permet d'obtenir le même environnement d'exécution localement et sur Render.
Je n'ai pas utilisé Docker Compose puisqu'un seul conteneur est nécessaire dans mon architecture.
J'ai rendu le dépôt public afin de faciliter la récupération de l'image lors de la correction du travail.

## Docker Hub

J'ai choisi Docker Hub pour héberger mon image Docker afin qu'elle puisse être récupérée et exécutée par Render sans avoir à reconstruire l'image sur le serveur.

## Inno Setup

J'ai choisi Inno Setup puisqu'il est gratuit et permet de créer un installateur Windows répondant aux exigences du travail. Il permet notamment de configurer les raccourcis, la désinstallation, l'espace disque nécessaire et le lancement de l'application après son installation. Aussi nous l'avions utilisé dans le passé et la configuration demandé se rapprocahit de celle de l'ancien projet en plus simple.

## Publication autonome de l'application WPF

J'ai choisi une publication autonome (self-contained) pour Windows 64 bits afin que l'utilisateur n'ait pas besoin d'installer .NET manuellement avant d'utiliser l'application.
Cette méthode augmente la taille de l'installateur, mais simplifie l'installation pour l'utilisateur. 
De plus pourquoi ne pas utilser un outil que Visual Studio propose alors qu'il est notre outil principale dans notre formation.

## GitHub et SourceTree

J'ai utilisé GitHub pour conserver le code source à distance et permettre son déploiement sur Render. SourceTree m'a permis de gérer mes commits et mes branches à l'aide d'une interface graphique ce qui est à mon avis beaucoup plus simple que par commande.

## Choix général de l'architecture

J'ai privilégié des services cloud gérés afin de réduire le temps consacré à la configuration et à la maintenance des serveurs. Mon objectif était de respecter les exigences du travail tout en limitant les coûts et la complexité du déploiement.
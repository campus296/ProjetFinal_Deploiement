# Marche à suivre pour reproduire le déploiement

## 1. Prérequis et préparation du projet

### 1.1 Outils nécessaires

-   Visual Studio 2022 avec les outils de développement .NET pour Windows et le SDK compatible avec le projet (.NET 10 dans notre déploiement).
-   Docker Desktop.
-   MySQL Workbench.
-   Inno Setup.
-   Git et SourceTree.

### 1.2 Comptes nécessaires

-   GitHub : hébergement du code source.
-   Docker Hub : hébergement de l'image Docker.
-   Neon : hébergement de PostgreSQL.
-   Aiven : hébergement de MySQL.
-   Render : hébergement des serveurs web et d'authentification.

### 1.3 Préparation du projet

1.  Récupérer les fichiers sources fournis.
2.  Créer un dépôt Git local.
3.  Créer un dépôt privé sur GitHub.
4.  Associer le dépôt local au dépôt distant.
5.  Créer un fichier `.gitignore` afin d'exclure les fichiers générés, les dépendances locales et les informations confidentielles.

Les fichiers contenant des identifiants de connexion ou des jetons d'accès ne doivent pas être publiés dans le dépôt Git.

## 2. Déploiement de PostgreSQL sur Neon

1. Se connecter à https://console.neon.tech/ et créer un projet `ProjetFinal-Authentification`.
2. Utiliser la branche `production` et la base `neondb` (ou adapter les noms à ceux créés).
3. Ouvrir le SQL Editor, sélectionner la base et exécuter le contenu de `BD Postgresql/init.sql` une seule fois.
4. Vérifier le peuplement :

```sql
SELECT id, username FROM users;
SELECT COUNT(*) FROM users;
```

Le résultat attendu est de cinq utilisateurs (`user1` à `user5`).

5. Dans les paramètres de connexion Neon, récupérer la chaîne PostgreSQL. Conserver celle-ci en privé. Elle sera utilisée par Render à l'étape 6. Pour le pilote psycopg2 utilisé dans notre projet, remplacer le préfixe `postgresql://` par `postgresql+psycopg2://`, en conservant les paramètres SSL fournis par Neon.

Neon a été choisi pour disposer d'une base PostgreSQL hébergée séparément du serveur Python, sans administrer de VM.

## 3. Déploiement de MySQL sur Aiven

1. Se connecter à https://console.aiven.io/ et créer un service MySQL `projetfinal-licences`.
2. Dans notre déploiement, le service MySQL 8.4 utilisait le forfait developer-1 couvert par un crédit d'essai. Vérifier les coûts et la durée du crédit avant de créer le service. (1 mois donc suffisant pour la correction et presentation)
3. Attendre que le service soit disponible et récupérer l'hôte, le port, l'utilisateur administrateur et son mot de passe.
4. Dans MySQL Workbench, créer une connexion Standard TCP/IP avec ces paramètres et SSL activé (utiliser le certificat CA du service si nécessaire).
5. Créer la base `gestionnaire_licences` et la sélectionner :

```sql
CREATE DATABASE gestionnaire_licences;
USE gestionnaire_licences;
```

6. Dans `BD MySQL/init.sql`, sélectionner et exécuter séparément le bloc `CREATE TABLE licences`, puis le bloc `INSERT INTO licences`.
7. Vérifier que les 50 licences sont présentes :

```sql
SELECT COUNT(*) FROM licences;
SELECT * FROM licences;
```

8. Créer un utilisateur réservé à l'application avec des permissions limitées et vérifié celles-ci:

```sql
CREATE USER 'app_licences'@'%' IDENTIFIED BY 'MOT_DE_Passe';
GRANT SELECT, INSERT, UPDATE, DELETE ON gestionnaire_licences.* TO 'app_licences'@'%';
SHOW GRANTS FOR 'app_licences'@'%';
```

Si l'utilisateur existe déjà, ne pas le recréer; vérifier ses permissions et utiliser son mot de passe actuel ou le renouveler avec `ALTER USER`.

Aiven permet d'héberger MySQL hors VM. Le compte limité évite de distribuer les droits administrateur avec l'application.

## 4. Configuration et publication du gestionnaire de licences

1. Ouvrir la solution du dossier `GestionnaireLicences` dans Visual Studio avec un SDK compatible .NET 10.
2. Configurer `GestionnaireLicences/GestionnaireLicences/appsettings.json` en conservant les autres paramètres existants :

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Warning"
    }
  },
  "ConnectionString": {
    "Server": "HOTE_MYSQL_AIVEN",
    "Port": "11983",
    "Database": "gestionnaire_licences",
    "User": "app_licences",
    "Password": "MOT_DE_PASSE_A_REMPLACER"
  }
}
```

Le port 11983 correspond à notre service; utiliser le port indiqué par Aiven lors d'une nouvelle installation.

3. Dans les propriétés du fichier `appsettings.json`, choisir « Copier toujours » pour la copie dans le répertoire de sortie. Vérifier aussi sa présence dans le dossier publié. Le code `FactoryBase` lit ce fichier à côté de l'exécutable.
4. Vérifier que la construction de la chaîne de connexion utilise le port configuré et permet la connexion SSL à Aiven.
5. Dans notre version, les références SQL à la table `Licences` ont été adaptées en `licences` pour correspondre au nom de la table créée sur Linux. Cette correction dépasse strictement les informations de connexion et doit être signalée au professeur.
6. Lancer l'application, consulter les licences et tester une modification dans MySQL Workbench.
7. Dans Visual Studio, clic droit sur le projet > Publier > Dossier. Configurer :

- Configuration : Release
- Runtime : win-x64
- Mode de déploiement : Autonome (Self-contained)
- Destination : PublicationGestionnaireDeLicenses à la racine du projet

8. Publier et lancer `GestionnaireLicences.exe` depuis le dossier de publication. Vérifier la présence de `appsettings.json` et le fonctionnement de la connexion.

Le mode autonome inclut le runtime .NET nécessaire, ce qui évite de devoir installer .NET séparément sur le poste client.

## 5. Création du progiciel avec Inno Setup

1. Ouvrir `Installateur/GestionnaireLicences.iss` dans Inno Setup Compiler. Le dossier de publication doit se trouver à la racine du projet, à côté du dossier `Installateur`.
2. Vérifier la présence de `Installateur/Information.txt`, qui contient la mention demandée sur Steven Duquette et l'application proche de la perfection.
3. Vérifier les paramètres du script fourni :

- AppName : Gestionnaire de licences
- AppVersion : 1.0
- AppPublisher : Steven Duquette
- DefaultDirName : `{autopf}\{#MyAppName}`
- PrivilegesRequired : admin
- PrivilegesRequiredOverridesAllowed : dialog
- ExtraDiskSpaceRequired : 1073741824
- InfoBeforeFile : Information.txt
- OutputDir : Output
- OutputBaseFilename : setup

La section `[Files]` copie récursivement les fichiers de `..\PublicationGestionnaireDeLicenses\*`. La section `[Icons]` crée les raccourcis du bureau et du menu Démarrer (lancement et désinstallation). La section `[Run]` propose le lancement en fin d'installation.

La vérification d'espace disque réserve 1 Gio en plus de la taille de l'application; elle est donc plus restrictive que le minimum demandé. Elle remplace une première tentative de vérification Pascal Script qui échouait lorsque le dossier cible n'existait pas.

4. Compiler avec Ctrl+F9. Le fichier généré se trouve dans `Installateur/Output/setup.exe`.
5. Tester l'installation, le lancement, les raccourcis et la désinstallation. Vérifier les deux modes d'installation et le contrôle d'espace disque si l'environnement de test le permet.
6. Copier l'installateur dans `web` (CMD, depuis la racine du dépôt) :

```cmd
copy /Y Installateur\Output\setup.exe web\setup.exe
```

Inno Setup a été choisi parce qu'il permet de générer gratuitement un installateur Windows personnalisable et reproductible à partir d'un script `.iss`.

## 6. Déploiement du serveur d'authentification sur Render

1. Dans `auth/app.py`, importer `os` et remplacer la valeur de connexion PostgreSQL par une variable d'environnement :

```python
import os
# Conserver les autres imports et le code fourni.
app.config['SQLALCHEMY_DATABASE_URI'] = os.environ['DATABASE_URL']
```

2. Conserver `auth/requirements.txt` avec Flask, Flask-SQLAlchemy, psycopg2-binary et Flask-CORS.
3. Committer les modifications dans SourceTree, les intégrer à `main` et pousser sur GitHub. Ne pas inclure les chaînes de connexion ni les jetons.
4. Dans https://dashboard.render.com/, créer un Web Service à partir du dépôt GitHub privé, en autorisant Render à accéder au dépôt.
5. Configurer le service :

- Name : projetfinal-auth
- Language : Python 3
- Branch : main
- Root Directory : auth
- Region : Ohio
- Instance Type : Free
- Build Command : `pip install -r requirements.txt gunicorn`
- Start Command : `gunicorn --bind 0.0.0.0:$PORT app:app`

6. Ajouter la variable d'environnement `DATABASE_URL` contenant la chaîne Neon avec le préfixe `postgresql+psycopg2://`. Exemple fictif :

```text
postgresql+psycopg2://UTILISATEUR:MOT_DE_PASSE@HOTE/neondb?sslmode=require&channel_binding=require
```

Utiliser la chaîne réelle fournie par Neon, avec ses paramètres et l'encodage des caractères spéciaux. Ne pas l'inscrire dans le dépôt.

7. Déployer et vérifier les logs. Si une erreur `No module named 'psycopg'` apparaît, vérifier le préfixe de la chaîne : notre dépendance est psycopg2-binary, pas psycopg3.
8. Tester directement le service dans PowerShell :

```powershell
Invoke-RestMethod -Uri "https://projetfinal-auth.onrender.com/auth" -Method POST -ContentType "application/json" -Body '{"username":"user1","password":"password1"}'
```

Résultat attendu : `authenticated = True`. Adapter l'URL si Render attribue un autre nom. Une visite de la racine dans le navigateur retourne normalement 404, car le service expose la route POST `/auth` et non une interface web.

Render permet de déployer Python sans gérer un serveur Linux. Gunicorn exécute l'application Flask et écoute sur le port attribué par Render.

## 7. Configuration du serveur web Node.js

1. Dans `web/app.js`, conserver la logique de connexion, de session et de téléchargement. Appliquer les adaptations réalisées :

```javascript
const path = require('path');
const PORT = process.env.PORT || 3000;
```

Remplacer l'adresse de la requête Axios par `process.env.AUTH_URL` :

```javascript
const response = await axios.post(process.env.AUTH_URL, {
    username,
    password
});
```

Dans la route `/download`, remplacer le chemin générique :

```javascript
const filePath = path.join(__dirname, 'setup.exe');
```

Ces adaptations rendent le service configurable et permettent de trouver l'installateur dans le conteneur. L'import de `path` et la correction du chemin sont à justifier au regard de l'obligation 9 de l'énoncé.

2. Créer `web/package.json` :

```json
{
  "name": "projetfinal-web",
  "version": "1.0.0",
  "main": "app.js",
  "scripts": { "start": "node app.js" },
  "dependencies": {
    "express": "^4.21.2",
    "body-parser": "^1.20.3",
    "express-session": "^1.18.1",
    "axios": "^1.7.9"
  }
}
```

3. Vérifier que `web/setup.exe` est présent. Le serveur web distribue ce fichier après authentification; il ne se connecte directement à aucune base de données.

## 8. Création et test de l'image Docker

1. Créer `web/Dockerfile` (sans extension) :

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev
COPY app.js .
COPY setup.exe .
EXPOSE 3000
CMD ["npm", "start"]
```

2. Démarrer Docker Desktop en mode conteneurs Linux. Dans CMD, depuis la racine du dépôt :

```cmd
cd web
docker build -t campus0007/projetfinal-web:1.0 .
docker run -d -p 3000:3000 -e AUTH_URL=https://projetfinal-auth.onrender.com/auth --name projetfinal-web campus0007/projetfinal-web:1.0
docker ps
docker logs projetfinal-web
```

3. Ouvrir http://localhost:3000, se connecter avec `user1` / `password1` et vérifier le téléchargement. Tester aussi un mauvais mot de passe et l'accès direct à `/download` en navigation privée.
4. Pour reconstruire et relancer après une modification, supprimer d'abord le conteneur de test avec `docker rm -f projetfinal-web`, puis répéter les commandes de build et run.

Docker permet de regrouper Node.js, les dépendances, le code et l'installateur dans une image portable. Docker Compose n'est pas nécessaire ici : un seul conteneur applicatif est déployé par nos soins.

## 9. Publication sur Docker Hub

1. Se connecter à https://hub.docker.com/ et créer le dépôt privé `campus0007/projetfinal-web` (adapter le namespace à son propre compte).
2. Dans CMD :

```cmd
docker login
docker push campus0007/projetfinal-web:1.0
```
3. Dans les paramètres Docker Hub, créer un jeton d'accès `Render-ProjetFinal` avec la permission `Repo Read-only` pour le dépôt privé. Conserver le jeton hors du dépôt Git.

Le dépôt privé empêche les personnes non autorisées de récupérer directement l'image et son installateur. Il ne rend pas le site Render privé et ne protège pas les identifiants présents dans un installateur téléchargé légitimement.
## 9.1 Modification dans le cadre de la remise (à ne pas faire en cas de vrai déploiemnent)
Le dépôt Docker Hub est public afin de permettre la récupération
de l'image sans authentification.

URL : https://hub.docker.com/r/campus0007/projetfinal-web

Image : campus0007/projetfinal-web:1.0

Commande pour récupérer l'image :
docker pull campus0007/projetfinal-web:1.0

Rendre le dépôt public permet également de récupérer directement l'installateur contenu dans l'image sans passer par le formulaire d'authentification du serveur web, ce qui compromet la sécurité du téléchargement de l'application. J'ai toutefois choisi de rendre le dépôt public afin de faciliter la correction du travail. Dans un véritable environnement de production, j'aurais conservé le dépôt privé.
## 10. Déploiement du serveur web sur Render

1. Dans Render, créer un nouveau Web Service et choisir Existing Image.
2. Indiquer `docker.io/campus0007/projetfinal-web:1.0`.
3. Ajouter une Registry Credential pour Docker Hub : nom `DockerHub-ProjetFinal`, utilisateur `campus0007`, mot de passe = jeton Read-only créé précédemment. Cette étape n'est pas nécessaire si le dépôt est public.
4. Configurer le service :

- Name : projetfinal-web
- Region : Ohio
- Instance Type : Free
- AUTH_URL : https://projetfinal-auth.onrender.com/auth
- Docker Command : Laisser vide (utilise la commande `CMD ["npm", "start"]` du Dockerfile, qui exécute `node app.js`)

5. Cliquer sur Deploy Web Service. Vérifier les logs : Node.js doit démarrer sur le port fourni par Render (10000 lors de notre déploiement). Il n'est pas nécessaire de fixer PORT manuellement.
6. Ouvrir l'adresse exacte affichée par Render dans les logs ou sur la page du service. Notre URL : https://projetfinal-web-ujgb.onrender.com .

Render récupère l'image privée avec le jeton de lecture, démarre le conteneur et fournit une URL HTTPS publique. Aucun accès Docker Hub n'est requis pour utiliser le site.

## 11. Validation du déploiement complet

- Appel PowerShell POST /auth : Authentification réussie.
- Accès au serveur web public : Formulaire affiché.
- Connexion user1 / password1 : Acceptée.
- Connexion avec un mauvais mot de passe : Refusée avec le message "Error during authentication".
- Accès à /download sans session : Redirection vers le formulaire de connexion.
- Téléchargement depuis Render : setup.exe récupéré.
- Désinstallation de l'ancienne version : Réussie.
- Installation à partir du fichier téléchargé : Réussie.
- Consultation et modification d'une licence : Modification constatée dans MySQL Workbench.




# Déployer THIEBBRO IMMO sur un serveur cPanel (API + site)

Ce manuel décrit le déploiement complet sur un hébergement mutualisé cPanel (testé sur o2switch) :
**partie A : l'API Django** (cPanel « Setup Python App »), **partie B : le site** (fichiers statiques). Compter 1 heure la première fois. Les intitulés des menus cPanel peuvent légèrement varier.

## Valeurs à adapter (exemple : celles utilisées pour le premier déploiement)
| Variable | Exemple | Votre valeur |
|---|---|---|
| `CPUSER` (identifiant cPanel) | `riil5934` | |
| Domaine de l'API | `thiebbro.maisonhautecouturerogerblon.com` | |
| Domaine du site | `frontthiebbro.maisonhautecouturerogerblon.com` | |

Dans la suite, `api.thiebbro.ci` désigne **le domaine de l'API** et `thiebbro_api` le dossier de l'application (le dossier peut porter le nom du domaine). Remplacez-les par vos valeurs.

# PARTIE A : l'API (backend)

## 0. Avant de commencer
- **Python 3.11** : c'est la version la plus récente proposée par o2switch dans *Setup Python App* (liste : 2.7, 3.3 … 3.11.18). Le projet y est **testé** (150 tests réussis en Python 3.11.18) : il utilise donc **Django 5.2 LTS**, compatible Python 3.10 à 3.13. Choisissez bien `3.11.18` : la valeur par défaut du menu est `2.7.18`, qui ne convient pas.
- Un **sous-domaine pour l'API**, par exemple `api.thiebbro.ci` (cPanel > *Domaines*, racine : `api.thiebbro.ci`), avec un certificat HTTPS (AutoSSL, automatique).
- Le code dans un dépôt Git (GitHub), ou une archive à téléverser.

## 1. Base de données MariaDB
o2switch fournit MariaDB 11.4 (pleinement supportée par Django 5.2). Son PostgreSQL (9.6) est trop ancien et le port 5432 vers l'extérieur est fermé : on utilise donc MariaDB.

1. cPanel > **Bases de données MySQL** : créer la base (`CPUSER_thiebbro`), puis un utilisateur avec un mot de passe fort, puis **ajouter l'utilisateur à la base** avec *tous les privilèges*.
2. Dans le `.env` : `DB_ENGINE=django.db.backends.mysql`, `DB_HOST=localhost`, `DB_PORT=3306`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`.

3. **Jeu de caractères (important)** : cPanel crée souvent la base en latin1/utf8 ancien, ce qui fait échouer les accents spéciaux et les flèches (`Incorrect string value`). Avant le premier `migrate`, dans **phpMyAdmin** : cliquer sur la base > onglet **Opérations** > *Collation* : choisir **`utf8mb4_unicode_ci`**, cocher *Changer la collation de toutes les tables*, valider. Si des tables existent déjà : les sélectionner toutes > *Supprimer* (DROP) avant, puis relancer `migrate`.

Le script de déploiement détecte ce moteur et installe `requirements-mysql.txt` (pilote PyMySQL, 100 % Python : `mysqlclient` ne s'installe pas sur le mutualisé car `gcc` y est interdit). Les tests passent à 150/150 sur MySQL.

## 2. Envoyer le code
Le plus simple : cPanel > **Git™ Version Control** > *Create Repository*, option *Clone a Repository* activée :
- **Clone URL** : `https://github.com/konatenhamedm/backend_immo_anvoh.git`
- **Repository Path** : `/home/CPUSER/thiebbro_api` (dossier **hors** de la racine web : le code ne doit pas être téléchargeable). Ici `CPUSER` = `riil5934`.
- **Repository Name** : `thiebbro_api`.

**Le dépôt est privé** : l'adresse HTTPS seule échouera. Utilisez une clé de déploiement (lecture seule) :
1. cPanel > **Accès SSH** (lien « Related Links » de la page Git) > *Gérer les clés SSH* > *Générer une nouvelle clé* (type RSA ou ED25519, **sans phrase secrète**, nom `github_deploy`), puis *Gérer* > **Authorize** pour cette clé.
2. Afficher la **clé publique** (*View/Download*) et la copier.
3. GitHub > dépôt `backend_immo_anvoh` > *Settings* > *Deploy keys* > *Add deploy key* : coller la clé, laisser *Allow write access* **décoché**.
4. Dans le formulaire cPanel, utiliser comme *Clone URL* : `git@github.com:konatenhamedm/backend_immo_anvoh.git` (au premier clonage, la connexion à `github.com` doit être acceptée : si cPanel affiche une erreur « Host key verification failed », ouvrez un terminal SSH et lancez une fois `ssh -T git@github.com`, répondre `yes`).

(Alternative : rendre temporairement le dépôt public.)

## 3. Créer l'application Python
cPanel > **Setup Python App** > *Create Application* :
| Champ | Valeur |
|---|---|
| Python version | **3.11.18** (pas la 2.7.18 proposée par défaut) |
| Application root | `thiebbro_api` |
| Application URL | `api.thiebbro.ci` |
| Application startup file | `passenger_wsgi.py` |
| Application Entry point | `application` |

Après *Create*, cPanel affiche en haut de page une commande du type `source /home/CPUSER/virtualenv/thiebbro_api/3.11/bin/activate && cd /home/CPUSER/thiebbro_api` : **copiez-la**, elle sert à l'étape 5. (Si cPanel a créé son propre `passenger_wsgi.py`, remplacez-le par celui du dépôt.)

## 4. Configuration (`.env`)
Dans `~/thiebbro_api`, copier le modèle puis le remplir :
```bash
cp .env.production.example .env && chmod 600 .env
python3 -c "import secrets; print(secrets.token_urlsafe(64))"   # à coller dans SECRET_KEY
nano .env
```
À renseigner au minimum : `SECRET_KEY`, `ALLOWED_HOSTS`, `CORS_ALLOWED_ORIGINS`, `CSRF_TRUSTED_ORIGINS`, les `DB_*`, `STATIC_ROOT`, `MEDIA_ROOT`, les `EMAIL_*` (créez avant un compte *no-reply@thiebbro.ci* dans cPanel > *Comptes de messagerie*) et `FRONTEND_URL`.

> `STATIC_ROOT` et `MEDIA_ROOT` pointent **dans la racine web du sous-domaine** (`/home/CPUSER/api.thiebbro.ci/…`) : c'est ce qui permet au serveur web de distribuer directement les images, les PDF et les fichiers de l'administration Django, sans passer par Python.

## 5. Installer et démarrer (Terminal cPanel ou SSH)
```bash
source /home/CPUSER/virtualenv/thiebbro_api/3.11/bin/activate && cd /home/CPUSER/thiebbro_api   # la commande copiée à l'étape 3
bash scripts/deploy_o2switch.sh      # dépendances, migrations, fichiers statiques, redémarrage
python manage.py createsuperuser     # votre compte administrateur
```
Puis dans *Setup Python App*, bouton **Restart**.

**Vérifier :** `https://api.thiebbro.ci/api/v1/properties/meta/` répond du JSON, `https://api.thiebbro.ci/api/docs/` affiche la documentation de l'API, `https://api.thiebbro.ci/admin/` s'ouvre avec le style de l'administration (sinon les fichiers statiques ne sont pas servis : revoir `STATIC_ROOT`).

## 6. Jouer les fixtures (base de démonstration)
```bash
python manage.py load_demo_data --force --password 'UnMotDePasseFortEtUnique'   # une seule fois, sur une base vide (--force n'efface rien)
python manage.py seed_demo_scenarios --force       # facultatif : prospects, visites, relances, statistiques à des dates récentes
```
- `--force` est obligatoire parce que l'application tourne avec `DEBUG=False`.
- `--password` est **obligatoire** hors développement : sans lui, les 16 comptes de démonstration (dont `admin@thiebbro.ci`, super-administrateur) garderaient le mot de passe public `Demo12345!`. Avec lui, tous les comptes chargés reçoivent le mot de passe choisi. La liste des comptes est dans `fixtures/demo_data.json` ; ceux que vous ne voulez pas, supprimez-les ensuite dans `/admin/`.
- La commande migre la base, charge `fixtures/demo_data.json` (≈ 12 800 objets), et copie les PDF de `fixtures/demo_media/` dans `MEDIA_ROOT`. Elle est relançable sans danger.
- Les photos des biens pointent vers des images Unsplash (aucun fichier à envoyer).
- **Pour un vrai site en production, ne chargez pas ces données** : créez seulement votre super-administrateur et saisissez vos biens. La base de démonstration sert aux présentations et aux recettes.

## 7. Tâche quotidienne (relances automatiques)
cPanel > **Tâches Cron** > une fois par jour, à 7 h :
```
cd /home/CPUSER/thiebbro_api && /home/CPUSER/virtualenv/thiebbro_api/3.11/bin/python manage.py create_followups
```

## 8. Autoriser le site (à faire une fois l'adresse du site connue)
Dans le `.env` de l'API, puis **Restart** de l'application Python :
```
CORS_ALLOWED_ORIGINS=https://frontthiebbro.maisonhautecouturerogerblon.com
FRONTEND_URL=https://frontthiebbro.maisonhautecouturerogerblon.com
```
(adresse exacte, avec `https://`, sans `/` final). Dans Google Cloud (identifiants OAuth « Web »), ajouter l'adresse du site aux **origines JavaScript autorisées** : sans cela, le bouton « Continuer avec Google » est refusé. Procédure détaillée : `CONNEXION_GOOGLE.md`.

## 8bis. Désactiver Tiger Protect pour l'API (o2switch)
Tiger Protect est l'anti-robots d'o2switch. Devant une API appelée depuis un autre site, il répond aux navigateurs par une redirection **307** (avec un cookie `o2s-chl`) **sans en-têtes CORS** : le navigateur affiche « Connexion au service impossible » et, dans l'onglet Network, « CORS Missing Allow Origin » avec le statut 307 et l'en-tête `tiger-protect-security`. `curl` n'est pas touché, ce qui rend le problème trompeur.
cPanel > **Tiger Protect** : désactiver la protection (ou la passer au niveau le plus bas) **pour le domaine de l'API**. Laisser la protection active pour le domaine du site si vous le souhaitez. Vérifier : la commande ci-dessous ne doit plus afficher `307` ni `tiger-protect-security` :
```bash
curl -s -o /dev/null -D - -X POST https://API/api/v1/auth/login/ -A "Mozilla/5.0 Firefox/150.0" -H "Content-Type: application/json" -d '{}' | grep -iE "^HTTP|tiger"
```
(attendu : `HTTP/2 400` ou `401`, pas de ligne `tiger`).

## 9. Mettre à jour plus tard (API)
```bash
source …/activate && cd ~/thiebbro_api
git pull && bash scripts/deploy_o2switch.sh
```

## 10. En cas de problème
| Symptôme | Piste |
|---|---|
| Page d'erreur 500 sans détail | Journal `stderr.log` dans le dossier de l'application, ou `~/logs/` (cPanel > *Erreurs*) |
| `ImproperlyConfigured: SECRET_KEY…` | `.env` absent, mal placé (il doit être à côté de `manage.py`) ou `SECRET_KEY` vide |
| Page blanche « Bad Request (400) » | `ALLOWED_HOSTS` ne contient pas exactement le domaine (sans `https://`, sans espace ni guillemets), ou l'application n'a pas été redémarrée. Vérifier : `python manage.py shell -c "from django.conf import settings; print(settings.ALLOWED_HOSTS)"`, puis `mkdir -p tmp && touch tmp/restart.txt` |
| `Incorrect string value … column` au chargement des données | Base en latin1/utf8 ancien : appliquer l'étape 1.3 (collation `utf8mb4_unicode_ci`), vider les tables, relancer `migrate` |
| `PostgreSQL 14 or later is required` | Le `.env` pointe vers la base PostgreSQL 9.6 du serveur : utiliser MariaDB (étape 1) |
| `Permission denied: 'gcc'` à l'installation | Normal sur mutualisé : le projet utilise PyMySQL (pur Python), lancer `bash scripts/deploy_o2switch.sh` qui installe `requirements-mysql.txt` |
| « Connexion au service impossible » ; Network : `CORS Missing Allow Origin`, statut **307**, en-tête `tiger-protect-security` | Tiger Protect d'o2switch intercepte les appels du navigateur : étape 8bis |
| Le site public reçoit des erreurs CORS | `CORS_ALLOWED_ORIGINS` : adresse exacte avec `https://`, sans `/` final |
| Connexion à `/admin/` refusée (CSRF) | `CSRF_TRUSTED_ORIGINS=https://api.thiebbro.ci` |
| Images/PDF en 404 | `MEDIA_ROOT` hors de la racine web, ou fichiers non copiés (relancer `load_demo_data`) |
| `pip install` échoue | Application créée avec la mauvaise version de Python (il faut 3.10 à 3.13, idéalement 3.11.18) |
| E-mails non reçus | Tester avec `python manage.py shell -c "from django.core.mail import send_mail; send_mail('Test','Bonjour','no-reply@thiebbro.ci',['vous@exemple.com'])"` |


# PARTIE B : le site (frontend)

Le site est livré en **fichiers statiques** : on le compile sur son ordinateur, on dépose le résultat dans le dossier du sous-domaine, c'est tout. Aucun Node, aucun `npm install`, aucune application à démarrer sur le serveur.

## B1. Compiler (sur votre ordinateur)
Les adresses de production sont dans `thiebbro-web/.env.production` :
```
VITE_API_URL=https://thiebbro.maisonhautecouturerogerblon.com/api/v1
VITE_SITE_URL=https://frontthiebbro.maisonhautecouturerogerblon.com
```
Pour un autre serveur : modifier ces deux lignes (et, dans `.env`, `VITE_WHATSAPP_NUMBER`, `VITE_CONTACT_PHONE`, `VITE_GOOGLE_CLIENT_ID`, `VITE_COMPANY_*`), puis :
```bash
cd thiebbro-web
npm install          # la première fois seulement
npm run build:cpanel
```
Résultat : le dossier **`release/site/`** et son archive **`release/thiebbro-site.zip`**. Les adresses sont intégrées au code à la compilation : changer d'adresse oblige à recompiler.

## B2. Créer le sous-domaine
cPanel > **Domaines** > créer `frontthiebbro.maisonhautecouturerogerblon.com`. Notez sa **racine de document** (par défaut `/home/CPUSER/frontthiebbro.maisonhautecouturerogerblon.com`). AutoSSL délivre le certificat HTTPS en quelques minutes.

## B3. Déposer le site
1. cPanel > **Gestionnaire de fichiers** > ouvrir la racine de document du sous-domaine. Supprimer ce qui s'y trouve s'il y a des fichiers par défaut (`index.html`, `cgi-bin`…).
2. Cocher *Afficher les fichiers cachés* (Paramètres, en haut à droite) : le fichier `.htaccess` est caché.
3. Téléverser `thiebbro-site.zip` dans ce dossier, clic droit > **Extract**, puis supprimer le zip.
4. Vérifier qu'on voit directement `index.html`, `assets/`, `.htaccess`, `robots.txt`… (pas un sous-dossier `site/`).

C'est terminé : ouvrir `https://frontthiebbro.maisonhautecouturerogerblon.com/`.

> Si vous aviez déployé l'ancienne version Node (*Setup Node.js App*), supprimez cette application et le dossier `thiebbro_front`, sinon elle prend l'adresse du sous-domaine.

## B4. Mettre à jour plus tard
Refaire `npm run build:cpanel`, téléverser le nouveau zip dans le même dossier, **Extract** en écrasant les fichiers. Les visiteurs voient la nouvelle version au rechargement (le site installe un service worker : un premier rechargement peut encore montrer l'ancienne version).

## B5. Limites de cette méthode
- Le `sitemap.xml` ne liste que les **pages fixes** (accueil, biens, investir…), pas chaque fiche de bien ou de programme : sans serveur, il ne peut pas être régénéré à chaque nouvelle annonce.
- Les pages sont affichées par le navigateur : les aperçus de partage (WhatsApp, Facebook) d'une fiche de bien montrent les informations générales du site et non celles du bien.
- Besoin de ces deux points ? Le site peut aussi tourner en mode serveur Node (rendu serveur) : voir l'historique Git de ce document (commit `bee7ed7`) pour la procédure *Setup Node.js App*.

## B6. Problèmes courants (site)
| Symptôme | Piste |
|---|---|
| Page d'accueil OK mais 404 en actualisant `/connexion` ou `/biens` | `.htaccess` absent (fichier caché non copié) : réextraire le zip avec l'affichage des fichiers cachés |
| Listes vides / « Connexion au service impossible » | Adresse de l'API compilée fausse (`VITE_API_URL`), ou CORS non autorisé côté API (A8) : vérifier avec `curl -i -X OPTIONS https://API/api/v1/auth/login/ -H "Origin: https://SITE" -H "Access-Control-Request-Method: POST"` : la réponse doit contenir `access-control-allow-origin` |
| « Continuer avec Google » refusé | Origine du site absente de Google Cloud ou `VITE_GOOGLE_CLIENT_ID` vide à la compilation |
| Ancien contenu après une mise à jour | Recharger deux fois, ou vider le cache du site (service worker) |

## Points de vigilance
- **Sauvegardes** : activer les sauvegardes cPanel et exporter régulièrement la base (cPanel > phpMyAdmin > Exporter, ou `mysqldump`) ; sauvegarder `media/`.
- **Documents sensibles** : les pièces d'identité et titres fonciers déposés par les propriétaires sont stockés dans `media/`, donc accessibles par leur adresse exacte. Avant un lancement public, il faut les servir par une route protégée (contrôle d'accès) plutôt que directement : à prévoir.
- **Documentation de l'API** (`/api/docs/`) publique : à restreindre si vous ne voulez pas l'exposer.

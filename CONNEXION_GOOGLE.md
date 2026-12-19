# Connexion et inscription avec Google

Le bouton « Continuer avec Google » utilise *Google Identity Services* : le navigateur obtient un jeton signé par Google, que le site envoie à l'API (`POST /api/v1/auth/google/`) ; l'API vérifie le jeton et connecte l'utilisateur, ou crée son compte. Il n'y a **pas de redirection** ni de « secret client » : seul l'**identifiant client** est nécessaire.

## Où se trouve l'identifiant client
Google Cloud Console : <https://console.cloud.google.com> > choisir le projet > **API et services** > **Identifiants** > section *ID clients OAuth 2.0* > l'entrée de type **Application Web**. L'identifiant ressemble à `123456789-xxxxxxxx.apps.googleusercontent.com`. (Si le menu s'appelle « Google Auth Platform », ouvrir *Clients*.)

Cette **même valeur** se place à deux endroits :
| Où | Variable | Quand |
|---|---|---|
| Site (`thiebbro-web/.env`) | `VITE_GOOGLE_CLIENT_ID=…` | **À la compilation** : changer la valeur oblige à refaire `npm run build:cpanel` |
| API (`.env` du serveur) | `GOOGLE_CLIENT_ID=…` | Puis *Restart* de l'application Python |

Sans cette variable, le bouton est masqué sur le site.

## Ajouter l'adresse d'un site (c'est ce qu'il faut faire à chaque nouvelle adresse)
Console > **Identifiants** > cliquer sur l'ID client « Application Web » > **Origines JavaScript autorisées** > **Ajouter un URI** :
```
https://frontthiebbro.maisonhautecouturerogerblon.com
```
puis **Enregistrer**. Règles : `https://`, nom de domaine exact, **sans** `/` final ni chemin. Pour le développement local, garder aussi `http://localhost:3100`. Les **URI de redirection autorisés** peuvent rester vides. Un changement peut mettre quelques minutes (parfois jusqu'à 1 h) à s'appliquer.

## Création initiale (si le projet est à refaire, ou pour un autre client)
1. <https://console.cloud.google.com> > *Sélecteur de projet* > **Nouveau projet** (nom : Thiebbro Immo).
2. **API et services** > **Écran de consentement OAuth** (ou *Google Auth Platform* > *Configuration*) : type d'utilisateur **Externe**, nom de l'application, e-mail d'assistance, e-mail du développeur. Champs d'application : aucun ajout (`email`, `profile`, `openid` suffisent).
3. **Publier l'application** (bouton *Publier l'application* / statut « En production »). Tant qu'elle est en « Test », seuls les comptes listés comme *utilisateurs test* peuvent se connecter.
4. **Identifiants** > **Créer des identifiants** > **ID client OAuth** > type **Application Web** > donner un nom > ajouter les **Origines JavaScript autorisées** (voir ci-dessus) > **Créer**.
5. Copier l'**ID client** et le placer dans `VITE_GOOGLE_CLIENT_ID` (site) et `GOOGLE_CLIENT_ID` (API).

## Règles de sécurité appliquées par l'API
- Via Google, on ne peut s'inscrire que comme **particulier, investisseur ou propriétaire** : jamais comme équipe.
- Un compte équipe/administrateur ne peut se connecter par Google que si son e-mail figure dans `GOOGLE_STAFF_EMAILS` (liste séparée par des virgules, dans le `.env` de l'API).
- Un compte existant protégé par mot de passe affiche « Ce compte se connecte avec son mot de passe » tant que l'e-mail n'est pas autorisé ainsi.
- Après une première connexion Google, l'utilisateur complète son profil (téléphone, pays).

## En cas de problème
| Symptôme | Piste |
|---|---|
| Bouton absent | `VITE_GOOGLE_CLIENT_ID` vide **au moment de la compilation** : corriger `.env`, recompiler, redéposer |
| Fenêtre Google : « Erreur 400 : origin_mismatch » ou bouton qui ne s'affiche pas | L'adresse du site n'est pas dans les *Origines JavaScript autorisées* (écriture exacte, https, sans `/`) ; attendre quelques minutes |
| « Accès bloqué : cette application n'a pas été validée » / seuls certains comptes passent | Application encore en statut *Test* : la **publier** |
| Google OK mais « Connexion au service impossible » | Problème d'API, pas de Google : voir `DEPLOIEMENT_CPANEL.md` (Tiger Protect, CORS) |
| « Jeton Google invalide » | `GOOGLE_CLIENT_ID` de l'API différent de `VITE_GOOGLE_CLIENT_ID` du site |

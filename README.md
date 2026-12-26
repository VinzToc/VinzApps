# VinZ Apps
Portail des applications personnelles de VinZ, hors enseignement.
URL : https://vinztoc.github.io/VinzApps/

- **Page d'accueil** (`index.html`) : tuiles des applications lues dans `apps.json`, recherche, lien retour vers MesAppsEPS Prof, installable (PWA) et utilisable hors connexion (`sw.js`).
- **MesAppsEPS Prof** lit le même `apps.json` pour sa zone « VinZ Apps » ; son bouton « ↗ Ouvrir VinZ Apps » mène à cette page.
- Aucune donnée d'élève : ces applications n'utilisent pas la liste de MesAppsEPS Prof (donc pas de `eps-core.js`).

Chaque application a son propre dépôt GitHub Pages.

Déploiement : Settings → Pages → Branch `main` / root.

## Applications
- **Budget familial** : https://vinztoc.github.io/Budget-_familial_moderne/ (dépôt `Budget-_familial_moderne`)
  Import du relevé CSV de la banque, charges fixes à pointer, disponible en temps réel, budget prévisionnel par catégorie, sauvegarde et import xlsx. Les données restent dans le navigateur de l'appareil : rien n'est envoyé ni publié.
- **Courses de Noël** : https://vinztoc.github.io/CoursesNoel/ (dépôt `CoursesNoel`)
  Liste des courses de Noël : total et prix par personne en temps réel, budget facultatif, sauvegarde .json et export Excel. Données dans le navigateur, synchronisation Google Sheets facultative.
- **MyRechargeVE** : https://stormvinz.github.io/MyRechargeVE/ (dépôt `StormVinz/MyRechargeVE`)
  Suivi des recharges du véhicule électrique et de leur coût par mois : historique, bilan, réglages des tarifs. Synchronisation avec un classeur Google Sheets via Apps Script.

## Ajouter une application
Ajouter une fiche dans `apps.json` : `id, nom, desc, url, icon, emoji, couleur` (et `categorie`, facultatif, pour regrouper les tuiles sur la page d'accueil). `url` et `icon` peuvent être des adresses complètes (`https://…`) ; une `icon` relative se lit dans ce dépôt (dossier `icons/`). Penser à la virgule entre deux fiches : un `apps.json` mal formé vide la page d'accueil et la zone VinZ Apps de MesAppsEPS Prof.

## Fichiers
| Fichier | Rôle |
|---|---|
| `index.html` | page d'accueil du portail |
| `confidentialite.html` | politique de confidentialité propre à VinZ Apps |
| `apps.json` | catalogue (partagé avec MesAppsEPS Prof) |
| `version.js` | numéro de version (seul endroit à modifier) |
| `config.js` | adresse de MesAppsEPS Prof |
| `sw.js`, `manifest.webmanifest` | installation et hors ligne (caches préfixés `vinz-apps-`, distincts de ceux de MesAppsEPS Prof) |
| `icons/` | icônes du portail |

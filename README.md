# MINHA DIN — prototype PWA

Plateforme éducative islamique en français, conçue comme base de travail évolutive.

## Fichiers
- `index.html` : structure des écrans et navigation.
- `styles.css` : design responsive mobile / tablette / ordinateur.
- `app.js` : parcours, leçons de démonstration, recherche, mémorisation et sauvegarde locale.
- `manifest.webmanifest` : identité et paramètres d’installation PWA.
- `sw.js` : cache hors ligne des fichiers essentiels.
- `assets/` : icônes de l’application.

## Publier gratuitement avec GitHub Pages
1. Créer un dépôt GitHub public nommé `minha-din`.
2. Décompresser cette archive sur le téléphone.
3. Dans le dépôt, choisir **Add file → Upload files**.
4. Envoyer les fichiers et le dossier `assets` à la racine du dépôt (pas le ZIP seul).
5. Valider avec **Commit changes**.
6. Ouvrir **Settings → Pages**.
7. Dans **Build and deployment**, choisir **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
8. Attendre la publication et ouvrir l’adresse GitHub Pages affichée par GitHub.

## Installer sur Android
Ouvrir l’adresse HTTPS publiée avec Chrome → menu ⋮ → **Installer l’application** ou **Ajouter à l’écran d’accueil**.

## Installer sur iPhone
Ouvrir l’adresse HTTPS avec Safari → bouton Partager → **Sur l’écran d’accueil**.

## Important : prototype, pas APK
Ce projet est une PWA installable depuis le navigateur. Il ne s’agit pas encore d’un APK Android ni d’une application native publiée sur les stores. Une conversion en APK/TWA demandera une étape de packaging et de signature.

## Périmètre actuel
- Parcours par niveau mémorisé localement.
- Trois formats de programme de mémorisation.
- Cases de suivi de session et historique local.
- Six leçons introductives de démonstration.
- Recherche de leçons.
- Cache hors ligne des fichiers essentiels.

Les données sont stockées uniquement dans le navigateur de l’appareil. Il n’y a pas encore de compte utilisateur, synchronisation cloud, audio coranique, correction de récitation, base complète de hadiths, examens ni espace enseignant.

## Exigences éditoriales avant une diffusion religieuse
Le texte coranique, les hadiths, leurs références, traductions, degrés d’authenticité et commentaires devront être contrôlés par des personnes qualifiées. Citer l’édition utilisée pour la numérotation des hadiths. Présenter les divergences reconnues des quatre écoles avec équité. Ne pas présenter le prototype comme un avis religieux ni comme un programme complet validé.

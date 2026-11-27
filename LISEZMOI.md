# Parcours Info 6 mois : installer l'application sur Android

Ce dossier est une application web installable (PWA). Pour l'installer sur Android, elle doit d'abord être mise en ligne en HTTPS. GitHub Pages le fait gratuitement.

## 1. Mettre l'application en ligne (GitHub Pages, gratuit)

1. Crée un compte sur https://github.com si ce n'est pas déjà fait.
2. Clique sur **New repository**. Nom : `parcours-info`. Coche **Public**, puis **Create repository**.
3. Clique sur **uploading an existing file** et dépose **tous les fichiers de ce dossier** (index.html, manifest.webmanifest, sw.js et les 4 images PNG). Clique sur **Commit changes**.
4. Va dans **Settings > Pages**. Sous **Branch**, choisis `main` et le dossier `/ (root)`, puis **Save**.
5. Après 1 à 2 minutes, ton adresse s'affiche : `https://TON-PSEUDO.github.io/parcours-info/`

## 2. Installer sur le téléphone Android

1. Ouvre cette adresse dans **Chrome** sur ton téléphone.
2. Touche le menu **⋮** (en haut à droite), puis **Installer l'application** (ou **Ajouter à l'écran d'accueil**).
3. L'icône « Parcours Info » apparaît avec tes autres applications. Elle s'ouvre en plein écran, sans barre d'adresse.
4. Après la première ouverture avec internet, elle fonctionne aussi **hors connexion**.

## 3. (Optionnel) Obtenir un vrai fichier APK ou le publier sur le Play Store

1. Va sur https://www.pwabuilder.com
2. Colle ton adresse GitHub Pages et clique sur **Start**.
3. Choisis **Android > Generate Package**. Tu obtiens un fichier `.apk` à installer directement (autorise « sources inconnues » sur le téléphone) et un fichier `.aab` pour le Play Store (compte développeur Google payant, 25 $ une seule fois).

## Bon à savoir

- La progression (XP, série, erreurs) est enregistrée **sur le téléphone**. Elle n'est pas partagée avec l'ordinateur.
- Pour mettre à jour l'application : remplace `index.html` sur GitHub. Le téléphone récupère la nouvelle version à la prochaine ouverture avec internet. Si tu modifies aussi la liste des fichiers, change `parcours-info-v1` en `v2` dans `sw.js`.
- Ne renomme pas les fichiers : ils sont liés entre eux.

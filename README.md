# Mes UP

Appli mobile de suivi des UP, de l'APE et de la rémunération (chargé de clientèle débutant M4).

C'est un site statique : il n'y a rien à compiler. Le fichier `index.html` est à la racine du dépôt. L'appli fonctionne hors ligne et s'installe sur l'écran d'accueil.

Les données (affaires, réglages) restent **uniquement dans le téléphone**. Elles ne sont jamais envoyées sur GitHub ni ailleurs : le dépôt ne contient que le code de l'appli.

## Mettre l'appli en ligne avec GitHub Pages

1. Crée un compte sur https://github.com.
2. Crée un nouveau dépôt, par exemple `mes-up`. Il doit être **public** : avec un compte gratuit, GitHub Pages ne publie que les dépôts publics. Le code est visible, mais aucune donnée client n'y figure.
3. Dans le dépôt, choisis **Add file → Upload files**, glisse tous les fichiers de ce dossier (pas le dossier lui-même), puis **Commit changes**.
4. Va dans **Settings → Pages** :
   - Source : **Deploy from a branch** ;
   - Branch : **main**, dossier **/ (root)** ;
   - **Save**.
5. Au bout d'une à deux minutes, l'adresse apparaît en haut de la page : `https://ton-identifiant.github.io/mes-up/`.
6. Sur le téléphone, ouvre cette adresse :
   - iPhone : dans Safari, touche Partager → « Sur l'écran d'accueil » ;
   - Android : dans Chrome, ouvre le menu ⋮ → « Installer l'application ».

## Mettre à jour l'appli

Pour une nouvelle version, refais **Add file → Upload files** avec les nouveaux fichiers. Ceux qui ont le même nom sont remplacés. GitHub republie le site tout seul.

Sur le téléphone, ferme l'appli puis rouvre-la, avec du réseau. La nouvelle version se charge, et les données restent dans le téléphone.

## Autres hébergeurs compatibles

Le même dépôt GitHub peut aussi être publié par :
- **Cloudflare Pages** : Create application → Pages → Connect to Git, choisis le dépôt, aucune commande de build, dossier de sortie `/`. Il accepte aussi les dépôts privés ;
- **Netlify** : Add new site → Import from Git ;
- **Vercel** : Add New Project → Import Git Repository.

Ces trois services savent aussi publier un dépôt **privé** avec leur offre gratuite, et ils republient le site à chaque modification du dépôt.

## Sauvegarde des données

Dans l'appli, va dans Réglages → Mes données :
- **Sauvegarder (fichier)** crée une copie de sécurité. Fais-en une régulièrement ;
- **Restaurer depuis un fichier** recharge une sauvegarde, par exemple sur un nouveau téléphone ;
- **Exporter en Excel (CSV)** donne la liste des affaires ;
- **Coller des données** reprend les données copiées depuis la page Claude.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | l'appli |
| `manifest.webmanifest` | nom, icône et couleurs pour l'installation |
| `sw.js` | fonctionnement hors ligne |
| `icon-*.png`, `apple-touch-icon.png` | icônes |

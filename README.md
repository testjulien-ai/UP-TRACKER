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

## Relevé mensuel en PDF

À partir du 5 de chaque mois, à l'ouverture, l'appli affiche « Relevé de [mois] prêt » sur l'écran Suivi. Le bouton **PDF** crée le relevé du mois précédent : chiffres clés et détail de chaque affaire. Une fois le relevé créé, le bandeau disparaît jusqu'au mois suivant.

Pour obtenir le relevé de n'importe quel mois : choisis le mois en haut de l'écran, puis Réglages → Mes données → **Relevé PDF de [mois]**.

## Modifier une affaire

Dans l'onglet Affaires, touche une affaire pour la modifier : client, particulier ou pro, date, contrat, montant, droits d'entrée et répartition fonds euros / euro croissance / UC. Les UP, l'abondement, la jauge et la paie se recalculent aussitôt. Le bouton Supprimer est aussi dans cette fenêtre.

## Synchronisation téléphone / tablette

L'appli peut garder tes affaires dans un **dépôt GitHub privé** (par exemple `mes-up-donnees`), distinct de ce dépôt public. Tu retrouves alors les mêmes données sur tous tes appareils.

1. **Crée le dépôt privé** sur https://github.com/new
   - Nom : `mes-up-donnees`.
   - Choisis **Private**.
   - Coche **Add a README file**.
   - Touche **Create repository**.
2. **Crée une clé d'accès** sur https://github.com/settings/personal-access-tokens/new
   - Token name : `Mes UP`.
   - Expiration : 1 an. Note la date d'expiration.
   - Repository access : **Only select repositories**, puis choisis `mes-up-donnees`.
   - Permissions → Repository permissions → **Contents : Read and write**.
   - Touche **Generate token**, puis copie la clé (elle commence par `github_pat_`). Ne la donne à personne.
3. **Dans l'appli, sur chaque appareil**, va dans Réglages → Synchronisation.
   - Dépôt privé : `testjulien-ai/mes-up-donnees`.
   - Colle la clé.
   - Touche **Activer la synchronisation**.

Commence par l'appareil qui contient déjà tes affaires (le téléphone), puis active la synchronisation sur la tablette. Les affaires des deux appareils s'additionnent.

Ensuite, tout est automatique : l'appli récupère les nouveautés à chaque ouverture et envoie chaque saisie, modification ou suppression. Sans réseau, elle continue de fonctionner et envoie les changements dès le retour de la connexion. Le point vert à côté de « Réglages » indique que tout est synchronisé.

Quand la clé expire, l'appli affiche « Clé refusée ». Crée alors une nouvelle clé de la même façon, puis, dans l'appli : **Désactiver sur cet appareil**, et active de nouveau avec la nouvelle clé.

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

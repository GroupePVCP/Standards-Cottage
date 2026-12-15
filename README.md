# Standard Cottage CP — PWA

## Publication sur GitHub Pages
1. Décompressez l'archive.
2. Déposez **le contenu** du dossier `standard-cottage-cp-pwa` à la racine de votre dépôt GitHub (ou dans le dossier publié par GitHub Pages).
3. Dans GitHub : **Settings → Pages**, choisissez la branche et le dossier contenant `index.html`, puis enregistrez.
4. Ouvrez l'adresse HTTPS de votre site. Le navigateur proposera l'installation si la plateforme le permet.

## Fonctionnement hors connexion
- Le service worker met en cache la page et les fichiers de l'application.
- Les modifications enregistrées par l'application restent dans le `localStorage` du navigateur/appareil.
- Les données locales ne sont pas synchronisées automatiquement entre appareils et peuvent être perdues si les données du navigateur sont effacées.
- La première ouverture doit se faire avec une connexion Internet pour télécharger la page et son cache.

## Mise à jour
Après une nouvelle publication, le cache sera remplacé à l'activation du nouveau service worker. Si nécessaire, fermez puis rouvrez l'application.

## Remarque
Le code HTML d'origine a été conservé, avec les ajouts nécessaires à la PWA et le titre « Standard Cottage CP ».

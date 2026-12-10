# Relevés de compteurs : compiler l'APK

1. Créez un compte gratuit sur https://github.com puis un nouveau dépôt (Repository), par exemple `releves`.
2. Envoyez tout le contenu de ce dossier dans le dépôt (bouton « Add file » > « Upload files »), y compris le dossier `www`.
3. Le dossier caché `.github` doit aussi être envoyé. S'il n'apparaît pas après l'envoi :
   « Add file » > « Create new file », tapez le nom `.github/workflows/build-apk.yml`
   et collez le contenu du fichier `build-apk.yml` fourni à la racine. Puis « Commit ».
4. Ouvrez l'onglet **Actions** du dépôt. La compilation démarre toute seule (3 à 6 minutes).
   Sinon : Actions > « Build APK » > « Run workflow ».
5. Quand la ligne est verte, ouvrez-la et téléchargez **releves-apk** en bas de page (fichier zip contenant `app-debug.apk`).
6. Copiez `app-debug.apk` sur le téléphone, ouvrez-le et autorisez l'installation depuis cette source.

Pour modifier l'application plus tard : changez `www/index.html` dans GitHub, l'APK est recompilé automatiquement.

Les données sont enregistrées sur le téléphone. Utilisez « Exporter CSV » pour en garder une copie.

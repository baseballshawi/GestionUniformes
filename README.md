# Gestion des uniformes — Google Drive + GitHub Pages

Cette version garde l’application statique sur GitHub Pages et le registre dans un fichier JSON privé de Google Drive. Elle vise un coût de 0 $ : GitHub Pages sur un dépôt public avec GitHub Free, et l’API Google Workspace dans son niveau Standard gratuit. Ne passez pas le projet Google Cloud au niveau Scaled et ne liez pas de compte de facturation. Le fichier JSON est très petit et utilise votre espace Drive existant; aucun forfait de base de données ni serveur n’est ajouté.

Au premier usage, connectez le compte Google et choisissez le dossier de sauvegarde. Sur les autres appareils, connectez le même compte Google et choisissez le même dossier (ou un dossier partagé auquel le compte a accès). Le fichier s’appelle `inventaire-chandails.json`.

## Préparer Google Drive

1. Ouvrez [Google Cloud Console](https://console.cloud.google.com/) et créez un projet dédié.
2. Dans **APIs & Services → Library**, activez **Google Drive API** et **Google Picker API**.
3. Configurez l’écran de consentement OAuth. Pour commencer, choisissez **External / Testing**, ajoutez votre adresse Google dans **Test users**, et demandez seulement l’accès `drive.file` (accès limité aux fichiers sélectionnés ou créés par l’application).
4. Dans **Credentials**, créez une clé **API key**. Restreignez-la à **Google Picker API** et aux sites web référents de votre site, par exemple `https://VOTRE-NOM.github.io/*` (ajoutez le domaine personnalisé si vous en utilisez un).
5. Créez un identifiant **OAuth client ID → Web application**. Dans **Authorized JavaScript origins**, ajoutez l’origine du site, par exemple `https://VOTRE-NOM.github.io` (sans chemin `/repo`).
6. Laissez le projet Google Cloud au niveau Standard gratuit; ne configurez pas la facturation. Copiez le numéro du projet, la clé API et l’identifiant OAuth dans `config.js`.

Ces trois valeurs sont des identifiants destinés au navigateur, pas des mots de passe. Ne mettez pas de secret OAuth client ni de clé de compte de service dans ce dépôt. Limitez la clé API au Picker et à votre domaine comme indiqué ci-dessus.

## Publier le site

1. Créez un dépôt GitHub **public** pour l’application (GitHub Pages est offert gratuitement avec GitHub Free sur les dépôts publics), puis placez les fichiers de ce dossier à la racine du dépôt. Le code de l’application sera visible, mais pas les données des joueurs, qui restent dans votre Drive privé.
2. Dans **Settings → Pages**, sélectionnez le déploiement depuis la branche principale et `/ (root)`.
3. Ajoutez l’adresse GitHub Pages exacte aux origines autorisées dans Google Cloud. Répétez si vous utilisez aussi un domaine personnalisé.
4. Ouvrez le site, connectez le compte Google, puis choisissez le dossier Drive.

Le dépôt ne contient pas la liste des joueurs. Le fichier JSON de données reste dans votre Drive privé et l’application utilise le droit Drive restreint `drive.file`.

## Charger le registre actuel

Dans l’application locale actuelle, utilisez **Exporter** pour télécharger `inventaire-chandails.json`. Dans la version en ligne, connectez-vous et choisissez le dossier Drive, puis sélectionnez **Importer JSON** et choisissez cette sauvegarde. Confirmez le remplacement du registre central. Après l’import, les changements sont enregistrés dans le fichier Drive.

Le bouton **Drive: [nom du dossier]** permet de choisir un autre dossier. Le changement de dossier ne déplace pas les données : le nouveau dossier doit déjà contenir `inventaire-chandails.json`, ou vous pouvez y importer une sauvegarde. Avant le changement, l’application avertit que les données de l’ancien dossier y resteront.

## Accès depuis plusieurs appareils

Chaque appareil doit ouvrir le site, connecter le même compte Google et sélectionner le même dossier. Pour une autre personne, partagez le dossier Drive avec son compte Google puis faites-lui choisir ce dossier dans l’application. Les sauvegardes se font dans Drive; faites aussi des copies périodiques du JSON si vous souhaitez une sauvegarde indépendante.

L’application vérifie si le fichier Drive a été modifié depuis son chargement. Si un autre appareil a enregistré entre-temps, elle signale le conflit au lieu d’écraser la version la plus récente; rechargez le site avant de continuer.
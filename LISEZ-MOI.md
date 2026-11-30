# Dr IBN RPR (Resuscitation Patient Recap) – installation pas à pas

Version 1.3.0 – application installable (PWA), utilisable hors connexion après la première ouverture.

## 1. Ce que contient le dossier
- `index.html` : l'application
- `sw.js` : fonctionnement hors connexion et mises à jour
- `manifest.webmanifest` et les `icon-*.png` : installation sur l'écran d'accueil (logo Dr IBN RPR)
- `tools/` : outils pour les codes d'abonnement (facultatif, voir §6)

## 2. Mettre l'application en ligne (une seule fois)
L'adresse doit être en **https** (obligatoire pour l'installation et le micro). Deux solutions gratuites :

### A. GitHub Pages (recommandé, durable)
1. Sur votre téléphone ou ordinateur, **extrayez le fichier zip** (le dossier `dr_ibn_rpr_pwa` doit s'ouvrir avec les fichiers visibles). GitHub n'ouvre pas les zip.
2. Créez un compte sur github.com, puis « New repository » : nom `dr-ibn-rpr`, **Public**, cochez « Add a README ». Créez.
3. Dans le dépôt : « Add file » > « Upload files ». Sélectionnez TOUS les fichiers extraits (y compris le dossier `tools` si votre navigateur le permet ; il n'est pas indispensable) puis « Commit changes ».
4. Settings > Pages > « Deploy from a branch » > Branch `main`, dossier `/ (root)` > Save.
5. Attendez 1 à 2 minutes. L'adresse apparaît en haut de la page Pages, de la forme `https://VOTRE-NOM.github.io/dr-ibn-rpr/`.

### B. Netlify (le plus rapide)
Sur app.netlify.com, section « Deploy manually / Drop » : déposez le dossier extrait. Vous obtenez une adresse en `netlify.app`. Créez un compte pour que le site ne soit pas supprimé.
(Les écrans de ces sites peuvent changer ; si un libellé diffère, suivez l'idée générale.)

## 3. Installer sur le téléphone
1. Ouvrez l'adresse **avec Internet**, attendez le chargement complet (quelques secondes).
2. Android (Chrome) : menu ⋮ > « Installer l'application » (ou « Ajouter à l'écran d'accueil »).
3. iPhone (Safari) : bouton Partager > « Sur l'écran d'accueil ».
4. Ouvrez l'application depuis l'icône. Désormais elle fonctionne sans connexion. Les données restent sur le téléphone.
5. Test conseillé : mettez le téléphone en mode avion et rouvrez l'application.

## 4. Le micro (dictée)
- Chaque champ de texte a un bouton micro rond. Touchez-le, parlez, retouchez pour arrêter. Le texte s'ajoute dans le champ.
- Au premier usage, le téléphone demande l'autorisation du micro : acceptez.
- Mots reconnus : « cent vingt sur soixante-dix » devient 120/70, « zéro virgule cinq » devient 0,5, « milligrammes par heure » devient mg/h, « pour cent » devient %.
- **Important** : sur la plupart des téléphones, la reconnaissance vocale du navigateur demande Internet. Sans connexion, utilisez le **micro du clavier** (Gboard : Paramètres > Saisie vocale > « Reconnaissance vocale hors connexion », téléchargez le français).
- Sur iPhone, le bouton micro peut ne pas s'afficher ; utilisez le micro du clavier.

## 5. Mettre à jour l'application
1. Modifiez `index.html` (ou demandez-moi la modification).
2. Dans `sw.js`, changez la version : `const V="fiche-rea-1.3.1";`
3. Remplacez les fichiers sur GitHub (Add file > Upload files, mêmes noms).
4. À la prochaine ouverture avec Internet, les utilisateurs voient « Une nouvelle version est disponible » > « Mettre à jour ». Leurs données sont conservées.
Pensez à « Sauvegarder les données » (en bas de page) régulièrement, et à « Restaurer » après un changement de téléphone.

## 6. Abonnement (1 000 F CFA / mois) – par code d'activation
Principe : vous encaissez le paiement (Mobile Money ou autre), puis vous envoyez à l'abonné un **code** valable 30 jours. L'application vérifie le code **hors connexion**. Sans code valide, un écran demande le code ; les données ne sont pas supprimées. Par défaut, l'abonnement est **désactivé**.

Mise en place (nécessite Node.js sur un ordinateur) :
1. Dans `tools/` : `node genkey.mjs`. Cela crée `cle-privee.pem` (À GARDER SECRÈTE, ne jamais la mettre en ligne) et affiche une clé publique.
2. Dans `index.html`, en bas, remplacez `PUBKEY=null` par la clé affichée, mettez `LICENCE_ON=true`, renseignez `PRIX` et `CONTACT`. Mettez à jour (§5).
3. Pour chaque abonné : `node issue.mjs "Nom de l'abonné" 30` donne un code à envoyer (WhatsApp, SMS).

Limites : contrôle simple (contournable en changeant la date du téléphone ou le code) ; encaissement manuel au départ ; l'automatiser demande un prestataire de paiement et un petit serveur. Vous êtes responsable de l'encaissement, des taxes, des conditions d'utilisation et de la protection des données de santé : renseignez-vous auprès de votre établissement avant de proposer l'application à d'autres.

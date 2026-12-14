# Mineo pour Android

Ce dépôt sert uniquement à distribuer les versions de l'application Android **Mineo**, dans l'onglet [Releases](../../releases).

- **Installer** : sur la tablette ou le téléphone, ouvrez la dernière release, téléchargez `Mineo-<version>.apk`, puis ouvrez le fichier. Android 9 ou plus récent est requis, avec un processeur 64 bits (arm64).
- **Mises à jour automatiques** : à partir de la version 0.3.2, Mineo vérifie cette page toutes les 6 heures et installe tout seul la nouvelle version. Vous pouvez désactiver cela dans Réglages → Mises à jour. Une mise à jour n'est installée que si elle est signée par la même clé que la version déjà installée.
- **Ce que fait l'appli** : elle mine avec XMRig 6.27.0, sans modification, seulement quand vous appuyez sur « Démarrer » ou pendant votre planning. Une notification avec un bouton « Arrêter » reste visible pendant tout le minage. L'appli ne demande jamais de phrase de récupération ni de clé privée : seulement votre adresse publique.
- **Commission** : 1 minute sur 100, Mineo mine pour son créateur (1 %, payé en SOL), quelle que soit la crypto que vous minez. XMRig garde aussi son don habituel de 1 % à ses développeurs. Les deux sont affichés dans l'appli et écrits dans son journal.

Chaque release contient :

- `Mineo-<version>.apk` : l'application ;
- `mineo-android.json` : l'annonce lue par l'application (numéro de version, adresse de l'APK, taille, empreinte SHA-256, nouveautés).

## Licences

- XMRig : © XMRig et SChernykh, sous GPL-3.0. Code source de la version incluse : https://github.com/xmrig/xmrig/tree/v6.27.0
- libuv : licence MIT.
- Son des gains : « Cash Register Purchase » de Zott820 (https://freesound.org/s/209578/), domaine public (CC0).

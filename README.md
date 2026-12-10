# Ultimate Studio

Ultimate Studio est la plateforme de jeux (le « launcher ») qui installe, met à jour et lance
**Ultimate Simulator**, une simulation de supermarché pour Windows.

## Installer

1. Ouvrez la [dernière version](https://github.com/zanibal/ultimate-studio/releases/latest).
2. Téléchargez `Ultimate-Studio-<version>-installation.exe` et lancez-le. Aucun droit administrateur n'est
   demandé : Ultimate Studio s'installe pour votre compte Windows.
3. Dans Ultimate Studio, choisissez un jeu puis « Installer ».

L'installateur n'est pas encore signé par un certificat : Windows peut afficher un avertissement
(« Informations complémentaires », puis « Exécuter quand même »).

## Mises à jour

Ultimate Studio se met à jour tout seul : il propose chaque nouvelle version, avec ses nouveautés. Les
fichiers `launcher.pck`, `manifest.json` et `manifest.json.sig` des versions publiées ici sont lus par le
launcher ; inutile de les télécharger à la main. Chaque mise à jour est signée, et le launcher vérifie sa
signature et l'empreinte de chaque fichier avant de l'utiliser. Vos jeux, vos parties et vos réglages ne
sont jamais touchés par une mise à jour.

Les jeux eux-mêmes sont publiés dans leur propre dépôt, par exemple
[Ultimate Simulator](https://github.com/zanibal/ultimate-simulator/releases).

Ce dépôt ne contient que les fichiers distribués aux joueurs, pas le code source.

Cliquez sur **ÉDITER UN DUMP** pour ouvrir un dump (`.mfd` MWT, format MCT ou Flipper).

![Fenêtre dump](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/dump-window-fr.png)

Les blocs trailer sont colorés : clé A, conditions d'accès (ACs) et clé B. Le bloc UID / fabricant est en violet. **Taille du badge** est détectée d'après la taille du dump : Mini (5 secteurs), 1K (16), 2K (32), 4K (40 secteurs : 32 de 4 blocs puis 8 de 16 blocs), NTag213/215/216 (affichés en pages de 4 octets numérotées, sans clés). Choisissez une autre taille pour afficher le dump avec ce découpage. **Clés de ce dump** liste les clés trouvées dans le dump.

Boutons :

- **Enregistrer le dump** : enregistrer le dump sous un autre nom.
- **Enregistrer les clés** : enregistrer les clés de ce dump dans un nouveau fichier de clés.
- **Ajouter les clés** : ajouter les clés de ce dump à un fichier de clés existant.
- **ASCII** / **Hexa** : basculer l'affichage des données entre ASCII et hexadécimal.
- **Éditer le dump** : modifier le dump dans l'éditeur hexadécimal.
- **Fermer**

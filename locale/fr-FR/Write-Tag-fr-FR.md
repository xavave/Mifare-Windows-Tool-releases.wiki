Posez un badge sur le lecteur et cliquez sur **ÉCRIRE BADGE**.

Si MWT ne connaît pas encore le badge, il demande d'abord de le lire et de le décoder (voir [Lire un badge](Read-Tag-fr-FR)) : ses clés sont nécessaires pour écrire dessus, même pour un badge vierge. La fenêtre **Ecrire sur le badge** s'ouvre ensuite. Choisissez **Formatage d'usine** ou **Ecrire le dump (dupliquer)**.

## Formatage d'usine

Remet tous les secteurs à l'état d'usine (données vides, clés par défaut `FFFFFFFFFFFF`, conditions d'accès par défaut).

![Formatage usine](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/write-tag-format-fr.png)

## Dupliquer un badge

![Ecrire le dump (dupliquer)](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/write-tag-clone-fr.png)

1. **Fichier dump source** (bouton dossier) : le dump à écrire sur le badge.
2. **Fichier dump du badge cible** : le dump du badge cible (rempli automatiquement après sa lecture), pour connaître ses clés.
3. Choisissez les options puis cliquez sur **Lancer la duplication**.

Options :

- **Utiliser les conditions d'accès suivantes pour tous les secteurs** : `FF078069` est la valeur par défaut. Le bouton à côté ouvre un calculateur d'access bits MIFARE Classic.
- **Avancé : Autoriser l'écriture sur le bloc 0** : écrit le bloc 0 (UID). Uniquement sur les badges « magic ».
- **Ecrire sur des secteurs spécifiques** : premier et dernier bloc à écrire.
- **Clés** : écrire avec la clé A ou la clé B.
- **Gestion des erreurs** : tolérer les erreurs ou s'arrêter en cas d'erreur.
- **Type de badge** : *Not 0 writable (w)*, *chinese magic unlocked / gen1 (W)* ou *chinese magic direct / CUID / gen2 (C)*.

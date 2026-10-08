![MWT](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/mwt-logo.png)

**Mifare Windows Tool (MWT)** permet de lire, décoder, dupliquer et éditer des badges MIFARE Classic sous Windows avec un lecteur NFC PC/SC (testé avec l'ACS ACR122U), ou lecteur PN532 UART

**Téléchargement :** [dernière version](https://github.com/xavave/Mifare-Windows-Tool-releases/releases/latest)

## Fenêtre principale

![Fenêtre principale](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/main-window-fr.png)

- La partie droite affiche le journal : détection des badges, sortie des outils NFC (décodage, écriture...). La barre de titre affiche l'UID du badge posé sur le lecteur, « Aucun badge » ou « Aucun lecteur ».
- **Détection automatique du badge** (activée par défaut) : MWT écoute les événements du lecteur (PC/SC Windows, sans interrogation périodique). Quand un badge est posé, son UID est lu aussitôt et son type (MIFARE Classic 1K / 4K, Ultralight / NTAG...) s'affiche dans le journal ; le retrait du badge et le débranchement / rebranchement du lecteur sont aussi détectés. La détection est suspendue pendant la lecture ou l'écriture d'un badge.
- **Mode simplifié** : réutilise le dump existant d'un badge s'il est trouvé, au lieu de le décoder à nouveau.
- **Stopper le rafraîchissement des infos** / **Arrêter** : fige l'affichage du journal ou arrête la tâche en cours.

## Fonctionnalités

- [Lire un badge](Read-Tag-fr-FR)
- [Écrire un badge](Write-Tag-fr-FR)
  - [Formatage d'usine](Write-Tag-fr-FR#formatage-dusine)
  - [Dupliquer un badge](Write-Tag-fr-FR#dupliquer-un-badge)
- [Éditer les fichiers de clés](Edit-Key-Files-fr-FR)
- [Éditer / analyser un dump](Show-Dump-fr-FR)
- [Outils / Options](Tools-Options-fr-FR) : langue, comparaison de dumps, conversion de dumps, changement d'UID
- [Pilote LibUsbK (mise à jour depuis MWT 1.x)](LibUsbK-Driver-fr-FR)

## Aide / Infos

![Infos](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/info.png)

MWT est gratuit. S'il vous est utile, vous pouvez le soutenir avec le bouton **Donate** (PayPal).

## Remerciements

MWT utilise les outils suivants, compilés pour Windows (PC/SC) :

- [libnfc](https://github.com/nfc-tools/libnfc) (nfc-list, nfc-mfclassic), [fork avec outils supplémentaires](https://github.com/xavave/libnfc_with_extra_tools)
- [mfoc hardnested](https://github.com/vk496/mfoc/tree/hardnested)
- [libfreefare](https://github.com/nfc-tools/libfreefare) (mifare-classic-format)

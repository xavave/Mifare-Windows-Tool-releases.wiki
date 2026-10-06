Posez un badge sur le lecteur et cliquez sur **LIRE BADGE**.

La fenêtre **Décryptage du badge** s'ouvre. Cochez les fichiers de clés à essayer (`std.keys` suffit en général pour un badge vierge ; ajoutez d'autres fichiers de clés pour des badges spécifiques) :

![Décryptage du badge](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/read-tag-keys-fr.png)

La partie **Avancé** (Activer) permet de régler l'attaque hardnested : nombre de sondes par secteur et tolérance de nonce.

Cliquez sur **Décoder et lire le badge**. Les clés connues sont testées d'abord, puis mfoc (attaque nested / hardnested) retrouve les clés manquantes. La progression s'affiche dans la fenêtre principale :

![Lecture du badge](https://raw.githubusercontent.com/wiki/xavave/Mifare-Windows-Tool-releases/images/read-tag-progress-fr.png)

Une fois le badge décodé, son dump est enregistré dans le dossier des dumps avec l'UID dans le nom, ex. `Dump_9A00D612.mfd`. Il peut ensuite être ouvert avec [Éditer / analyser un dump](Show-Dump-fr-FR).

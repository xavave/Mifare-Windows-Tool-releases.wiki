MWT 2.x communique avec le lecteur via **PC/SC** (pilote carte à puce standard de Windows). MWT 1.x utilisait à la place le pilote **LibUsbK** sur l'ACR122U.

Au démarrage, MWT 2 détecte LibUsbK sur le lecteur et le désinstalle automatiquement. Si cela échoue, désinstallez-le manuellement.

### Gestionnaire de périphériques

1. Branchez le lecteur, ouvrez le **Gestionnaire de périphériques** (`devmgmt.msc`).
2. Sous **libusbK USB Devices**, clic droit sur **ACR122U** → **Désinstaller l'appareil**, cochez **Tenter de supprimer le pilote de cet appareil**.
3. Débranchez puis rebranchez le lecteur : Windows installe le pilote standard (le lecteur apparaît sous **Lecteurs de cartes à puce**).

### Ligne de commande (en administrateur)

```
pnputil /enum-drivers
```

Repérez le `oemXX.inf` dont le fournisseur est libusbK, puis :

```
pnputil /delete-driver oemXX.inf /uninstall /force
```

Débranchez / rebranchez le lecteur et relancez MWT.

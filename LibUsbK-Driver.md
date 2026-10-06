MWT 2.x talks to the reader through **PC/SC** (standard Windows smart card driver). MWT 1.x used the **LibUsbK** driver on the ACR122U instead.

At startup MWT 2 detects LibUsbK on the reader and uninstalls it automatically. If that fails, uninstall it manually.

### Device Manager

1. Plug the reader, open **Device Manager** (`devmgmt.msc`).
2. Under **libusbK USB Devices**, right-click **ACR122U** → **Uninstall device**, tick **Attempt to remove the driver for this device**.
3. Unplug and plug the reader again: Windows installs the standard driver (the reader appears under **Smart card readers**).

### Command line (as administrator)

```
pnputil /enum-drivers
```

Find the `oemXX.inf` whose provider is libusbK, then:

```
pnputil /delete-driver oemXX.inf /uninstall /force
```

Unplug / plug the reader and restart MWT.

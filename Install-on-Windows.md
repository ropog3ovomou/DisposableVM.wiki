### Certificate installation
Certificate installation is optional unless your platform requires it. MSI installer will automatically install the certificate on the first run. To install the certificate manually, you can follow [instructions](https://support.kerioconnect.gfi.com/hc/en-us/articles/360015200119-Adding-Trusted-Root-Certificates-to-the-Server).

### Software installation
1. Doubcle-click _DisposableVM_ MSI installer and follow the instructions. 

### Optional features
You can select following features when you select **Custom** installation type in installation wizard.
#### Panic shortcut
Installer enables this shortcut by default. When enabled, you can hold down your rightmost `Ctrl` key, and press `Scroll Lock` key twice to cause fast and relatively safe system reboot. This combination works in many instances where `CTRL+ALT+DELETE` does not work. You can read about this Windows feature [here](https://docs.microsoft.com/en-us/windows-hardware/drivers/debugger/forcing-a-system-crash-from-the-keyboard). Enabling this feature causes the installer to ask for reboot.

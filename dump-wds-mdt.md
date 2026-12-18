---
description: Discover WDS servers and extract deployment credentials from WDS/MDT shares
---

# 🆕 Dump WDS/MDT

Windows Deployment Services (WDS) and the Microsoft Deployment Toolkit (MDT) install Windows over the network (PXE). To join machines to the domain and run task sequences unattended, they store service account credentials in plaintext config files and inside the boot images. Any share you can read then becomes a source of credentials.

The module works over two protocols:

* **LDAP** – discover WDS servers published in Active Directory.
* **SMB** – enumerate the deployment shares and extract credentials from them.

## Discover WDS servers (LDAP)

WDS servers register a `netbootServer` service connection point in AD, so any authenticated domain user can locate them without touching the hosts:

```bash
nxc ldap 192.168.0.10 -u user -p password -M wds_mdt
```

## Extract credentials (SMB)

```bash
nxc smb 192.168.0.10 -u user -p password -M wds_mdt
```

### Shares to expect

| Share                       | Role                                                         | Typical access                                                 |
| --------------------------- | ------------------------------------------------------------ | -------------------------------------------------------------- |
| `REMINST` / `RemoteInstall` | WDS remote install folder (holds boot/install `.wim` images) | Often readable by **any domain user**                          |
| `DeploymentShare$`          | MDT deployment share (task sequences, control files)         | Usually restricted to **administrators / deployment accounts** |

Not every host has both: a plain WDS server exposes `REMINST`, an MDT server exposes `DeploymentShare$`, and a combined setup exposes both.

### Where the credentials live

**MDT control files** (`DeploymentShare$\Control\`):

* `Bootstrap.ini` and `CustomSettings.ini` – domain-join and task-sequence accounts (`DomainAdmin`, `UserID`, `ADDSUserName`, `SMSTSRunCommandLineUserName`), plus other secrets such as the MDT database password, `SafeModeAdminPassword` and BitLocker recovery material.
* `Unattend.xml` – answer-file credentials: autologon, local/offline administrator passwords and the domain-join account.

**WIM boot images** (`REMINST\Boot\x64\Images\`, `...\x86\Images\`):

The same `Bootstrap.ini`, `CustomSettings.ini` and `*unattend*.xml` files are baked into the WinPE boot images. The module reads them in place, without downloading the full image, and decodes base64-obfuscated passwords automatically.

### Downloading the WIM images

By default the module only reads the config files inside the images. To download the full `.wim` images for offline analysis:

```bash
nxc smb 192.168.0.10 -u user -p password -M wds_mdt -o DOWNLOAD_WIM=true
```

Extracted files and downloaded images are stored under `~/.nxc/modules/wds_mdt/`.

### Sources

For more information, check out the following article:

{% embed url="https://le-guide-du-secops.fr/2025/09/17/quid-de-la-securite-du-role-windows-deployment-services-wds/" %}

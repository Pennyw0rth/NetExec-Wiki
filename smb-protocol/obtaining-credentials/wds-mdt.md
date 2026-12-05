# Extract Credentials from WDS/MDT Shares

Windows Deployment Services (WDS) and Microsoft Deployment Toolkit (MDT) deploy Windows over the network and often leave credentials in distributed config files (`Bootstrap.ini`, `CustomSettings.ini`, `Unattend.xml`, WinPE `.wim` images). The `wds_mdt` module enumerates published WDS servers over LDAP, then loots REMINST / DeploymentShare$ over SMB.

{% hint style="info" %}
`REMINST` is typically readable by any authenticated domain user. `DeploymentShare$` usually needs higher privileges unless misconfigured.
{% endhint %}

***

#### Usage

### Enumerate WDS servers via LDAP

```bash
nxc ldap <dc-ip> -u user -p 'PASSWORD' -M wds_mdt
```

### Loot WDS/MDT shares via SMB

```bash
nxc smb <wds-host> -u user -p 'PASSWORD' -M wds_mdt
```

### Module options

| Option | Description | Default |
| --- | --- | --- |
| `DOWNLOAD_WIM` | Download WinPE `.wim` images found on the WDS share for offline analysis | `False` |

```bash
nxc smb <wds-host> -u user -p 'PASSWORD' -M wds_mdt -o DOWNLOAD_WIM=True
```

#### References

{% embed url="https://x.com/al3x_n3ff/status/2128505337225359868" %}

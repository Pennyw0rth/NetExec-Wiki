# Dump SAM

### Dump SAM hashes over MSSQL using methods from secretsdump.py

`--sam` is available on the **MSSQL** protocol (as with SMB/WinRM), so you can extract local SAM hashes when you have admin via SQL without a separate registry hive workflow.

{% hint style="warning" %}
Requires **sysadmin** on the MSSQL instance (NetExec shows `Pwn3d!`). The SQL service account must be able to `reg save` SAM/SECURITY/SYSTEM. Not a privilege escalation path by itself.
{% endhint %}

#### Usage

```bash
nxc mssql <ip> -u user -p 'PASSWORD' --sam
```

You can combine this with `--lsa` in a single run:

```bash
nxc mssql <ip> -u user -p 'PASSWORD' --sam --lsa
```

#### References

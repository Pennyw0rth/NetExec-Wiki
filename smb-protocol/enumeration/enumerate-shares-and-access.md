# Enumerate Shares and Access

Enumerate permissions on all shares

```bash
nxc smb 192.168.1.0/24 -u user -p 'PASSWORDHERE' --shares
```

{% hint style="info" %}
By far one of the most useful feature of nxc
{% endhint %}

If you want to filter only by readable or writable share

```bash
nxc smb 192.168.1.0/24 -u user -p 'PASSWORDHERE' --shares READ,WRITE
nxc smb 192.168.1.0/24 -u user -p 'PASSWORDHERE' --shares READ
nxc smb 192.168.1.0/24 -u user -p 'PASSWORDHERE' --shares WRITE
```

## Share type column

`--shares` now prints a **Type** column so you can tell disk shares from printers, IPC, and cluster shares at a glance (`DISKTREE`, `PRINTQ`, `IPC`, etc.) instead of guessing from the share name/remark alone.

```bash
nxc smb <ip> -u user -p 'PASSWORDHERE' --shares
```

Example columns:

```text
Share           Permissions     Type        Remark
-----           -----------     ----        ------
IPC$            READ            IPC         Remote IPC
printer                         PRINTQ      Print stuff
public          READ,WRITE      DISKTREE
```

## ACL-based share write detection

Share permissions are now resolved via **ACL enumeration** by default (no temp-file write probe). If write access comes from ACLs rather than classic share permissions, the Permissions column is tagged with `(ACL)` — e.g. `READ,WRITE (ACL)`.

```bash
nxc smb <ip> -u user -p 'PASSWORDHERE' --shares
```

### Force the old write-via-file-creation check

```bash
nxc smb <ip> -u user -p 'PASSWORDHERE' --shares --file-write-check
```

{% hint style="info" %}
`--file-write-check` requires `--shares`. Default behavior is ACL-based and does not write files to the share.
{% endhint %}


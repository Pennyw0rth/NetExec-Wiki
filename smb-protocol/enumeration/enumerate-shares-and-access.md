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

`--shares` now prints a **Type** column so you can tell disk shares from printers, IPC, devices, and cluster shares at a glance (`DISKTREE`, `PRINTQ`, `IPC`, `DEVICE`, `CLUSTER_FS` / `CLUSTER_SOFS` / `CLUSTER_DFS`, plus a `,TEMPORARY` suffix when set) instead of guessing from the share name/remark alone.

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

By default, `--shares` checks write access by opening the share root with specific access masks (**no temp file/dir is created**). Labels:

- `WRITE` — direct write (`GENERIC_WRITE` / `FILE_ADD_FILE`)
- `WRITE (SUBDIR)` — can create subdirectories only
- `WRITE (ACL)` — has `WRITE_DAC` / `WRITE_OWNER` (can grant yourself write via ACL changes; "indirect" write). Example: `READ,WRITE (ACL)`

If direct `WRITE` is present, the more granular labels are suppressed.

```bash
nxc smb <ip> -u user -p 'PASSWORDHERE' --shares
```

### Force the old write-via-file-creation check

```bash
nxc smb <ip> -u user -p 'PASSWORDHERE' --shares --file-write-check
```

{% hint style="info" %}
`--file-write-check` requires `--shares`. It creates and deletes a temp file/dir (can catch AV/EDR/quota blocks the ACL check misses, but leaves a brief artifact if delete fails). Default ACL-based check does not write files.
{% endhint %}

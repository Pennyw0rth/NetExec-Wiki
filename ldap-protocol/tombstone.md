# Tombstoned AD Objects

If the AD Recycle Bin is enabled, deleted objects land in `CN=Deleted Objects`. The `tombstone` LDAP module can **query**, **delete**, and **restore** those objects (given sufficient privileges).

***

#### Usage

### List tombstoned objects

```bash
nxc ldap <dc-ip> -u user -p 'PASSWORD' -M tombstone
nxc ldap <dc-ip> -u user -p 'PASSWORD' -M tombstone -o ACTION=query
```

### Soft-delete an object

```bash
nxc ldap <dc-ip> -u user -p 'PASSWORD' -M tombstone -o ACTION=delete DN="CN=psh_user,CN=Users,DC=domain,DC=local"
```

### Restore by object ID (GUID)

```bash
nxc ldap <dc-ip> -u user -p 'PASSWORD' -M tombstone -o ACTION=restore ID=f699599c-bc09-4df8-b048-c972de7de60f
```

### Module options

| Option | Description |
| --- | --- |
| `ACTION` | `query` (default), `delete`, or `restore` |
| `DN` | Distinguished name of the object to delete (`ACTION=delete`) |
| `ID` | GUID / deleted-object id to restore (`ACTION=restore`) |

#### References

{% embed url="https://x.com/al3x_n3ff/status/2103490890106867715" %}

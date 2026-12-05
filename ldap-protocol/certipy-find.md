# Certipy Find

The `certipy-find` module runs Certipy’s **find** workflow inside NetExec to enumerate CAs, templates, and ESC misconfigs without leaving the `nxc` CLI. By default it focuses on vulnerable configurations.

***

#### Usage

```bash
nxc ldap <dc-ip> -u user -p 'PASSWORD' -M certipy-find
```

### Options

```bash
nxc ldap <dc-ip> -u user -p 'PASSWORD' -M certipy-find -o VULN=True ENABLED=True
nxc ldap <dc-ip> -u user -p 'PASSWORD' -M certipy-find -o JSON=True CSV=True TEXT=True
```

| Option | Description | Default |
| --- | --- | --- |
| `VULN` | Show only vulnerable configurations | `True` |
| `ENABLED` | Show only enabled templates | `False` |
| `TEXT` / `CSV` / `JSON` | Export results to the matching format under `~/.nxc/modules/certipy-find/` | `False` |

{% hint style="info" %}
This is separate from the older `-M adcs` helper, which lists PKI enrollment servers / certs inside a PKI.
{% endhint %}

#### References

{% embed url="https://x.com/al3x_n3ff/status/1974869084107128832" %}

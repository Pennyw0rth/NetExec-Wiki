# Onelogon Enumeration

Onelogon is a Netlogon auth-bypass research finding that can compromise accounts listed in the Zerologon-era **VulnerableChannelAllowList** / “Allow vulnerable Netlogon secure channel connections” GPO. The `onelogon` module scans SYSVOL GPOs and the DC registry for that allow-list — it is a **detection/enumeration** module, not an exploit runner.

***

#### Usage

```bash
nxc smb <dc-ip> -u user -p 'PASSWORD' -M onelogon
```

No module options.

{% hint style="info" %}
Paper / tooling: https://softsec.rub.de/files/pdf/woot2026-onelogon.pdf · https://github.com/rub-softsec/onelogon
{% endhint %}

#### References

{% embed url="https://softsec.rub.de/files/pdf/woot2026-onelogon.pdf" %}

{% embed url="https://github.com/rub-softsec/onelogon" %}

{% embed url="https://x.com/al3x_n3ff/status/2069482623672435049" %}

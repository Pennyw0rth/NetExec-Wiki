# Bloodhound Ingestor

{% hint style="warning" %}
Default Bloodhound ingestor is CE (Community Edition). Click [here](https://www.netexec.wiki/getting-started/installation/setting-up-tab-completion) to see how to edit nxc.conf to use legacy ingestor.
{% endhint %}

NetExec has a built-in bloodhound collector. To configure the name server, dns timeout or to use tcp for dns resolution take a look at the NetExec command line options for [dns](../getting-started/dns-options.md).

```bash
nxc ldap <ip> -u user -p pass --bloodhound --collection All
```

#### Specifying Bloodhound collection methods
```bash
nxc ldap <ip> -u user -p pass --bloodhound --collection Method1,Method2
```

The other collection methods can be found at the official Bloodhound.py docs [here](https://github.com/dirkjanm/BloodHound.py/blob/master/README.md#usage).

## BloodHound CE ADCS collection (CertiHound)

When BloodHound **CE** is enabled in `nxc.conf`, `--bloodhound` can collect **ADCS** graph data via CertiHound and fold it into the exported zip for BloodHound CE import.

```bash
nxc ldap <dc-ip> -u user -p 'PASSWORD' --bloodhound --collection All
nxc ldap <dc-ip> -u user -p 'PASSWORD' --bloodhound --collection adcs
```

{% hint style="warning" %}
ADCS collection requires the BloodHound-CE collector (`bhce_enabled = True` in config). Legacy BloodHound is not supported for ADCS.
{% endhint %}

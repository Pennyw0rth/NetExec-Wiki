# 🐋 Using Docker

{% hint style="success" %}
If Python is available it is recommended to install NetExec with pipx
{% endhint %}

Install Docker by following the [official guide](https://docs.docker.com/engine/install/).

## Running NetExec

```bash
docker run --rm -it -v nxc:/root/.nxc ghcr.io/pennyw0rth/netexec:latest smb <target>
```

The `nxc` volume keeps your NetExec configuration, logs and workspaces between runs.

Updating the image:

```bash
docker pull ghcr.io/pennyw0rth/netexec:latest
```

The image is built for amd64. On other platforms, build it yourself and use `netexec` as the image name:

```bash
docker build -t netexec https://github.com/Pennyw0rth/NetExec.git
```

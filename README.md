# vlan releases

Programs of `vlan`, a self-hosted virtual LAN for a small number of personal
machines. The source code is not public.

Update a device that is set up already:

```bash
curl -fsSL https://github.com/zephyr-zdz/vlan-releases/releases/latest/download/install.sh | sh
```

Set up a new device, with the key and the address of your own server:

```bash
curl -fsSL https://github.com/zephyr-zdz/vlan-releases/releases/latest/download/install.sh | sh -s -- SERVER-KEY@vps.example.com
```

This is for macOS and for Linux with systemd, on amd64 and arm64. There is no
warranty and no support. `LICENSES.txt` in each release lists the software of others
that the programs contain.

# vlan releases

Programs of `vlan`, a self-hosted virtual LAN for a small number of personal
machines. The source code is not public.

## macOS and Linux

For Linux with systemd, on amd64 and arm64. Set up a new device, with the key and the
address of your own server:

```bash
curl -fsSL https://github.com/zephyr-zdz/vlan-releases/releases/latest/download/install.sh | sh -s -- SERVER-KEY@vps.example.com
```

Update a device:

```bash
sudo vlan update
```

Versions before 0.3.0 do not have this command. They update with:

```bash
curl -fsSL https://github.com/zephyr-zdz/vlan-releases/releases/latest/download/install.sh | sh
```

## Windows

Not tested on a real machine yet. In a PowerShell that runs as administrator:

```powershell
& ([scriptblock]::Create((irm https://github.com/zephyr-zdz/vlan-releases/releases/latest/download/install.ps1))) SERVER-KEY@vps.example.com
```

The installer also downloads the driver of the virtual interface from
[wintun.net](https://www.wintun.net). To update, run `vlan update` as administrator.

## Notes

There is no warranty and no support. `LICENSES.txt` in each release lists the software
of others that the programs contain.

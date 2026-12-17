# ImmortalWrt Builder — Generic x86-64 / EXT4 / EFI

GitHub Actions workflow for building ImmortalWrt from an official stable release tag.
Defaults are tailored to the requested configuration:

- Source: ImmortalWrt `v25.12.2` (input can be changed to another stable version tag)
- Target: `x86 / x86_64 / Generic`
- Filesystem: EXT4
- Boot image: combined EFI
- RootFS partition: 4096 MiB
- Hostname: `SANAEKO-RT`
- LAN: `192.168.0.1/24`
- WAN: `eth0` using DHCP
- LAN bridge: `br-lan` containing `eth1`
- IPv6 enabled; DHCPv6 client on WAN and prefix delegation to LAN
- LuCI via Nginx (uHTTPd intentionally not selected)
- Themes: Argon and Vantage; Vantage selected by default
- LuCI applications: DDNS-Go, vlmcsd, PassWall, OpenClash, and WireGuard LuCI protocol support

## Add to GitHub

1. Create a new GitHub repository.
2. Copy the project files and directories into the repository.
3. Commit and push to the default branch.
4. In repository Settings → Actions → General, allow Actions.
5. In Settings → Actions → General → Workflow permissions, enable read/write permissions if required. The workflow also declares `contents: write`.
6. Open Actions → **ImmortalWrt x86-64 EXT4 build** → Run workflow.
7. Keep `v25.12.2` for the first build. Later, enter another official stable tag such as `v25.12.3` if published.

## Network file is intentional and editable

`files/etc/config/network` is copied into the image at build time. It is the authoritative uploaded network configuration.

Current topology assumption:
- `eth0` is WAN.
- `eth1` is the only LAN bridge member.
- LAN address is `192.168.0.1/24`.

**Check your physical NIC mapping before flashing.** If the router has multiple NICs and LAN ports are not represented by `eth1`, edit the bridge `list ports` entries in that file. Do not assume Linux interface numbering matches physical port numbering.

Workflow inputs `lan_ip` and `hostname` replace the placeholders in the uploaded network/first-boot files.

## Package compatibility and WireGuard naming

On current LuCI releases, the normal LuCI WireGuard integration is `luci-proto-wireguard` (with `wireguard-tools` and `kmod-wireguard`), rather than a standalone `luci-app-wireguard` application. This project therefore selects those current packages. It does not invent a package symbol named `luci-app-wireguard`.

The workflow checks that the requested package symbols survive `make defconfig`. If a package is absent or incompatible with a selected release, the build stops with an explicit error instead of silently publishing a firmware without it.

PassWall, OpenClash, Argon and Vantage are fetched from their upstream repositories. Third-party feed HEAD can change over time; for production/reproducibility, pin those feed refs to reviewed commit hashes.

## Nginx

The build selects `luci-nginx`, `nginx`, and `nginx-ssl`, and explicitly does not select uHTTPd. This uses the LuCI Nginx integration rather than running both web servers.

## Output

The workflow uploads:
- EFI combined EXT4 qcow2 image (for Proxmox VE)
- Raw EFI combined EXT4 image `.img.gz` for the official x86/64 sysupgrade
- Full `.config`
- Feed source list
- Firmware manifest
- Build metadata
- Feed update/install, defconfig, download and compile logs
- SHA256SUMS

The same output is attached to a GitHub Release tagged
`firmware-<release>-x86_64-efi-<yyyyMMdd>-<run-number>` (date in UTC).

## RootFS size

`CONFIG_TARGET_ROOTFS_PARTSIZE` is set from the workflow input, in MiB. This sets the root filesystem partition size in the generated x86 combined image. It is not a separate OverlayFS quota. EXT4 uses the writable root filesystem directly; the effective free space depends on image contents and partition size.

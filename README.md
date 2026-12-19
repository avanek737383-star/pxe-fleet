# Andrew PXE Fleet (NUC NUC_LAN_IP)
Proxy-DHCP only: router ROUTER_IP stays DHCP server. dnsmasq adds PXE info, TFTP iPXE, HTTP :18080 LAN-only.
Hosts by MAC: OptiPlex 9020 DAN_PC_MAC -> dan-pc overlay; Inspiron 3668 INSPIRON_MAC -> inspiron-3668 overlay.
Alpine 3.25.1 diskless, apkovl overlays on NUC, provision installs SSH/Tailscale/Docker (+xmrig Inspiron, +Jellyfin media mount Dan).
State note: diskless RAM root; Tailscale/Docker state resets on reboot until SSD/persistent volume. Re-login Tailscale after PXE boot if needed.
Inspiron migration: PXE boot verified Dec 18, 2026 (see v1.0.8). Run a week, then retire SanDisk USB as labeled fallback (do not wipe). Desktop/XFCE not in PXE image v1; headless fleet node first.
BIOS: enable NIC/PXE boot, F12 one-time boot -> NIC/IP4 (legacy) or UEFI PXE. Remove extra USBs that confuse Dell boot order.

Note: MAC/IP values are placeholders in the public repo; deployed values live only on the NUC.

## v1.0.3 — PXE-E78 fix

Realtek PXE ROM failed boot-server discovery (PXE-E78) when dnsmasq advertised pxe-service entries. Removed pxe-service; proxy-DHCP dhcp-boot/next-server now sends ROM straight to TFTP undionly.kpxe, then iPXE fetches boot.ipxe over HTTP.

## v1.0.6 — iPXE Nothing to boot fix
iPXE loaded via TFTP and configured net0, but ignored the proxy-DHCP bootfile (Nothing to boot: No such file or directory; no HTTP fetch of boot.ipxe). Fix: undionly.kpxe rebuilt with embedded script (embed.ipxe: dhcp + chain http://NUC:18080/boot.ipxe), plus dhcp-option-force 67 bootfile-name for iPXE-tagged clients. Stock undionly backed up on NUC.

## v1.0.5 — PXE-E78 single service
Two pxe-service menu entries (BIOS+UEFI) forced a boot-server discovery round-trip the Inspiron Realtek ROM never completed. Fix: single BIOS pxe-service only, pxe-prompt timeout 0. A stale permanent ARP entry on the NUC mapping the Inspiron address to another device was also found and deleted, so unicast replies reach the right MAC.

## v1.0.7 — initramfs permission fix
Menu reached and kernel downloaded, but initramfs failed with iPXE "Operation not permitted": nginx returned 403 because the Alpine tarball extracted initramfs-lts/initramfs-virt as mode 600. Fix: chmod 644 on both initramfs files; HTTP 200 verified for boot.ipxe, vmlinuz, initramfs, modloop, and overlay. Setup note: after extracting Alpine netboot files, ensure everything under alpine/boot is world-readable.

## v1.0.8 — Inspiron 3668 PXE boot completed (Dec 18, 2026)
The Inspiron 3668 PXE-booted Alpine 3.25.1 diskless from the NUC and joined the tailnet as `inspiron-3668` (100.71.174.98) after Andrew approved the device. Docker 29.10.2 and sshd are running on the diskless node. A modloop self-heal and the xmrig configuration are baked into `inspiron-3668.apkovl.tar.gz` (sha256 `0dee6f09711b5b564c978a762d52f9979b0eb9ebd6596182be93ea80c15526b8`), so a PXE reboot reapplies them from the overlay instead of relying on hand setup in RAM. Monero mining (heavy, 3 threads) measured about 1,867 H/s. Wallet and miner secrets stay only in the deployed overlay on the NUC — never in this public repo.

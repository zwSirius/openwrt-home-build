# openwrt-home-build

Build OpenWrt **25.12.7** for **JDCloud RE-CS-07** (`qualcommax/ipq60xx`) on GitHub Actions.

- Source: `openwrt/openwrt` tag `v25.12.7`
- Patch: `patches/001-re-cs-07-support.patch` (RE-CS-07 DTS/device profile, `02_network`, `platform.sh` eMMC upgrade + `platform_copy_config`, `uboot-envtools`)
- Config: `configs/openwrt-25.12.7-recs07.config`
- Trigger: Actions → **Build OpenWrt 25.12.7 for JDCloud RE-CS-07** → **Run workflow**
- Outputs: sysupgrade image, initramfs uImage, overlay kmod apks (`kmods.tar.gz`), SHA256SUMS, build info

No router credentials, keys or configuration backups are stored in this repository.
The built image contains no site-specific configuration; first-boot configuration is injected separately.

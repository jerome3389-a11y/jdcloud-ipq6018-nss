# Validation

What was tested on real hardware before release, and what was not.
As of this writing, no JDCloud build has been flashed or tested on
hardware. Everything below is build-level verification only.

Hardware (intended test targets):

- RE-SS-01 (JDCloud AX1800): IPQ6018 / ipq6000, 512 MB RAM, eMMC.
  Main router at 192.168.1.1. This is the test target.
- RE-CS-02 (JDCloud AX1800 Pro): IPQ6018 / ipq6010 + QCN9074,
  512 MB RAM, eMMC. Compile-only; no hardware verification.

Base for all builds below: LiBwrt/LibWrt, branch `25.12-nss`,
pinned commit `4923bfe4` (2026-12-05), kernel 6.12.118, mac80211
backports 6.18.55; laipeng668/nss-packages, pinned commit `6c11e733`;
NSS firmware 12.5. Only the base tree and the NSS feed are pinned;
packages/luci/routing/telephony/video and sqm-scripts-nss track
their branch HEAD on every build.

Each result names the build it ran on. A build is only "verified"
when it ran on the hardware with the feature working; a green CI
run is not on-device verification.

| Build | What it adds / what was checked |
|---|---|
| #8 | Built on the laipeng/LibWrt line (run 42422290621). CI green. NOT flashed. |
| #9 | Built on the laipeng/LibWrt line (run 43774381476). ath11k patch 998 (`ath11k_dp_rx_frag_h_mpdu` double-free fix) binary-confirmed in the built image. CI green. NOT flashed. |
| #10 | LuCI Simplified Chinese, forced default (run 47979245445). Superseded by #11 before any test; final status not checked. NOT flashed. |
| #11 | First build on the strongest-component pins: LibWrt `4923bfe4`, NSS feed `6c11e733`, floating user-space feeds, LuCI language auto (browser), homeproxy added (run 47981857625, HEAD `cdb18935`). Release `re-ss-01-6.12-12.5-11-1` published 2026-12-08: `jdcloud_re-ss-01-squashfs-factory.bin` 37.1 MB, `jdcloud_re-ss-01-squashfs-sysupgrade.bin` 36.5 MB. Both CI jobs green, all steps green including Build firmware, Verify wireless stack built, Verify factory image, Publish release. NOT flashed; on-device status unknown. |

## Not yet tested on hardware

- NSS acceleration (qca-nss-drv + ECM, wired plane, WiFi via ath11k NSS).
- SQM with nssfq_codel.
- LuCI Simplified Chinese and auto language.
- homeproxy / proxy core.
- WiFi (both bands), 160 MHz, mesh (NSS mesh unavailable on 12.5; only 11.4 provides it on IPQ60xx).
- RE-CS-02: no hardware results at all; compile-only.

Flashing a JDCloud build for the first time is the user's decision.
Until then, every build above is build-verified only.

# n60pro-uboot-fit

Netcore N60 Pro 专用 U-Boot fit 版云编译：拉 Yuzhii0718/bl-mt798x-dhcpd master，
`BOARD=netcore_n60-pro SOC=mt7986 VERSION=SP2 VARIANT=ubootmod`（configs-fit）。

用途：引导 ImmortalWrt/OpenWrt 25.12 的 .itb（UBI fit 卷）布局，保留 Web failsafe + DHCP。
刷 bootloader 有变砖风险，刷前备份 factory 与 env 分区，备 TTL 救砖。

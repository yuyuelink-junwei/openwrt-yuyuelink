# YuyueLink OpenWrt x86_64 固件

Lean 大神 lede 源码（coolsnowwolf/lede）编译的 x86_64 固件，带 LuCI 界面。

## 本版信息

- 编译日期：2026-11-28
- 源码：coolsnowwolf/lede（commit 01d4261e），内核 6.18.65
- 主机名：YuyueLink
- 默认 root 密码：`admin`（首次登录后请修改）
- 根分区：2GB（为 Docker 预留）

## 预装软件

- openclash 0.48.002
- netdata 1.33.1-1
- BBR 加速（kmod-tcp-bbr）
- WireGuard（含 wireguard-tools）
- luci-app-dockerman + Docker（dockerd 29.6.1-1）

## 下载

固件在 Google Drive（永久链接，网盘文件夹：OpenWrt固件 / 2026-11-28）：

| 文件 | 说明 | 大小 | SHA256 |
|---|---|---|---|
| [openwrt-x86-64-generic-ext4-combined-efi.img.gz](https://drive.google.com/file/d/1_-jxm7C8_ckGRa6TV3kd2CfoVeDPFOBI/view?usp=drivesdk) | ext4 固件（推荐，解压后写盘/U 盘启动） | 254 MB | `30ba695a678be26f9e562d32c25193e45b52b7f89febeae8ce881cebaa98d129` |
| [openwrt-x86-64-generic-squashfs-combined-efi.img.gz](https://drive.google.com/file/d/1Z5ipdk-mlQJWq0M-EmsKcxKpgsp1AX7J/view?usp=drivesdk) | squashfs 固件 | 202 MB | `f307d7e10a94319b654312b3c678708be8eacd74061d0c837b42ba0936ef1059` |
| [openwrt-x86-64-generic-image-efi.iso](https://drive.google.com/file/d/1DaoXrRiSN579xt9tD1v1V7Trj9gzLFJO/view?usp=drivesdk) | ISO（光盘/虚拟机启动） | 642 MB | `748b63b9e7aeee170423bbfd8fc7a45833b1e391e675f077d598881c346d6f1b` |
| [openwrt-x86-64-generic-squashfs-combined-efi.vmdk](https://drive.google.com/file/d/1b7WWJ6IvoryQeRgVXaPhLK-mn2CwgQV4/view?usp=drivesdk) | VMware 虚拟磁盘（squashfs） | 201 MB | `b35119eb00fdc70d7090667b7b1044784a7892f3b19386db5d0e3773d1c1c8d3` |
| [openwrt-x86-64-generic-ext4-combined-efi.vmdk.gz](https://drive.google.com/file/d/1MMpUKYDTz8VlBGhQtf76UMn-iNSK3sEx/view?usp=drivesdk) | VMware 虚拟磁盘（ext4，压缩） | 253 MB | `ba9c024c4a89f423bb807c1007a8d2acc06d844092b9d9d5668c666a488856e3` |

ext4 明文 IMG（2.06 GB）也在同一个网盘文件夹里，它就是 ext4 img.gz 解压出来的。GitHub Release 之后再补。

## Win11 主题

本版固件不内置 Win11 主题，可单独安装：https://github.com/yuyuelink-junwei/luci-theme-win11

下一版固件将把 Win11 主题直接编进去，刷好就是 Win11 界面。

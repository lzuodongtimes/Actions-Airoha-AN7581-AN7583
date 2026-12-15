# AN7581/AN7583 PonWrt 固件 · U-Boot / Stock2UBI 自动编译

GitHub Actions 流水线，包含三条独立构建线。每 6 小时巡检一次上游源码，**有变动才编译**，产物与源码快照一起发布到本仓库 Releases。

## 三条构建线

| 工作流 | 文件 | 上游源码 | 内容 | Release 标签前缀 |
| --- | --- | --- | --- | --- |
| 【主线固件】PonWrt Baseline | `.github/workflows/build.yml` | `pbs05/ponwrt` | an7581 / an7583 全机型；在通用调整之外，额外恢复 fraglist-GRO 默认、修复 LuCI 菜单缓存 | `ponwrt-all-v<轮次>` |
| 【基线固件】PonWrt Stock | `.github/workflows/build-ponwrt-stock.yml` | `pbs05/ponwrt` | an7581 / an7583 全机型；**内核一行不改**，只做主题 / 菜单 / 打包调整，作为上游基线与对照 | `ponwrt-stock-v<轮次>` |
| 【U-Boot/工具】AN758x | `.github/workflows/build-uboot-stock2ubi.yml` | `pbs05/uboot-an758x`、`pbs05/an758x-stock2ubi` | 13 个目标 U-Boot（`.bin` / `.fip`）矩阵编译 + aarch64-musl 的 `stock2ubi` 二进制 | `an758x-uboot-v<轮次>`、`stock2ubi-v<轮次>` |

## 固件机型

- **an7581**：13 款机型；**an7583**：2 款机型。
- 具体机型清单以上游源码 `configs/` 目录为准；其他机型配置不在编译范围内。

## 源码随固件发布（删库兜底）

- 不设独立的源码镜像 Release。**源码 tar.gz 随每次固件/U-Boot/工具 Release 一起发布**，正文记录 `upstream_sha`：
  - 两条 PonWrt 固件线各带 `ponwrt-src.tar.gz`
  - U-Boot Release 带 `uboot-an758x-src.tar.gz`
  - Stock2UBI Release 带 `stock2ubi-src.tar.gz`
- 上游可达时直接 clone 最新提交；快照保留浅 `.git`，保证版本号 `git describe` 可用。
- 上游不可达（含删库、网络中断）时，从上一个固件 Release 里下载源码 tar.gz 继续编译；已发布的固件产物不受影响。

## 两条固件线的通用调整

- LuCI 主题由 Argon 换为 Aurora。
- 移除 LuCI「插件」页面与「交换机 VLAN 配置」菜单（仅删菜单项，保留视图文件）。
- 移除 `fkwnopd` / `luci-app-fkwnopd`（其 Config.in 存在 kconfig 循环依赖，会阻断 `make defconfig`）。
- 固件包名前缀由 `ponwrt-` 改为 `immortalwrt-`，`sha256sums` 同步改名。
- XG-040G-MD 设备块补出 `preloader.bin`、`bl31-uboot.fip` 救砖文件。

## 主线固件（Baseline）相对基线版的额外修复

- 删除上游 airoha 的 `980-revert-fraglist-gro-by-default.patch`，保留 generic 的 `600-net-enable-fraglist-GRO-by-default.patch`，恢复 fraglist-GRO 默认开启，改善二层桥接转发吞吐。
- 修补 LuCI `dispatcher.uc`：不再把页面树落盘成索引缓存，每次请求重建菜单树，避免新装插件后菜单不显示。
- **不含**桥接硬件卸载补丁链；桥接场景仍为软件转发。

## 共同规则

- **触发方式**：均可手动 Run workflow；每 6 小时定时巡检。Baseline 与 U-Boot 线修改自身工作流文件的 push 也会触发编译；Stock 线仅手动 / 定时触发。
- **变更检测**：用 `git ls-remote` 取上游 HEAD，与镜像快照正文记录的 `upstream_sha` 比对；无变动且为定时触发则跳过本轮。
- **产物发布**：各线标签前缀独立，互不覆盖；U-Boot 矩阵按目标分别出 artifact，汇总到同一 Release。

## 相关仓库

- 上游：`pbs05/ponwrt`（默认分支 `master`）、`pbs05/uboot-an758x`、`pbs05/an758x-stock2ubi`

---

## 原厂登录、Telnet 与分区备份 / 刷机参考

### 默认超级管理员密码

- 移动版常用：`CMCCAdmin` / `aDm8H%MdA`
- 电信版常用：`telecomadmin` / `nE7jA%5m`

登录 Web 后台（http://192.168.1.1 ），然后访问 http://192.168.1.1/system.cgi?telnet 来开启 Telnet 功能。

### 获取 root 明文密码

在浏览器中打开配置文件页面：http://192.168.1.1/dumpdatamodel.cgi

在页面中搜索 `SuPassword`，找到类似 `v="22u6zmz4ygRP+o1jYHyVow=="` 的字段，引号中的 `22u6zmz4ygRP+o1jYHyVow==` 就是加密后的 root 密码。

**最快的方式：打开在线解密页，粘进去就行**

> https://lzuodongtimes.github.io/Actions-Airoha-an758x/

纯浏览器本地计算，不联网上传，手机上也能用。不想联网就把 [`tools/bell-supass/decode.html`](tools/bell-supass/decode.html) 下载下来双击打开，功能完全一样。

命令行版（纯标准库、离线，不需要任何 exe）：

```sh
python3 tools/bell-supass/supass.py -d "22u6zmz4ygRP+o1jYHyVow=="
```

也可以对保存下来的页面整份扫描，直接列出 `SuPassword`、`Password`、`UserName`：

```sh
python3 tools/bell-supass/supass.py -f dumpdatamodel.html
```

嫌每次敲参数麻烦，直接进粘贴模式，只粘密文：

```sh
python3 tools/bell-supass/paste.py
```

粘一条出一行，粘整行 `<SuPassword ... v="...">` 也行；Codespaces 里已经配好别名，敲 `supass` 就能进。

脚本用法与验证记录见 [`tools/bell-supass/`](tools/bell-supass/README.md)。

### 不装 Python 的两种用法

**在线网页**：直接打开 https://lzuodongtimes.github.io/Actions-Airoha-an758x/ ，粘密文点「解密」。

**Codespaces**（GitHub 借你一台云端 Linux，输出只有你自己能看）：

1. 仓库页点 **Code** → **Codespaces** → **Create codespace on main**，等半分钟
2. 底部终端里敲 `supass` 回车，然后粘密文；或执行：

```sh
python3 tools/bell-supass/supass.py -d "22u6zmz4ygRP+o1jYHyVow=="
```

3. 用完点 **Codespaces: Stop**（免费账号每月 60 核时，别让它空转）

**Actions 表单**：仓库转成私有后，去 Actions 跑「【工具】解密 SuPassword」，输入框里只填密文（整行粘也行），结果在 run 的 Summary 里。

注意：**公开仓库别用 Actions 解**，run 日志对所有访问者可见，等于把密码贴在公开网页上。仓库里的 `decrypt-supass.yml` 第一步就硬校验仓库必须为私有，公开状态会直接失败退出。

### U 盘备份原厂分区方法

接入 U 盘（FAT32 / exFAT），确认挂载点 `ls /mnt/`，然后备份核心分区：

```sh
# 备份 Bootloader（mtd0）
dd if=/dev/mtd0 of=/mnt/USB_disc1/bootloader.bin

# 备份 bosa（光模块校准，mtd6）
dd if=/dev/mtd6 of=/mnt/USB_disc1/bosa.bin

# 备份 ri（设备身份，mtd7）
dd if=/dev/mtd7 of=/mnt/USB_disc1/ri.bin

# 备份全量固件（mtd16，包含所有分区）
dd if=/dev/mtd16 of=/mnt/USB_disc1/all.bin
```

退出 U 盘：

```sh
sync
umount /mnt/USB_disc1
```

### TFTP 备份原厂分区方法

```sh
# 备份 bosa（光模块校准，mtd6）
dd if=/dev/mtd6 of=/tmp/bosa.bin
tftp -p -l /tmp/bosa.bin -r bosa.bin 192.168.1.254

# 备份 ri（设备身份，mtd7）
dd if=/dev/mtd7 of=/tmp/ri.bin
tftp -p -l /tmp/ri.bin -r ri.bin 192.168.1.254

# 备份 Bootloader（mtd0）
dd if=/dev/mtd0 of=/tmp/bootloader.bin
tftp -p -l /tmp/bootloader.bin -r bootloader.bin 192.168.1.254

# 备份全量固件（mtd16，包含所有分区）
tftp -p -l /dev/mtd16 -r all.bin -b 1024 192.168.1.254
```

### 免拆机刷机方法

把电脑 TFTP 根目录下的 `an758x-stock2ubi` 上传到光猫的 `/tmp` 目录：

```sh
tftp -g -r an758x-stock2ubi -l /tmp/an758x-stock2ubi 192.168.1.254
```

赋予执行权限并运行：

```sh
chmod +x /tmp/an758x-stock2ubi
/tmp/an758x-stock2ubi
```

网页访问 http://192.168.1.1:3333/

上传 `an7583-nokia-xg-040g-mf-preloader.bin` 跟 `an7583-nokia-xg-040g-mf-bl31-u-boot.fip` 刷入引导。

重启系统，网线不要插 lan1 的 2.5G 网口，访问 http://192.168.0.1 ，点击“重建UBI”，上传并写入各个文件。

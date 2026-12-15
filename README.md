# AN7581/AN7583 PonWrt 固件 · U-Boot / Stock2UBI 自动编译

GitHub Actions 流水线，包含三条独立构建线。每 6 小时巡检一次上游源码，**有变动才编译**，编译前全新拉取最新源码，产物发布到本仓库 Releases。

## 三条构建线

| 工作流 | 文件 | 上游源码 | 内容 | Release 标签前缀 |
| --- | --- | --- | --- | --- |
| 【主线固件】PonWrt Baseline | `.github/workflows/build.yml` | `pbs05/ponwrt` | an7581 / an7583 全机型；在通用调整之外，额外恢复 fraglist-GRO 默认、修复 LuCI 菜单缓存 | `ponwrt-all-v<轮次>` |
| 【基线固件】PonWrt Stock | `.github/workflows/build-ponwrt-stock.yml` | `pbs05/ponwrt` | an7581 / an7583 全机型；**内核一行不改**，只做主题 / 菜单 / 打包调整，作为上游基线与对照 | `ponwrt-stock-v<轮次>` |
| 【U-Boot/工具】AN758x | `.github/workflows/build-uboot-stock2ubi.yml` | `pbs05/uboot-an758x`、`pbs05/an758x-stock2ubi` | 13 个目标的 U-Boot（`.bin` / `.fip`）矩阵编译 + aarch64-musl 的 `stock2ubi` 二进制 | `an758x-uboot-v<轮次>`、`stock2ubi-v<轮次>` |

## 固件机型

- **an7581**：13 款机型；**an7583**：2 款机型。
- 具体机型清单以上游源码 `configs/` 目录为准；其他机型配置不在编译范围内。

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
- **变更检测**：用 `git ls-remote` 取上游 HEAD，与最近同前缀 Release 正文记录的 `upstream_sha` 比对；无变动且为定时触发则跳过本轮。
- **源码拉取**：每次编译前 `git clone --depth=1` 全新拉取上游最新提交，不沿用旧源码。
- **产物发布**：各线标签前缀独立，互不覆盖；U-Boot 矩阵按目标分别出 artifact，汇总到同一 Release。

## 相关仓库

- 上游：`pbs05/ponwrt`（默认分支 `master`）、`pbs05/uboot-an758x`、`pbs05/an758x-stock2ubi`
- 桥接硬件卸载版：`lzuodongtimes/Actions-PonWrt-AI-Offload-Fix`
- 卸载相关文档：`lzuodongtimes/Notes`

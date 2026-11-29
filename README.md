# PonWrt 全机型构建 · 基线主线版（标准补丁）

基于 `pbs05/ponwrt` 编 an7581 / an7583 两个整机配置下的全部机型。比作者源码版多做了几处工程性修复，但**不含桥接硬件卸载补丁链**。它是“上游 + 工程修复”的干净主线，也是卸载版出问题时的对照物。

## 这套固件做了什么

1. **Restore upstream fraglist-GRO default**：删掉 `airoha/patches-6.18/980-revert-fraglist-gro-by-default.patch`，只保留 generic 的 `600-net-enable-fraglist-GRO-by-default.patch`。本机是纯二层桥，关掉 fraglist GRO 等于每包多一次 skb 复制/线性化，实测吞吐 1150 → 900 Mbps，所以必须删。
2. **Export XG-040G-MD preloader/bl31 ARTIFACTS**：在 `an7581.mk` 的设备块里注入三行 `ARTIFACT/ARTIFACTS`，让 Release 直接带 `preloader.bin`、`bl31-uboot.fip`（救砖用）。
3. **Fix LuCI page tree cache**：immortalwrt/luci 的 ucode dispatcher 用 `/tmp/luci-indexcache.<指纹>.json` 做页面树缓存，指纹算漏了“新装应用”这一项，导致装完新插件菜单不出现；构建时打补丁修指纹计算。
4. 界面/打包：LuCI 主题换 Aurora；移除 LuCI「插件」页与「交换机 VLAN 配置」菜单；移除 `fkwnopd` / `luci-app-fkwnopd`（kconfig 循环依赖阻断 `make defconfig`）；包名前缀 `ponwrt-` → `immortalwrt-`。

**没有的**：947-954 补丁链、fw4 的 `001-add-bridge-flowtable-support.patch` 与 `flow_offloading_hw 1`。所以桥接场景（模式 B，上游 3130 tag）仍是软件转发，不会绑出 `BND L2B` 表项。

## 工作流结构（`.github/workflows/build.yml`，17816 字节，16 步）

三个 job，按执行顺序：

1. **check-upstream**（1 步）`Check pbs05/ponwrt updates and scan configs`：取上游 HEAD，与最近 release 正文里的 `upstream_sha` 比对，无变化且是定时触发就跳过；只扫 `configs/` 下的 `an7581`、`an7583`。
2. **build**（11 步，matrix 按 config 展开）：Checkout config repo / Free up disk space / Install build dependencies / Clone pbs05/ponwrt and Aurora theme / **Restore upstream fraglist-GRO default** / **Export XG-040G-MD preloader/bl31 ARTIFACTS** / Update and install feeds / **Fix LuCI page tree cache** / Apply config with Aurora theme / Download sources, compile, collect outputs, clean junk / Upload build artifacts。
3. **release**（4 步）：Download all firmware artifacts / Collect release files without config prefix / Release all hardware firmware / Clean release staging directories。

| 项 | 值 |
|---|---|
| workflow 名 | `Build PonWrt for All Supported Hardware` |
| 触发 | `workflow_dispatch` + push main 且 paths 命中 `.github/workflows/build.yml` + 每 6 小时 cron |
| 并发 | **无 concurrency 组**：同仓库两次运行会并行（同一 tag 前缀可能撞号，手工触发前先看一眼正在跑的运行） |
| 权限 | `contents: write` |
| matrix | `config_name` 来自 check-upstream 输出的 JSON |
| 产物 tag | `ponwrt-all-v<run_number>` |
| artifact | `ponwrt-<cfg>`；MD 额外带 `preloader.bin`、`bl31-uboot.fip` |

注意：改这个文件的 push 会**直接触发编译**（paths 命中）。只想改注释/说明而不想跑构建的话，告诉助手，让它用不触发的方式落盘。

## 当前状态

- 最新产物 tag：**`ponwrt-all-v71`**
- 构建：稳定可用，定位为常用主线（无硬件卸载需求时用它）。
- 桥接硬件卸载：本仓库不提供；需要卸载及验证口径看 `lzuodongtimes/Notes` 的 `hw-offload/`。

## 维护约定

1. 要改 `.github/workflows/build.yml`，**只能由助手用 GitHub 连接器（用户身份令牌）推**：Actions 自带的 `GITHUB_TOKEN` 不能推送/删除 `.github/workflows/*` 下的文件。
2. commit message 统一用 `ci: <改了什么>`；不要 squash。
3. 加/删 step 后必须同步更新 Notes 仓库 `hw-offload/01` 里的“17816 字节 / 16 步”这两个数字，否则下次核对会误判“被人改过”。
4. 新增机型：只扫 `an7581`、`an7583`，其他名字（如 7585f）不在矩阵内；要加机型先改 check-upstream 扫描逻辑。

## 相关

- 文档仓库：`lzuodongtimes/Notes`（`hw-offload/` 目录）
- 作者源码版（无内核改动）：`lzuodongtimes/Actions-PonWrt-All-Stock`
- 卸载版（唯一出可用固件）：`lzuodongtimes/Actions-PonWrt-AI-Offload-Fix`
- 上游源码：`pbs05/ponwrt`（默认分支 `master`，用 `main` 取 raw 会 404）
- 飞书主文档：https://my.feishu.cn/docx/WOFYdKpexo9deUxCpBrcr9gOnpc
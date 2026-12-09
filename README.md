# LuCI App TimeControl

OpenWrt 上网时间控制插件，用于管理指定网络设备的上网时间。可以按照设备的 IP 地址或 MAC 地址设置上网时间段、每日或周期性上网时长限制，并通过 LuCI 页面管理规则、查看运行状态和日志。

本项目基于 [sirpdboy/luci-app-timecontrol](https://github.com/sirpdboy/luci-app-timecontrol) 原项目源码维护，保留原有目录结构、主要函数设计、运行逻辑和界面，在此基础上进行必要的兼容性修复、汉化补全及问题修正。

## 项目说明

| 项目 | 信息 |
|---|---|
| 软件包名称 | `luci-app-timecontrol` |
| 软件包版本 | `3.2.4` |
| 软件包架构 | `all` |
| 目标平台 | OpenWrt |
| 重点适配分支 | 官方 OpenWrt 25.12 |
| 其他构建分支 | OpenWrt 24.10、SNAPSHOT |
| 维护仓库 | [cheery-wen/luci-app-timecontrol](https://github.com/cheery-wen/luci-app-timecontrol) |
| 原项目 | [sirpdboy/luci-app-timecontrol](https://github.com/sirpdboy/luci-app-timecontrol) |

## 功能介绍

### 1. 设备上网控制

- 支持通过 IPv4 地址、IPv4 地址段及 CIDR 格式指定控制目标。
- 支持通过 MAC 地址指定控制目标。
- 支持 IPv6 地址及 CIDR 格式。
- 支持添加、编辑和删除设备规则。
- 支持单独启用或停用设备规则。
- 支持填写设备备注。
- 支持从 LuCI 已识别的网络设备列表中选择 IP 或 MAC 地址。

当前页面提供黑名单控制模式，用于限制指定设备的上网行为。

### 2. 时间控制模式

每条设备规则可以选择以下控制方式：

| 控制方式 | 说明 |
|---|---|
| 时间段控制 | 在设定的允许上网时间段内允许设备上网，其他时间限制上网。 |
| 时长控制 | 累计设备允许上网期间的使用时长，达到设定额度后限制上网。 |
| 组合控制 | 同时使用允许上网时间段和上网时长限制。 |

时间段控制支持：

- 设置允许上网的开始时间和结束时间。
- 设置允许上网的星期。
- 支持每天、单独星期及工作日、休息日等选择。
- 支持跨午夜的时间段。

时长控制支持：

- 设置允许上网时长，单位为分钟。
- 支持每日重置。
- 支持每周重置。
- 支持每月重置。
- 支持永不自动重置。

组合控制可以设置是否在允许上网的时间段内启用时长限制。

同一控制目标存在多条规则时，时间段规则按照允许时段合并处理；时长限制共享该目标的累计使用时长。

### 3. 防火墙控制

- 优先使用 nftables 处理防火墙规则。
- 保留 iptables / ip6tables / ipset 后备处理逻辑。
- 支持普通转发控制（FORWARD）。
- 支持强力控制（INPUT + FORWARD）。
- 通过 conntrack 清理相关连接，使控制规则及时生效。

**注意：** 强力控制会同时影响设备访问路由器本机的流量。启用后，受控设备可能无法访问路由器管理页面及其他本机服务。建议一般情况下使用普通转发控制。

### 4. 运行状态与日志

- 显示时间控制后台服务运行状态。
- 显示后台进程 PID。
- 定时刷新服务状态。
- 提供独立日志页面。
- 日志页面支持自动刷新。
- 支持在 LuCI 页面清空日志。
- 日志内容发生变化时，尽量保持当前阅读位置，避免阅读旧日志时被自动跳回顶部。

## LuCI 页面

安装后，在 LuCI 菜单中进入：

**服务 → 时间控制**

页面包括：

- **时间控制：** 配置控制模式、控制强度及设备规则，查看后台服务状态。
- **日志：** 查看运行日志、自动刷新日志及清空日志。

## 软件依赖

软件包 Makefile 当前声明的依赖：

| 软件包 | 用途 |
|---|---|
| `luci-base` | LuCI 基础组件 |
| `bc` | 数值计算 |
| `nftables` | nftables 防火墙规则处理 |
| `bash` | 后台脚本运行环境 |
| `conntrack` | 连接跟踪管理 |
| `iptables-nft` | iptables 后备处理 |
| `ip6tables-nft` | IPv6 iptables 后备处理 |
| `ipset` | ipset 后备处理 |

依赖由软件包构建系统根据 Makefile 声明处理。

## 编译方法

### 方法一：集成到 OpenWrt 源码

在 OpenWrt 源码根目录执行：

```bash
git clone --depth 1 https://github.com/cheery-wen/luci-app-timecontrol.git luci-app-timecontrol-src

mkdir -p package/luci-app-timecontrol

cp -a luci-app-timecontrol-src/luci-app-timecontrol/. package/luci-app-timecontrol/

rm -rf luci-app-timecontrol-src
```

更新并安装 feeds：

```bash
./scripts/feeds update -a
./scripts/feeds install -a
```

进入配置界面：

```bash
make menuconfig
```

在软件包选择界面搜索并选择：

```text
luci-app-timecontrol
```

保存配置后编译：

```bash
make package/luci-app-timecontrol/compile V=s
```

### 方法二：使用 OpenWrt SDK 编译

使用与目标 OpenWrt 分支和设备架构匹配的 SDK 编译本项目。

将本仓库中的 `luci-app-timecontrol` 软件包目录放入 SDK 的 `package` 目录，然后按照 SDK 的常规流程更新 feeds、配置并编译。

## GitHub Actions 自动构建

仓库提供 GitHub Actions 自动构建工作流。

支持的 SDK 分支：

- `openwrt-24.10`
- `openwrt-25.12`
- `SNAPSHOT`

工作流配置了多种目标架构，包括：

- aarch64
- arm
- mips
- mipsel
- riscv64
- x86_64

可以通过 GitHub Actions 手动触发构建，也可以通过推送 `v` 开头的标签触发构建。

构建完成后，生成的软件包会作为 Actions 构建产物提供；发布标签构建还会整理并上传对应架构和 SDK 分支的软件包压缩包。

具体构建结果以 GitHub Actions 实际执行情况为准。

## 安装与使用

1. 根据设备的 OpenWrt 版本和 CPU 架构，选择对应的软件包。
2. 安装软件包及其依赖。
3. 登录 LuCI 管理页面。
4. 进入 **服务 → 时间控制**。
5. 根据需要选择控制强度，添加设备规则。
6. 设置控制方式、允许上网时间及星期。
7. 保存并应用配置。
8. 在日志页面查看后台运行情况。

首次使用建议先选择普通转发控制，并使用一台测试设备验证规则是否符合预期。

## 项目维护原则

本项目以原项目源码为基础维护，遵循以下原则：

- 保留原项目目录结构、函数设计和主要运行逻辑。
- 以官方 OpenWrt 25.12 分支兼容性为重点。
- 只修复能够确认的兼容性问题和实际缺陷。
- 补全 LuCI 菜单、页面、提示及错误信息的中文翻译。
- 不擅自改变原有功能和规则语义。
- 不为了理论上的边界情况进行无必要重构。
- 不随意改变计时、数据库及防火墙处理机制。

## 版权与致谢

本项目基于 [sirpdboy/luci-app-timecontrol](https://github.com/sirpdboy/luci-app-timecontrol) 原项目进行维护。

感谢原作者 sirpdboy 的开发和贡献。

原项目版权及相关许可信息以源码文件中的声明和 LICENSE 文件为准。

维护仓库：

https://github.com/cheery-wen/luci-app-timecontrol

如遇到问题，请提交 Issue，并尽可能附上 OpenWrt 版本、设备架构、相关日志及复现步骤。

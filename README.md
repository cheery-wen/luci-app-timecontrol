# LuCI App TimeControl

OpenWrt 上网时间控制插件，用于管理指定网络设备的上网时间。

本仓库基于 [sirpdboy/luci-app-timecontrol](https://github.com/sirpdboy/luci-app-timecontrol) 源码整理和维护，保留原作者版权信息，并针对当前源码进行了兼容性和稳定性方面的调整。

## 项目说明

| 项目 | 信息 |
|---|---|
| 软件包名称 | `luci-app-timecontrol` |
| 当前源码版本 | `3.2.4` |
| 软件包架构 | `all` |
| 维护仓库 | [cheery-wen/luci-app-timecontrol](https://github.com/cheery-wen/luci-app-timecontrol) |

## 功能介绍

### 1. 设备上网控制

- 支持 IPv4 地址、地址段及 CIDR 格式。
- 支持 MAC 地址控制。
- 支持 IPv6 地址及 CIDR 格式。
- 支持添加、编辑和删除设备规则。
- 支持单独启用或停用设备规则。

### 2. 时间控制模式

支持以下三种控制模式：

| 控制模式 | 功能说明 |
|---|---|
| 时间段控制 | 在指定时间段内允许设备上网 |
| 时长控制 | 累计使用达到指定时长后限制上网 |
| 组合控制 | 同时使用时间段和上网时长限制 |

时长重置周期：

- 每日重置
- 每周重置
- 每月重置
- 不自动重置

### 3. 防火墙控制

- 支持 nftables。
- 保留 iptables / ipset 后端处理逻辑。
- 支持普通控制（FORWARD）。
- 支持强力控制（INPUT + FORWARD）。
- 通过 conntrack 清理相关连接。

注意：强力控制可能同时限制受控设备访问路由器本机服务。

### 4. 运行状态与日志

- 显示后台服务运行状态。
- 显示服务进程 PID。
- 提供独立日志页面。
- 支持日志自动刷新。
- 支持在 LuCI 页面清空日志。

## 软件依赖

当前 Makefile 声明的依赖：

- `luci-base`
- `bc`
- `nftables`
- `bash`
- `conntrack`
- `iptables-nft`
- `ip6tables-nft`
- `ipset`

## 编译方法

### 方法一：集成到 OpenWrt 源码

在 OpenWrt 源码根目录执行：

```bash
git clone --depth 1 https://github.com/cheery-wen/luci-app-timecontrol.git luci-app-timecontrol-src

mkdir -p package/luci-app-timecontrol

cp -a luci-app-timecontrol-src/luci-app-timecontrol/. package/luci-app-timecontrol/

rm -rf luci-app-timecontrol-src

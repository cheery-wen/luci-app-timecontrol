# LuCI App TimeControl

OpenWrt 上网时间控制插件，用于通过 IP 地址或 MAC 地址管理网络设备的上网权限和上网时长。

支持黑名单和白名单两种控制模式，以及时间段控制、允许上网时长控制和组合控制。可通过 LuCI 页面管理设备规则、查看服务运行状态和运行日志。

本项目基于原项目 [sirpdboy/luci-app-timecontrol](https://github.com/sirpdboy/luci-app-timecontrol) 源码维护，保留原有目录结构、主要函数设计、运行逻辑和界面，在此基础上进行必要的 OpenWrt 兼容性修复、中文翻译补全及问题修正。

## 项目信息

| 项目 | 信息 |
|---|---|
| 软件包名称 | `luci-app-timecontrol` |
| 软件包版本 | `26.12.09` |
| 软件包架构 | `all` |
| 目标平台 | OpenWrt |
| 重点适配版本 | 官方 OpenWrt 25.12 |
| 其他构建版本 | OpenWrt 24.10、SNAPSHOT |
| 维护仓库 | [cheery-wen/luci-app-timecontrol](https://github.com/cheery-wen/luci-app-timecontrol) |
| 原始项目 | [sirpdboy/luci-app-timecontrol](https://github.com/sirpdboy/luci-app-timecontrol) |
| 软件包许可证 | Apache-2.0 |

## 功能介绍

### 1. 设备管理

支持通过以下地址指定需要控制的设备：

- IPv4 地址
- IPv4 地址范围
- IPv4 CIDR 网段
- IPv6 地址
- IPv6 CIDR 网段
- MAC 地址

设备规则支持：

- 添加、编辑和删除规则
- 单独启用或停用规则
- 设置设备备注
- 从 LuCI 已识别的网络设备列表中选择 IP 或 MAC 地址
- 为不同设备设置独立的时间和时长控制规则

### 2. 上网控制模式

插件提供两种控制模式：

| 控制模式 | 功能说明 |
|---|---|
| 黑名单模式 | 对指定设备实施上网限制，未列入规则的设备不受插件限制 |
| 白名单模式 | 仅允许符合当前授权规则的设备上网，其他 LAN 客户端默认不能通过路由器转发流量 |

**黑名单模式**

- 对指定设备进行上网限制
- 根据时间段和时长规则动态控制设备访问权限
- 保持原有黑名单控制逻辑

**白名单模式**

- 仅允许当前获得授权的设备通过 LAN 转发访问网络
- 未获得授权的 LAN 客户端默认禁止转发流量
- 支持 IPv4、IPv6 和 MAC 地址
- MAC 地址或 IP 地址任一匹配白名单即可获得相应授权
- 授权状态根据设备时间段和时长规则动态更新
- 白名单仅支持 nftables 防火墙后端

白名单模式只控制 LAN 客户端经过路由器转发的流量，不创建路由器本机 INPUT 限制规则，因此不主动限制通过本机网络接口访问路由器管理页面和本机服务。

**时间段控制**

每条设备规则支持：

- 设置允许上网开始时间
- 设置允许上网结束时间
- 设置允许上网的星期
- 支持每天、单独星期、工作日和休息日等选择
- 支持跨午夜时间段

**上网时长控制**

- 自定义允许上网时长
- 时长单位为分钟
- 支持每日重置
- 支持每周重置
- 支持每月重置
- 支持永不自动重置，直至手动处理

**组合控制**

- 同时配置允许上网时间段和时长限制
- 可单独设置是否在允许上网时间段内启用时长限制

### 3. 防火墙控制

插件通过防火墙规则实现设备上网权限控制。

**防火墙后端**

- 优先使用 nftables
- 黑名单模式保留 iptables、ip6tables 和 ipset 后备实现
- 白名单模式仅支持 nftables
- 支持 IPv4 地址控制
- 支持 IPv6 地址控制
- 支持 MAC 地址控制

**黑名单控制强度**

| 模式 | 作用范围 |
|---|---|
| 普通转发控制 | 控制设备经过路由器转发的网络流量 |
| 强输入控制 | 在普通转发控制基础上，同时限制设备访问路由器本机的流量 |

注意：强输入控制可能导致受控设备无法访问路由器管理页面及其他本机服务。一般使用场景建议选择普通转发控制。

白名单模式只作用于 LAN 转发流量，不使用强输入控制规则。

**Flow Offloading 处理**

白名单模式需要确保 LAN 转发流量经过授权检查。

如果检测到 Software Flow Offloading、Hardware Flow Offloading 或 fw4 flowtable 处于活动状态，插件会采取故障保护措施，暂时阻断 LAN 客户端转发流量，避免已有卸载连接绕过白名单检查。

待 Flow Offloading 关闭且 fw4 flowtable 不再存在后，白名单控制才恢复正常。

此过程不会自动修改 OpenWrt 全局防火墙 UCI 配置。用户需要自行关闭相应的 Flow Offloading 设置。

**LAN 接口识别**

白名单模式通过 OpenWrt 官方 fw4 获取实际 LAN zone 接口，不固定使用 `br-lan`，并对接口进行有效性检查。

当防火墙配置或接口状态无法安全确认时，白名单采用故障保护策略，避免因识别失败而意外放行未授权设备。

### 4. 后台服务

插件使用 OpenWrt procd 管理后台控制进程。

主要功能：

- 根据设备规则执行时间控制
- 定期检查设备控制状态
- 根据配置更新防火墙规则
- 记录设备允许上网和阻止上网状态变化
- 累计和保存设备上网时长
- 在服务停止时处理活动计时记录
- 对异常配置和防火墙操作失败进行日志记录

### 5. LuCI 管理页面

安装后，在 LuCI 菜单中进入：

**服务 → 时间控制**

包含两个页面：

**时间控制**

- 查看后台服务运行状态
- 查看服务进程 PID
- 配置黑名单或白名单模式
- 配置控制强度
- 添加和管理设备规则
- 设置设备时间段和上网时长
- 设备规则采用紧凑显示方式，其他配置可通过更多选项查看和编辑

**日志**

- 查看时间控制运行日志
- 每 5 秒自动刷新
- 日志倒序显示，方便查看最新记录
- 日志更新时尽量保持用户当前阅读位置
- 支持在 LuCI 页面清空日志
- 清空操作包含执行状态和结果确认处理

### 6. 中文界面

提供简体中文翻译，覆盖：

- LuCI 菜单
- 页面标题
- 设备规则字段
- 控制模式和选项
- 服务运行状态
- 日志页面
- 操作提示及错误信息

## 软件依赖

当前 Makefile 声明的依赖如下：

| 依赖 | 用途 |
|---|---|
| `luci-base` | LuCI 基础组件 |
| `luci-mod-network` | LuCI 网络模块 |
| `bc` | 数值计算 |
| `nftables` | nftables 防火墙 |
| `bash` | 后台脚本运行环境 |
| `conntrack` | 连接跟踪管理 |
| `iptables-nft` | iptables 后备实现 |
| `ip6tables-nft` | IPv6 iptables 后备实现 |
| `ipset` | ipset 后备实现 |

软件包依赖由 OpenWrt 软件包构建系统根据 Makefile 声明处理。

## 编译方法

### 方法一：集成到 OpenWrt 源码

在 OpenWrt 源码根目录执行：

```bash
git clone --depth 1 https://github.com/cheery-wen/luci-app-timecontrol.git /tmp/luci-app-timecontrol

mkdir -p package/luci-app-timecontrol

cp -a /tmp/luci-app-timecontrol/luci-app-timecontrol/. package/luci-app-timecontrol/
```

进入配置界面：

```bash
make menuconfig
```

在软件包选择界面中找到并选择：

```text
LuCI → Applications → luci-app-timecontrol
```

保存配置后编译：

```bash
make package/luci-app-timecontrol/compile V=s
```

### 方法二：使用 OpenWrt SDK

使用与目标 OpenWrt 版本和设备架构匹配的 SDK。

将仓库中的 `luci-app-timecontrol` 目录放入 SDK 的 `package` 目录，然后按照 SDK 的常规流程配置并编译：

```bash
make menuconfig
```

选择 `luci-app-timecontrol` 后执行：

```bash
make package/luci-app-timecontrol/compile V=s
```

## GitHub Actions 自动构建

仓库提供 GitHub Actions 自动构建工作流：

`.github/workflows/Build.yml`

支持以下 SDK 分支：

- `openwrt-24.10`
- `openwrt-25.12`
- `SNAPSHOT`

**当前构建架构**

- `aarch64_cortex-a53`
- `aarch64_cortex-a72`
- `aarch64_cortex-a76`
- `aarch64_generic`
- `arm_cortex-a7`
- `arm_cortex-a9`
- `mips_24kc`
- `mipsel_24kc`
- `riscv64_riscv64`
- `x86_64`

**构建排除项**

- `riscv64_riscv64` 不构建 `openwrt-24.10`
- `riscv64_riscv64` 不构建 `SNAPSHOT`
- RISC-V 64 位当前仅保留 `openwrt-25.12` 构建

**触发方式**

- 在 GitHub Actions 页面手动运行工作流
- 推送以 `v` 开头的 Git 标签触发构建

**构建产物**

- 构建成功后上传 Actions Artifacts
- 根据 SDK 和架构整理构建产物
- 发布对应 SDK 和架构的软件包压缩包
- Release 显示名称为 `TimeControl - OpenWrt LuCI Plugin`
- 手动运行工作流时使用 `main` 作为 Release Tag
- 推送版本标签时使用对应的版本标签作为 Release Tag

具体可用的软件包格式和构建结果以对应工作流实际执行结果为准。

## 安装与使用

1. 根据设备的 OpenWrt 版本和 CPU 架构选择对应的软件包。
2. 安装软件包及其依赖。
3. 登录 OpenWrt LuCI 管理页面。
4. 进入 **服务 → 时间控制**。
5. 选择黑名单或白名单控制模式。
6. 根据实际需求设置控制规则。
7. 添加需要控制的设备。
8. 设置时间控制方式、允许上网时间、星期及上网时长。
9. 保存并应用配置。
10. 进入日志页面查看运行情况。

**首次使用建议**

- 黑名单模式建议先选择普通转发控制，并使用测试设备验证规则效果。
- 白名单模式建议先确认 LAN 网络接口识别正常。
- 使用白名单模式前，请关闭 Software Flow Offloading 和 Hardware Flow Offloading。
- 白名单模式下未授权设备默认不能通过路由器转发流量，建议先使用测试设备验证，避免影响正常网络使用。

## 项目维护原则

本项目以原项目源码为基础进行维护，遵循以下原则：

- 保留原项目目录结构
- 保留原有函数设计和主要运行逻辑
- 以官方 OpenWrt 25.12 分支兼容性为重点
- 只修复能够确认的兼容性问题和实际缺陷
- 补全简体中文翻译
- 不擅自改变原有功能和控制规则语义
- 不进行没有必要的代码重构
- 不随意改变计时、数据库及防火墙处理机制
- 优先保证功能稳定性和不同设备的兼容性

## 版权与致谢

本项目基于原作者 sirpdboy 的 `luci-app-timecontrol` 项目进行维护。

原项目地址：

https://github.com/sirpdboy/luci-app-timecontrol

维护仓库：

https://github.com/cheery-wen/luci-app-timecontrol

感谢原作者 sirpdboy 的开发和贡献。

原项目版权声明及许可信息以源码文件中的声明和 LICENSE 文件为准。

## 问题反馈

如果使用过程中遇到问题，请通过维护仓库的 Issues 提交反馈，并尽可能提供：

- OpenWrt 版本
- 设备架构
- 软件包版本
- 当前使用的控制模式
- 相关运行日志
- 问题复现步骤

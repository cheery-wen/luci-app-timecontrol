# LuCI App TimeControl

OpenWrt 上网时间控制插件，用于按设备 IP 地址或 MAC 地址管理上网权限和上网时长。

支持时间段控制、允许上网时长控制及组合控制，可通过 LuCI 页面管理设备规则、查看服务运行状态和运行日志。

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
- 通过设备规则页面管理控制参数

### 2. 上网控制模式

插件提供黑名单控制模式，对指定设备实施上网限制。

每条设备规则支持以下三种时间控制方式：

| 控制模式 | 功能说明 |
|---|---|
| 时间段控制 | 在指定的允许上网时间段内允许设备上网，其他时间限制上网 |
| 时长控制 | 累计设备允许上网期间的使用时长，达到设定额度后限制上网 |
| 组合控制 | 同时使用允许上网时间段和上网时长限制 |

**时间段控制**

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

插件通过防火墙规则实现设备上网限制。

支持：

- 优先使用 nftables
- 保留 iptables、ip6tables 和 ipset 后备实现
- IPv4 地址控制
- IPv6 地址控制
- MAC 地址控制
- 普通转发控制（FORWARD）
- 强输入控制（INPUT + FORWARD）
- 使用 conntrack 清理相关连接，帮助控制规则及时生效

**控制强度说明**

| 模式 | 作用范围 |
|---|---|
| 普通转发控制 | 控制设备经过路由器转发的网络流量 |
| 强输入控制 | 在普通转发控制基础上，同时限制设备访问路由器本机的流量 |

注意：强输入控制可能导致受控设备无法访问路由器管理页面及其他本机服务。一般使用场景建议选择普通转发控制。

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
- 配置控制模式和控制强度
- 添加和管理设备规则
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

当前构建架构包括：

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

**触发方式**

- 在 GitHub Actions 页面手动运行工作流
- 推送以 `v` 开头的 Git 标签触发构建

**构建产物**

- 构建成功后上传 Actions Artifacts
- 根据 SDK 和架构整理构建产物
- 发布构建产物压缩包

具体可用的软件包格式和构建结果以对应工作流实际执行结果为准。

## 安装与使用

1. 根据设备的 OpenWrt 版本和 CPU 架构选择对应的软件包。
2. 安装软件包及其依赖。
3. 登录 OpenWrt LuCI 管理页面。
4. 进入 **服务 → 时间控制**。
5. 根据实际需求选择控制强度。
6. 添加需要控制的设备。
7. 设置控制模式、允许上网时间、星期及上网时长。
8. 保存并应用配置。
9. 进入日志页面查看运行情况。

首次使用建议先选择普通转发控制，并使用测试设备验证规则效果。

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
- 相关运行日志
- 问题复现步骤

# LuCI App TimeControl

OpenWrt 上网时间控制插件，用于管理指定网络设备的上网时间。

本仓库基于 "sirpdboy/luci-app-timecontrol" (https://github.com/sirpdboy/luci-app-timecontrol) 源码整理和维护，保留原作者版权信息，并针对当前源码进行了兼容性和稳定性方面的调整。

项目| 信息
软件包名称| "luci-app-timecontrol"
当前源码版本| "3.2.4"
软件包架构| "all"
维护仓库| "cheery-wen/luci-app-timecontrol" (https://github.com/cheery-wen/luci-app-timecontrol)

---

功能介绍

1. 设备上网控制

- 支持 IPv4 地址、地址段及 CIDR 格式。
- 支持 MAC 地址控制。
- 支持 IPv6 地址及 CIDR 格式。
- 支持添加、编辑和删除设备规则。
- 支持单独启用或停用设备规则。

2. 时间控制模式

支持以下三种控制模式：

控制模式| 功能说明
时间段控制| 在指定时间段内允许设备上网
时长控制| 累计使用达到指定时长后限制上网
组合控制| 同时使用时间段和上网时长限制

时长重置周期：

- 每日重置
- 每周重置
- 每月重置
- 不自动重置

3. 防火墙控制

- 支持 nftables。
- 保留 iptables / ipset 后端处理逻辑。
- 支持普通控制（FORWARD）。
- 支持强力控制（INPUT + FORWARD）。
- 通过 conntrack 清理相关连接。

注意： 强力控制可能同时限制受控设备访问路由器本机服务。

4. 运行状态与日志

- 显示后台服务运行状态。
- 显示服务进程 PID。
- 提供独立日志页面。
- 支持日志自动刷新。
- 支持在 LuCI 页面清空日志。

---

软件依赖

当前 Makefile 声明的依赖：

- "luci-base"
- "bc"
- "nftables"
- "bash"
- "conntrack"

---

编译方法

方法一：集成到 OpenWrt 源码

在 OpenWrt 源码根目录执行以下命令：

git clone --depth 1 https://github.com/cheery-wen/luci-app-timecontrol.git luci-app-timecontrol-src

mkdir -p package/luci-app-timecontrol

cp -a luci-app-timecontrol-src/luci-app-timecontrol/. package/luci-app-timecontrol/

rm -rf luci-app-timecontrol-src

进入配置菜单：

make menuconfig

在 LuCI 应用程序中选择：

LuCI
└── Applications
    └── luci-app-timecontrol

保存配置后，执行编译：

make package/luci-app-timecontrol/compile V=s

方法二：GitHub Actions

本仓库提供 GitHub Actions 自动构建工作流。

操作步骤：

1. 进入本仓库。
2. 打开 "Actions"。
3. 选择 "Build Packages"。
4. 点击 "Run workflow"。
5. 等待构建完成，在运行记录中下载构建产物。

当前工作流配置了 OpenWrt 24.10 和 SNAPSHOT 构建目标，以及多个处理器架构。

注意： 工作流配置不代表已经完成 OpenWrt 25.12.6 的编译和设备运行验证。

---

安装与使用

编译生成软件包后，将对应的 "luci-app-timecontrol" 软件包安装到 OpenWrt 路由器。

安装后进入 LuCI：

服务 → Time Control

- 基础页面： 配置设备和上网时间规则。
- 日志页面： 查看运行记录及清空日志。

后台服务管理命令：

/etc/init.d/timecontrol start
/etc/init.d/timecontrol stop
/etc/init.d/timecontrol restart

---

配置与运行文件

项目| 文件路径
UCI 配置| "/etc/config/timecontrol"
运行日志| "/var/log/timecontrol.log"
时长统计目录| "/var/lib/timecontrol/"
设备阻止状态文件| "/var/timecontrol.idlist"
服务启动脚本| "/etc/init.d/timecontrol"

后台程序根据设备规则和时间设置检查设备状态，并更新相应的防火墙规则。

---

注意事项

1. 建议为受控设备设置固定 DHCP 地址，避免 IP 地址变化影响规则匹配。
2. 使用 MAC 地址控制时，注意部分设备可能启用了随机 MAC。
3. 强力控制模式可能影响设备访问路由器本机服务。
4. 请确保系统安装了对应的防火墙及连接跟踪依赖。
5. 修改规则后，建议查看日志确认运行情况。
6. 本仓库尚未完成 OpenWrt 25.12.6 实际编译及设备运行验证。

---

源码来源与版权

原始项目：

"sirpdboy/luci-app-timecontrol" (https://github.com/sirpdboy/luci-app-timecontrol)

本仓库在原始项目基础上进行源码整理和修改，保留原作者版权声明。

相关修改不代表原作者对本仓库的认可或背书。

---

维护仓库

"https://github.com/cheery-wen/luci-app-timecontrol" (https://github.com/cheery-wen/luci-app-timecontrol)

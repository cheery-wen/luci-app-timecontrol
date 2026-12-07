LuCI App TimeControl

OpenWrt 上网时间控制插件，用于管理指定网络设备的上网时间。

本仓库基于 "sirpdboy/luci-app-timecontrol" (https://github.com/sirpdboy/luci-app-timecontrol) 源码整理和维护，保留原作者版权信息，并针对当前源码进行了兼容性和稳定性方面的调整。

当前源码版本： 3.2.4

维护仓库： https://github.com/cheery-wen/luci-app-timecontrol

---

功能介绍

1. 设备上网控制

- 支持通过 IPv4 地址控制设备。
- 支持 IPv4 地址段和 CIDR 地址。
- 支持通过 MAC 地址控制设备。
- 支持 IPv6 地址及 CIDR 地址。
- 支持添加、编辑和删除设备控制规则。
- 支持单独启用或停用设备规则。

2. 时间控制模式

支持三种控制模式：

模式| 说明
时间段控制| 在指定时间段内允许设备上网
时长控制| 设备累计使用达到指定时长后限制上网
组合控制| 同时使用时间段和上网时长限制

时长控制支持以下重置周期：

- 每日重置
- 每周重置
- 每月重置
- 永不自动重置

3. 防火墙控制

- 自动检测可用的防火墙后端。
- 支持 nftables。
- 保留 iptables / ipset 后端处理逻辑。
- 支持普通控制（FORWARD）。
- 支持强力控制（INPUT + FORWARD）。
- 通过 conntrack 清理相关连接，帮助限制规则及时生效。

注意：强力控制可能同时阻止受控设备访问路由器本机服务，请谨慎使用。

4. 运行状态与日志

- LuCI 页面显示后台服务运行状态。
- 显示服务进程 PID。
- 提供独立日志页面。
- 自动刷新日志内容。
- 支持在 LuCI 页面清空日志。

---

项目目录

luci-app-timecontrol/
├── .github/
│   └── workflows/
│       └── Build.yml
├── README.md
└── luci-app-timecontrol/
    ├── Makefile
    ├── htdocs/
    │   └── luci-static/resources/view/timecontrol/
    │       ├── basic.js
    │       └── log.js
    ├── po/
    │   └── zh_Hans/
    │       └── timecontrol.po
    └── root/
        ├── etc/
        │   ├── config/timecontrol
        │   ├── init.d/timecontrol
        │   └── uci-defaults/luci-timecontrol
        └── usr/
            ├── bin/
            │   ├── timecontrol
            │   ├── timecontrol-log
            │   └── timecontrolctrl
            ├── libexec/
            │   └── timecontrol-call
            └── share/
                ├── luci/menu.d/
                │   └── luci-app-timecontrol.json
                └── rpcd/acl.d/
                    └── luci-app-timecontrol.json

软件依赖

Makefile 中声明的依赖：

- "luci-base"
- "bc"
- "nftables"
- "bash"
- "conntrack"

软件包名称："luci-app-timecontrol"

软件包版本："3.2.4"

软件包架构："all"

---

编译方法

本仓库采用独立目录结构，真正的 OpenWrt 软件包位于：

luci-app-timecontrol/

方法一：集成到 OpenWrt 源码

在 OpenWrt 源码根目录执行：

git clone https://github.com/cheery-wen/luci-app-timecontrol.git luci-app-timecontrol-src

mkdir -p package/luci-app-timecontrol

cp -a luci-app-timecontrol-src/luci-app-timecontrol/. package/luci-app-timecontrol/

rm -rf luci-app-timecontrol-src

进入配置菜单：

make menuconfig

选择：

LuCI
  └── Applications
      └── luci-app-timecontrol

保存配置后编译：

make package/luci-app-timecontrol/compile V=s

方法二：GitHub Actions

仓库提供 GitHub Actions 自动构建工作流。

进入仓库：

Actions → Build Packages → Run workflow

当前工作流配置了 OpenWrt 24.10 和 SNAPSHOT 构建目标，以及多个常见处理器架构。

注意：工作流中的构建目标不代表已经完成 OpenWrt 25.12.6 的编译和运行验证。

---

安装与使用

编译生成软件包后，将对应的 "luci-app-timecontrol" 软件包安装到路由器。

安装后进入 LuCI：

服务 → Time Control

基础页面用于配置设备和上网时间规则。

日志页面用于查看运行记录及清空日志。

后台服务由 "/etc/init.d/timecontrol" 管理。

---

数据与运行机制

- UCI 配置文件："/etc/config/timecontrol"
- 运行日志："/var/log/timecontrol.log"
- 时长统计目录："/var/lib/timecontrol/"
- 设备阻止状态文件："/var/timecontrol.idlist"

后台守护进程按周期检查设备规则，并根据配置更新防火墙状态。

设备规则停用或不再需要控制时，后台会按规则清理对应的防火墙限制。

---

注意事项

1. 建议为需要控制的设备设置固定 DHCP 地址，避免 IP 地址变化影响规则匹配。
2. 使用 MAC 地址控制时，注意手机、平板等设备可能启用了随机 MAC。
3. 强力控制模式会限制设备访问路由器本机服务。
4. 请确保系统已安装对应防火墙及连接跟踪依赖。
5. 修改规则后，请观察日志确认后台服务和防火墙规则是否正常工作。
6. 本仓库目前尚未完成 OpenWrt 25.12.6 实际编译及设备运行验证。

---

源码来源与版权

原始项目：

https://github.com/sirpdboy/luci-app-timecontrol

本仓库在原始项目基础上进行源码整理和修改。

原作者版权声明予以保留。相关修改不代表原作者对本仓库的认可或背书。

维护仓库

https://github.com/cheery-wen/luci-app-timecontrol

#
# Copyright (C) 2006-2017 OpenWrt.org
# Copyright (C) 2022-2026 sirpdboy <herboy2008@gmail.com>
# Modified by cheery-wen
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

THEME_NAME:=timecontrol
PKG_NAME:=luci-app-$(THEME_NAME)

PKG_LICENSE:=Apache-2.0

LUCI_TITLE:=LuCI support for timecontrol for nftables
LUCI_DESCRIPTION:=LuCI support for Easy timecontrol for nftables(Internet time control).
LUCI_DEPENDS:=+luci-base +luci-mod-network +bc +nftables +bash +conntrack \
	+iptables-nft +ip6tables-nft +ipset
LUCI_PKGARCH:=all

PKG_VERSION:=26.12.10
PKG_RELEASE:=20261210
PKG_MAINTAINER:=cheery-wen

define Build/Compile
endef

define Package/$(PKG_NAME)/conffiles
/etc/config/timecontrol
/etc/timecontrol/duration.db
endef

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature

include $(TOPDIR)/rules.mk

THEME_NAME:=timecontrol
PKG_NAME:=luci-app-$(THEME_NAME)

PKG_LICENSE:=Apache-2.0

LUCI_TITLE:=LuCI support for timecontrol for nftables
LUCI_DESCRIPTION:=LuCI support for Easy timecontrol for nftables(Internet time control).
LUCI_DEPENDS:=+luci-base +luci-mod-network +bc +nftables +bash +conntrack \
	+iptables-nft +ip6tables-nft +ipset
LUCI_PKGARCH:=all

PKG_VERSION:=26.12.09
PKG_RELEASE:=20260322
PKG_MAINTAINER:=sirpdboy <herboy2008@gmail.com>

define Build/Compile
endef

define Package/$(PKG_NAME)/conffiles
/etc/config/timecontrol
/etc/timecontrol/duration.db
endef

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature

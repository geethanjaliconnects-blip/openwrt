include $(TOPDIR)/rules.mk

PKG_NAME:=sdb
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=git@github.com:geethanjaliconnects-blip/geethanjali-git1.git
PKG_SOURCE_DATE:=2026-12-18-1
PKG_SOURCE_VERSION:=7ef4ba5c14fa83d605b9b0f4a5e24a124fa091a1
PKG_MIRROR_HASH:=skip

PKG_MAINTAINER:=<Your Name> <your@email.com>

include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
  SECTION:=RTU
  CATEGORY:=RTU
  DEPENDS:=
  TITLE:=Simple student database app
endef

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/bin
	$(CP) $(PKG_BUILD_DIR)/sdb $(1)/bin/
endef

$(eval $(call BuildPackage,$(PKG_NAME)))

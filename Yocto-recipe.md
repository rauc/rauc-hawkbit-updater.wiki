Example recipe file for yocto.

# rauc-hawkbit-update.bb
```
SUMMARY = "RAUC hawkBit Updater"
DESCRIPTION = "RAUC hawkBit updater is a simple daemon written in C (glib). It is a port of the RAUC hawkBit Client written in Python. The daemon runs on your target and operates as an interface between the RAUC D-Bus API and the hawkBit DDI API"
HOMEPAGE = "https://github.com/prevas-dk/rauc-hawkbit-updater"
LIC_FILES_CHKSUM = "file://LICENSE;md5=a6b3e0e80a447361bcce89da8a1765e1"
LICENSE = "LGPL-2.1"

DEPENDS = "glib-2.0 glib-2.0-native json-glib curl"

SRC_URI = " \
    git://github.com/prevas-dk/rauc-hawkbit-updater.git;protocol=https;branch=master \
    file://config.conf \
"
SRCREV = "c6ffe5b10fe426404039ee1f1e483f37d41ee88a"
S = "${WORKDIR}/git"

inherit cmake pkgconfig systemd useradd

PACKAGECONFIG ??= "${@bb.utils.filter('DISTRO_FEATURES', 'systemd', d)}"
PACKAGECONFIG[systemd] = "-DWITH_SYSTEMD=ON,-DWITH_SYSTEMD=OFF,systemd,systemd"

do_install_append() {
  install -d ${D}${sysconfdir}/rauc-hawkbit-updater/
  install -m 0644 ${WORKDIR}/config.conf ${D}${sysconfdir}/rauc-hawkbit-updater/
}

USERADD_PACKAGES = "${PN}"
USERADD_PARAM_${PN} = "--system -M -d /etc/rauc-hawkbit-updater -s /bin/nologin rauc-hawkbit;"
```
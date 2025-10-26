pkgname=geoclue
pkgver=2.8.0
pkgrel=1
pkgdesc="Modular geoinformation service built on the D-Bus messaging system"
arch=('x86_64')
url="https://gitlab.freedesktop.org/geoclue/geoclue/-/wikis/home"
license=(
    'LGPL-2.1-or-later'
    'GPL-2.0-or-later'
)
depends=(
    'avahi'
    'gcc-libs'
    'glib2'
    'glibc'
    'json-glib'
    'libmm-glib'
    'libsoup'
)
makedepends=(
    'git'
    'glib2-devel'
    'gobject-introspection'
    'gtk-doc'
    'libnotify'
    'meson'
    'systemd'
    'vala'
)
backup=(etc/geoclue/geoclue.conf)
source=(git+https://gitlab.freedesktop.org/geoclue/geoclue#tag=${pkgver})
sha256sums=(f36bde3bb5e9cd3f9a49375cd87fc306efa2154d8a30cadf453d5ff6fd534a36)

# Google API keys (see https://www.chromium.org/developers/how-tos/api-keys)
# Note: These are for Flarebird Linux use ONLY. For your own distribution, please
# get your own set of keys.
_google_api_key=AIzaSyB6QTtSPrWQX-BMi5XJMa5BNGt1JcSlbJk

build() {
    cd ${pkgname}

    local meson_args=(
        -D dbus-srv-user=geoclue
        -D default-wifi-url="https://www.googleapis.com/geolocation/v1/geolocate?key=${_google_api_key}"
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}

    ${meson_install} ${pkgdir}

    echo 'd /var/lib/geoclue 0755 geoclue geoclue' |
        install -Dm644 /dev/stdin ${pkgdir}/usr/lib/tmpfiles.d/geoclue.conf

}

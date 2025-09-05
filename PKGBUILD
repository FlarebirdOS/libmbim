pkgname=libmbim
pkgver=1.32.0
pkgrel=1
pkgdesc="MBIM modem protocol helper library"
arch=('x86_64')
url="https://www.freedesktop.org/wiki/Software/libmbim/"
license=('GPL-2.0-or-later')
depends=(
    'bash'
    'gcc-libs'
    'glib2'
    'glibc'
)
makedepends=(
    'bash-completion'
    'gobject-introspection'
    'help2man'
    'meson'
)
source=(https://gitlab.freedesktop.org/mobile-broadband/libmbim/-/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(7eca9f5af2eecfdb5e3a2a865a7f29d0ac9532ab187a9c6adce4d85f897eb385)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -D man=false
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}


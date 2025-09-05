pkgname=cairo
pkgver=1.18.4
pkgrel=1
pkgdesc="2D graphics library with support for multiple output devices"
arch=('x86_64')
url="https://cairographics.org"
license=('LGPL-2.1-only OR MPL-1.1')
depends=(
    'bash'
    'fontconfig'
    'freetype2'
    'glib2'
    'glibc'
    'libpng'
    'libx11'
    'libxcb'
    'libxext'
    'libxrender'
    'lzo'
    'pixman'
    'zlib'
)
makedepends=(
    'meson'
    'valgrind'
)
source=(https://www.cairographics.org/releases/${pkgname}-${pkgver}.tar.xz)
sha256sums=(445ed8208a6e4823de1226a74ca319d3600e83f6369f99b14265006599c32ccb)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -D tests=disabled
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}

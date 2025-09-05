pkgname=libxfont2
pkgver=2.0.7
pkgrel=1
pkgdesc="X11 font rasterisation library"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=(
    'BSD-2-Clause'
    'BSD-4-Clause-UC'
    'HPND-sell-variant'
    'MIT-open-group'
    'SMLNJ'
    'X11'
)
depends=(
    'glibc'
    'freetype2'
    'libfontenc'
    'xorgproto'
    'zlib'
)
makedepends=(
    'xorg-util-macros'
    'xtrans'
)
source=(https://www.x.org/pub/individual/lib/libXfont2-${pkgver}.tar.xz)
sha256sums=(8b7b82fdeba48769b69433e8e3fbb984a5f6bf368b0d5f47abeec49de3e58efb)

build() {
    cd libXfont2-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        --docdir=/usr/share/doc/libXfont2-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd libXfont2-${pkgver}
    
    make DESTDIR=${pkgdir} install
}


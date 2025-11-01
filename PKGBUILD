pkgname=(
  webkit2gtk
  webkit2gtk-docs
)
pkgbase=webkit2gtk
pkgver=2.51.1
pkgrel=1
pkgdesc="Web content engine for GTK"
arch=('x86_64')
url="https://webkitgtk.org"
license=(
    'AFL-2.0 OR GPL-2.0-or-later'
    'Apache-2.0'
    'Apache-2.0 WITH LLVM-exception'
    'BSD-2-Clause'
    'BSD-2-Clause-Views'
    'BSD-3-Clause'
    'BSD-Source-Code'
    'BSL-1.0'
    'bzip2-1.0.6'
    'GPL-2.0-only'
    'GPL-3.0-only WITH Autoconf-exception-3.0'
    'GPL-3.0-or-later WITH Bison-exception-2.2'
    'ICU'
    'ISC'
    'LGPL-2.1-only'
    'LGPL-2.1-or-later'
    'MIT'
    'MPL-1.1'
    'MPL-2.0'
    'NCSA'
    'NCSA OR MIT'
    'OFL-1.1'
    'SunPro'
    'Unicode-TOU'
)
depends=(
    'at-spi2-core'
    'aspell'
    'bubblewrap'
    'cairo'
    'enchant'
    'expat'
    'fontconfig'
    'freetype2'
    'gcc-libs'
    'gdk-pixbuf'
    'glib2'
    'glibc'
    'gst-plugins-bad-libs'
    'gst-plugins-base-libs'
    'gstreamer'
    'gtk3'
    'harfbuzz'
    'harfbuzz-icu'
    'hspell'
    'hyphen'
    'icu'
    'lcms2'
    'libavif'
    'libdrm'
    'libepoxy'
    'libgcrypt'
    'libglvnd'
    'libjpeg-turbo'
    'libjxl'
    'libmanette'
    'libpng'
    'libseccomp'
    'libsecret'
    'libsoup'
    'systemd-libs'
    'libtasn1'
    'libwebp'
    'libx11'
    'libxml2'
    'libxslt'
    'mesa'
    'openjpeg'
    'pango'
    'sqlite'
    'ttf-bitstream-vera'
    'gnu-free-fonts'
    'noto-fonts'
    'ttf-croscore'
    'dejavu-fonts-ttf'
    'ttf-droid'
    'ttf-ibm-plex'
    'ttf-input'
    'ttf-liberation'
    'ttf-roboto'
    'wayland'
    'woff2'
    'xdg-dbus-proxy'
    'zlib'
)
makedepends=(
    'clang'
    'cmake'
    'python-gi-docgen'
    'glib2-devel'
    'gobject-introspection'
    'gperf'
    'gst-plugins-bad'
    'lld'
    'ninja'
    'python'
    'ruby'
    'ruby'
    'systemd'
    'unifdef'
    'wayland-protocols'
)
source=(https://webkitgtk.org/releases/webkitgtk-${pkgver}.tar.xz)
sha256sums=(01d0aa6375a60188b5835d91e75daf8f5f734d2ff906f37e89c4a632123c3fe9)

build() {
    cd webkitgtk-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON
        -D CMAKE_SKIP_RPATH=ON
        -D ENABLE_DOCUMENTATION=ON
        -D ENABLE_MINIBROWSER=ON
        -D ENABLE_SPEECH_SYNTHESIS=OFF
        -D PORT=GTK
        -D USE_FLITE=OFF
        -D USE_GTK4=OFF
        -D USE_LIBBACKTRACE=OFF
    )

    # Upstream prefers Clang
    # https://gitlab.archlinux.org/archlinux/packaging/packages/webkitgtk-6.0/-/issues/4
    export CC=clang
    export CXX=clang++
    LDFLAGS+=" -fuse-ld=lld"

    # Skia uses malloc_usable_size
    CFLAGS="${CFLAGS/_FORTIFY_SOURCE=3/_FORTIFY_SOURCE=2}"
    CXXFLAGS="${CXXFLAGS/_FORTIFY_SOURCE=3/_FORTIFY_SOURCE=2}"

    # JITted code crashes when CET is used
    CFLAGS+=' -fcf-protection=none'
    CXXFLAGS+=' -fcf-protection=none'

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package_webkit2gtk() {
    cd webkitgtk-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build

    rm -r ${pkgdir}/usr/bin

    _pick doc ${pkgdir}/usr/share/doc
}

package_webkit2gtk-docs() {
    pkgdesc+=" (documentation)"
    depends=()

    mv doc/* ${pkgdir}
}

pkgname=kwayland
pkgver=6.5.0
pkgrel=1
pkgdesc="Qt-style Client and Server library wrapper for the Wayland libraries"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'gcc-libs'
    'glibc'
    'qt6-qtbase'
    'wayland'
)
makedepends=(
    'cmake'
    'doxygen'
    'extra-cmake-modules'
    'plasma-wayland-protocols'
    'qt6-qtdoc'
    'qt6-qttools'
    'wayland-protocols'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(60b7ec95636d9ec4d16d80bc21611c2c3d525514ad0a23f033a206a53c4b27c1)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -D BUILD_QCH=ON
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}

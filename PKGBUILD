pkgname=oxygen
pkgver=6.5.0
pkgrel=1
pkgdesc="KDE Oxygen style"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'frameworkintegration'
    'gcc-libs'
    'glibc'
    'kcmutils'
    'kcolorscheme'
    'kcompletion'
    'kconfig'
    'kconfigwidgets'
    'kcoreaddons'
    'kdecoration'
    'kguiaddons'
    'ki18n'
    'kwidgetsaddons'
    'kwindowsystem'
    'libxcb'
    'qt6-qtbase'
    'qt6-qtdeclarative'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'libplasma'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(ad018491a84cdf69fbba209752261106a97e1baa02aa9db51d76b2b120b618a3)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -D BUILD_QT5=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}

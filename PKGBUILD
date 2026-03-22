pkgname=python-dulwich
pkgver=1.1.0
pkgrel=1
pkgdesc="Pure-Python implementation of the Git file formats and protocols"
arch=('x86_64')
url="https://www.dulwich.io"
license=('Apache-2.0 OR GPL-2.0-or-later')
depends=(
    'python'
    'python-urllib3'
)
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools-rust'
    'python-wheel'
)
source=(https://github.com/jelmer/dulwich/archive/${pkgname#*-}-${pkgver}/${pkgname#*-}-${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(e544eb494211660fb291e125e8da9c814b8620da0e0866f87bc1b7d1e5172a1c)

build() {
    cd ${pkgname#*-}-${pkgname#*-}-${pkgver}

    python3 -m build --wheel --skip-dependency-check --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}

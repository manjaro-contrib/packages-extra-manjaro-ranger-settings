# Maintainer: Matti Hyttinen <matti@manjaro.org>

pkgname=manjaro-ranger-settings
pkgver=20230527
pkgrel=1
arch=('any')
url="https://gitlab.manjaro.org/profiles-and-settings/manjaro-ranger-settings"
license=('GPL-3.0-or-later')
pkgdesc='Manjaro Linux ranger settings'
depends=('ranger'
         'poppler'
         'python-ueberzug'
         'highlight'
         'ttf-terminus-nerd'
         'perl-image-exiftool'
         'mediainfo')
makedepends=('git')
_commit=58b7c1e28a510168ac1a258d73f7bf250a59d089  # branch/master
source=("git+$url.git#commit=$_commit")
sha256sums=('SKIP')

pkgver() {
    date +%Y%m%d
}

package() {
    cd manjaro-ranger-settings
    install -d $pkgdir/etc/skel/.config/
    cp -r ranger $pkgdir/etc/skel/.config/
}

# Maintainer: Matti Hyttinen <matti@manjaro.org>

pkgname=manjaro-ranger-settings
pkgver=20240626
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
_commit=18c25aa46e83d499a5b2a58510d630d6c040799e  # branch/master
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

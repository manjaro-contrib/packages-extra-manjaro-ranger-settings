# Maintainer: Matti Hyttinen <matti@manjaro.org>

pkgname=manjaro-ranger-settings
pkgver=20230527
pkgrel=1
arch=('any')
url="https://gitlab.manjaro.org/profiles-and-settings/manjaro-ranger-settings"
_branch=master
license=('GPL')
pkgdesc='Manjaro Linux ranger settings'
depends=('ranger'
         'poppler'
         'python-ueberzug'
         'highlight'
         'ttf-terminus-nerd'
         'perl-image-exiftool'
         'mediainfo')
makedepends=('git')
source=("git+$url.git#branch=$_branch")
sha256sums=('SKIP')

pkgver() {
    date +%Y%m%d
}

package() {
    cd manjaro-ranger-settings
    install -d $pkgdir/etc/skel/.config/
    cp -r ranger $pkgdir/etc/skel/.config/
}

# Maintainer: Matti Hyttinen <matti@manjaro.org>

_pkgbase=manjaro-ranger-settings
pkgname=manjaro-ranger-settings
pkgver=20221022
pkgrel=1
arch=('any')
url="https://gitlab.manjaro.org/profiles-and-settings/$_pkgbase"
_branch=master
license=('GPL')
pkgdesc='Manjaro Linux bspwm settings'
groups=('bspwm-manjaro')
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
    cd $_pkgbase
    install -d $pkgdir/etc/skel/.config/
    cp -r ranger $pkgdir/etc/skel/.config/
}

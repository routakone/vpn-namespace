# Maintainer: me

pkgname=vpn-namespace
# Taken from the checkout. With no pkgver() makepkg leaves this file alone
pkgver=$(git describe | sed 's/^v//;s/\([^-]*-g\)/r\1/;s/-/./g')
pkgrel=1
pkgdesc='OpenVPN in a network namespace'
arch=('any')
depends=(
    openvpn nftables iproute2 network-hardening sudo inetutils
)
optdepends=(
    'tcpdump: for vpnn-leaks'
)
makedepends=(
    git
)
backup=(
"etc/netns/vpn/nsswitch.conf"
"etc/openvpn/vpnns.conf"
"etc/nftables.defaultns.d/vpn-users.conf"
)
license=('Apache-2.0')
url="https://github.com/routakone/vpn-namespace.git"
source=("$pkgname::git+file://$PWD#commit=$(git rev-parse HEAD)?signed")
validpgpkeys=(D47AF080A89B17BA083053B68DFE60B7327D52D6) # routakone
sha256sums=(SKIP)

install=$pkgname.install

prepare() {
  cd "$pkgname"
  ./autogen.sh
  ./configure \
    --sysconfdir=/etc \
    --localstatedir=/var
}

#build() {
#  cd "$pkgname"
##  make --warn-undefined-variables all V=0
#}

check() {
  cd "$pkgname"
  make --warn-undefined-variables check
}

package() {
  cd "$pkgname"
  make --warn-undefined-variables DESTDIR="$pkgdir" install
}

# vim: filetype=PKGBUILD

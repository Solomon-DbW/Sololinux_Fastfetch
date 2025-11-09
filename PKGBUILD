# Maintainer: Solomon Fosuhene <your@email.com>
pkgname=sololinux-fastfetch
pkgver=1.0
pkgrel=1
pkgdesc="SoloLinux Fastfetch configuration (ascii.txt + config.jsonc)"
arch=('any')
url="https://github.com/yourusername/fastfetch-config-solomon"
license=('MIT')
depends=('fastfetch')
source=('ascii.txt' 'config.jsonc')
sha256sums=('SKIP' 'SKIP')

package() {
  install -dm755 "${pkgdir}/etc/skel/.config/fastfetch"
  install -Dm644 "${srcdir}/ascii.txt" "${pkgdir}/etc/skel/.config/fastfetch/ascii.txt"
  install -Dm644 "${srcdir}/config.jsonc" "${pkgdir}/etc/skel/.config/fastfetch/config.jsonc"
}


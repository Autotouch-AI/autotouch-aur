# Maintainer: Autotouch AI <engineering@autotouch.ai>
pkgname=autotouch-bin
pkgver=0.2.0
pkgrel=1
pkgdesc='Official CLI for the Autotouch AI REST API (prebuilt binary)'
arch=('x86_64')
url='https://www.autotouch.ai'
license=('MIT')
provides=('autotouch')
conflicts=('autotouch')
source_x86_64=("${pkgname}-${pkgver}.tar.gz::https://github.com/Autotouch-AI/autotouch-go/releases/download/v${pkgver}/autotouch_${pkgver}_linux_amd64.tar.gz")
sha256sums_x86_64=('91ee9470114d5872cef57b0d0489032112ec910ac7f2226bdcb9f7c93e91a8b4')

package() {
  install -Dm755 "${srcdir}/autotouch" "${pkgdir}/usr/bin/autotouch"
  install -Dm644 "${srcdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
  install -Dm644 "${srcdir}/README.md" "${pkgdir}/usr/share/doc/${pkgname}/README.md"
}

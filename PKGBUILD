pkgname=ripgrep-all
pkgver=0.10.9
pkgrel=1
pkgdesc="rga: ripgrep, but also search in PDFs, E-Books, Office documents, zip, tar.gz, etc."
arch=('x86_64')
url='https://github.com/phiresky/ripgrep-all'
license=('AGPL3')
depends=(
    'ripgrep'
    'xz'
)
makedepends=('rust')
options=('!lto')
source=(https://github.com/phiresky/ripgrep-all/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(a5b3150940dcddd35a26e9de398f11a563d0466a335e5450ceb7ff369e9fef45)

prepare() {
    cd ${pkgname}-${pkgver}

    cargo fetch --locked --target "$(rustc -vV | sed -n 's/host: //p')"
}

build() {
    cd ${pkgname}-${pkgver}

    export RUSTUP_TOOLCHAIN=stable
    export CARGO_TARGET_DIR=target

    cargo build --frozen --release --all-features
}

package() {
    cd ${pkgname}-${pkgver}

    install -Dm 755 target/release/rga ${pkgdir}/usr/bin/rga
    install -Dm 755 target/release/rga-preproc ${pkgdir}/usr/bin/rga-preproc
    install -Dm 755 target/release/rga-fzf ${pkgdir}/usr/bin/rga-fzf
    install -Dm 755 target/release/rga-fzf-open ${pkgdir}/usr/bin/rga-fzf-open
}

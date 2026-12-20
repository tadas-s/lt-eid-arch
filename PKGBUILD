# Maintainer: Tadas Sasnauskas <tadas@yoyo.lt>

pkgname=lt-eid
pkgver=0.1.2
pkgrel=1
# The OpenSC snapshot of packaging/lt-eid.spec in v$pkgver, in full.
_opensc_commit=768a7b0fa036de2aeb25f0de59e798c5534ddfb7
pkgdesc='Lithuanian eID card access through one central daemon'
arch=('x86_64')
url='https://github.com/tadas-s/lt-eid'
# lt-eid: LGPL-2.1-or-later. Bundled OpenSC: LGPL-2.1-or-later AND BSD-3-Clause.
# Rust crates compiled in: the rest; cargo-licenses.txt has the tally.
license=('LGPL-2.1-or-later' 'BSD-3-Clause' 'Apache-2.0' 'ISC' 'MIT'
         'MIT OR Apache-2.0' 'Unlicense OR MIT')
# OpenSC loads libpcsclite with dlopen(). ccid drives the USB card readers.
depends=('ccid' 'glibc' 'hicolor-icon-theme' 'libgcc' 'openpace' 'openssl'
         'p11-kit' 'pcsclite' 'pinentry' 'readline' 'zlib')
makedepends=('cargo')
# /usr/bin/pinentry picks the first of its frontends whose libraries are
# installed. lt-eidd has no terminal, so one of them must be graphical.
optdepends=('gcr: GNOME PIN dialogs (pinentry-gnome3)'
            'gtk3: GTK PIN dialogs (pinentry-gtk)'
            'kguiaddons: Qt PIN dialogs (pinentry-qt), with kwindowsystem'
            'kwindowsystem: Qt PIN dialogs (pinentry-qt), with kguiaddons')
backup=('opt/lt-eid/etc/opensc.conf')
install=lt-eid.install
source=("$pkgname-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz"
        "opensc-$_opensc_commit.tar.gz::https://github.com/OpenSC/OpenSC/archive/$_opensc_commit.tar.gz")
sha256sums=('970aa7613838d670eae4e916d0b819cc5306e4f6217f8964a6fdcad623072e50'
            '36f6cc55b01b729d1f3562b5fea781d3fac7e0c5d3d562f85e7e6af2f5b030ef')

_ltdir=/opt/lt-eid
_tools='opensc-tool opensc-explorer pkcs11-tool pkcs15-tool lteid-tool'

prepare() {
  local spec=$srcdir/$pkgname-$pkgver/packaging/lt-eid.spec patch

  # lt-eid is built and tested with the OpenSC snapshot and the patches of
  # its spec: the patch list comes from there, the commit must match it.
  local commit=$(sed -n 's/^%global opensc_commit //p' "$spec")
  if [[ -z $commit || $_opensc_commit != "$commit"* ]]; then
    echo "_opensc_commit is not the OpenSC commit of the spec ($commit)" >&2
    return 1
  fi

  cd "OpenSC-$_opensc_commit"
  for patch in $(sed -n 's/^Patch[0-9]*: *//p' "$spec"); do
    patch -p1 -F0 -s --no-backup-if-mismatch < "$srcdir/$pkgname-$pkgver/packaging/$patch"
  done
  autoreconf -fi

  cd "$srcdir/$pkgname-$pkgver"
  export RUSTUP_TOOLCHAIN=stable
  cargo fetch --locked --target "$(rustc --print host-tuple)"
}

build() {
  cd "OpenSC-$_opensc_commit"
  # OpenSC builds with -Werror, and Arch's OpenSSL can be newer than the
  # snapshot: a function it deprecates is still there.
  CFLAGS+=' -Wno-error=deprecated-declarations' \
  ./configure \
    --prefix=$_ltdir \
    --libdir=$_ltdir/lib \
    --sysconfdir=$_ltdir/etc \
    --enable-p11_system_config_modules=$_ltdir/share/p11-kit/modules \
    --with-completiondir=$_ltdir/share/bash-completion/completions \
    --disable-doc \
    --disable-notify \
    --disable-autostart-items \
    --disable-tests \
    --enable-pcsc \
    --enable-sm
  make

  cd "$srcdir/$pkgname-$pkgver"
  export RUSTUP_TOOLCHAIN=stable
  export CARGO_TARGET_DIR=target
  cargo build --frozen --release
}

check() {
  cd "$pkgname-$pkgver"
  export RUSTUP_TOOLCHAIN=stable
  export CARGO_TARGET_DIR=target
  cargo test --frozen
}

package() {
  local r=$pkgdir$_ltdir f

  # OpenSC, pruned to the PKCS#11 module and the tools worth having.
  make -C "OpenSC-$_opensc_commit" DESTDIR="$pkgdir" install
  find "$r/lib" -mindepth 1 -maxdepth 1 ! -name opensc-pkcs11.so -exec rm -rf {} +
  for f in "$r"/bin/* "$r"/share/bash-completion/completions/*; do
    case " $_tools " in *" ${f##*/} "*) ;; *) rm -f "$f" ;; esac
  done
  rm -rf "$r"/share/{opensc,applications,p11-kit,doc,man}
  # Terminal certificates for the German eID (EAC); the Lithuanian card needs none.
  rm -rf "$pkgdir/etc"

  cd "$pkgname-$pkgver"
  install -pm 0644 packaging/opensc.conf "$r/etc/opensc.conf"

  install -Dpm 0755 target/release/lt-eidd "$r/bin/lt-eidd"
  install -Dpm 0755 target/release/lt-eid-signing-server "$r/bin/lt-eid-signing-server"
  install -Dpm 0755 target/release/lt-eid "$r/bin/lt-eid"
  # Cargo names it lib<crate>.so; install it under the name it is known by.
  install -Dpm 0755 target/release/liblt_eid_pkcs11.so "$r/lib/lt-eid-pkcs11.so"

  # Enabled for every user by lt-eid.install; Arch applies no presets.
  install -Dpm 0644 -t "$pkgdir/usr/lib/systemd/user" \
    systemd/lt-eidd.socket systemd/lt-eidd.service \
    systemd/lt-eid-signing-server.socket systemd/lt-eid-signing-server.service
  install -Dpm 0644 packaging/lt-eid.module "$pkgdir/usr/share/p11-kit/modules/lt-eid.module"
  install -Dpm 0644 packaging/lt-eid-change-pin.desktop "$pkgdir/usr/share/applications/lt-eid-change-pin.desktop"
  install -Dpm 0644 packaging/lt-eid.svg "$pkgdir/usr/share/icons/hicolor/scalable/apps/lt-eid.svg"

  install -Dpm 0644 README.md "$pkgdir/usr/share/doc/$pkgname/README.md"
  install -Dpm 0644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  install -pm 0644 "$srcdir/OpenSC-$_opensc_commit/COPYING" "$pkgdir/usr/share/licenses/$pkgname/COPYING.opensc"
  # The licenses of the crates compiled in (and of lt-eid's own), counted.
  RUSTUP_TOOLCHAIN=stable cargo metadata --frozen --format-version 1 \
      --filter-platform "$(rustc --print host-tuple)" |
    sed 's/"license":/\n&/g' | sed -n 's/^"license":\("[^"]*"\).*/\1/p' |
    sort | uniq -c > "$pkgdir/usr/share/licenses/$pkgname/cargo-licenses.txt"
}


pkgname=nuviocodeinexo
pkgver=6.2.2
pkgrel=1
pkgdesc="NuvioCodeineXO desktop application"
arch=('x86_64')
url="https://github.com/Calix05/NuvioCodeineXO"
license=('GPL-3.0-only')

depends=(
  'gtk3'
  'mpv'
  'webkit2gtk-4.1'
  'gstreamer'
  'gst-plugins-base-libs'
  'libx11'
  'libxcomposite'
  'libxext'
)

makedepends=(
  'base-devel'
  'cmake'
  'git'
  'jdk-openjdk'
  'pkgconf'
  'patchelf'
)

source=("$pkgname::git+https://github.com/Calix05/NuvioCodeineXO.git#branch=main")
sha256sums=('SKIP')

_appdir="$srcdir/$pkgname/composeApp/build/compose/binaries/main-release/app/NuvioCodeineXO"

prepare() {
  cd "$srcdir/$pkgname"

  git submodule sync -- MPVKit
  git submodule update --init -- MPVKit

  touch local.properties
}

build() {
  cd "$srcdir/$pkgname"

  ./gradlew \
    :composeApp:createReleaseDistributable \
    -Pcompose.desktop.packaging.checkJdkVendor=false \
    --no-configuration-cache \
    --no-daemon \
    --stacktrace
}

package() {
  if [[ ! -d "$_appdir" ]]; then
    error "Application bundle not found: $_appdir"
  fi

  install -d "$pkgdir/opt/nuviocodeinexo"
  cp -a "$_appdir/." "$pkgdir/opt/nuviocodeinexo/"

  install -Dm755 /dev/stdin "$pkgdir/usr/bin/nuviocodeinexo" <<'EOF'
#!/bin/sh
exec /opt/nuviocodeinexo/bin/NuvioCodeineXO "$@"
EOF

  install -Dm644 \
    "$_appdir/lib/NuvioCodeineXO.png" \
    "$pkgdir/usr/share/pixmaps/nuviocodeinexo.png"

  install -Dm644 /dev/stdin \
    "$pkgdir/usr/share/applications/nuviocodeinexo.desktop" <<'EOF'
[Desktop Entry]
Name=NuvioCodeineXO
Comment=NuvioCodeineXO Desktop
Exec=nuviocodeinexo
Icon=nuviocodeinexo
Terminal=false
Type=Application
Categories=AudioVideo;Video;Player;
EOF
}

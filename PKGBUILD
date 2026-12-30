pkgname=bloodterm
pkgver=0.2.0
pkgrel=1
pkgdesc="Native GPU terminal emulator written in Blood with live Kitty config, splits, and theme hot-reload"
arch=('x86_64' 'aarch64')
url="https://github.com/eliakimrosil/bloodterm"
license=('MIT')
depends=(
    'glibc'
    'libxcb'
    'libxkbcommon'
    'wayland'
    'freetype2'
    'harfbuzz'
    'fontconfig'
    'vulkan-icd-loader'
    'xdg-utils'
)
optdepends=(
    'vulkan-driver: hardware-accelerated Vulkan rendering (e.g. vulkan-intel, vulkan-radeon, nvidia-utils)'
    'vulkan-swrast: software Vulkan fallback (lavapipe)'
)
makedepends=('clang' 'lld')
_blood_ver=0.0.27
_wgpu_ver=29.0.1.1
source_x86_64=(
    "blood-${_blood_ver}-linux-x86_64.tar.gz::https://github.com/anomalyco/blood/releases/download/v${_blood_ver}/blood-${_blood_ver}-linux-x86_64.tar.gz"
    "wgpu-linux-x86_64-release.zip::https://github.com/gfx-rs/wgpu-native/releases/download/v${_wgpu_ver}/wgpu-linux-x86_64-release.zip"
)
source_aarch64=(
    "blood-${_blood_ver}-linux-arm64.tar.gz::https://github.com/anomalyco/blood/releases/download/v${_blood_ver}/blood-${_blood_ver}-linux-arm64.tar.gz"
    "wgpu-linux-aarch64-release.zip::https://github.com/gfx-rs/wgpu-native/releases/download/v${_wgpu_ver}/wgpu-linux-aarch64-release.zip"
)
noextract=(
    "blood-${_blood_ver}-linux-x86_64.tar.gz"
    "blood-${_blood_ver}-linux-arm64.tar.gz"
    "wgpu-linux-x86_64-release.zip"
    "wgpu-linux-aarch64-release.zip"
)
sha256sums_x86_64=(
    'cf8ed8424b7a6bf28425c3464ba9f4d4c005bd0a3c424a14df612ece0e28878a'
    '95a4d90c071005a98d03eab348beaa6b07e16eb00d1dcdb9f8348f75eb97ec5a'
)
sha256sums_aarch64=(
    'ad4bcbe4fe12e65ca046b0d20f3ee0da6071c7149c9a466cf1626da9133971a8'
    '015fcdf1dbae82e614a783cc38017e5399ae0927a889fe9b69c9b664bc61b47a'
)

prepare() {
    rm -rf "$srcdir/blood-toolchain" "$srcdir/wgpu" "$srcdir/build-src"
    mkdir -p "$srcdir/blood-toolchain" "$srcdir/wgpu" "$srcdir/build-src"

    if [[ "$CARCH" == "x86_64" ]]; then
        tar -xzf "$srcdir/blood-${_blood_ver}-linux-x86_64.tar.gz" -C "$srcdir/blood-toolchain"
        bsdtar -xf "$srcdir/wgpu-linux-x86_64-release.zip" -C "$srcdir/wgpu"
    else
        tar -xzf "$srcdir/blood-${_blood_ver}-linux-arm64.tar.gz" -C "$srcdir/blood-toolchain"
        bsdtar -xf "$srcdir/wgpu-linux-aarch64-release.zip" -C "$srcdir/wgpu"
    fi

    cp "$startdir"/package.lock "$startdir"/*.blood "$srcdir/build-src/"

    cat > "$srcdir/wgpu-clang" <<EOF
#!/bin/sh
exec clang -Wno-unused-command-line-argument -DUI_LINUX_HAS_WGPU=1 -L"$srcdir/wgpu/lib" -Wl,-rpath,"/usr/lib/$pkgname" "\$@"
EOF
    chmod +x "$srcdir/wgpu-clang"
}

build() {
    if [[ ! -f /usr/include/webgpu/webgpu.h && ! -f /usr/local/include/webgpu/webgpu.h ]]; then
        echo "ERROR: Blood requires webgpu/webgpu.h and webgpu/wgpu.h under /usr/include/webgpu or /usr/local/include/webgpu." >&2
        echo "Install them once from wgpu-native v${_wgpu_ver}:" >&2
        echo "  sudo install -Dm644 \"$srcdir/wgpu/include/webgpu/\"*.h -t /usr/local/include/webgpu/" >&2
        return 1
    fi
    cd "$srcdir/build-src"
    export BLOOD_CC="$srcdir/wgpu-clang"
    export LD_LIBRARY_PATH="$srcdir/wgpu/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
    "$srcdir/blood-toolchain/blood" build -o "$srcdir/build-src/$pkgname"
    ldd "$srcdir/build-src/$pkgname" | grep -q 'libwgpu_native\.so'
}

check() {
    cd "$srcdir/build-src"
    export BLOOD_CC="$srcdir/wgpu-clang"
    export LD_LIBRARY_PATH="$srcdir/wgpu/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
    "$srcdir/blood-toolchain/blood" check
    "$srcdir/blood-toolchain/blood" lint
    "$srcdir/blood-toolchain/blood" test
}

package() {
    install -Dm755 "$srcdir/build-src/$pkgname" "$pkgdir/usr/lib/$pkgname/$pkgname"
    install -Dm755 "$srcdir/wgpu/lib/libwgpu_native.so" "$pkgdir/usr/lib/$pkgname/libwgpu_native.so"
    install -Dm644 "$startdir/assets/$pkgname.desktop" "$pkgdir/usr/share/applications/$pkgname.desktop"
    install -Dm755 /dev/stdin "$pkgdir/usr/bin/$pkgname" <<'EOF'
#!/bin/sh
export LD_LIBRARY_PATH="/usr/lib/bloodterm${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
exec /usr/lib/bloodterm/bloodterm "$@"
EOF
}

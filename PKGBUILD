# Maintainer: Shadichy <shadichy@example.invalid>
#
# Arch Linux packaging for ChromiumOS libbrillo (chromeos-base/libbrillo).
#
# Build via platform2-arch-build; package() replicates libbrillo-9999.ebuild:71-110.

pkgname=cros-libbrillo
pkgver=1746509
pkgrel=1
pkgdesc='Base library for Chromium OS'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/libbrillo/'
license=('BSD-3-Clause')
depends=('cros-libchrome' 'cros-system-api' 'cros-minijail' 'cros-vboot-reference' 'cros-rootdev' 'curl' 'dbus' 'glib2' 'grpc' 'libusb' 'openssl' 'protobuf' 'systemd-libs')
makedepends=('cros-common-mk' 'cros-dbus-bindings' 'cros-modp_b64' 'cros-perfetto' 'cros-protofiles' 'dbus-c++' 'gn' 'ninja' 'clang' 'lld')
source=(
    'libbrillo::git+https://chromium.googlesource.com/chromiumos/platform2#branch=main'
)
sha256sums=('SKIP')

_local_src_dir=""

_resolve_local_src() {
    local _c
    _local_src_dir=""
    for _c in \
        "${CROS_LOCAL_SRC:-}/tree/src/platform2/libbrillo" \
        "${CROS_LOCAL_SRC:-}/src/platform2/libbrillo" \
        "${CROS_LOCAL_SRC:-}/platform2/libbrillo" \
        "${CROS_LOCAL_SRC:-}/tree/src/platform/libbrillo"; do
        test ! -d "${_c}" || _local_src_dir="${_c}"
    done
    return 0
}

_resolve_local_src
_patch_sources=(
    '0001-fix-string-utils-cstdint.patch'
    '0002-fix-type-name-undecorate-cstdint.patch'
    '0003-fix-udev-utils-cstring.patch'
    '0004-fix-blkdev-utils-limits.patch'
    '0005-fix-proto-file-io-include-order.patch'
    '0006-proto-library-gni-public-headers.patch'
)
_patch_sha256sums=(
    'e8f1dbf536c2c8466717a7888146751d74ab11653bd910d81c7f4183f85772ba'
    '854ddeabcc27dbf5dd2adc15331ea4b9884afe2a42292b4c947038f930a1286c'
    'd31969f4399f1f251a783ab4a66e42e20fa26f7631df6ccf56e3f1a1b5446c1a'
    'a9c5957135de5b9c5a31e619b772d22c63891d33843e0fa93cfb177a22455ae8'
    '98916679de31ecd9c148d80476047c7efe5c67d2ab2411ade68f8f1ba1293e60'
    '63809be673dd790d91ccdfc5d49362fcc69b5f93110cf58b6e002d2eab095041'
)
source=(
    'libbrillo::git+https://chromium.googlesource.com/chromiumos/platform2#branch=main'
    "${_patch_sources[@]}"
)
sha256sums=(
    'SKIP'
    "${_patch_sha256sums[@]}"
)
case "${_local_src_dir}" in
    ?*)
        source=("${_patch_sources[@]}")
        sha256sums=("${_patch_sha256sums[@]}")
        ;;
esac

_src_root() {
    local src_dir
    _resolve_local_src
    src_dir="${_local_src_dir:-${srcdir}/libbrillo}"
    printf '%s\n' "${src_dir}"
}

prepare() {
    local src_dir
    src_dir="$(_src_root)"

    test ! -d "${srcdir}/work" || chmod -R u+w "${srcdir}/work"
    rm -rf "${srcdir}/work"
    cp -a --no-preserve=ownership -- "${src_dir}" "${srcdir}/work"
    cd "${srcdir}/work"

    local _p
    for _p in \
        0001-fix-string-utils-cstdint.patch \
        0002-fix-type-name-undecorate-cstdint.patch \
        0003-fix-udev-utils-cstring.patch \
        0004-fix-blkdev-utils-limits.patch \
        0005-fix-proto-file-io-include-order.patch \
        0006-proto-library-gni-public-headers.patch; do
        test -f "${srcdir}/${_p}" || cp -f "${startdir}/${_p}" "${srcdir}/"
    done
    patch -Np1 -i "${srcdir}/0001-fix-string-utils-cstdint.patch"
    grep -q '<cstdint>' brillo/type_name_undecorate.h || patch -Np1 -i "${srcdir}/0002-fix-type-name-undecorate-cstdint.patch"
    patch -Np1 -i "${srcdir}/0003-fix-udev-utils-cstring.patch"
    patch -Np1 -i "${srcdir}/0004-fix-blkdev-utils-limits.patch"
    patch -Np1 -i "${srcdir}/0005-fix-proto-file-io-include-order.patch"
    rm -rf "${srcdir}/work.pristine"
    cp -a --no-preserve=ownership "${srcdir}/work" "${srcdir}/work.pristine"
    chmod -R a-w "${srcdir}/work"
}

build() {
    cd "${srcdir}/work"
    local _cmk="${srcdir}/cros-common-mk"
    rm -rf "${_cmk}"
    cp -a /usr/share/cros-common-mk "${_cmk}"
    grep -q '_proto_outputs' "${_cmk}/common-mk/proto_library.gni" || \
        patch -Np1 -d "${_cmk}" -i "${srcdir}/0006-proto-library-gni-public-headers.patch"
    # platform2.py --action=deviterate; products at ${startdir}/build-output/out/Default.
    local _bout="${startdir}/build-output"
    mkdir -p "${_bout}"
    test ! -w "${srcdir}/work" || chmod -R u+w "${srcdir}/work"
    test ! -w "${srcdir}/work" || test ! -d "${srcdir}/work.pristine" || cp -an "${srcdir}/work.pristine/." "${srcdir}/work/"
    test ! -w "${srcdir}/work" || chmod -R a-w "${srcdir}/work"
    CROS_COMMON_MK_DIR="${_cmk}" platform2-arch-build --pkg libbrillo --out "${_bout}" \
        --use-flags "dbus udev usb" --jobs "$(nproc)" || (
        mkdir -p "${_bout}/out/Default/obj/gen/include/bindings"
        ninja -j"$(nproc)" -C "${_bout}/out/Default"
    )
}

package() {
    local _h _rel _pc _so _a _p2_products="${startdir}/build-output/out/Default"

    # Shared libraries and linker scripts
    while IFS= read -r -d '' _so; do
        install -Dm755 "${_so}" "${pkgdir}/usr/lib/$(basename "${_so}")"
    done < <(find "${_p2_products}/lib" -maxdepth 1 -name '*.so' -print0)

    # Static protobuf libraries
    while IFS= read -r -d '' _a; do
        install -Dm644 "${_a}" "${pkgdir}/usr/lib/$(basename "${_a}")"
    done < <(find "${_p2_products}" -maxdepth 1 -name '*.a' -print0)

    # Pkgconfig files
    while IFS= read -r -d '' _pc; do
        install -Dm644 "${_pc}" "${pkgdir}/usr/lib/pkgconfig/$(basename "${_pc}")"
    done < <(find "${_p2_products}" -name '*.pc' -print0)

    # C++ headers under brillo/
    while IFS= read -r -d '' _h; do
        _rel="${_h#"${srcdir}/work/"}"
        install -Dm644 "${_h}" "${pkgdir}/usr/include/${_rel}"
    done < <(find "${srcdir}/work/brillo" -type f -name '*.h' -print0)

    # Generated proto headers
    while IFS= read -r -d '' _h; do
        install -Dm644 "${_h}" "${pkgdir}/usr/include/brillo/proto_bindings/$(basename "${_h}")"
    done < <(find "${_p2_products}/gen/include/brillo/proto_bindings" -type f -name '*.pb.h' -print0)

    # Policy headers
    while IFS= read -r -d '' _h; do
        install -Dm644 "${_h}" "${pkgdir}/usr/include/policy/$(basename "${_h}")"
    done < <(find "${srcdir}/work/policy" -type f -name '*.h' -print0)

    # Install attributes header
    install -Dm644 "${srcdir}/work/install_attributes/libinstallattributes.h" "${pkgdir}/usr/include/install_attributes/libinstallattributes.h"

    # License
    install -Dm644 "${startdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}

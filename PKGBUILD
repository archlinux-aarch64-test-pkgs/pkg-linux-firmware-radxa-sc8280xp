pkgname=linux-firmware-radxa-sc8280xp
pkgver=0.r4.gf1d257f
pkgrel=2
pkgdesc="Firmware files for Radxa SC8280XP devices"
arch=('any')
url="https://github.com/strongtz/linux-firmware-radxa-sc8280xp"
license=('unknown')
depends=('linux-firmware-qcom')
makedepends=('git')
options=('!strip' '!debug')
source=("${pkgname}::git+${url}.git#commit=f1d257f462115ef6918207f38d02af91cc825802")
sha256sums=('SKIP')

package() {
  cd "$pkgname"

  install -dm755 "$pkgdir/usr/lib/firmware"
  cp -a firmware/. "$pkgdir/usr/lib/firmware/"

  # linux-firmware-qcom already ships these two files (zstd-compressed, same
  # content). An uncompressed copy here would take precedence over it and
  # hide future updates, so drop ours.
  local fw="$pkgdir/usr/lib/firmware/qcom"
  rm "$fw/vpu/vpu20_p4_gen2_s6.mbn"
  rmdir "$fw/vpu"
  rm "$fw/sc8280xp/radxa/dragon-q8b/SC8280XP-Radxa-Dragon-Q8B-tplg.bin"
  rmdir "$fw/sc8280xp/radxa/dragon-q8b" "$fw/sc8280xp/radxa"

  # The kernel requests the topology as
  # qcom/sc8280xp/SC8280XP-Radxa-Dragon-Q8B-tplg.bin, which linux-firmware-qcom
  # only provides under radxa/dragon-q8b/. Point the top-level name at it.
  rm "$fw/sc8280xp/SC8280XP-Radxa-Dragon-Q8B-tplg.bin"
  ln -s radxa/dragon-q8b/SC8280XP-Radxa-Dragon-Q8B-tplg.bin.zst \
    "$fw/sc8280xp/SC8280XP-Radxa-Dragon-Q8B-tplg.bin.zst"
}

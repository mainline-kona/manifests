# Mainline Kona Local Manifest (AOSPA Calcite / Android 17)

Drop-in `local_manifest` for building **OnePlus 8T (`kebab`)** on **AOSPA Calcite (`arc`, Android 17)** with an inline mainline-based Linux 6.18 kernel.

## Usage

After initializing AOSPA Calcite (`repo init -u https://github.com/AOSPA/manifest -b calcite`):

```bash
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/mainline-kona/manifests/arc/default.xml \
  -o .repo/local_manifests/mainline-kona.xml
repo sync -c --no-clone-bundle --no-tags -j$(nproc)
```

## Build

```bash
source build/envsetup.sh
lunch aospa_kebab_mainline-cp2a-userdebug
m updatepackage
```

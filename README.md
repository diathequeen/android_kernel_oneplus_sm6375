OnePlus camry SM6375 blair experimental kernel
==

Forked to be built inline (AOSP/LineageOS/AOSPA) or using legacy make (worse, harder with building system_dlkm image).
Synced latest clo msm android14-6.1-lts changes.

## How to use
Clone this repo to `kernel/oneplus/sm6375` from your LineageOS source:
```
git clone https://github.com/diathequeen/android_kernel_oneplus_sm6375 -b lineage-24.0_exp kernel/oneplus/sm6375
```
Then use lineage-24.0_exp trees set up for building inline instead of prebuilt. See https://github.com/diathequeen/android_device_oneplus_sm6375-common/tree/lineage-24.0_exp https://github.com/diathequeen/android_device_oneplus_camry/tree/lineage-24.0

# How to build it using make
Download your google clang and kernel-build-tools prebuilts, see android.googlesource. Put it however you want but better use ~/prebuilts.

Define them in your bash session:
```
KERNEL_TOOLS=/home/diathequeen/prebuilts/kernel-build-tools/linux-x86/bin/
CLANG_PATH=/home/diathequeen/prebuilts/clang/host/linux-x86/clang-r614150/bin/

export PATH="$KERNEL_TOOLS:$CLANG_PATH:$PATH"
```

Make configs:
```
make O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 gki_defconfig vendor/blair_GKI.config
```

Make headers_install if you need:
```
make O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 headers_install INSTALL_HDR_PATH=../kernel-headers
```

Make Image and modules:
```
make O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 Image modules
```

Make modules_staging (system_dlkm):
```
make O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 INSTALL_MOD_PATH=$PWD/out/modules_staging INSTALL_MOD_STRIP=1 modules_install
```

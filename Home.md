`.repo/local_manifests/odin.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <remote  name="inkypen" fetch="https://github.com/Inkypen79" revision="lineage-21.0" />
  <remote  name="igyene" fetch="https://github.com/igyene" revision="udc" />
  <remote  name="evox" fetch="https://github.com/Evolution-X" revision="udc" />
  <remote  name="inkypen-gitlab" fetch="https://gitlab.com/Inkypen" revision="lineage-20.0" />

  <project name="device_xiaomi_odin" path="device/xiaomi/odin" remote="igyene" />
  <project name="kernel_xiaomi_odin" path="kernel/xiaomi/odin" remote="inkypen" revision="ksu"/>
<!-- todo: add KSU repo to clone -->
  <project name="vendor_xiaomi_odin" path="vendor/xiaomi/odin" remote="inkypen" />
  <project name="vendor_xiaomi_odin-firmware" path="vendor/xiaomi/odin-firmware" remote="inkypen-gitlab" />
  <project name="prebuilts_clang_host_linux-x86" path="prebuilts/clang/host/linux-x86/clang-r468909b" revision="clang-r498229b" remote="inkypen-gitlab" />
</manifest>```
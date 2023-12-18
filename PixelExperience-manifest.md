```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <remote  name="inkypen" fetch="https://github.com/Inkypen79" revision="lineage-21.0" />
  <remote  name="igyene" fetch="https://github.com/igyene" revision="fourteen" />
  <remote  name="pe" fetch="https://github.com/PixelExperience-Staging" revision="fourteen" />
  <remote  name="inkypen-gitlab" fetch="https://gitlab.com/Inkypen" revision="lineage-20.0" />

  <project name="device_xiaomi_odin" path="device/xiaomi/odin" remote="igyene" />
  <project name="kernel_xiaomi_odin" path="kernel/xiaomi/odin" remote="inkypen" revision="lineage-19.1"/>
  <project name="vendor_xiaomi_odin" path="vendor/xiaomi/odin" remote="inkypen" />
  <project name="vendor_xiaomi_odin-firmware" path="vendor/xiaomi/odin-firmware" remote="inkypen-gitlab" />
  <project name="hardware_xiaomi" path="hardware/xiaomi" remote="pe" />
  <project name="prebuilts_clang_host_linux-x86" path="prebuilts/clang/host/linux-x86/clang-r468909b" revision="clang-r498229b" remote="inkypen-gitlab" />
</manifest>
```
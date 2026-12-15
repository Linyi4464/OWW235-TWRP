# OPPO Watch Sport (OWW235) TWRP 设备树

由 [Stvev25/OWW251-TWRP](https://github.com/Stvev25/OWW251-TWRP)（OPPO Watch X2 / OWW251 A.87）
适配而来，目标机型为 **OPPO Watch Sport（OWW235，OWW235_11_A.81）**。

> **状态：尚未完成构建，更未在 OWW235 上实机测试。**
> 不要直接刷入；先按下方步骤构建，完成离线校验，并明确确认设备恢复方案后再测试。
> 本适配基于公开的 X2 设备树和 OWW235 A.81 原厂 boot/recovery 镜像，所有硬件
> prebuilt 均来自 OWW235 A.81。没有对任何真机分区做过修改。

## 机型与硬件依据

- SoC 平台：`monaco`（`ro.product.board=monaco`、`ro.board.platform=monaco`）
- 系统：Android 11，32 位 ARM，A-only 分区，super 内动态分区
- 屏幕：466x466，`ro.sf.lcd_density=320`，圆形表盘
- USB UDC：`4e00000.dwc3`（ABL 不传 `androidboot.usbcontroller`，沿用上游的兜底）
- 逻辑分区：`system`、`system_ext`、`vendor`、`product`；没有 `odm`，没有 SD 卡槽
- 逻辑分区映射在 `/dev/block/mapper/<name>`，物理分区在
  `/dev/block/bootdevice/by-name/*`

### 来自 OWW235 A.81 原厂 recovery.img 的 prebuilt

| 文件 | 来源 | 大小 | SHA256 |
| --- | --- | --- | --- |
| `prebuilt/zImage` | OWW235 A.81 `recovery.img` 内核段 | 14209296 | `68D9300C33E7DFAA8EDE5532D7CACD1E9AA29B3144ECC7A0CD3E56A371265861` |
| `prebuilt/dtb.img` | OWW235 A.81 `recovery.img` dtb | 257441 | `A40114A93A8B6453F673096CAAB5AE61E3A27A9EE21B2A72B99D32DF0AF1E397` |
| `prebuilt/dtbo.img` | OWW235 A.81 `recovery.img` recovery_dtbo | 302683 | `7DD9FD5A4CF4F4794DDC8E24CE0F60D328D33886DDC4F23D45B3F10FC7284141` |

内核版本：`5.4.210-perf-g2b07cefb1d91`（`iot_watch@cnsxzszpdu07-96-15`，
`#1 SMP PREEMPT Fri Oct 9 23:37:09 CST 2026`）。

Boot header v2 的地址与 OWW235 原厂 recovery 一致：
`kernel_offset=0x8000`、`ramdisk_offset=0x1000000`、`tags_offset=0x100`、
`dtb_offset=0x1f00000`、`page_size=4096`、`os_version=11.0.0`、
`os_patch_level=2024-03`。

## 相对 OWW251 上游设备树的适配改动

- 产品名 / lunch：`twrp_OWW235-eng`，产品文件 `twrp_OWW235.mk`。
- `PRODUCT_DEVICE` / `PRODUCT_NAME` / `PRODUCT_MODEL` / `ro.twrp.target.devices`
  改为 OWW235。
- `TW_DEVICE_VERSION` 改为 OWW235。
- `TW_OVERRIDE_SYSTEM_PROPS`、`BUILD_FINGERPRINT` 改为 OWW235 A.81：
  `OPPO/OWW235/OWW235:11/RKQ1.220916.001.11_A.81.261009234121/01:user/release-keys`。
- `prebuilt/zImage`、`prebuilt/dtb.img`、`prebuilt/dtbo.img` 替换为 OWW235 A.81
  原厂 recovery 的三段。
- GitHub Actions 的构建目标、输出路径和 artifact 名称改为 OWW235。
- 注释/文档中的机型名改为 OWW235。

功能逻辑沿用 X2 上游的修复（动态分区、只读挂载、fastbootd、EDL、USB/UDC、
shared_blocks 等），见 `docs/04_修复说明.md`。上游的 `docs/01`–`docs/05` 保留作
X2 参考；OWW235 的适配说明与验证清单见 `docs/06_OWW235_适配说明.md`。

## 构建

本仓库本身是 TWRP 设备树，需要 TWRP 11 的 minimal manifest。仓库自带
`.github/workflows/build.yml`：把本设备树 push 到 GitHub fork 后运行
**Build TWRP (OWW235)**，产物是：

```
out/target/product/OWW235/recovery.img
```

也可以本地 Linux 编译：

```bash
repo init --depth=1 -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git -b twrp-11
repo sync -j8
mkdir -p device/oppo && cp -a <本仓库> device/oppo/OWW235
source build/envsetup.sh && lunch twrp_OWW235-eng && m recoveryimage
```

- 必须使用 `twrp-11` 分支；上游记录 12.1 在 X2 上会卡在 TWRP 启动画面。
- recovery 镜像使用 mkbootimg 直出（header v2 + dtb + recovery_dtbo）。
- 构建使用 AOSP 测试密钥 `external/avb/test/data/testkey_rsa4096.pem` 给 recovery
  做 AVB 签名（`BOARD_AVB_ENABLE`）。上游 X2 构建也使用测试签名；作者确认测试签名
  的方式可用。这里不提供任何 OPPO 官方签名密钥。

## 刷入前必须确认

- 当前 `recovery.img` 尚未构建成功，也没有在 OWW235 上验证；**不要先刷**。
- OWW235 的 bootloader / AVB 行为、触摸输入黑名单（`TW_INPUT_BLACKLIST`）、
  `/data` 是否加密，以及上游沿用的 super/cache 等分区尺寸，都还需要在构建产物
  和真机上确认；不要把本设备树当作已验证版本。
- OWW235 原厂 recovery 已在之前的临时 root 阶段只读备份（32MB boot / 64MB
  recovery），但刷机必须以用户明确同意为前提，并且只考虑 recovery 分区。

## 已知限制（继承自上游，未在 OWW235 上验证）

- X2 上游的 `/data` 默认不加密、fastbootd 修复等结论来自 X2；OWW235 需要重新验证。
- 上游 `docs/04` 说移除了 crypto blobs，但当前树里仍有未引用的
  `prebuilt/system`、`prebuilt/vendor` 文件；这些文件没有在构建规则中被引用。
- 触摸、显示、亮度、USB、MTP、EDL 等仍需在 OWW235 上逐项验证。

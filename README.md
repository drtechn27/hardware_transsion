# hardware_transsion (LineageOS 24.0 / Android 17 — X6837)

Fork dari `mt6789-transsion/hardware_transsion` (`lineage-23.0@ae70c5e8b9`).
Repository ini menggunakan `soong_namespace {}`, sehingga tidak ada modul yang otomatis ter-build
kecuali dipanggil eksplisit lewat `PRODUCT_SOONG_NAMESPACES` dan `PRODUCT_PACKAGES` di device tree.

## Status Modul pada Infinix HOT 40 Pro (`X6837`, Kernel 6.12)

| Modul | Status pada `X6837` 6.12 | Catatan |
| :--- | :--- | :--- |
| `android.hardware.lights-service.transsion` (`aidl/light`) | **Aktif / Kompatibel** | Rust `android.hardware.light-V2-rust`, membaca `/sys/class/leds/lcd-backlight/max_brightness` (`4095` di DTS X6837); label SELinux sudah ada di `file_contexts`. Pilih satu saja (jangan berdampingan dengan `android.hardware.light-service.lineage`). |
| `android.hardware.sensors-service.transsion` (`aidl/sensors`) | **Aktif / Kompatibel** | AIDL v3 `ISensors/default` multihal membungkus `android.hardware.sensors@2.0-subhal-impl-1.0` + `configs/sensors/hals.conf`. Regex `file_contexts` di `device_infinix_X6837-6.12` diperluas ke `(\.multihal|\.transsion)?`. |
| `android.hardware.vibrator-service.transsion` (`aidl/vibrator`) | **Tidak dipakai di 6.12** | Hardcode `/sys/class/leds/vibrator_single/{activate,duration,index}`, sedangkan DTS 6.12 X6837 memakai `regulator-vibrator` (`/sys/class/leds/vibrator/`). Gunakan `android.hardware.vibrator-service.mediatek`. |
| `DSPVolumeSynchronizer` | **Di-drop** | Audio HAL `X6837` (`audio.primary.mediatek.so`) tidak memakai parameter `volume_change=` (memakai `TRAN_AW87XXX_PA` & `aw87xxx_pa`). |
| `vintf/transsion_framework_compatibility_matrix.xml` | **Opsional / Tidak di-include** | Tidak punya `Android.bp`/`Android.mk`, duplikat dengan FCM device tree, dan mendeklarasikan `vendor.nxp.nxpnfc_aidl` (X6837 memakai HIDL `nxp@1.2`). |

## Branch
- `lineage-24.0` — Release track (default)
- `staging` — Eksperimen / uji coba sebelum promosi ke `lineage-24.0`

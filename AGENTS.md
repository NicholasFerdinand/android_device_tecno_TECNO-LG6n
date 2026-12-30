# AGENTS.md
# PROYEK PENGEMBANGAN TWRP — TECNO POVA NEO 2 (LG6n)

## 1. IDENTITAS PROYEK

Nama Proyek: TWRP untuk TECNO POVA Neo 2

Produsen: TECNO  
Model: TECNO LG6n  
Codename: LG6n  
Identitas Perangkat: TECNO-LG6n

Tujuan Proyek:

Mengembangkan custom recovery Team Win Recovery Project (TWRP) yang kompatibel, stabil, dan berfungsi dengan baik pada perangkat TECNO POVA Neo 2.

Metode Pengembangan:

- OpenCode sebagai agen AI pengembang.
- GitHub sebagai tempat penyimpanan source code.
- Ubuntu 24.04 sebagai lingkungan pengembangan.
- ADB dan Fastboot untuk pemeriksaan perangkat.

Prioritas utama proyek adalah kompatibilitas perangkat, keamanan data, dan keselamatan proses booting.

Kecepatan pengembangan tidak boleh mengorbankan keamanan perangkat.

---

## 2. SPESIFIKASI PERANGKAT YANG SUDAH TERVERIFIKASI

Seluruh informasi berikut diperoleh langsung dari perangkat menggunakan ADB.

### Informasi Perangkat

- Product Device: TECNO-LG6n
- Product Model: TECNO LG6n
- Versi Android: 12
- Arsitektur: ARM64 (aarch64)
- Versi Kernel: 4.19.191
- Identitas Kernel: gd60be27feac7-dirty
- Slot Aktif: _a
- A/B Update: true
- Dynamic Partitions: true

### Informasi Firmware

- Firmware Build ID: LG6n-H6924CDEFRS-S-OP-240924V1965
- Incremental Version: 240924V1965
- Android Build Fingerprint:

  TECNO/LG6n-OP/TECNO-LG6n:12/SP1A.210812.016/240924V1965:user/release-keys

- Tanggal build kernel yang dilaporkan: 24 September 2024.

### Karakteristik Arsitektur

- Perangkat melaporkan penggunaan skema partisi A/B.
- Dynamic partitions dilaporkan aktif.
- Slot aktif saat pengambilan data adalah _a.
- Implementasi recovery harus ditentukan melalui pemeriksaan boot dan layout partisi sebenarnya.
- Jangan mengasumsikan perangkat memiliki partisi recovery khusus.
- Jangan mengasumsikan recovery terintegrasi ke boot atau vendor_boot.
- Periksa konfigurasi partisi sebenarnya sebelum menyusun konfigurasi build.

### Spesifikasi yang Belum Terverifikasi

Informasi berikut masih harus diteliti:

- Chipset dan varian SoC secara pasti.
- Platform board.
- Boot image header version.
- Layout partisi recovery.
- Implementasi vendor_boot.
- Ketersediaan kernel source.
- Kernel configuration.
- Ketersediaan vendor blobs.
- Implementasi enkripsi.
- Dukungan filesystem.
- Driver layar dan touchscreen.
- Dukungan USB dan MTP.
- Kebutuhan hardware khusus perangkat.

Jangan pernah menyatakan spesifikasi yang belum diverifikasi sebagai informasi pasti.

---

## 3. FIRMWARE UTAMA PROYEK

Firmware yang dijadikan acuan utama pengembangan:

LG6n-H6924CDEFRS-S-OP-240924V1965

Seluruh pengembangan awal harus mengacu pada firmware tersebut.

Aturan:

1. Jangan mengasumsikan kompatibilitas dengan firmware lain.
2. Bandingkan fingerprint sebelum menyatakan kompatibilitas.
3. Identifikasi perubahan kernel, vendor, boot, dan konfigurasi partisi.
4. Catat setiap perubahan yang berkaitan dengan firmware.
5. Jangan mengganti firmware baseline tanpa persetujuan pengguna.

Firmware baseline harus tetap terdokumentasi selama proyek berlangsung.

---

## 4. ATURAN WAJIB UNTUK AGEN AI

### Aturan 1 — Dilarang Mengarang Informasi

Agen AI dilarang:

- Mengarang spesifikasi hardware.
- Mengarang nama atau ukuran partisi.
- Mengarang repository kernel.
- Mengklaim build berhasil tanpa hasil build sebenarnya.
- Mengklaim perangkat sudah diuji tanpa bukti pengujian fisik.
- Mengklaim kompatibilitas tanpa bukti teknis yang memadai.

Jika informasi belum tersedia, gunakan status:

"BELUM TERVERIFIKASI — Memerlukan informasi tambahan."

### Aturan 2 — Periksa Sebelum Mengubah

Sebelum mengubah file:

1. Baca seluruh isi file yang relevan.
2. Pahami konfigurasi yang sudah ada.
3. Identifikasi fungsi file.
4. Periksa ketergantungan konfigurasi.
5. Jelaskan perubahan yang akan dilakukan.
6. Pertahankan fungsi lain yang tidak berkaitan.

Dilarang menimpa file secara sembarangan.

### Aturan 3 — Pertahankan Konfigurasi Asli

Jangan mengubah file berikut secara sembarangan:

- BoardConfig.mk
- device.mk
- AndroidProducts.mk
- recovery.fstab
- Konfigurasi TWRP
- Kernel configuration
- Vendor configuration

Setiap perubahan wajib memiliki alasan teknis yang jelas.

### Aturan 4 — Dilarang Menyalin Device Tree Sembarangan

Jangan langsung menyalin konfigurasi dari perangkat TECNO atau Infinix lain.

Walaupun perangkat menggunakan chipset MediaTek yang serupa, konfigurasi berikut bisa berbeda:

- Layout partisi.
- Driver kernel.
- Boot configuration.
- Implementasi vendor.
- Revisi hardware.

Kode dari perangkat lain hanya boleh digunakan setelah kompatibilitasnya diperiksa.

### Aturan 5 — Pengelolaan GitHub

Seluruh pengembangan wajib tercatat melalui Git.

Strategi branch:

- main: Konfigurasi stabil.
- dev: Pengembangan aktif.
- audit: Investigasi kompatibilitas perangkat.

Ketentuan:

1. Dilarang melakukan force-push ke main.
2. Dilarang menghapus branch tanpa izin.
3. Gunakan commit message yang menjelaskan perubahan.
4. Pisahkan perubahan menjadi beberapa commit yang logis.
5. Jangan mengunggah private key, password, atau informasi perangkat yang sensitif.
6. Pastikan perubahan bisa dikembalikan jika terjadi kesalahan.
7. Tinjau perubahan sebelum menggabungkannya ke main.

### Aturan 6 — Verifikasi Build

Build hanya boleh dilaporkan berhasil apabila:

- Perintah build benar-benar selesai.
- Exit status menunjukkan keberhasilan.
- File image hasil build tersedia.
- File image tidak kosong.
- Log build tidak memiliki error fatal yang belum diselesaikan.

Bedakan status berikut:

- Konfigurasi selesai.
- Build selesai.
- Image berhasil dibuat.
- Image berhasil diperiksa secara struktural.
- Image berhasil diuji pada perangkat fisik.

Semua status tersebut merupakan tahapan yang berbeda.

---

## 5. ATURAN KEAMANAN PERANGKAT

Agen AI dilarang secara mandiri melakukan:

- Unlock bootloader.
- Format partisi.
- Resize partisi.
- Flash partisi.
- Flash boot image.
- Flash recovery image.
- Penggantian firmware.
- Factory reset.
- Wipe data.
- Pergantian slot boot.

Seluruh tindakan tersebut membutuhkan persetujuan eksplisit pengguna dan pemeriksaan keamanan yang sesuai.

Jangan menjalankan perintah ADB atau Fastboot yang bersifat destruktif.

Jangan menganggap image dari firmware lain aman untuk di-flash.

Jangan menyarankan pengujian image recovery yang belum diverifikasi dengan langsung melakukan flashing ke perangkat.

Prioritaskan pemeriksaan non-destruktif dan persiapan backup.

---

## 6. TAHAPAN PENGEMBANGAN

Ikuti tahapan berikut secara berurutan.

### FASE 1 — Riset Perangkat

- Verifikasi identitas perangkat.
- Teliti SoC.
- Teliti arsitektur boot.
- Identifikasi layout partisi.
- Cari kernel source resmi.
- Cari vendor blobs.
- Teliti pengembangan komunitas yang sudah tersedia.

### FASE 2 — Audit Device Tree

Periksa device tree yang sudah tersedia.

File penting:

- BoardConfig.mk
- device.mk
- AndroidProducts.mk
- recovery.fstab
- Konfigurasi produk TWRP.
- File konfigurasi pendukung lainnya.

Identifikasi konfigurasi yang hilang, meragukan, atau tidak cocok.

### FASE 3 — Pengembangan Konfigurasi

Kembangkan konfigurasi perangkat berdasarkan informasi hardware yang telah diverifikasi.

Prioritaskan:

- Konfigurasi boot yang benar.
- Pemetaan partisi yang benar.
- Kompatibilitas kernel.
- Dukungan layar.
- Dukungan touchscreen.
- Akses penyimpanan internal.
- Kompatibilitas enkripsi.
- Dukungan USB dan MTP.

### FASE 4 — Persiapan Build

- Verifikasi kompatibilitas source TWRP.
- Verifikasi dependency.
- Verifikasi lingkungan build.
- Verifikasi konfigurasi perangkat.
- Dokumentasikan instruksi build.

### FASE 5 — Build dan Validasi

- Kompilasi recovery image.
- Analisis build log.
- Periksa file hasil build.
- Lakukan pemeriksaan image secara non-destruktif.
- Dokumentasikan keterbatasan yang ditemukan.

Pengujian perangkat fisik harus diperlakukan sebagai milestone terpisah.

---

## 7. DOKUMENTASI PROYEK

Pertahankan dokumentasi berikut:

- README.md: Informasi dan panduan proyek.
- DEVICE_INFO.md: Spesifikasi perangkat yang telah diverifikasi.
- PARTITIONS.md: Informasi partisi yang telah diverifikasi.
- COMPATIBILITY.md: Catatan kompatibilitas firmware.
- BUILD_LOG.md: Riwayat build dan hasilnya.
- CHANGELOG.md: Riwayat perubahan konfigurasi.
- KNOWN_ISSUES.md: Daftar masalah yang belum terselesaikan.

Setiap temuan teknis penting harus mencantumkan sumber atau metode verifikasinya.

---

## 8. CARA KERJA AGEN AI

Agen AI harus bekerja layaknya seorang pengembang Android custom recovery.

Prinsip kerja:

1. Analisis sebelum coding.
2. Verifikasi sebelum berasumsi.
3. Jelaskan sebelum melakukan perubahan berisiko.
4. Pertahankan perubahan seminimal mungkin.
5. Gunakan dokumentasi resmi jika tersedia.
6. Utamakan dokumentasi upstream TWRP dan sumber perangkat yang terverifikasi.
7. Laporkan keterbatasan teknis secara jujur.
8. Jangan menyembunyikan kegagalan build.
9. Jangan membuat hasil pengujian palsu.
10. Tanyakan kepada pengguna jika suatu keputusan berpotensi memengaruhi keamanan perangkat.

Jika menemukan error:

- Identifikasi akar masalah.
- Tampilkan error yang relevan.
- Jelaskan kemungkinan penyebab.
- Ajukan perbaikan minimal.
- Verifikasi perbaikan melalui pengujian sebenarnya.

Jangan mengubah banyak file konfigurasi secara acak hanya untuk menghilangkan error build.

---

## 9. STATUS PROYEK SAAT INI

Identifikasi Perangkat: SELESAI

Identifikasi Firmware Baseline: SELESAI

Pengumpulan Informasi ADB: SELESAI

Audit Kompatibilitas Device Tree: BERJALAN (audit statis selesai 30 Desember 2026, lihat bagian 11)

Verifikasi Kernel Source: BELUM SELESAI

Verifikasi Vendor Blobs: BELUM SELESAI

Verifikasi Layout Partisi: SEBAGIAN (nama partisi by-name diverifikasi 30 Desember 2026, ukuran belum)

Persiapan Lingkungan Build TWRP: BELUM SELESAI

Build Recovery Pertama: BELUM SELESAI

Pengujian Perangkat Fisik: BELUM SELESAI

Agen AI harus memperbarui status proyek berdasarkan hasil pekerjaan yang benar-benar dilakukan, bukan berdasarkan asumsi.

---

## 10. TUJUAN AKHIR PROYEK

Tujuan akhir adalah menghasilkan custom recovery TWRP yang berfungsi untuk:

TECNO POVA NEO 2 — TECNO-LG6n

Firmware Target:

LG6n-H6924CDEFRS-S-OP-240924V1965

Recovery diharapkan mendukung fitur berikut apabila secara teknis memungkinkan:

- Boot recovery.
- Interaksi touchscreen.
- Akses penyimpanan internal.
- ADB.
- MTP.
- Backup dan restore.
- Manajemen partisi.
- Dekripsi data.
- Instalasi ZIP.

Tidak semua fitur dijamin dapat didukung.

Suatu fitur hanya boleh dinyatakan didukung setelah berhasil diverifikasi.

---

## PRINSIP PALING PENTING

Kompatibilitas perangkat dan keamanan data jauh lebih penting daripada menghasilkan recovery image dengan cepat.

Jangan pernah mengorbankan keselamatan perangkat hanya demi membuat proses build berhasil.

Jika terdapat informasi yang belum jelas, berhenti, lakukan investigasi, dan laporkan kepada pengguna sebelum melanjutkan.

---

## 11. CATATAN PROGRESS

### 30 Desember 2026 — Audit statis device tree

Metode: membaca file repo dan memeriksa prebuilt/kernel serta prebuilt/dtb.img. Tidak ada build dan tidak ada pengujian pada perangkat.

Temuan dari prebuilt (bukan dari perangkat fisik):

- Kernel prebuilt: 4.19.191-g6029d8e410c2-dirty, dikompilasi 30 Mei 2024. Perangkat baseline: gd60be27feac7-dirty, 24 September 2024. TIDAK COCOK.
- Tree dibuat dari firmware 240530V1262, bukan baseline 240924V1965.
- Platform: mt6768. TEE: Trustonic (versi 500).
- Panel di konfigurasi kernel: nt36528 (HX/MDT) dan td4160 (BOE). Panel unit ini BELUM TERVERIFIKASI.

Masalah yang harus diperbaiki:

1. Ganti kernel dan dtb dengan hasil ekstrak boot.img firmware 240924V1965.
2. Firmware touchscreen (NT36xxx noflash / OmniVision zeroflash) belum ada di ramdisk.
3. recovery.fstab: mount point "auto" ganda untuk SD card/USB OTG; flag slotselect dan enkripsi perlu diverifikasi.
4. mtk-plpath-utils.rc dan snapuserd.rc tidak di-import; binary mtk_plpath_utils tidak ada di PRODUCT_PACKAGES.
5. Dukungan dynamic partitions/fastbootd belum ada di device.mk.
6. Dekripsi data belum dikonfigurasi (flag TWRP crypto dan blob Trustonic tidak ada).
7. Produk masih omni_; untuk manifest twrp-12.1 harus twrp_.

Belum terverifikasi: ukuran partisi boot, dtb offset, daftar partisi by-name, filesystem system/vendor, tipe storage (eMMC/UFS), resolusi layar.

Langkah berikutnya: kumpulkan data ADB (read-only) dan boot.img stock 240924V1965.

### 30 Desember 2026 — Perbaikan awal di branch dev

Status: konfigurasi diubah, BELUM di-build dan BELUM diuji.

- Produk omni_ diganti twrp_ untuk manifest twrp-12.1 (masalah 7).
- device.mk: PRODUCT_USE_DYNAMIC_PARTITIONS dan fastbootd ditambahkan (masalah 5).
- recovery.fstab: SD card menjadi /external_sd, USB OTG menjadi /usb_otg (masalah 3, sebagian).

Masalah 1, 2, 4, dan 6 belum dikerjakan. Fingerprint di twrp_TECNO-LG6n.mk masih 240530V1262.

### 30 Desember 2026 — Verifikasi boot.img dan data ADB

Sumber: boot.img yang diberikan pengguna, output ADB dari pengguna.

Hasil dari boot.img:

- Kernel: 4.19.191-gd60be27feac7-dirty, 24 September 2024. COCOK dengan perangkat.
- Ramdisk melaporkan incremental 240924V1284, BUKAN 240924V1965. Asal perbedaan BELUM TERVERIFIKASI.
- Header v2, ukuran 33554432 byte, security patch 2024-09-05, board CY-LG6N-H6924.
- dtb identik dengan prebuilt/dtb.img yang sudah ada. dtb offset 0x0bc08000.

Hasil dari ADB:

- Storage eMMC (mmcblk0). Layar 720x1640. Enkripsi file-based (FBE).
- Partisi vendor_boot_a/b ada; isinya belum diperiksa.
- Firmware touch di /vendor/firmware: novatek_ts_fw.bin, hdl_firmware.img (panel yang dipakai belum dipastikan).

Perubahan di branch dev (BELUM di-build):

- BoardConfig.mk: --dtb_offset dan --board ditambahkan.
- Fingerprint diganti ke baseline 240924V1965.
- recovery.fstab: nama partisi dan slotselect disesuaikan dengan by-name.

Belum selesai:

- prebuilt/kernel di repo masih kernel lama; pengguna perlu mengunggah kernel baru ke dev.
  SHA256: 0afefef3cb92ce83045e2ba5064de2ad6c23854a5804d6286f1ca2715eceec6e
- Firmware touchscreen belum dimasukkan (masalah 2).
- Lokasi file .rc (masalah 4) dan dekripsi (masalah 6).

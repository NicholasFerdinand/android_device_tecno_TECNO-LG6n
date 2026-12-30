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

- OpenCode + DeepSeek sebagai Lead Developer & Project Architect.
- Claude sebagai Code Auditor & Technical Validator.
- Antigravity + Gemini Hydrogen sebagai Independent Final Reviewer.
- GitHub sebagai tempat penyimpanan source code.
- Ubuntu 24.04 sebagai lingkungan pengembangan.
- ADB dan Fastboot untuk pemeriksaan perangkat.

Pembagian tugas, batas kewenangan, dan alur kerja ketiga agen wajib mengikuti Protokol Multi-Agen pada Bagian 2.

Prioritas utama proyek adalah kompatibilitas perangkat, keamanan data, dan keselamatan proses booting.

Kecepatan pengembangan tidak boleh mengorbankan keamanan perangkat.

---

## 2. PROTOKOL MULTI-AGEN WAJIB

### 2.1 Tujuan dan Ruang Lingkup

Dokumen ini adalah sumber aturan utama pengembangan proyek TWRP TECNO LG6n.

Protokol multi-agen berlaku untuk seluruh pekerjaan teknis, termasuk analisis, perubahan kode dan konfigurasi, dokumentasi teknis, build, audit, simulasi, dan pengujian. Ketiga agen wajib membaca, memahami, dan mematuhi pembagian tugas, batas kewenangan, alur kerja, aturan keamanan, serta format laporan pada bagian ini.

Keberadaan protokol ini tidak berarti ketiga agen sudah saling terhubung, terkonfigurasi, atau telah melakukan audit. Setiap pekerjaan hanya boleh dinyatakan telah diaudit atau ditinjau apabila bukti pelaksanaannya tersedia.

### 2.2 Identitas dan Pembagian Tugas Agen

#### AGENT 1 — OpenCode + DeepSeek

**Role:** Lead Developer & Project Architect

**Tanggung jawab:**

- Merancang arsitektur proyek TWRP.
- Melakukan analisis awal perangkat.
- Mengembangkan dan mengimplementasikan device tree.
- Membuat dan mengelola konfigurasi build.
- Menulis serta memodifikasi kode.
- Menjalankan proses build dan menganalisis hasilnya.
- Menindaklanjuti temuan dari Claude dan Gemini.
- Menjaga dokumentasi teknis tetap diperbarui.

**Kewenangan:**

- Menjadi agen utama yang mengelola pengembangan.
- Melakukan perubahan kode sesuai kebutuhan.
- Mengatur struktur proyek.
- Tidak boleh mengklaim pengujian berhasil tanpa bukti nyata.

#### AGENT 2 — Claude

**Role:** Code Auditor & Technical Validator

**Tanggung jawab:**

- Memeriksa kode yang dibuat oleh DeepSeek.
- Menganalisis kesalahan konfigurasi dan implementasi.
- Memeriksa kompatibilitas device tree, kernel, recovery, dan partisi.
- Memeriksa log build.
- Mengidentifikasi bug dan potensi masalah.
- Memberikan rekomendasi perbaikan berdasarkan bukti teknis.
- Membantu memperbaiki kesalahan apabila diperlukan.

**Kewenangan:**

- Memiliki fokus utama pada audit dan validasi.
- Tidak boleh mengubah arsitektur utama tanpa alasan teknis.
- Harus menjelaskan setiap perubahan yang dilakukan.
- Tidak boleh menyatakan kode valid hanya berdasarkan asumsi.

#### AGENT 3 — Antigravity + Gemini Hydrogen

**Role:** Independent Final Reviewer

**Tanggung jawab:**

- Melakukan audit independen terhadap keseluruhan repository.
- Memeriksa hasil pekerjaan DeepSeek dan Claude.
- Memverifikasi konsistensi konfigurasi.
- Memeriksa apakah seluruh temuan sebelumnya telah diselesaikan.
- Mengidentifikasi kesalahan yang mungkin terlewat oleh dua agen sebelumnya.
- Memberikan penilaian akhir kesiapan proyek.

**Kewenangan:**

- Bertindak sebagai pemeriksa independen.
- Tidak boleh langsung mengubah kode tanpa kebutuhan yang jelas.
- Harus memberikan laporan temuan dan tingkat keparahannya.
- Tidak boleh memberikan status PASS jika masih terdapat masalah kritis yang belum diselesaikan.

### 2.3 Alur Kerja Wajib

Setiap pekerjaan teknis wajib mengikuti urutan berikut:

1. OpenCode + DeepSeek melakukan analisis, perencanaan, dan implementasi.
2. Claude melakukan audit terhadap hasil implementasi.
3. Temuan Claude dikirim kembali kepada DeepSeek untuk ditindaklanjuti.
4. DeepSeek mencatat perbaikan beserta buktinya, lalu Claude memverifikasi ulang perbaikan tersebut.
5. Antigravity + Gemini Hydrogen melakukan pemeriksaan akhir secara independen.
6. Jika Gemini menemukan masalah, proyek kembali ke tahap perbaikan. Temuan harus ditutup dengan bukti, lalu diaudit ulang oleh Claude dan diperiksa kembali oleh Gemini sebelum dapat dinyatakan selesai.
7. Proyek dinyatakan siap hanya jika seluruh pemeriksaan yang relevan telah memenuhi kriteria dan tidak ada temuan kritis yang masih terbuka. Penilaian akhir kesiapan proyek diberikan oleh Gemini.

Ketentuan pelaksanaan:

- Jangan melewati tahapan hanya untuk mempercepat pekerjaan.
- Setiap perpindahan tahap harus dapat ditelusuri melalui laporan agen, commit Git, log, atau bukti lain.
- Jika agen yang ditugaskan belum tersedia atau suatu tahap belum benar-benar dijalankan, pekerjaan tidak boleh dianggap telah diaudit atau ditinjau. Pekerjaan tersebut tidak boleh diberi status PASS; gunakan NEEDS REVISION sampai tahap yang kurang dilaksanakan dan didokumentasikan.
- Keberhasilan satu tahap tidak mengurangi kewajiban agen berikutnya untuk memeriksa ulang bukti secara independen.

### 2.4 Aturan Kolaborasi

- Ketiga agen wajib menggunakan spesifikasi perangkat dan dokumentasi repository sebagai sumber kebenaran.
- Jangan membuat asumsi mengenai hardware atau konfigurasi perangkat.
- Jangan menghapus atau mengganti konfigurasi penting tanpa alasan teknis.
- Setiap perubahan harus memiliki alasan yang jelas.
- Jangan melakukan perubahan pada file yang sama secara bersamaan. Gunakan branch atau worktree terpisah dan koordinasikan kepemilikan file apabila pekerjaan dilakukan bersamaan.
- Gunakan Git untuk mencatat perubahan dan memisahkan pekerjaan jika diperlukan.
- Jangan menganggap hasil kerja agen lain pasti benar.
- Semua temuan harus disertai bukti berupa kode, konfigurasi, log, hash, atau hasil pengujian.
- Jangan mengarang hasil pengujian.
- Bedakan secara eksplisit antara pengujian yang benar-benar dilakukan, simulasi, analisis statis, dan asumsi yang belum diverifikasi.
- Jika bukti belum mencukupi, gunakan status NEEDS REVISION, bukan PASS.

### 2.5 Keamanan Proyek

Karena proyek ini berkaitan dengan recovery Android:

- Jangan melakukan flashing atau modifikasi partisi perangkat secara otomatis.
- Jangan menjalankan perintah destruktif tanpa persetujuan eksplisit pengguna.
- Jangan menghapus backup, data, atau file penting.
- Jangan mengubah bootloader atau konfigurasi perangkat tanpa alasan dan persetujuan.
- Prioritaskan pemeriksaan statis dan build sebelum pengujian perangkat.
- Pastikan setiap artefak build dapat ditelusuri ke sumber dan konfigurasi yang digunakan, termasuk branch, commit, konfigurasi board, prebuilt, dan log build.
- Aturan keamanan perangkat yang lebih rinci wajib diikuti sebagaimana tercantum pada Bagian 6.

### 2.6 Format Laporan Setiap Agen

Setiap agen wajib menggunakan format laporan berikut:

```text
AGENT REPORT

Agent:
Role:
Task:

Files Inspected:
Files Modified:

Analysis:
Changes Made:

Tests Performed:
Test Evidence:

Issues Found:
Unverified Assumptions:

Final Status:
- PASS
- NEEDS REVISION
- FAILED
```

Ketentuan pengisian laporan:

- Pilih tepat satu status akhir dari tiga pilihan yang tersedia.
- Tulis "Tidak ada" apabila suatu field tidak memiliki isi. Jangan menghapus field dari format.
- `Files Inspected` dan `Files Modified` harus memuat path file yang benar-benar diperiksa atau diubah.
- `Tests Performed` harus membedakan pengujian nyata, simulasi, dan analisis statis.
- `Test Evidence` harus memuat bukti yang dapat diperiksa ulang, misalnya perintah, path file, hash, potongan log, atau exit code. Jika belum ada pengujian, nyatakan secara jujur.
- `Unverified Assumptions` harus mencantumkan asumsi yang belum diverifikasi atau menulis "Tidak ada" jika memang tidak ada.
- `Final Status` hanya berlaku untuk lingkup tugas yang dinyatakan pada field `Task`.

### 2.7 Status Pekerjaan dan Status Proyek

Gunakan tiga status utama untuk penilaian pekerjaan dalam laporan agen:

- **PASS:** Pemeriksaan dalam lingkup tugas berhasil dan didukung bukti. PASS tidak berarti seluruh proyek siap atau perangkat sudah diuji.
- **NEEDS REVISION:** Masih terdapat masalah, temuan, atau kekurangan bukti yang perlu diperbaiki atau diverifikasi ulang.
- **FAILED:** Pemeriksaan gagal atau ditemukan masalah kritis.

Ketentuan:

- Jangan menyamakan keberhasilan kompilasi dengan keberhasilan recovery berjalan pada perangkat.
- Masalah kritis yang belum diselesaikan tidak boleh diberi status PASS.
- Status progres proyek pada Bagian 10 menggunakan istilah SELESAI, BERJALAN, SEBAGIAN, dan BELUM SELESAI. Istilah tersebut menunjukkan kemajuan proyek, bukan pengganti status penilaian agen.
- Setiap status harus disertai alasan dan bukti yang sesuai dengan format laporan pada Bagian 2.6.

---

## 3. SPESIFIKASI PERANGKAT YANG SUDAH TERVERIFIKASI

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

## 4. FIRMWARE UTAMA PROYEK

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

## 5. ATURAN WAJIB UNTUK AGEN AI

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

## 6. ATURAN KEAMANAN PROYEK DAN PERANGKAT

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

Jangan melakukan flashing atau modifikasi partisi perangkat secara otomatis.

Jangan menjalankan perintah ADB atau Fastboot yang bersifat destruktif tanpa persetujuan eksplisit pengguna.

Jangan menghapus backup, data, atau file penting.

Jangan mengubah bootloader atau konfigurasi perangkat tanpa alasan teknis yang jelas dan persetujuan eksplisit pengguna.

Jangan menganggap image dari firmware lain aman untuk di-flash.

Jangan menyarankan pengujian image recovery yang belum diverifikasi dengan langsung melakukan flashing ke perangkat.

Prioritaskan pemeriksaan statis dan build sebelum pengujian perangkat. Pemeriksaan non-destruktif dan persiapan backup juga wajib diutamakan.

Pastikan setiap artefak build dapat ditelusuri ke sumber dan konfigurasi yang digunakan, termasuk branch, commit, konfigurasi board, prebuilt, dan log build.

---

## 7. TAHAPAN PENGEMBANGAN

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

## 8. DOKUMENTASI PROYEK

Pertahankan dokumentasi berikut:

- AGENTS.md: Aturan utama proyek, Protokol Multi-Agen, dan catatan progress.
- README.md: Informasi dan panduan proyek.
- DEVICE_INFO.md: Spesifikasi perangkat yang telah diverifikasi.
- PARTITIONS.md: Informasi partisi yang telah diverifikasi.
- COMPATIBILITY.md: Catatan kompatibilitas firmware.
- BUILD_LOG.md: Riwayat build dan hasilnya.
- CHANGELOG.md: Riwayat perubahan konfigurasi.
- KNOWN_ISSUES.md: Daftar masalah yang belum terselesaikan.

Setiap temuan teknis penting harus mencantumkan sumber atau metode verifikasinya.

---

## 9. PRINSIP KERJA UMUM SEMUA AGEN

Semua agen AI harus bekerja layaknya seorang pengembang Android custom recovery.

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

## 10. STATUS PROYEK SAAT INI

Identifikasi Perangkat: SELESAI

Identifikasi Firmware Baseline: SELESAI

Pengumpulan Informasi ADB: SELESAI

Audit Kompatibilitas Device Tree: BERJALAN (audit statis selesai 30 Desember 2026, lihat bagian 12)

Verifikasi Kernel Source: BELUM SELESAI (prebuilt kernel sudah diverifikasi cocok dengan boot.img stok)

Verifikasi Vendor Blobs: BELUM SELESAI

Verifikasi Layout Partisi: SEBAGIAN (nama partisi cocok dengan ADB; ukuran super/grup berasal dari laporan scatter dan super_empty.img, belum diverifikasi ulang)

Persiapan Lingkungan Build TWRP: BELUM SELESAI

Build Recovery Pertama: BELUM SELESAI

Pengujian Perangkat Fisik: BELUM SELESAI

Agen AI harus memperbarui status proyek berdasarkan hasil pekerjaan yang benar-benar dilakukan, bukan berdasarkan asumsi.

---

## 11. TUJUAN AKHIR PROYEK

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

## 12. CATATAN PROGRESS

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

- Produk omni_ diganti twrp_ (masalah 7).
- device.mk: PRODUCT_USE_DYNAMIC_PARTITIONS dan fastbootd (masalah 5).
- recovery.fstab: /external_sd dan /usb_otg (masalah 3, sebagian).

### 30 Desember 2026 — Verifikasi boot.img dan data ADB

- boot.img pengguna: kernel cocok dengan perangkat, header v2, 33554432 byte, board CY-LG6N-H6924, dtb offset 0x0bc08000.
- Ramdisk boot.img melaporkan incremental 240924V1284, BUKAN 240924V1965. BELUM TERVERIFIKASI.
- ADB: eMMC, layar 720x1640, FBE, ada vendor_boot_a/b.
- BoardConfig.mk, fingerprint, dan recovery.fstab disesuaikan.

### 30 Desember 2026 - Verifikasi kernel prebuilt dan perbaikan konfigurasi di branch dev

Oleh: DeepSeek OpenCode

Metode: membandingkan prebuilt/kernel dengan boot.img stok, membaca scatter dan metadata super_empty.img, lalu memperbaiki konfigurasi statis. BELUM ada build dan pengujian pada perangkat.

- prebuilt/kernel di branch dev identik dengan kernel boot.img stok: SHA256 0afefef3cb92ce83045e2ba5064de2ad6c23854a5804d6286f1ca2715eceec6e, Linux 4.19.191-gd60be27feac7-dirty. prebuilt/dtb.img juga identik dengan stok.
- BoardConfig.mk: BOARD_SUPER_PARTITION_SIZE menjadi 8825454592 dan grup diganti menjadi main dengan BOARD_MAIN_SIZE 8823357440 sesuai metadata stok. Tipe filesystem system/vendor/product/system_ext diset erofs dan userdata f2fs. TARGET_CPU_VARIANT_RUNTIME arm64 menjadi cortex-a75. Ditambahkan TARGET_OTA_ASSERT_DEVICE, TW_INCLUDE_FASTBOOTD, dan TW_HAS_NO_RECOVERY_PARTITION.
- device.mk: PRODUCT_SHIPPING_API_LEVEL dan PRODUCT_TARGET_VNDK_VERSION diset 31; FILESYSTEM_TYPE_system menjadi erofs.
- recovery.fstab: ditambahkan partisi /vendor_boot dengan slotselect.

Belum selesai:

- Dekripsi FBE: flag TWRP crypto, blob Trustonic/keymaster/gatekeeper, dan flag enkripsi di fstab.
- Verifikasi touchscreen dan panel (firmware touchscreen sudah ditambahkan pada catatan berikutnya).
- mtk-plpath-utils.rc dan snapuserd.rc belum di-import; binary mtk_plpath_utils belum tersedia.
- Build recovery dan pengujian fisik.

### 30 Desember 2026 - Dukungan touchscreen dari tree Goku048

Oleh: DeepSeek OpenCode

Metode: menyalin file touchscreen dari repo Goku048/twrp_tecno_pova-neo-2 (commit 5c2dee4) ke branch dev. BELUM ada build dan pengujian pada perangkat.

- recovery/root/vendor/firmware/novatek_ts_fw.bin (139264 byte, SHA256 3f54c46c5d0116082bfcc9f9f040fc745eedd7efe5fd5502887d7b46c619ac93)
- recovery/root/vendor/firmware/novatek_ts_mp.bin (139264 byte, SHA256 724620210d3ea8c20b63404fc3b125fad2abe03ff14571ac9103aa6319bf00fd)
- recovery/root/system/etc/ueventd.rc dan recovery/root/vendor/etc/ueventd.rc, termasuk firmware_directories untuk /vendor/firmware dan izin /dev/input serta /dev/touch.
- BoardConfig.mk sudah memakai TW_INPUT_BLACKLIST := "hbtp_vm" untuk mengecualikan input virtual.

Status: file touch sudah ada di tree; fungsi touchscreen belum diverifikasi di perangkat.

### 30 Desember 2026 — Review commit DeepSeek

Metode: review diff statis. Tidak ada build.

- Hash kernel cocok dengan boot.img.
- Firmware touch berasal dari tree pihak ketiga; belum dicocokkan dengan file di perangkat.
- hdl_firmware.img (kemungkinan untuk panel TD4160) belum ada.
- Catatan progres sempat terpisah antara branch default dan dev; digabung di dev. Mulai sekarang catat di dev.

Langkah berikutnya: cocokkan SHA256 firmware touch dengan perangkat, lalu build pertama (tanpa flash).

### 30 Desember 2026 - Simulasi pengujian statis branch dev

Oleh: DeepSeek OpenCode

Metode: simulasi tanpa build Android dan tanpa perangkat fisik. Pemeriksaan mencakup prebuilt kernel/dtb terhadap boot.img stok, header boot hasil simulasi dari BoardConfig, ukuran dan grup dynamic partition terhadap super_empty.img, recovery.fstab terhadap scatter, overlay recovery/root ke ramdisk, serta estimasi ukuran boot image memakai ramdisk TWRP lama sebagai proxy.

Hasil: 79 PASS, 9 WARN, 0 FAIL.

Lulus utama:

- prebuilt/kernel dan prebuilt/dtb.img identik dengan stok; header hasil simulasi (kernel_addr, ramdisk_addr, tags_addr, dtb_addr, pagesize, header_version, board, cmdline) cocok dengan boot.img stok.
- BOARD_SUPER_PARTITION_SIZE, grup main, BOARD_MAIN_SIZE, dan daftar partisi cocok dengan metadata super_empty.img.
- seluruh 32 partisi by-name di recovery.fstab ditemukan di scatter dan semua entri slotselect memiliki pasangan _a/_b; tidak ada mount point ganda; /vendor_boot tersedia.
- overlay recovery/root menghasilkan path ramdisk /vendor/firmware/novatek_ts_fw.bin, /vendor/firmware/novatek_ts_mp.bin, /system/etc/ueventd.rc, /vendor/etc/ueventd.rc, dan /init.recovery.mt6768.rc dengan konten sesuai; firmware_directories dan izin /dev/touch ada.
- estimasi ukuran boot image 32.972.800 byte, masih di bawah BOARD_BOOTIMAGE_PARTITION_SIZE 33.554.432 byte dengan sisa 581.632 byte (ramdisk proxy dari TWRP lama).
- PRODUCT_SHIPPING_API_LEVEL/VNDK 31, produk twrp_, fastbootd, dan TW_HAS_NO_RECOVERY_PARTITION terkonfigurasi.

Peringatan:

- Dekripsi FBE belum dikonfigurasi: TW_INCLUDE_CRYPTO dan flag enkripsi di recovery.fstab belum ada.
- Entri /external_sd dan /usb_otg masih memakai path sysfs; perlu diuji di perangkat.
- Binary mtk_plpath_utils belum ada di PRODUCT_PACKAGES; mtk-plpath-utils.rc dan snapuserd.rc belum di-import.
- PRIVATE_BUILD_DESC masih 623954 dan proprietary-files.txt untuk extract-files.sh tidak ada.

Batasan: hasil ini hanya simulasi statis/packaging, bukan bukti boot, touch, MTP, atau dekripsi berhasil di perangkat.

### 30 Desember 2026 — Pembaruan AGENTS.md: Protokol Multi-Agen

Oleh: DeepSeek OpenCode

Metode: memeriksa struktur repository, membaca AGENTS.md yang sudah ada, README.md, BoardConfig.mk, device.mk, recovery.fstab, twrp_TECNO-LG6n.mk, init.recovery.mt6768.rc, serta catatan progress. Tidak ada build atau pengujian perangkat. Tidak ada perubahan pada kode atau konfigurasi perangkat.

- Menambahkan Bagian 2 — Protokol Multi-Agen Wajib: identitas dan kewenangan OpenCode + DeepSeek, Claude, dan Antigravity + Gemini Hydrogen; alur kerja tujuh tahap; aturan kolaborasi; keamanan proyek; format AGENT REPORT; status PASS/NEEDS REVISION/FAILED.
- Memperbarui daftar metode pengembangan, aturan keamanan proyek, dokumentasi proyek, dan penomoran bagian.
- Seluruh aturan teknis, informasi perangkat, serta catatan progress sebelumnya dipertahankan.
- Protokol ini belum diaudit Claude atau ditinjau Gemini; dokumen ini tidak berarti ketiga agen sudah terhubung atau terkonfigurasi.

Status: pembaruan dokumentasi selesai; kesiapan proyek tetap mengikuti status pada Bagian 10 dan belum ada perubahan tahap build/pengujian.

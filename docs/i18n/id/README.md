# ZagoSheetsWin

<details>
<summary>🌐 Bahasa dokumentasi · Pilih bahasa</summary>

- [EN - English](../../../README.md)
- [ZH - 中文 / Chinese (Simplified) (zh)](../zh/README.md)
- [HI - हिन्दी / Hindi (hi)](../hi/README.md)
- [ES - Español / Spanish (es)](../es/README.md)
- [AR - العربية / Arabic (ar)](../ar/README.md)
- [FR - Français / French (fr)](../fr/README.md)
- [BN - বাংলা / Bengali (bn)](../bn/README.md)
- [PT - Português / Portuguese (pt)](../pt/README.md)
- **ID - Bahasa Indonesia / Indonesian (id)** — halaman ini
- [UR - اردو / Urdu (ur)](../ur/README.md)
- [RU - Русский / Russian (ru)](../ru/README.md)
- [DE - Deutsch / German (de)](../de/README.md)
- [JA - 日本語 / Japanese (ja)](../ja/README.md)
- [VI - Tiếng Việt / Vietnamese (vi)](../vi/README.md)
- [TR - Türkçe / Turkish (tr)](../tr/README.md)
- [KO - 한국어 / Korean (ko)](../ko/README.md)
- [IT - Italiano / Italian (it)](../it/README.md)
- [TH - ไทย / Thai (th)](../th/README.md)
- [TL - Filipino](../fil/README.md)
- [MS - Bahasa Melayu / Malay (ms)](../ms/README.md)
- [SW - Kiswahili / Swahili (sw)](../sw/README.md)
- [PCM - Nigerian Pidgin](../pcm/README.md)
- [MR - मराठी / Marathi (mr)](../mr/README.md)
- [TE - తెలుగు / Telugu (te)](../te/README.md)
- [HA - Hausa](../ha/README.md)
- [PA - ਪੰਜਾਬੀ / Punjabi (pa)](../pa/README.md)
- [TA - தமிழ் / Tamil (ta)](../ta/README.md)
- [YUE - 粵語 / Cantonese (yue)](../yue/README.md)
- [FA - فارسی / Persian (fa)](../fa/README.md)
- [AM - አማርኛ / Amharic (am)](../am/README.md)
- [JV - Basa Jawa / Javanese (jv)](../jv/README.md)
- [GU - ગુજરાતી / Gujarati (gu)](../gu/README.md)
- [KN - ಕನ್ನಡ / Kannada (kn)](../kn/README.md)
- [YO - Yorùbá / Yoruba (yo)](../yo/README.md)
- [BHO - भोजपुरी / Bhojpuri (bho)](../bho/README.md)
- [PS - پښتو / Pashto (ps)](../ps/README.md)
- [OR - ଓଡ଼ିଆ / Odia (or)](../or/README.md)
- [MY - မြန်မာဘာသာ / Burmese (my)](../my/README.md)
- [ML - മലയാളം / Malayalam (ml)](../ml/README.md)
- [PL - Polski / Polish (pl)](../pl/README.md)
- [SU - Basa Sunda / Sundanese (su)](../su/README.md)
- [MAI - मैथिली / Maithili (mai)](../mai/README.md)
- [UK - Українська / Ukrainian (uk)](../uk/README.md)
- [OM - Afaan Oromoo / Oromo (om)](../om/README.md)
- [UZ - Oʻzbekcha / Uzbek (uz)](../uz/README.md)
- [SD - سنڌي / Sindhi (sd)](../sd/README.md)
- [NE - नेपाली / Nepali (ne)](../ne/README.md)
- [IG - Igbo](../ig/README.md)
- [AZ - Azərbaycanca / Azerbaijani (az)](../az/README.md)
- [NL - Nederlands / Dutch (nl)](../nl/README.md)
- [GN - Avañe’ẽ / Guarani (gn)](../gn/README.md)

</details>

**Buka file spreadsheet lokal di Google Spreadsheet dari Windows.** ZagoSheetsWin adalah aplikasi Windows gratis dan sumber terbuka yang dikembangkan oleh **Zagotools** dan berasal dari [Open in Google](https://github.com/SwatiK425/open-in-google).

**Status: rilis stabil 1.0.0 — [diterbitkan di GitHub Releases](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0).** Aplikasi yang dirilis mempertahankan perilaku fungsional versi dasar akhir 0.9.48. Tag rilis menunjuk ke commit `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`. [Catatan rilis](../../RELEASE_1_0.md) dan [dokumentasi teknis terkini](../../README.md) menjelaskan versi yang diterbitkan.

> README bahasa Indonesia ini diselaraskan dengan dokumentasi bahasa Inggris dan Portugis Brasil versi 1.0.0. Halaman bahasa lain mungkin masih berisi catatan historis; periksa keterangan versi pada setiap halaman. Ketersediaan 51 bahasa antarmuka tidak berarti semua terjemahan telah ditinjau secara editorial oleh penutur asli.

## Cara kerja

Setelah akun Google diotorisasi dan jenis file yang didukung dikaitkan di Windows, buka spreadsheet melalui aplikasi atau klik dua kali file:

1. ZagoSheetsWin memvalidasi file lokal dan membuat cadangan yang dapat dipulihkan.
2. Aplikasi mengimpor dan mengonversi file melalui API resmi Google Drive menjadi dokumen Google Spreadsheet asli.
3. Jika penggantian diizinkan dan terverifikasi, aplikasi membuat pintasan Internet `.url` **di folder asal** dan memindahkan file asli dari lokasi tersebut. Cadangan yang dapat dipulihkan tetap berada di penyimpanan lokal privat aplikasi.
4. Browser membuka dokumen Google Spreadsheet. Selanjutnya, membuka pintasan yang sama langsung menuju dokumen jarak jauh tanpa unggahan ulang.

Penggantian bergantung pada **preferensi pengguna dan pemeriksaan keamanan**. Untuk **CSV/TSV**, perbedaan nilai sel yang diekspor Google **menghalangi penggantian**. Untuk **XLS/ODS dan konversi nonteks lain yang didukung**, kesetiaan penuh terhadap spreadsheet asli tidak dijamin: jika pemeriksaan integritas dan dokumen jarak jauh yang diperlukan berhasil, rumus, nilai, atau fitur kompleks yang kesetaraannya tidak dapat dibuktikan dapat dikonversi dan file asli tetap dapat diganti dengan pintasan. **Cadangan lokal terverifikasi** memungkinkan pemulihan byte asli. **Periksa hasilnya di Google Spreadsheet**, khususnya XLS atau ODS. Pilih **Impor sebagai salinan** sebelum membuka file jika ingin mempertahankan file asli di tempatnya. Perlindungan sinkronisasi/jaringan atau kegagalan validasi fatal tetap dapat mempertahankan sumber atau memblokir operasi. Atribut **hanya baca** Windows dapat mencegah penghapusan file dari lokasi asal: aplikasi melaporkan kesalahan dan mempertahankan sumber serta cadangan yang ada.

**Tidak ada sinkronisasi dua arah**: perubahan daring berikutnya tidak ditulis kembali ke file Excel/ODS/CSV/TSV asli maupun cadangan awalnya. ZagoSheetsWin tidak menimpa dokumen Google Spreadsheet jarak jauh secara diam-diam setelah file lokal berubah.

## Format spreadsheet yang didukung

| Masukan | Perilaku saat ini | Batasan penting |
|---|---|---|
| `.xlsx` | Impor asli ke Sheets; file lokal yang memenuhi syarat dapat diganti dengan pintasan | VBA/makro tidak didukung; impor asli tidak menjamin kesetaraan visual atau fungsional |
| `.xls` | Excel biner dikonversi secara lokal ke XLSX; beberapa ekspor HTML bernama `.xls` dibaca sebagai tabel | Sebagian rumus, nilai, dan fitur lanjutan dapat berubah; impor yang berhasil dapat mengganti file asli; gunakan cadangan untuk memulihkan byte asli; VBA/makro tidak dipertahankan |
| `.ods` | Paket OpenDocument asli diperiksa dan diimpor menggunakan byte ODS asli; sel kosong berulang di bagian akhir ditangani tanpa memperluasnya dalam memori | Rumus kompleks, tanggal, gaya dan penggabungan sel dapat berubah meskipun penggantian berhasil; file tidak valid atau HTML yang diubah namanya menjadi `.ods` ditolak; validasi menyeluruh dengan Google nyata masih tertunda |
| `.csv` | Parser ketat v4 dengan koma, titik koma, TAB, pipa, petunjuk `sep=` pada baris pertama, teks satu kolom/tanpa tajuk dan sel literal | Ambiguitas nyata memicu pilihan kontekstual dan pratinjau; tanda kutip tidak aman/lebar tidak teratur ditolak; nilai yang diekspor dari dokumen jarak jauh harus cocok agar penggantian diizinkan |
| `.tsv` | Impor teks dengan bidang bertanda kutip/multibaris serta interpretasi berversi | TSV satu kolom dapat valid; ketidakcocokan nilai yang dikonfirmasi memblokir penggantian; sesi jarak jauh lama mempertahankan parser dan muatan unggahannya |

Batas masukan tetap **20 MiB** (muatan unggahan yang dinormalisasi juga harus mematuhinya). Untuk **impor CSV/TSV v4 baru**, batasnya **100.000 rekaman logis, 2.000.000 sel dan 1.000 kolom**; v1/v2 memiliki batas lebih kecil, sedangkan v3/v4 berbagi batas baris dan sel saat ini dengan mempertahankan aturan interpretasi dan muatan masing-masing. Format lain tetap memiliki batas **50.000 baris / 500.000 sel** jika berlaku. Batas teks per bidang adalah **32.767 karakter**. Khusus verifikasi teks, batas XML/paket lebih tinggi (128 MiB per XML lembar kerja; 160 MiB paket yang diekstrak), bukan untuk XLS/ODS/XLSX secara umum. Keberhasilan impor **bukan** jaminan kesetaraan visual/fungsional penuh. Lihat [format dan batasan](../../FORMATS_AND_LIMITS.md).

## Perilaku impor, pemulihan dan antarmuka saat ini

**Impor teks (0.9.36–0.9.41):** CSV/TSV mendukung koma, titik koma, TAB, pipa, penanganan tanda kutip dan multibaris yang tepat, masukan satu kolom/tanpa tajuk, petunjuk opsional `sep=` pada baris pertama, pilihan kontekstual dengan pratinjau tiga baris untuk pemisah yang benar-benar ambigu, serta fallback terbatas ke Windows-1252. Interpretasi dan muatan unggahan memiliki versi per operasi; **impor jarak jauh yang ada tidak pernah diinterpretasikan ulang secara diam-diam**. Impor CSV/TSV baru dapat berisi hingga **100.000 rekaman logis dan 2.000.000 sel**, dengan tunduk pada batas ukuran dan batas lainnya. **Untuk CSV/TSV, ketidakcocokan nilai hasil ekspor Google memblokir penggantian**; perbedaan kesetiaan pada XLS/ODS kompleks tetap menjadi peringatan sesuai kebijakan terpisah 0.9.33.

**Perbaikan eksplisit (0.9.36):** Dari **Cadangan → Tindakan lainnya → Impor ulang ke dokumen baru**, pilih interpretasi CSV/TSV yang sebelumnya salah dibaca. Aplikasi membaca cadangan asli terverifikasi dan membuat dokumen Google Spreadsheet **terpisah**. Dokumen lama, pintasannya dan operasi asli tetap utuh. Cadangan asli harus tersedia untuk perbaikan.

**Penanganan kegagalan (0.9.36–0.9.39):** Pesan kesalahan tetap terlihat setelah jendela diminimalkan/dipulihkan; kemajuan yang terlambat tidak menimpa kegagalan akhir; diagnostik membedakan percobaan saat ini dari seluruh riwayat. Sumber yang tidak valid secara permanen tidak dicoba ulang otomatis. Ambiguitas pemisah yang nyata menampilkan tindakan **Pilih pemisah** dan pratinjau. Penyelesaian unggahan jarak jauh yang tidak pasti direkonsiliasi melalui penanda operasi **yang ada**, bukan dibuat ulang tanpa verifikasi; pintasan yang hilang dapat diperbaiki dengan aman dari jurnal operasi tanpa mengunggah ulang.

**Kebijakan cadangan (0.9.43):** **Pembersihan hanya manual.** Cadangan selesai yang kedaluwarsa atau memenuhi syarat penghapusan berdasarkan kuota tidak dihapus otomatis; aplikasi tidak lagi menunggu impor lain membebaskan kapasitas. Jika snapshot akan melampaui kuota, operasi segera gagal, mempertahankan file asli dan mengarahkan pengguna ke **Cadangan** untuk membebaskan ruang yang memenuhi syarat. **Bersihkan yang kedaluwarsa** menggunakan masa retensi yang ditetapkan; memilih dan menghapus cadangan selesai adalah tindakan eksplisit pengguna. Cadangan tertunda/belum terverifikasi tetap terlindungi. Retensi dan kuota disimpan otomatis; **tidak ada tombol pembersihan otomatis**. File sumber berbeda masih dapat diimpor secara paralel (tanpa antrean global atau batas jumlah file).

**Keandalan dan memori (0.9.43):** Unggahan snapshot memakai satu buffer berukuran tepat, bukan dua salinan penuh dalam memori. Konfirmasi jarak jauh hanya mencatat kode status HTTP numerik; pembuatan yang tidak pasti diperiksa ulang melalui penanda operasi yang ada **tanpa membuat dokumen/sesi lain**. Folder akun Google yang ada divalidasi tanpa permintaan GET berulang yang tidak perlu. Kesalahan kekurangan memori menghindari diagnostik mahal dan menawarkan **Tutup**. Ukuran jendela utama tetap, dapat diminimalkan tetapi tidak dapat dimaksimalkan atau diubah ukurannya. Ukuran awal area klien pada 1.0.0 adalah **540 × 190 px**, sebelum penyesuaian DPI dan tinggi terkait bahasa.

**Ikon konsisten (0.9.37):** Aplikasi, penginstal, jendela asli, asosiasi file dan pintasan `.url` menggunakan ikon spreadsheet yang sama. Logo Zagotools dan atribusi MIT proyek asal tidak berubah.

## Peningkatan fungsional dari 0.9.44–0.9.48

**Operasi tertunda (0.9.44):** Cadangan yang belum selesai tetap terlihat sebagai **tertunda**. Pada **pembukaan independen berikutnya**, jika operasi sebelumnya telah dilanjutkan/direkonsiliasi dengan aman dan dokumen Google dipastikan tidak ada, impor baru dapat dimulai sambil mempertahankan cadangan, asosiasi jarak jauh dan riwayat sebelumnya. Ini tidak berlaku untuk pembukaan bersamaan, pemeriksaan jarak jauh yang ambigu/gagal, atau percobaan ulang dalam pembukaan yang sama. Status tertunda bukan bukti bahwa byte asli boleh dibuang.

**Antarmuka Windows yang didesain ulang (0.9.45–0.9.47):** Tajuk visual konsisten, penyelarasan kontrol, pengaturan, opsi lanjutan, panduan penggunaan pertama, Tentang/Lisensi dan kartu cadangan. Bilah sisi pemulihan memuat bagian independen yang awalnya diciutkan: **Pengaturan**, **Ruang terpakai** dan **Tips**. Kotak centang mencerminkan baris yang benar-benar dipilih; metrik penyimpanan menunjukkan data nyata tanpa mengubah kebijakan kuota. Penyempurnaan teks 0.9.47 menggunakan **85 string dalam 51 bahasa yang sudah ada** dari CSV yang disetujui; tidak ada bahasa ditambah atau dihapus. Panduan penggunaan pertama tetap tiga langkah.

**Penyesuaian antarmuka akhir (0.9.48):** Dimensi pemilih bahasa penginstal dan panel samping bermerek, lebar bilah sisi cadangan dan batas indikator ruang, teks *isi* lebih kecil (judul tetap), penyelarasan vertikal tombol serta pembungkusan teks kesalahan dalam bahasa lokal. **Pilih semua / Hapus pilihan** menggunakan batch antarmuka asli berisi 32 item dengan indikator berputar sementara, tanpa mengubah kelayakan penghapusan. Kontrol pemilihan tajuk yang redundan dihapus, kotak centang tiap baris dipertahankan. Penyempurnaan akhir menyelaraskan ikon folder beranda, mengatur pembungkusan panah **Tindakan lainnya** dan menebalkan awalan ringkasan pemulihan serta tips pintasan. Hotfix RTL saat ini mempertahankan margin fisik Beranda/Pengaturan pada tata letak tercermin; tidak mengubah pemrosesan file.

**Cakupan dan validasi:** 1.0.0 yang diterbitkan berdasarkan 0.9.48, termasuk [hotfix RTL yang disetujui](../../implementation/rtl-insets-20261024.md). [Local core #40164076301](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301) dan [distribusi terlindungi #40164076287](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287) berhasil pada commit rilis (percobaan kedua build terlindungi). Catatan rilis menyebut 407 pengujian lulus dan 1 tidak dijalankan; CI luring dan penerimaan yang dicatat pemelihara tidak membuktikan semua skenario konversi/pemulihan Google nyata. Lihat [status rilis](../../RELEASE_STATUS.md).

## Instalasi dan penggunaan pertama

1. Unduh `ZagoSheetsWin-Setup-win-x64.exe` dari [rilis resmi 1.0.0](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0), beserta `SHA256SUMS.txt` dan `build-info.json`. Verifikasi SHA-256 yang diterbitkan dan metadata build. Build terlindungi resmi adalah [run 40164076287, percobaan 2](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287). Penginstal **tidak ditandatangani dengan Authenticode**; peringatan penerbit tidak dikenal atau reputasi mungkin muncul. Checksum mengidentifikasi byte terhadap referensi yang diterbitkan, bukan identitas penerbit atau ketiadaan malware. Jangan nonaktifkan fitur keamanan Windows; selidiki deteksi malware eksplisit secara terpisah.
2. Jalankan `ZagoSheetsWin-Setup-win-x64.exe` pada Windows 11 x64. Instalasi per pengguna; tidak perlu mengedit asosiasi default Windows secara manual.
3. Selesaikan panduan penggunaan pertama tiga halaman, termasuk otorisasi Google lewat browser. Build distribusi biasa dengan konfigurasi OAuth desktop bawaan tidak memerlukan proyek Google Cloud sendiri.
4. Gunakan **Pengaturan Windows → Aplikasi → Aplikasi default** untuk memilih ZagoSheetsWin bagi ekstensi yang ingin dibuka dengan klik dua kali. Aplikasi mendaftarkan diri sebagai pilihan, tidak mengubah default secara diam-diam.
5. Mulai dengan spreadsheet uji yang boleh dibuang dan periksa dokumen Sheets, pintasan lokal, cadangan dan pemulihan.

Aplikasi memiliki tutorial asli empat halaman yang terpisah dari panduan penggunaan pertama tiga halaman. Tombol **Bantuan** di beranda membuka URL Zagotools sesuai bahasa; **ketersediaan halaman web tersebut belum diverifikasi**. Gunakan panduan berversi di GitHub untuk instruksi yang dapat diandalkan. Tampilan default adalah **tema terang**; tema gelap dapat dipilih.

Untuk prosedur terkini, gunakan [panduan pengguna](../../USER_GUIDE.md) dan [pemecahan masalah](../../TROUBLESHOOTING.md). **Jangan mengikuti `SETUP.md` untuk memasang aplikasi ini:** file tersebut mendokumentasikan alat PowerShell lama dari proyek asal.

## Cadangan dan pemulihan

Snapshot byte asli disimpan sebelum penggantian, termasuk setelah konversi dengan kesetiaan yang tidak pasti. Kebijakan default adalah **retensi 30 hari** dengan **kuota penyimpanan 200 MB**, dapat diatur hingga **1.000 MB (1 GB)**. **Tidak ada pembersihan otomatis pada 1.0.0** (kebijakan sejak 0.9.43): pengguna harus secara eksplisit memilih cadangan yang akan dihapus atau menjalankan **Bersihkan yang kedaluwarsa**. Ambang usia menentukan kelayakan tindakan manual tersebut, bukan penghapusan terjadwal. Tidak ada layanan latar belakang atau tombol rotasi kuota. Pengaturan retensi dan kuota **disimpan otomatis**. Kuota penuh **memblokir snapshot baru tanpa menghapus cadangan selesai atau mengubah file asli**, serta menawarkan petunjuk pembersihan manual. Daftar memiliki kolom **File, Tanggal, Ukuran, Status** yang dapat diurutkan dan kolom kotak centang sempit. **Kotak centang tiap baris mencerminkan pilihan asli** (termasuk Ctrl/Shift); tindakan massal menggunakan baris yang benar-benar dipilih. **Pilih semua** dan **Hapus pilihan** berjalan dalam batch singkat di thread antarmuka dengan indikator berputar sementara, tanpa mengubah kelayakan cadangan. Penghapusan cadangan terpilih memerlukan konfirmasi, dengan perlindungan lebih kuat untuk operasi tertunda. Setelah penggantian berhasil, aplikasi menampilkan konfirmasi lokal dengan tombol **Cadangan** dan opsi persisten **Jangan tampilkan lagi** (hanya satu konfirmasi pada satu waktu).

Dari **Cadangan/Pemulihan**, pengguna dapat memulihkan ke lokasi lokal baru, melanjutkan operasi yang ada sebagai salinan, menyelesaikan penggantian yang memenuhi syarat, dan mengekspor diagnostik yang telah difilter demi privasi. Jangan menghapus `%LOCALAPPDATA%\SheetsWindows` untuk pemecahan masalah: folder tersebut memuat status pemulihan. Penghapus instalasi sengaja mempertahankan status lokal dan dokumen Google.

## Google, keamanan dan privasi

Aplikasi menggunakan OAuth desktop dengan PKCE dan cakupan Google Drive `https://www.googleapis.com/auth/drive.file`. Token pengguna dilindungi secara lokal dengan Windows DPAPI. Isi spreadsheet dikirim langsung ke API Google, bukan melalui server Zagotools. File diagnostik tidak berisi isi sel, token OAuth atau pengenal akun Google. **Nama file** diagnostik yang disarankan dapat menyertakan nama dasar file lokal yang telah disanitasi: periksa nama sebelum membagikan.

Kode sumber tersedia di bawah **lisensi MIT**, dengan hak cipta dan atribusi Swati K / [Open in Google](https://github.com/SwatiK425/open-in-google) dipertahankan. Pustaka pihak ketiga mungkin memiliki ketentuan lisensi terpisah; lihat [LICENSE](../../../LICENSE), [ATTRIBUTION.md](../../../ATTRIBUTION.md), [NOTICE.md](../../../NOTICE.md) dan [pemberitahuan pihak ketiga](../../../third-party/NOTICE.md).

Privasi dan ketentuan: [Privasi](https://zagotools.top/legal.html#privacidade), [Ketentuan](https://zagotools.top/legal.html#termos), [Lisensi](https://zagotools.top/legal.html#licencas). URL bantuan web terintegrasi dalam aplikasi, tetapi **ketersediaan publiknya belum diverifikasi di sini**; sementara gunakan [indeks dokumentasi](../../README.md) berversi.

## Preferensi antarmuka saat ini

Opsi lanjutan memuat konfigurasi klien Google, folder/sinkronisasi dan persetujuan penggantian, serta preferensi penggantian khusus XLS. **Bagian pengaturan global Format dan Teks dihapus pada 0.9.32**; kelima format tetap didukung. Preferensi teks yang ada tetap tersedia untuk operasi lama, sedangkan **pemilih teks per impor yang baru pada 0.9.36** muncul jika ambiguitas memerlukan keputusan atau selama perbaikan eksplisit. Fitur ini tidak mengembalikan bagian pengaturan global yang dihapus.

## Bahasa dan aksesibilitas

Aplikasi Windows dan penginstal menyediakan **51 pilihan bahasa**, mengikuti urutan kanonis T51 di `i18n/locales.json`. Bahasa yang dipilih dipertahankan; pemilihan otomatis mengikuti preferensi Windows. Antarmuka mendukung tata letak kanan-ke-kiri untuk bahasa terkait, font fallback Windows, kontrol asli dan tema terang/gelap. Pengemasan lokalisasi dan pemeriksaan otomatis tidak menjamin kualitas editorial setiap terjemahan.

## Dokumentasi dan pengembangan proyek

- [Indeks dokumentasi: terkini dan historis](../../README.md)
- [Panduan pengguna](../../USER_GUIDE.md)
- [Arsitektur saat ini](../../ARCHITECTURE_CURRENT.md)
- [Rilis resmi 1.0 dan catatan penerimaan](../../RELEASE_1_0.md)
- [Status 1.0.0 saat ini, rilis dan bukti CI](../../RELEASE_STATUS.md)
- [Tinjauan impor alfa 0.9.36 dan cakupan pengujian terverifikasi](../../IMPORT_REVIEW_0936.md)
- [Implementasi 0.9.44–0.9.48 dan catatan penerimaan UI](../../implementation/final-ui-20261024.md), [pemetaan terjemahan 0.9.47](../../implementation/refinement-20261024.md), [regresi backend 0.9.43](../../REGRESSION_0943.md), dan [kesiapan rilis stabil](../../PRE_RELEASE_CHECKLIST.md)
- [Format dan batasan](../../FORMATS_AND_LIMITS.md)
- [Pemecahan masalah](../../TROUBLESHOOTING.md)
- [Daftar periksa kesiapan rilis stabil](../../PRE_RELEASE_CHECKLIST.md)
- [Catatan perubahan (rilis stabil dan tonggak historis)](../../../CHANGELOG.md)
- [Kontribusi](../../../CONTRIBUTING.md)
- [Riwayat pengembangan](../../HISTORY.md)

## Hubungan dengan Open in Google

Berdasarkan / berasal dari **[Open in Google](https://github.com/SwatiK425/open-in-google)** oleh **Swati K (SwatiK425)**. Referensi proyek asal yang diaudit adalah `124419b9ffce1f42c696ab9068fa9db6a4a9c199`. ZagoSheetsWin merupakan pengembangan independen dengan aplikasi Windows asli C#/.NET, jurnal pemulihan, penginstal dan integrasi Google Spreadsheet. Proyek asal tetap independen dan tidak digambarkan sebagai pihak yang mendukung fork ini.

---

**ZagoSheetsWin — Zagotools.** Perangkat lunak kecil untuk masalah nyata.

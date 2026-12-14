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
- [ID - Bahasa Indonesia / Indonesian (id)](../id/README.md)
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
- **MS - Bahasa Melayu / Malay (ms)** — halaman semasa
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

**Buka fail hamparan tempatan dalam Google Sheets dari Windows.** ZagoSheetsWin ialah aplikasi Windows percuma dan sumber terbuka yang dibangunkan oleh **Zagotools** dan diterbitkan daripada [Open in Google](https://github.com/SwatiK425/open-in-google).

**Status: keluaran stabil 1.0.0 — [diterbitkan di GitHub Releases](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0).** Aplikasi yang diterbitkan mengekalkan tingkah laku fungsi versi asas terakhir 0.9.48. Tag keluaran merujuk kepada komit `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`. [Rekod keluaran](../../RELEASE_1_0.md) dan [dokumentasi teknikal semasa](../../README.md) menerangkan versi yang diterbitkan.

> README bahasa Melayu ini diselaraskan dengan dokumentasi versi 1.0.0 dalam bahasa Inggeris dan Portugis Brazil. Halaman bahasa lain mungkin masih mengandungi maklumat terdahulu; semak notis versi pada setiap halaman. Ketersediaan 51 bahasa antara muka tidak bermakna semua terjemahan telah melalui semakan editorial oleh penutur asli.

## Cara ia berfungsi

Selepas akaun Google diberi kebenaran dan jenis fail yang disokong dikaitkan dengan aplikasi dalam Windows, buka hamparan melalui aplikasi atau klik dua kali pada fail:

1. ZagoSheetsWin mengesahkan fail tempatan dan mencipta sandaran yang boleh dipulihkan.
2. Aplikasi mengimport dan menukar fail melalui API Google Drive rasmi kepada dokumen dalam format asli Google Sheets.
3. Apabila penggantian dibenarkan dan disahkan, aplikasi mencipta pintasan Internet `.url` **dalam folder asal** dan mengeluarkan fail asal dari lokasi tersebut. Sandaran yang boleh dipulihkan kekal dalam storan tempatan peribadi aplikasi.
4. Pelayar membuka dokumen Google Sheets. Apabila pintasan yang sama dibuka kemudian, dokumen jauh dibuka secara langsung tanpa muat naik semula.

Penggantian bergantung pada **keutamaan pengguna dan pemeriksaan keselamatan**. Bagi **CSV/TSV**, perbezaan nilai sel yang dieksport oleh Google **menghalang penggantian**. Bagi **XLS/ODS dan penukaran bukan teks lain yang disokong**, kesetiaan penuh hamparan tidak dijamin: apabila pemeriksaan integriti dan dokumen jauh yang diperlukan berjaya, formula, nilai atau ciri kompleks yang kesetaraannya tidak dapat dibuktikan mungkin berubah semasa penukaran, dan fail asal masih boleh digantikan dengan pintasan. Gunakan **sandaran tempatan yang disahkan** untuk memulihkan bait asal. **Semak hasil dalam Google Sheets**, terutamanya untuk XLS atau ODS. Pilih **Import sebagai salinan** sebelum membuka fail jika anda mahu mengekalkan fail asal di tempatnya. Perlindungan penyegerakan/rangkaian atau kegagalan pengesahan yang serius masih boleh mengekalkan fail asal atau menyekat operasi. Atribut Windows **baca sahaja** boleh menghalang pengeluaran fail: aplikasi melaporkan ralat dan mengekalkan sumber serta sandaran sedia ada.

**Tiada penyegerakan dua hala**: suntingan dalam talian selepas itu tidak disalin semula ke fail Excel/ODS/CSV/TSV asal atau sandaran asalnya. ZagoSheetsWin tidak menulis ganti dokumen Google Sheets jauh secara senyap apabila fail tempatan berubah.

## Format hamparan yang disokong

| Input | Tingkah laku semasa | Had penting |
|---|---|---|
| `.xlsx` | Import ke format asli Sheets; fail tempatan yang layak boleh digantikan dengan pintasan | VBA/makro tidak disokong; import asli tidak menjamin kesetaraan visual atau fungsi |
| `.xls` | Excel binari ditukar kepada XLSX secara tempatan; sesetengah eksport HTML bernama `.xls` dibaca sebagai jadual | Sesetengah formula, nilai dan ciri lanjutan boleh berubah; import berjaya boleh menggantikan fail asal; gunakan sandaran untuk memulihkan bait asal; VBA/makro tidak dikekalkan |
| `.ods` | Pakej OpenDocument sebenar diperiksa dan diimport menggunakan bait ODS asal; sel kosong jarang di bahagian akhir dikendalikan tanpa dikembangkan dalam memori | Formula kompleks, tarikh, gaya dan sel bercantum boleh berubah walaupun penggantian berjaya; fail tidak sah atau HTML yang dinamakan semula sebagai `.ods` ditolak; pengesahan hujung ke hujung dengan Google sebenar masih belum selesai |
| `.csv` | Penghurai ketat v4 dengan koma, koma bertitik, TAB, garis menegak, petunjuk `sep=` pada baris pertama, teks satu lajur/tanpa pengepala dan nilai sel literal | Kekaburan sebenar mencetuskan pilihan mengikut konteks dan pratonton; petikan tidak selamat/lebar tidak seragam ditolak; nilai eksport jauh mesti sepadan untuk membenarkan penggantian |
| `.tsv` | Import teks dengan medan dalam tanda petikan/berbilang baris dan tafsiran mengikut versi | TSV satu lajur boleh sah; ketidakpadanan nilai yang disahkan menghalang penggantian; sesi jauh lama mengekalkan penghurai dan muatan muat naik masing-masing |

Had input fail kekal **20 MiB** (muatan muat naik yang dinormalkan juga mesti mematuhi had ini). Bagi **import CSV/TSV v4 baharu**, hadnya ialah **100,000 baris logik, 2,000,000 sel dan 1,000 lajur**; v1/v2 mengekalkan had yang lebih rendah, manakala v3 dan v4 berkongsi had baris/sel semasa tetapi mengekalkan peraturan tafsiran dan muatan masing-masing. Format lain mengekalkan had **50,000 baris / 500,000 sel** apabila berkenaan. Had medan teks ialah **32,767 aksara**. Hanya untuk pengesahan format teks, had XML/pakej lebih tinggi (128 MiB bagi setiap XML lembaran kerja; 160 MiB bagi pakej yang dikembangkan), bukan untuk XLS/ODS/XLSX secara umum. Import yang berjaya **tidak bermakna** kesetiaan visual atau fungsi sepenuhnya. Lihat [format dan had](../../FORMATS_AND_LIMITS.md).

## Tingkah laku import, pemulihan dan antara muka semasa

**Import teks (0.9.36–0.9.41):** CSV/TSV menyokong koma, koma bertitik, TAB, garis menegak, pengendalian tanda petikan dan medan berbilang baris yang tepat, input satu lajur/tanpa pengepala, petunjuk pilihan `sep=` pada baris pertama, pilihan mengikut konteks dengan pratonton tiga baris bagi pembatas yang benar-benar kabur, dan penggunaan Windows-1252 sebagai pilihan sandaran yang terhad. Tafsiran dan muatan muat naik mempunyai versi bagi setiap operasi; **import jauh sedia ada tidak pernah ditafsir semula secara senyap**. Import CSV/TSV baharu boleh mengandungi sehingga **100,000 baris logik dan 2,000,000 sel**, tertakluk pada had saiz input/muatan dan had lain. **Bagi CSV/TSV, ketidakpadanan nilai sel yang dieksport oleh Google menghalang penggantian**; perbezaan kesetiaan XLS/ODS kompleks kekal sebagai amaran di bawah dasar berasingan 0.9.33.

**Pembaikan secara eksplisit (0.9.36):** Daripada **Sandaran → Tindakan lain → Import semula ke dokumen baharu**, pilih tafsiran CSV/TSV yang sebelum ini tersalah baca. Aplikasi membaca sandaran asal yang disahkan dan mencipta dokumen Google Sheets **berasingan**. Dokumen lama, pintasannya dan operasi asal tidak berubah. Pembaikan memerlukan sandaran asal tersedia.

**Pengendalian kegagalan (0.9.36–0.9.39):** Mesej ralat kekal kelihatan selepas tetingkap diminimumkan/dipulihkan; kemajuan yang lewat tidak menulis ganti kegagalan muktamad, dan diagnostik membezakan percubaan daripada sejarah lengkap. Sumber yang tidak sah secara kekal tidak dicuba semula secara automatik. Kekaburan pembatas sebenar memaparkan tindakan **Pilih pemisah** yang diserlahkan dan pratonton. Penyelesaian muat naik jauh yang tidak pasti disemak menggunakan penanda operasi **sedia ada**, bukan dicipta semula tanpa pemeriksaan; pintasan yang hilang boleh dibaiki dengan selamat daripada jurnal operasi tanpa muat naik semula.

**Dasar sandaran (0.9.43):** **Pembersihan hanya dilakukan secara manual.** Sandaran lengkap yang tamat tempoh atau layak dipadam berdasarkan kuota tidak dialih keluar secara automatik; aplikasi juga tidak lagi menunggu import lain untuk membebaskan kapasiti sandaran. Jika petikan keadaan akan melebihi kuota, operasi segera gagal, mengekalkan fail asal dan mengarahkan pengguna ke **Sandaran** untuk membebaskan ruang yang layak. Tindakan **Bersihkan yang tamat tempoh** menggunakan tempoh penyimpanan yang dikonfigurasi; memilih dan memadam sandaran lengkap ialah tindakan eksplisit pengguna. Sandaran tertunda atau belum disahkan kekal dilindungi. Tempoh penyimpanan dan kuota disimpan secara automatik; **tiada suis pembersihan automatik**. Fail sumber berbeza masih boleh diimport serentak (tiada baris gilir import global atau had bilangan fail).

**Kebolehpercayaan dan memori (0.9.43):** Muat naik petikan keadaan menggunakan satu penimbal bersaiz tepat dan bukannya dua salinan penuh dalam memori. Pengesahan jauh merekodkan status HTTP berangka sahaja; penciptaan yang tidak pasti disemak semula melalui penanda operasi sedia ada **tanpa mencipta dokumen atau sesi lain**. Folder akaun Google sedia ada disahkan tanpa permintaan GET berlebihan. Pengecualian memori rendah mengelakkan diagnostik yang mahal dan menawarkan **Tutup**. Tetingkap utama bersaiz tetap, boleh diminimumkan tetapi tidak boleh dimaksimumkan atau diubah saiz. Saiz awal kawasan klien dalam 1.0.0 ialah **540 × 190 px**, sebelum pelarasan DPI dan ketinggian mengikut bahasa.

**Ikon seragam (0.9.37):** Aplikasi, pemasang, tetingkap asli, perkaitan fail dan pintasan `.url` menggunakan ikon hamparan yang sama. Logo Zagotools sedia ada dan penghargaan MIT projek asal tidak berubah.

## Penambahbaikan fungsi daripada 0.9.44–0.9.48

**Operasi tertunda (0.9.44):** Sandaran yang belum lengkap kekal dipaparkan sebagai **tertunda**. Pada **pembukaan bebas yang berikutnya**, apabila operasi sebelumnya telah disambung atau disemak dengan selamat dan dokumen Googlenya disahkan tidak wujud, import baharu boleh dimulakan sambil mengekalkan sandaran sebelumnya, perkaitan jauh dan sejarah. Ini tidak berlaku bagi pembukaan serentak, pemeriksaan jauh yang kabur/gagal atau percubaan semula dalam pembukaan yang sama. Status tertunda bukan bukti bahawa bait asal boleh dibuang.

**Antara muka Windows yang direka semula (0.9.45–0.9.47):** Tajuk visual yang konsisten, penjajaran kawalan, tetapan, pilihan lanjutan, bestari penggunaan pertama, Perihal/Lesen dan kad sandaran. Bar sisi pemulihan mengandungi bahagian bebas yang pada mulanya diruntuhkan: **Tetapan**, **Ruang digunakan** dan **Petua**. Kotak semak mencerminkan baris yang benar-benar dipilih; metrik storan mencerminkan data sebenar dan tidak mengubah dasar kuota. Penambahbaikan teks 0.9.47 menggunakan **85 rentetan dalam 51 bahasa sedia ada** daripada CSV yang diluluskan; tiada bahasa ditambah atau dibuang. Bestari penggunaan pertama kekal tiga langkah.

**Pelarasan akhir antara muka (0.9.48):** Dimensi pemilih bahasa pemasang dan panel sisi berjenama, lebar bar sisi sandaran dan sempadan meter storan, teks *isi* yang lebih kecil (tajuk tidak berubah), penjajaran menegak butang dan pemisahan baris mesej ralat setempat. **Pilih semua / Kosongkan pilihan** menggunakan kelompok antara muka asli sebanyak 32 item dengan penunjuk berputar sementara, tanpa mengubah item yang boleh dipadam. Kawalan pemilihan pengepala yang berlebihan dibuang sementara kotak semak setiap baris dikekalkan. Kemasan visual terakhir menjajarkan ikon folder halaman utama, melaraskan pemisahan baris anak panah **Tindakan lain** dan menebalkan awalan ringkasan pemulihan serta petua pintasan. Pembaikan RTL semasa mengekalkan jarak dalaman fizikal dalam susun atur cermin halaman utama/tetapan; pemprosesan fail tidak berubah.

**Skop dan pengesahan:** Versi 1.0.0 yang diterbitkan berasaskan 0.9.48, termasuk [pembaikan RTL yang diluluskan](../../implementation/rtl-insets-20261024.md). [Local core #40164076301](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301) dan [pengedaran terlindung #40164076287](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287) berjaya pada komit keluaran (percubaan kedua binaan terlindung). Rekod keluaran melaporkan 407 ujian lulus dan 1 tidak dijalankan; CI luar talian dan penerimaan yang direkodkan oleh penyelenggara tidak membuktikan semua senario penukaran atau pemulihan Google sebenar. Lihat [status keluaran](../../RELEASE_STATUS.md).

## Pemasangan dan penggunaan pertama

1. Muat turun `ZagoSheetsWin-Setup-win-x64.exe` daripada [keluaran rasmi 1.0.0](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0), bersama `SHA256SUMS.txt` dan `build-info.json`. Sahkan SHA-256 yang diterbitkan dan metadata binaan. Binaan terlindung rasmi ialah [pelaksanaan 40164076287, percubaan 2](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287). Pemasang **tidak ditandatangani dengan Authenticode**; amaran penerbit tidak diketahui atau reputasi mungkin muncul. Jumlah semak mengenal pasti bait berbanding rujukan yang diterbitkan, bukan identiti penerbit atau ketiadaan perisian hasad. Jangan nyahdayakan ciri keselamatan Windows; siasat pengesanan perisian hasad yang jelas secara berasingan.
2. Jalankan `ZagoSheetsWin-Setup-win-x64.exe` pada Windows 11 x64. Pemasangan adalah bagi setiap pengguna; tidak perlu menyunting perkaitan lalai Windows secara manual.
3. Lengkapkan pembantu penggunaan pertama tiga halaman, termasuk pemberian kebenaran Google melalui pelayar. Anda tidak perlu mencipta projek Google Cloud sendiri untuk binaan pengedaran biasa yang menyertakan konfigurasi OAuth desktop.
4. Gunakan **Tetapan Windows → Aplikasi → Aplikasi lalai** untuk memilih ZagoSheetsWin bagi sambungan fail disokong yang anda mahu buka dengan klik dua kali. Aplikasi mendaftar sebagai pilihan tetapi tidak mengubah tetapan lalai secara senyap.
5. Mulakan dengan hamparan ujian yang tidak penting dan sahkan dokumen Sheets yang dihasilkan, pintasan tempatan, sandaran dan pemulihan.

Aplikasi mempunyai tutorial asli empat halaman yang berasingan daripada pembantu penggunaan pertama tiga halaman. Butang **Bantuan** pada skrin utama membuka URL Zagotools mengikut bahasa; **ketersediaan halaman web itu belum disahkan**. Untuk arahan yang boleh dipercayai, gunakan panduan mengikut versi di GitHub. Penampilan lalai ialah **tema cerah**; tema gelap boleh dipilih.

Bagi prosedur semasa, rujuk [panduan pengguna](../../USER_GUIDE.md) dan [penyelesaian masalah](../../TROUBLESHOOTING.md). **Jangan ikut `SETUP.md` untuk memasang aplikasi ini:** fail itu mendokumenkan alat PowerShell lama projek asal.

## Sandaran dan pemulihan

Petikan keadaan bait asal disimpan sebelum penggantian, termasuk selepas penukaran yang kesetiaannya tidak pasti. Dasar lalai ialah **tempoh penyimpanan 30 hari** dengan **kuota storan 200 MB**, boleh dikonfigurasi sehingga **1,000 MB (1 GB)**. **Tiada pembersihan automatik dalam 1.0.0** (dasar diperkenalkan pada 0.9.43): pengguna mesti memilih secara eksplisit sandaran untuk dipadam atau menjalankan **Bersihkan yang tamat tempoh**. Ambang umur menentukan kelayakan tindakan manual tersebut, bukan pemadaman berjadual. Tiada perkhidmatan latar belakang atau suis putaran automatik mengikut kuota. Tetapan tempoh penyimpanan dan kuota **disimpan secara automatik**. Kuota penuh **menghalang petikan keadaan baharu tanpa memadam sandaran lengkap atau mengubah fail asal**, dan menawarkan panduan pembersihan manual. Senarai mempunyai lajur **Fail, Tarikh, Saiz, Status** yang boleh diisih dan lajur kotak semak yang sempit. **Kotak semak setiap baris mencerminkan pemilihan asli** (termasuk Ctrl/Shift); tindakan pukal menggunakan baris yang benar-benar dipilih. **Pilih semua** dan **Kosongkan pilihan** beroperasi dalam kelompok pendek pada bebenang UI dengan penunjuk berputar sementara, tanpa mengubah kelayakan sandaran. Pemadaman sandaran terpilih memerlukan pengesahan, dengan perlindungan lebih ketat bagi operasi tertunda. Selepas penggantian berjaya, aplikasi memaparkan pengesahan tempatan dengan butang **Sandaran** dan pilihan kekal **Jangan tunjuk lagi** (hanya satu pengesahan pada satu masa).

Daripada **Sandaran/Pemulihan**, pengguna boleh memulihkan ke destinasi tempatan baharu, meneruskan operasi sedia ada sebagai salinan, menyelesaikan penggantian yang layak dan mengeksport diagnostik yang ditapis untuk privasi. Jangan padam `%LOCALAPPDATA%\SheetsWindows` sebagai langkah penyelesaian masalah: folder itu mengandungi keadaan pemulihan. Penyahpasang sengaja mengekalkan keadaan tempatan dan dokumen Google.

## Google, keselamatan dan privasi

Aplikasi menggunakan aliran OAuth desktop dengan PKCE dan skop Google Drive `https://www.googleapis.com/auth/drive.file`. Token pengguna dilindungi secara tempatan dengan Windows DPAPI. Kandungan hamparan dihantar terus ke API Google, bukan melalui pelayan Zagotools. Fail diagnostik tidak mengandungi kandungan sel, token OAuth atau pengecam akaun Google. **Nama fail** diagnostik yang dicadangkan mungkin mengandungi nama asas fail tempatan yang telah disanitasi: semak nama fail sebelum berkongsi.

Kod sumber tersedia di bawah **lesen MIT**, dengan hak cipta dan atribusi Swati K / [Open in Google](https://github.com/SwatiK425/open-in-google) dikekalkan. Pustaka pihak ketiga mungkin mempunyai syarat lesen berasingan; semak [LICENSE](../../../LICENSE), [ATTRIBUTION.md](../../../ATTRIBUTION.md), [NOTICE.md](../../../NOTICE.md) dan [notis pihak ketiga](../../../third-party/NOTICE.md).

Privasi dan terma: [Privasi](https://zagotools.top/legal.html#privacidade), [Terma](https://zagotools.top/legal.html#termos), [Lesen](https://zagotools.top/legal.html#licencas). URL bantuan web disepadukan dalam aplikasi tetapi **ketersediaan awamnya belum disahkan di sini**; buat masa ini gunakan [indeks dokumentasi](../../README.md) mengikut versi.

## Keutamaan antara muka semasa

Pilihan Lanjutan mengandungi persediaan klien Google, tetapan folder/penyegerakan dan persetujuan penggantian, serta keutamaan penggantian khusus XLS. **Bahagian tetapan global Format dan Teks dibuang dalam 0.9.32**; kelima-lima format kekal disokong. Keutamaan teks sedia ada masih tersedia untuk operasi lama, manakala **pemilih teks bagi setiap import yang diperkenalkan dalam 0.9.36** dipaparkan apabila kekaburan input memerlukan keputusan atau semasa pembaikan eksplisit. Ia tidak mengembalikan bahagian tetapan global yang dibuang.

## Bahasa dan kebolehcapaian

Aplikasi Windows dan pemasang menyediakan **51 pilihan bahasa** mengikut susunan kanonik T51 dalam `i18n/locales.json`. Bahasa yang dipilih dikekalkan; pemilihan automatik mengikut keutamaan Windows. Antara muka menyokong susun atur kanan ke kiri bagi bahasa berkaitan, fon gantian Windows, kawalan UI asli dan tema cerah/gelap. Pembungkusan penyetempatan dan pemeriksaan automatik tidak memperakui kualiti editorial setiap terjemahan.

## Dokumentasi dan pembangunan projek

- [Indeks dokumentasi: semasa dan terdahulu](../../README.md)
- [Panduan pengguna](../../USER_GUIDE.md)
- [Seni bina semasa](../../ARCHITECTURE_CURRENT.md)
- [Keluaran rasmi 1.0 dan rekod penerimaan](../../RELEASE_1_0.md)
- [Status semasa 1.0.0, keluaran dan bukti CI](../../RELEASE_STATUS.md)
- [Semakan import alfa 0.9.36 dan skop ujian yang disahkan](../../IMPORT_REVIEW_0936.md)
- [Pelaksanaan 0.9.44–0.9.48 dan rekod penerimaan UI](../../implementation/final-ui-20261024.md), [pemetaan terjemahan 0.9.47](../../implementation/refinement-20261024.md), [regresi bahagian belakang 0.9.43](../../REGRESSION_0943.md) dan [kesediaan keluaran stabil](../../PRE_RELEASE_CHECKLIST.md)
- [Format dan had](../../FORMATS_AND_LIMITS.md)
- [Penyelesaian masalah](../../TROUBLESHOOTING.md)
- [Senarai semak kesediaan keluaran stabil](../../PRE_RELEASE_CHECKLIST.md)
- [Log perubahan (keluaran stabil dan peringkat pembangunan terdahulu)](../../../CHANGELOG.md)
- [Sumbangan](../../../CONTRIBUTING.md)
- [Rekod sejarah pembangunan](../../HISTORY.md)

## Hubungan dengan Open in Google

Berasaskan / diterbitkan daripada **[Open in Google](https://github.com/SwatiK425/open-in-google)** oleh **Swati K (SwatiK425)**. Rujukan projek asal yang diaudit ialah `124419b9ffce1f42c696ab9068fa9db6a4a9c199`. ZagoSheetsWin ialah pembangunan bebas dengan aplikasi Windows asli C#/.NET, jurnal pemulihan, pemasang dan penyepaduan Google Sheets. Projek asal kekal bebas dan tidak digambarkan sebagai menyokong fork ini.

---

**ZagoSheetsWin — Zagotools.** Perisian kecil untuk masalah sebenar.

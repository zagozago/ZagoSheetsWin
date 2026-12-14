# ZagoSheetsWin

<details>
<summary>🌐 Basa dokumentasi · Pilih basa</summary>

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
- **JV - Basa Jawa / Javanese (jv)** — kaca saiki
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

**Bukak berkas spreadsheet lokal saka Windows ing Google Sheets.** ZagoSheetsWin iku aplikasi Windows gratis lan sumber terbuka sing dikembangake dening **Zagotools**, adhedhasar [Open in Google](https://github.com/SwatiK425/open-in-google).

**Status: rilis stabil 1.0.0 — [wis diterbitake ing GitHub Releases](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0).** Aplikasi sing dirilis njaga cara kerja fungsional versi dhasar pungkasan 0.9.48. Tag rilis nuduhake commit `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`. [Cathetan rilis](../../RELEASE_1_0.md) lan [dokumentasi teknis saiki](../../README.md) nerangake versi sing wis diterbitake.

> README basa Jawa iki wis diselarasake karo dokumentasi basa Inggris lan Portugis Brasil versi 1.0.0. Kaca basa liyane bisa isih ngemot informasi lawas; priksa katrangan versi ing saben kaca. Kasedhiyan antarmuka ing 51 basa ora ateges kabeh terjemahan wis ditinjau dening panutur asli.

## Cara kerjane

Sawise menehi idin marang akun Google lan nggandhengake jinis berkas sing didhukung karo aplikasi ing Windows, bukak spreadsheet liwat aplikasi utawa klik kaping pindho ing berkas:

1. ZagoSheetsWin mriksa keabsahan berkas lokal lan nggawe serep sing bisa dipulihake.
2. Aplikasi ngimpor lan ngowahi berkas liwat API resmi Google Drive dadi dokumen format asli Google Sheets.
3. Yen panggantos diidinake lan wis diverifikasi, aplikasi nggawe trabasan internet `.url` **ing folder asline** lan mbusak berkas asli saka panggonan kuwi. Serep sing bisa dipulihake tetep ana ing panyimpenan lokal pribadi aplikasi.
4. Browser mbukak dokumen Google Sheets. Yen mengko trabasan sing padha dibukak, dokumen jarak adoh langsung kabukak tanpa ngunggah maneh.

Panggantos gumantung marang **pilihan pangguna lan pamriksaan keamanan**. Kanggo **CSV/TSV**, bedane nilai sel sing diekspor Google **ngalang-alangi panggantos**. Kanggo **XLS/ODS lan konversi nonteks liyane sing didhukung**, ora ana jaminan yen spreadsheet tetep padha kanthi lengkap: yen pamriksaan integritas lan dokumen jarak adoh sing dibutuhake kasil, rumus rumit, nilai utawa fitur sing ora bisa dibuktekake kesetaraane bisa owah nalika konversi, lan berkas asli isih bisa diganti trabasan. **Serep lokal sing wis diverifikasi** bisa digunakake kanggo mulihake byte asli. **Priksa asile ing Google Sheets**, utamane nalika nggunakake XLS utawa ODS. Pilih **Impor minangka salinan** sadurunge mbukak berkas yen pengin njaga berkas asli ing panggonane. Perlindungan sinkronisasi/jaringan utawa kegagalan validasi fatal isih bisa njaga berkas asli utawa ngalangi operasi. Berkas Windows sing ditandhani **mung diwaca** bisa ngalangi pambusakan; aplikasi nglaporake kesalahan lan njaga berkas sumber lan serep sing wis ana.

**Ora ana sinkronisasi rong arah**: suntingan online sabanjure ora ditulis bali menyang berkas Excel/ODS/CSV/TSV asli utawa serep asline. ZagoSheetsWin ora nimpa dokumen Google Sheets jarak adoh kanthi meneng nalika berkas lokal owah.

## Format spreadsheet sing didhukung

| Input | Cara kerja saiki | Watesan penting |
|---|---|---|
| `.xlsx` | Impor menyang format asli Google Sheets; berkas lokal sing layak bisa diganti trabasan | VBA/makro ora didhukung; impor asli ora njamin kesetaraan tampilan utawa fungsi |
| `.xls` | Excel binèr dikonversi sacara lokal dadi XLSX; sawetara ekspor HTML sing dijenengi `.xls` diwaca minangka tabel | Sawetara rumus, nilai lan fitur lanjut bisa owah; impor sing kasil bisa ngganti berkas asli; gunakake serep kanggo mulihake byte asli; VBA/makro ora dijaga |
| `.ods` | Paket OpenDocument sing asli dipriksa lan diimpor nganggo byte ODS asli; sel kosong jarang ing pungkasan ditangani tanpa ngembangake ing memori | Rumus rumit, tanggal, gaya lan sel gabungan bisa owah sanajan panggantos kasil; berkas ora sah utawa HTML sing dijenengi `.ods` ditolak; validasi saka wiwitan nganti pungkasan ing Google nyata isih durung rampung |
| `.csv` | Parser v4 ketat ndhukung koma, titik koma, TAB, garis tegak, pituduh `sep=` ing baris kapisan, teks sak kolom/tanpa judhul lan nilai sel literal | Ambiguitas nyata nyedhiyakake pilihan miturut konteks lan pratinjau; tanda petik sing ora aman utawa cacah kolom ora ajeg ditolak; nilai ekspor jarak adoh kudu cocog supaya panggantos diidinake |
| `.tsv` | Impor teks kanthi kolom data ing tanda petik utawa pirang-pirang baris, lan interpretasi miturut versi | TSV sak kolom bisa sah; bedane nilai sing wis dikonfirmasi ngalangi panggantos; sesi jarak adoh lawas njaga parser lan data unggahane |

Wates ukuran berkas input tetep **20 MiB** (data unggahan sing dinormalisasi uga kudu muat). Kanggo **impor CSV/TSV v4 anyar**, watese **100.000 baris logis, 2.000.000 sel lan 1.000 kolom**; v1/v2 tetep nduweni wates luwih cilik, dene v3 lan v4 nggunakake wates baris/sel saiki sing padha nanging njaga aturan interpretasi lan data unggahan dhewe-dhewe. Format liyane tetep nganggo wates **50.000 baris / 500.000 sel** yen ditrapake. Wates kolom data teks yaiku **32.767 karakter**. Mung kanggo verifikasi format teks, wates XML/paket luwih dhuwur (128 MiB saben XML lembar kerja; 160 MiB paket sing wis diekspansi), dudu kanggo XLS/ODS/XLSX umume. Impor kasil **ora ateges** tampilan lan fungsi padha kanthi lengkap. Delengen [format lan watesan](../../FORMATS_AND_LIMITS.md).

## Cara kerja impor, pemulihan lan antarmuka saiki

**Impor teks (0.9.36–0.9.41):** CSV/TSV ndhukung koma, titik koma, TAB, garis tegak, pangolahan tanda petik lan kolom data multibaris kanthi tliti, input sak kolom/tanpa judhul, pituduh opsional `sep=` ing baris kapisan, pilihan miturut konteks kanthi pratinjau telung baris kanggo pemisah sing pancen ambigu, lan fallback Windows-1252 sing diwatesi. Interpretasi lan data unggahan diwenehi versi saben operasi; **impor jarak adoh sing wis ana ora tau diinterpretasi maneh kanthi meneng**. Impor CSV/TSV anyar bisa ngemot nganti **100.000 baris logis lan 2.000.000 sel**, manut ukuran input/data unggahan lan wates liyane. **Kanggo CSV/TSV, nilai sel ekspor Google sing ora cocog ngalangi panggantos**; bedane kesetaraan ing XLS/ODS rumit tetep dadi bebaya manut kabijakan 0.9.33 sing kapisah.

**Ndandani kanthi sengaja (0.9.36):** Saka **Serep → Tumindak liyane → Impor maneh menyang dokumen anyar**, pilih interpretasi CSV/TSV sing sadurunge salah diwaca. Aplikasi maca serep asli sing wis diverifikasi lan nggawe dokumen Google Sheets **kapisah**. Dokumen lawas, trabasane lan operasi asli ora diowahi. Ndandani mbutuhake serep asli sing isih kasedhiya.

**Penanganan kegagalan (0.9.36–0.9.39):** Pesen kesalahan tetep katon sawise jendhela diminimalake lan dibalekake; laporan kemajuan sing telat ora nimpa kegagalan pungkasan, lan diagnostik mbedakake upaya saiki saka riwayat lengkap. Sumber sing ora sah permanen ora dicoba maneh kanthi otomatis. Ambiguitas pemisah sing nyata nampilake tumindak **Pilih pemisah** sing ditonjolake lan pratinjau. Yen rampunge unggahan jarak adoh durung mesthi, aplikasi mriksa lan nyelarasake karo tandha operasi **sing wis ana**, ora nggawe maneh tanpa pamriksaan; trabasan sing ilang bisa didandani kanthi aman saka jurnal operasi tanpa unggahan maneh.

**Kabijakan serep (0.9.43):** **Reresik mung manual.** Serep rampung sing wis kadaluwarsa utawa layak dibusak miturut kuota ora dibusak otomatis; aplikasi uga ora ngenteni impor liyane mbebasake kapasitas serep. Yen snapshot bakal ngluwihi kuota, operasi langsung gagal, njaga berkas asli lan ngarahake pangguna menyang **Serep** kanggo mbebasake papan sing layak. Tumindak **Resiki sing kadaluwarsa** nggunakake wektu retensi sing wis disetel; milih lan mbusak serep rampung minangka tumindak pangguna sing eksplisit. Serep sing isih ditundha/durung diverifikasi tetep dilindhungi. Retensi lan kuota disimpen otomatis; **ora ana saklar reresik otomatis**. Berkas sumber sing beda-beda isih bisa diimpor bebarengan (ora ana antrean impor global utawa wates cacah berkas).

**Keandalan lan memori (0.9.43):** Unggahan snapshot nggunakake siji buffer kanthi ukuran pas, dudu rong salinan lengkap ing memori. Konfirmasi jarak adoh mung nyathet kode status HTTP numerik; yen nggawe dokumen durung mesthi, priksa maneh nganggo tandha operasi sing wis ana **tanpa nggawe dokumen/sesi liyane**. Folder akun Google sing wis ana divalidasi tanpa panjalukan GET sing ora perlu. Yen memori kurang, diagnostik sing ngentekake sumber daya diendhani lan pilihan **Tutup** ditawakake. Jendhela utama tetep ukurane, bisa diminimalake nanging ora bisa dimaksimalake utawa diowahi ukurane. Ukuran area klien awal ing 1.0.0 yaiku **540 × 190 px**, sadurunge pangaturan DPI lan dhuwur miturut basa.

**Ikon sing konsisten (0.9.37):** Aplikasi, installer, jendhela native, asosiasi berkas lan trabasan `.url` nggunakake ikon spreadsheet sing padha. Logo Zagotools sing wis ana lan atribusi MIT proyek asal ora diowahi.

## Dandan fungsi saka 0.9.44–0.9.48

**Operasi sing ditundha (0.9.44):** Serep sing durung rampung tetep katon minangka **ditundha**. Ing **pambukaan mandiri sabanjure**, yen operasi sadurunge wis diterusake utawa direkonsiliasi kanthi aman lan dokumen Google sing gegandhengan wis dikonfirmasi ora ana, impor anyar bisa diwiwiti kanthi njaga serep sadurunge, asosiasi jarak adoh lan riwayat. Iki ora kedadeyan kanggo pambukaan bebarengan, pamriksaan jarak adoh ambigu/gagal utawa upaya maneh ing pambukaan sing padha. Status ditundha dudu bukti yen byte asli bisa dibuwang.

**Antarmuka Windows dirancang maneh (0.9.45–0.9.47):** Judhul visual konsisten, tata letak kontrol, setelan, opsi lanjut, tuntunan panggunaan kapisan, Babagan/Lisensi lan kertu serep. Sidebar pemulihan ngemot bagean mandiri sing wiwitane dilipet: **Setelan**, **Papan sing digunakake** lan **Pituduh**. Kothak centhang nggambarake baris sing pancen dipilih; metrik panyimpenan nuduhake data nyata lan ora ngowahi kabijakan kuota. Dandan teks 0.9.47 nggunakake **85 string ing 51 basa sing wis ana** saka CSV sing disetujoni; ora ana basa ditambah utawa dibusak. Tuntunan panggunaan kapisan tetep telung langkah.

**Pangaturan antarmuka pungkasan (0.9.48):** Ukuran pilihan basa installer lan panel sisih mawa merek, ambane sidebar serep lan wates indikator panyimpenan, ukuran *teks isi* luwih cilik (judhul ora owah), tata letak tombol vertikal lan pambungkus baris pesen kesalahan basa lokal. **Pilih kabeh / Busak pilihan** nggunakake kelompok 32 item ing UI native kanthi indikator muter sauntara, tanpa ngowahi syarat pambusakan. Kontrol pilihan judhul sing ora perlu wis dibusak, nanging kothak centhang saben baris tetep ana. Dandan visual pungkasan nyelarasake ikon folder kaca utama, pambungkus panah ing **Tumindak liyane** lan teks kandel ing awalan ringkesan pemulihan lan pituduh trabasan. Perbaikan RTL saiki njaga jarak njero fisik ing tata letak Kaca utama/Setelan sing dicerminke; ora ngowahi pangolahan berkas.

**Cakupan lan validasi:** 1.0.0 sing diterbitake adhedhasar 0.9.48, kalebu [perbaikan RTL sing disetujoni](../../implementation/rtl-insets-20261024.md). [Local core #40164076301](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301) lan [distribusi terlindhungi #40164076287](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287) kasil ing commit rilis (upaya build terlindhungi kaping 2). Cathetan rilis nglaporake 407 tes kasil lan 1 ora ditindakake; CI offline lan panriman pangelola sing dicathet ora mbuktekake kabeh skenario konversi utawa pemulihan Google nyata. Delengen [status rilis](../../RELEASE_STATUS.md).

## Instalasi lan panggunaan kapisan

1. Undhuh `ZagoSheetsWin-Setup-win-x64.exe` saka [rilis resmi 1.0.0](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0), bareng `SHA256SUMS.txt` lan `build-info.json`. Verifikasi SHA-256 sing diterbitake lan metadata build. Build resmi terlindhungi yaiku [run 40164076287, upaya 2](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287). Installer **ora ditandhatangani Authenticode**; bebaya penerbit ora dikenal utawa reputasi bisa katon. Checksum mriksa kesesuaian byte karo referensi sing diterbitake, dudu identitas penerbit utawa bukti ora ana malware. Aja mateni fitur keamanan Windows; priksa deteksi malware sing eksplisit kanthi kapisah.
2. Jalanake `ZagoSheetsWin-Setup-win-x64.exe` ing Windows 11 x64. Instalasi saben pangguna; ora perlu nyunting default Windows kanthi manual.
3. Rampungake tuntunan panggunaan kapisan telung kaca, kalebu otorisasi Google liwat browser. Ora perlu nggawe proyek Google Cloud kanggo build distribusi biasa sing wis ngemot konfigurasi OAuth desktop.
4. Gunakake **Setelan Windows → Aplikasi → Aplikasi standar** kanggo milih ZagoSheetsWin kanggo ekstensi sing didhukung sing pengin dibukak kanthi klik kaping pindho. Aplikasi didaftarake minangka pilihan, ora ngganti default kanthi meneng.
5. Miwiti nganggo spreadsheet tes sing ora penting lan priksa dokumen Sheets asil, trabasan lokal, serep lan pemulihane.

Aplikasi duwe tutorial native patang kaca sing kapisah saka tuntunan panggunaan kapisan telung kaca. Tombol **Pitulung** ing kaca utama mbukak URL Zagotools miturut basa; **kasedhiyan kaca web kuwi durung diverifikasi**. Kanggo pandhuan sing bisa dipercaya, gunakake dokumentasi berversi ing GitHub. Tampilan default yaiku **tema padhang**; tema peteng bisa dipilih.

Kanggo prosedur saiki, gunakake [pandhuan pangguna](../../USER_GUIDE.md) lan [solusi masalah](../../TROUBLESHOOTING.md). **Aja ngetutake `SETUP.md` kanggo nginstal aplikasi iki:** berkas kuwi nyathet piranti PowerShell lawas saka proyek asal.

## Serep lan pemulihan

Snapshot byte asli disimpen sadurunge panggantos, kalebu kanggo konversi sing kesetaraane durung mesthi. Kabijakan standar yaiku **retensi 30 dina** kanthi **kuota panyimpenan 200 MB**, bisa disetel nganti **1.000 MB (1 GB)**. **Ora ana reresik otomatis ing 1.0.0** (kabijakan wiwit 0.9.43): pangguna kudu milih serep sing arep dibusak kanthi sengaja utawa nglakokake **Resiki sing kadaluwarsa**. Wates umur nemtokake kelayakan kanggo tumindak manual kuwi, dudu pambusakan terjadwal. Ora ana layanan latar mburi utawa saklar rotasi kuota. Setelan retensi lan kuota **disimpen otomatis**. Kuota kebak **ngalangi snapshot anyar tanpa mbusak serep rampung utawa ngowahi berkas asli** lan menehi pandhuan reresik manual. Dhaptar nduweni kolom **Berkas, Tanggal, Ukuran, Status** sing bisa diurutake lan kolom kothak centhang sing sempit. **Kothak centhang saben baris nggambarake pilihan native** (kalebu Ctrl/Shift); tumindak bebarengan nggunakake baris sing pancen dipilih. **Pilih kabeh** lan **Busak pilihan** mlaku ing kelompok cilik ing thread UI, kanthi indikator muter sauntara, lan ora ngowahi kelayakan serep. Mbusak serep sing dipilih mbutuhake konfirmasi, kanthi perlindungan luwih ketat kanggo operasi sing ditundha. Sawise panggantos kasil, aplikasi nuduhake konfirmasi lokal kanthi tombol **Serep** lan opsi **Aja ditampilake maneh** sing disimpen (mung siji konfirmasi ing wektu sing padha).

Saka **Serep/Pemulihan**, pangguna bisa mulihake menyang panggonan lokal anyar, nerusake operasi sing ana minangka salinan, ngrampungake panggantos sing layak lan ngekspor diagnostik sing disaring kanggo privasi. Aja mbusak `%LOCALAPPDATA%\SheetsWindows` kanggo ngatasi masalah: isine status pemulihan. Uninstaller kanthi sengaja njaga status lokal lan dokumen Google.

## Google, keamanan lan privasi

Aplikasi nggunakake alur OAuth desktop kanthi PKCE lan cakupan Google Drive `https://www.googleapis.com/auth/drive.file`. Token pangguna dilindhungi sacara lokal nganggo Windows DPAPI. Isi spreadsheet langsung dikirim menyang API Google, ora liwat server Zagotools. Berkas diagnostik ora ngemot isi sel, token OAuth utawa pengenal akun Google. **Jeneng berkas** diagnostik sing disaranake bisa ngemot jeneng dhasar berkas lokal sing wis diresiki; priksa jeneng sadurunge nuduhake.

Kode sumber kasedhiya miturut **lisensi MIT**, kanthi njaga hak cipta lan atribusi Swati K / [Open in Google](https://github.com/SwatiK425/open-in-google). Pustaka pihak katelu bisa duwe syarat lisensi dhewe; delengen [LICENSE](../../../LICENSE), [ATTRIBUTION.md](../../../ATTRIBUTION.md), [NOTICE.md](../../../NOTICE.md) lan [katrangan pihak katelu](../../../third-party/NOTICE.md).

Privasi lan syarat: [Privasi](https://zagotools.top/legal.html#privacidade), [Syarat](https://zagotools.top/legal.html#termos), [Lisensi](https://zagotools.top/legal.html#licencas). URL pitulung web wis digabung ing aplikasi nanging **kasedhiyan umum durung diverifikasi ing kene**; saiki gunakake [indeks dokumentasi](../../README.md) sing berversi.

## Pilihan antarmuka saiki

Opsi Lanjut ngemot konfigurasi klien Google, folder/sinkronisasi lan idin panggantos, uga pilihan panggantos XLS khusus. **Bagean setelan global Format lan Teks dibusak ing 0.9.32**; limang format tetep didhukung. Pilihan teks sing wis ana tetep kasedhiya kanggo operasi lawas, dene **pilihan teks anyar saben impor saka 0.9.36** katon nalika ambiguitas input mbutuhake keputusan utawa nalika ndandani kanthi sengaja. Iki ora mbalekake bagean setelan global sing dibusak.

## Basa lan aksesibilitas

Aplikasi Windows lan installer nyedhiyakake **51 pilihan basa**, manut urutan kanonik T51 ing `i18n/locales.json`. Basa sing dipilih disimpen; pilihan otomatis manut preferensi Windows. Antarmuka ndhukung tata letak saka tengen menyang kiwa kanggo basa sing relevan, font fallback Windows, kontrol UI native lan tema padhang/peteng. Paket lokalisasi lan pamriksaan otomatis ora njamin kualitas editorial saben terjemahan.

## Dokumentasi lan pangembangan proyek

- [Indeks dokumentasi: saiki lan historis](../../README.md)
- [Pandhuan pangguna](../../USER_GUIDE.md)
- [Arsitektur saiki](../../ARCHITECTURE_CURRENT.md)
- [Rilis resmi 1.0 lan cathetan panriman](../../RELEASE_1_0.md)
- [Status 1.0.0 saiki, rilis lan bukti CI](../../RELEASE_STATUS.md)
- [Tinjauan impor Alpha 0.9.36 lan cakupan tes sing diverifikasi](../../IMPORT_REVIEW_0936.md)
- [Implementasi 0.9.44–0.9.48 lan cathetan panriman UI](../../implementation/final-ui-20261024.md), [pemetaan terjemahan 0.9.47](../../implementation/refinement-20261024.md), [regresi backend 0.9.43](../../REGRESSION_0943.md) lan [kesiapan rilis stabil](../../PRE_RELEASE_CHECKLIST.md)
- [Format lan watesan](../../FORMATS_AND_LIMITS.md)
- [Solusi masalah](../../TROUBLESHOOTING.md)
- [Dhaptar priksa kesiapan rilis stabil](../../PRE_RELEASE_CHECKLIST.md)
- [Cathetan owah-owahan (rilis stabil lan tonggak pangembangan historis)](../../../CHANGELOG.md)
- [Kontribusi](../../../CONTRIBUTING.md)
- [Cathetan pangembangan historis](../../HISTORY.md)

## Hubungan karo Open in Google

Adhedhasar / diturunake saka **[Open in Google](https://github.com/SwatiK425/open-in-google)** dening **Swati K (SwatiK425)**. Referensi proyek asal sing wis diaudit yaiku `124419b9ffce1f42c696ab9068fa9db6a4a9c199`. ZagoSheetsWin minangka pangembangan mandiri kanthi aplikasi Windows native C#/.NET, jurnal pemulihan, installer lan integrasi Google Sheets. Proyek asal tetep mandiri lan ora ditampilake minangka panyengkuyung fork iki.

---

**ZagoSheetsWin — Zagotools.** Piranti lunak cilik kanggo masalah nyata.

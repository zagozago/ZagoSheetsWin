# ZagoSheetsWin

<details>
<summary>🌐 Wika ng dokumentasyon · Piliin ang wika</summary>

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
- **TL - Filipino** — kasalukuyang pahina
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

**Buksan ang mga lokal na spreadsheet file sa Google Sheets mula sa Windows.** Ang ZagoSheetsWin ay isang libre at open-source na Windows application na binuo ng **Zagotools** at nagmula sa [Open in Google](https://github.com/SwatiK425/open-in-google).

**Katayuan: stable na bersyon 1.0.0 — [inilathala sa GitHub Releases](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0).** Pinananatili ng inilathalang application ang mga pag-andar ng huling batayang bersyon 0.9.48. Ang release tag ay tumutukoy sa commit na `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`. Inilalarawan ng [tala ng release](../../RELEASE_1_0.md) at [kasalukuyang teknikal na dokumentasyon](../../README.md) ang inilathalang bersyon.

> Ang README na ito sa Filipino ay nakaayon sa dokumentasyon ng bersyon 1.0.0 sa Ingles at Brazilian Portuguese. Maaaring may lumang impormasyon pa sa mga pahina ng ibang wika; tingnan ang abiso ng bersyon sa bawat pahina. Ang pagkakaroon ng 51 wika sa interface ay hindi nangangahulugang nasuri na ng mga katutubong nagsasalita ang lahat ng salin.

## Paano ito gumagana

Matapos pahintulutan ang isang Google account at iugnay ang suportadong uri ng file sa Windows, magbukas ng spreadsheet mula sa app o i-double-click ang file:

1. Sinusuri ng ZagoSheetsWin ang lokal na file at gumagawa ng backup na maaaring maibalik.
2. Ini-import at kino-convert ng app ang file sa pamamagitan ng opisyal na Google Drive API tungo sa dokumentong nasa katutubong format ng Google Sheets.
3. Kapag pinahintulutan at napatunayan ang pagpapalit, lumilikha ang app ng Internet shortcut na `.url` **sa orihinal na folder** at inaalis doon ang orihinal na file. Nananatili ang backup na maaaring maibalik sa pribadong lokal na storage ng app.
4. Binubuksan ng browser ang dokumento ng Google Sheets. Sa susunod na pagbukas ng parehong shortcut, direktang bubukas ang remote na dokumento nang hindi muling nag-a-upload.

Nakadepende ang pagpapalit sa **mga kagustuhan ng gumagamit at mga pagsusuring pangkaligtasan**. Para sa **CSV/TSV**, ang pagkakaiba ng mga value ng cell na na-export ng Google ay **humaharang sa pagpapalit**. Para sa **XLS/ODS at iba pang suportadong conversion ng hindi text na format**, hindi garantisado ang ganap na pagkakatulad sa orihinal na spreadsheet: kapag pumasa ang kinakailangang pagsusuri sa integridad at remote na dokumento, maaaring ma-convert ang mga komplikadong formula, value o feature na hindi mapatunayang katumbas, at maaari pa ring mapalitan ng shortcut ang orihinal na file. Gamitin ang **napatunayang lokal na backup** upang maibalik ang orihinal na bytes. **Suriin ang resulta sa Google Sheets**, lalo na sa XLS o ODS. Piliin ang **I-import bilang kopya** bago buksan ang file kung nais mong manatili ang orihinal sa kinalalagyan nito. Ang mga proteksyon sa synchronization/network o malubhang pagkabigo sa validation ay maaari pa ring magpanatili sa orihinal o humarang sa operasyon. Maaaring mahadlangan ng Windows na katangiang **read-only** ang pag-alis ng file: nag-uulat ang app ng error at pinananatili ang source at kasalukuyang backup.

**Walang bidirectional synchronization**: ang mga susunod na online na pagbabago ay hindi isinusulat pabalik sa orihinal na Excel/ODS/CSV/TSV file o unang backup nito. Hindi tahimik na ino-overwrite ng ZagoSheetsWin ang remote na dokumento ng Google Sheets kapag nagbago ang lokal na file.

## Mga suportadong format ng spreadsheet

| Input | Kasalukuyang pag-andar | Mahahalagang limitasyon |
|---|---|---|
| `.xlsx` | Import sa katutubong format ng Sheets; maaaring palitan ng shortcut ang mga karapat-dapat na lokal na file | Hindi suportado ang VBA/macros; hindi garantisado ang visual o functional na pagkakatumbas |
| `.xls` | Lokal na kino-convert ang binary Excel sa XLSX; binabasa bilang mga table ang ilang HTML export na may pangalang `.xls` | Maaaring magbago ang ilang formula, value at advanced feature; maaaring mapalitan ang orihinal kahit matagumpay ang import; gamitin ang backup upang maibalik ang orihinal na bytes; hindi napapanatili ang VBA/macros |
| `.ods` | Sinusuri ang tunay na OpenDocument package at ini-import gamit ang orihinal na ODS bytes; pinoproseso ang mga kalat-kalat na bakanteng cell sa dulo nang hindi pinalalawak ang mga ito sa memory | Maaaring magbago ang komplikadong formula, petsa, style at pinagsamang cell kahit matagumpay ang pagpapalit; tinatanggihan ang invalid o HTML file na pinalitan ang pangalan ng `.ods`; nakabinbin pa ang end-to-end validation sa aktuwal na Google |
| `.csv` | Mahigpit na v4 parser na sumusuporta sa kuwit, semicolon, TAB, pipe, `sep=` sa unang linya, text na iisang column o walang header at literal na mga value ng cell | Kapag may tunay na kalabuan, may pagpili batay sa konteksto at preview; tinatanggihan ang hindi ligtas na quotation o hindi pare-parehong lapad; dapat magkatugma ang mga value na na-export mula sa remote na dokumento bago palitan ang orihinal |
| `.tsv` | Text import na may quoted/multiline field at bersyon ng interpretasyon | Maaaring valid ang TSV na iisang column; hinaharang ng napatunayang pagkakaiba ng value ang pagpapalit; pinapanatili ng lumang remote session ang parser at upload payload nito |

Nananatiling **20 MiB** ang limitasyon sa laki ng input file (dapat pasok din dito ang normalized na upload payload). Para sa **mga bagong CSV/TSV v4 import**, ang limitasyon ay **100,000 logical row, 2,000,000 cell at 1,000 column**; mas mababa ang limitasyon ng v1/v2, habang pareho ang kasalukuyang row at cell ceiling ng v3 at v4 ngunit pinananatili ang kani-kanilang tuntunin sa interpretasyon at payload. Para sa ibang format, nananatili ang **50,000 row / 500,000 cell** kung naaangkop. Ang limitasyon sa text field ay **32,767 character**. Para lamang sa text verification, mas mataas ang limitasyon ng XML/package (128 MiB bawat worksheet XML; 160 MiB na expanded package), hindi para sa XLS/ODS/XLSX sa pangkalahatan. Ang matagumpay na import ay **hindi** nangangahulugan ng ganap na visual o functional na pagkakatulad. Tingnan ang [mga format at limitasyon](../../FORMATS_AND_LIMITS.md).

## Kasalukuyang pag-andar ng import, recovery at interface

**Text import (0.9.36–0.9.41):** Sinusuportahan ng CSV/TSV ang kuwit, semicolon, TAB, pipe, tumpak na pagproseso ng quotation at multiline field, input na iisang column o walang header, opsyonal na `sep=` sa unang linya, pagpili batay sa konteksto na may preview ng tatlong row kapag tunay na malabo ang delimiter, at limitadong Windows-1252 fallback. May bersyon ang interpretasyon at upload payload sa bawat operasyon; **hindi tahimik na binabago ang interpretasyon ng umiiral na remote import**. Ang bagong CSV/TSV import ay maaaring magkaroon ng hanggang **100,000 logical row at 2,000,000 cell**, depende sa laki ng input/payload at iba pang limitasyon. **Sa CSV/TSV, hinaharang ng hindi magkatugmang mga value na na-export ng Google ang pagpapalit**; ang pagkakaiba sa pagkakatulad ng komplikadong XLS/ODS ay nananatiling babala ayon sa hiwalay na patakaran ng 0.9.33.

**Tahasang pag-aayos (0.9.36):** Sa **Mga backup → Iba pang aksyon → Muling i-import sa bagong dokumento**, piliin ang interpretasyon ng CSV/TSV na dati nang maling nabasa. Binabasa ng app ang napatunayang orihinal na backup at gumagawa ng **hiwalay** na dokumento ng Google Sheets. Hindi binabago ang lumang dokumento, shortcut at orihinal na operasyon. Kinakailangang available ang orihinal na backup upang maisagawa ang pag-aayos.

**Pangangasiwa sa pagkabigo (0.9.36–0.9.39):** Nananatiling nakikita ang mga error pagkatapos i-minimize at ibalik ang window; hindi napapalitan ng nahuling progress update ang huling error, at pinag-iiba ng diagnostics ang kasalukuyang pagtatangka at buong kasaysayan. Hindi awtomatikong inuulit ang operasyon para sa permanenteng invalid na source. Sa tunay na kalabuan ng delimiter, itinatampok ang aksyong **Pumili ng separator** at ipinapakita ang preview. Kapag hindi tiyak ang pagkumpleto ng remote upload, sinusuri ito gamit ang marker ng **umiiral** na operasyon at hindi basta lumilikha ng panibago; ligtas na maaayos ang nawawalang shortcut mula sa journal nang walang panibagong upload.

**Patakaran sa backup (0.9.43):** **Manu-mano lamang ang paglilinis.** Hindi awtomatikong inaalis ang mga nakumpletong backup na nag-expire o maaaring tanggalin batay sa quota; hindi na rin naghihintay ang app na magpalaya ng espasyo ang ibang import. Kapag lalampas sa quota ang snapshot, agad na mabibigo ang operasyon, mapapanatili ang orihinal na file at gagabayan ang gumagamit sa **Mga backup** upang magpalaya ng karapat-dapat na espasyo. Ginagamit ng **Linisin ang mga nag-expire** ang nakatakdang retention period; ang pagpili at pagtanggal ng nakumpletong backup ay tahasang aksyon ng gumagamit. Protektado pa rin ang pending at hindi napatunayang backup. Awtomatikong sine-save ang retention at quota; **walang switch para sa awtomatikong paglilinis**. Maaaring sabay-sabay na mag-import ng magkakaibang source file (walang global na pila o limitasyon sa bilang ng file).

**Pagiging maaasahan at memory (0.9.43):** Gumagamit ang snapshot upload ng iisang buffer na eksakto ang laki sa halip na dalawang buong kopya sa memory. Numeric HTTP status lamang ang itinatala sa remote acknowledgment; muling sinusuri ang hindi tiyak na paglikha sa pamamagitan ng umiiral na operation marker **nang hindi lumilikha ng isa pang dokumento o session**. Sinusuri ang mga umiiral na Google account folder nang walang paulit-ulit na GET request. Sa low-memory exception, iniiwasan ang magastos na diagnostics at iniaalok ang **Isara**. Fixed-size ang pangunahing window, maaaring i-minimize ngunit hindi i-maximize o baguhin ang laki. Ang unang client area sa 1.0.0 ay **540 × 190 px**, bago ang DPI at mga pagsasaayos ng taas ayon sa wika.

**Pare-parehong icon (0.9.37):** Parehong spreadsheet icon ang ginagamit ng app, installer, native window, file association at `.url` shortcut. Hindi binago ang umiiral na Zagotools logo at MIT credits ng pinagmulang proyekto.

## Mga pagpapahusay na minana mula sa 0.9.44–0.9.48

**Mga pending na operasyon (0.9.44):** Nananatiling nakikita bilang **pending** ang hindi kumpletong backup. Sa **isang hiwalay na pagbukas sa kalaunan**, kapag ligtas nang naipagpatuloy o nasuri ang naunang operasyon at nakumpirmang wala ang Google document nito, maaaring magsimula ng bagong import habang pinananatili ang dating backup, remote association at kasaysayan. Hindi ito nangyayari sa sabay na pagbukas, hindi tiyak o bigong remote check, o retry sa loob ng parehong pagbukas. Ang pending na katayuan ay hindi patunay na maaaring itapon ang orihinal na bytes.

**Muling dinisenyong Windows interface (0.9.45–0.9.47):** Pare-parehong visual header, pagkakahanay ng mga control, settings, advanced options, first-use wizard, About/Licenses at backup card. May magkakahiwalay at nakatiklop muna na seksyon ang recovery sidebar: **Mga setting**, **Nagamit na espasyo** at **Tip**. Ipinapakita ng checkbox ang aktuwal na napiling row; tunay na datos ang storage metrics at hindi binabago ang patakaran sa quota. Gumamit ang text refinement ng 0.9.47 ng **85 string sa 51 umiiral na wika** mula sa aprubadong CSV; walang idinagdag o inalis na wika. Tatlong hakbang pa rin ang first-use wizard.

**Huling pagsasaayos ng UI (0.9.48):** Mga sukat ng language selector ng installer at branded side panel, lapad ng backup sidebar at hangganan ng storage meter, mas maliit na *body* text (hindi binago ang heading), patayong pagkakahanay ng mga button at line wrapping ng localized na error. Ang **Piliin lahat / Alisin ang pagpili** ay gumagamit ng native UI batch na tig-32 item na may pansamantalang spinner, nang hindi binabago kung ano ang maaaring tanggalin. Inalis ang redundant selection control sa header habang pinanatili ang checkbox ng bawat row. Inaayos ng huling visual polish ang home folder icon, line wrapping ng arrow sa **Iba pang aksyon**, at naka-bold na prefix ng recovery summary at shortcut tip. Pinapanatili ng kasalukuyang RTL hotfix ang pisikal na inset sa Home/Settings sa mirrored layout; hindi nito binabago ang file processing.

**Saklaw at validation:** Nakabatay ang inilathalang 1.0.0 sa 0.9.48, kasama ang [aprubadong RTL hotfix](../../implementation/rtl-insets-20261024.md). Pumasa ang [Local core #40164076301](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301) at [protected distribution #40164076287](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287) sa release commit (ikalawang pagtatangka ng protected build). Nakatala sa release record ang 407 pumasa na test at 1 hindi isinagawa; hindi pinatutunayan ng offline CI at nakatalang pagtanggap ng maintainer ang bawat aktuwal na Google conversion o recovery scenario. Tingnan ang [katayuan ng release](../../RELEASE_STATUS.md).

## Pag-install at unang paggamit

1. I-download ang `ZagoSheetsWin-Setup-win-x64.exe` mula sa [opisyal na 1.0.0 release](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0), kasama ang `SHA256SUMS.txt` at `build-info.json`. Suriin ang inilathalang SHA-256 at build metadata. Ang opisyal na protected build ay [run 40164076287, ikalawang pagtatangka](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287). **Walang Authenticode signature** ang installer; maaaring lumabas ang babala tungkol sa hindi kilalang publisher o reputasyon. Tinutukoy ng checksum ang pagkakatugma ng bytes sa inilathalang reference, hindi ang pagkakakilanlan ng publisher o kawalan ng malware. Huwag i-disable ang mga security feature ng Windows; siyasatin nang hiwalay ang tahasang pagtukoy ng malware.
2. Patakbuhin ang `ZagoSheetsWin-Setup-win-x64.exe` sa Windows 11 x64. Per-user ang installation; hindi kailangang manu-manong baguhin ang default association ng Windows.
3. Kumpletuhin ang tatlong pahinang first-use assistant, kabilang ang Google authorization sa browser. Hindi kailangang gumawa ng sariling Google Cloud project para sa ordinaryong distribution build na may kasamang desktop OAuth configuration.
4. Sa **Windows Settings → Apps → Default apps**, piliin ang ZagoSheetsWin para sa mga suportadong extension na nais buksan sa pamamagitan ng double-click. Nagrerehistro ang app bilang opsyon ngunit hindi tahimik na binabago ang iyong mga default.
5. Magsimula sa hindi mahalagang test spreadsheet at suriin ang nagresultang Sheets document, lokal na shortcut, backup at restoration.

May native na apat na pahinang tutorial ang app na hiwalay sa tatlong pahinang first-use assistant. Binubuksan ng **Tulong** na button sa home screen ang URL ng Zagotools ayon sa wika; **hindi pa napatunayan ang availability ng web page na iyon**. Para sa maaasahang tagubilin, gamitin ang mga gabay na may bersyon sa GitHub. Ang default na hitsura ay **light theme**; maaaring piliin ang dark theme.

Para sa kasalukuyang mga pamamaraan, gamitin ang [gabay sa gumagamit](../../USER_GUIDE.md) at [pag-troubleshoot](../../TROUBLESHOOTING.md). **Huwag sundin ang `SETUP.md` sa pag-install ng app na ito:** dokumentasyon iyon ng lumang PowerShell tool ng pinagmulang proyekto.

## Mga backup at recovery

Pinapanatili ang snapshot ng orihinal na bytes bago ang pagpapalit, kasama na ang mga conversion na hindi tiyak ang pagkakatulad. Ang default na patakaran ay **30 araw na retention** at **200 MB na storage quota**, na maaaring itakda hanggang **1,000 MB (1 GB)**. **Walang awtomatikong paglilinis sa 1.0.0** (patakarang ipinakilala sa 0.9.43): kailangang tahasang piliin ng gumagamit ang mga backup na tatanggalin o patakbuhin ang **Linisin ang mga nag-expire**. Ang age threshold ay nagtatakda ng eligibility para sa manu-manong aksyon, hindi ng nakaiskedyul na deletion. Walang background service o switch para sa awtomatikong rotation ayon sa quota. **Awtomatikong sine-save** ang mga setting ng retention at quota. Kapag puno ang quota, **hinaharang ang bagong snapshot nang hindi tinatanggal ang nakumpletong backup o binabago ang orihinal**, at may tagubilin para sa manu-manong paglilinis. Ang listahan ay may mga column na maaaring i-sort na **File, Petsa, Laki, Katayuan** at makitid na checkbox column. **Sinasalamin ng checkbox ng bawat row ang native selection** (kabilang ang Ctrl/Shift); ginagamit ng bulk action ang aktuwal na napiling row. Ang **Piliin lahat** at **Alisin ang pagpili** ay gumagana sa maiikling batch sa UI thread, na may pansamantalang spinner, at hindi binabago ang eligibility ng backup. Kinakailangan ang kumpirmasyon sa pagtanggal ng napiling backup, na may mas matibay na proteksyon para sa pending na operasyon. Matapos ang matagumpay na pagpapalit, may lokal na kumpirmasyon na may button na **Mga backup** at nananatiling opsyong **Huwag nang ipakita** (iisa lamang ang kumpirmasyon sa bawat pagkakataon).

Mula sa **Mga backup/Recovery**, maaaring mag-restore sa bagong lokal na destinasyon, ipagpatuloy ang umiiral na operasyon bilang kopya, tapusin ang pinahihintulutang pagpapalit at mag-export ng diagnostics na na-filter para sa privacy. Huwag tanggalin ang `%LOCALAPPDATA%\SheetsWindows` bilang hakbang sa pag-troubleshoot: naroon ang recovery state. Sadyang pinapanatili ng uninstaller ang lokal na state at mga Google document.

## Google, seguridad at privacy

Gumagamit ang app ng desktop OAuth flow na may PKCE at Google Drive scope na `https://www.googleapis.com/auth/drive.file`. Lokal na pinoprotektahan ng Windows DPAPI ang user token. Direktang ipinapadala sa Google API ang nilalaman ng spreadsheet, hindi sa pamamagitan ng server ng Zagotools. Hindi kasama sa diagnostics file ang nilalaman ng cell, OAuth token o Google account identifier. Maaaring kasama sa iminumungkahing **pangalan ng diagnostics file** ang sanitized na lokal na base filename; suriin ang pangalan bago ibahagi.

Available ang source code sa ilalim ng **MIT license**, na pinapanatili ang copyright at pagkilala kay Swati K / [Open in Google](https://github.com/SwatiK425/open-in-google). Maaaring may hiwalay na kondisyon ng lisensya ang third-party library; tingnan ang [LICENSE](../../../LICENSE), [ATTRIBUTION.md](../../../ATTRIBUTION.md), [NOTICE.md](../../../NOTICE.md) at [mga abiso ng third party](../../../third-party/NOTICE.md).

Privacy at mga tuntunin: [Privacy](https://zagotools.top/legal.html#privacidade), [Mga tuntunin](https://zagotools.top/legal.html#termos), [Mga lisensya](https://zagotools.top/legal.html#licencas). May web help URL sa app ngunit **hindi pa napatunayan dito ang pampublikong availability nito**; gamitin muna ang [index ng dokumentasyon](../../README.md) na may bersyon.

## Kasalukuyang mga kagustuhan sa interface

Kasama sa Advanced Options ang Google client setup, folder/synchronization at pahintulot sa pagpapalit, pati ang partikular na kagustuhan sa pagpapalit ng XLS. **Inalis ang global na seksyon ng settings para sa Format at Text sa 0.9.32**; suportado pa rin ang lahat ng limang format. Available pa ang dating text preferences para sa legacy na operasyon, samantalang ipinapakita ang **bagong text chooser sa bawat import mula sa 0.9.36** kapag kailangan ng desisyon dahil sa kalabuan ng input o sa tahasang pag-aayos. Hindi nito ibinabalik ang inalis na global settings section.

## Mga wika at accessibility

Nagbibigay ang Windows application at installer ng **51 pagpipiliang wika**, ayon sa canonical T51 order sa `i18n/locales.json`. Pinapanatili ang napiling wika; sumusunod ang awtomatikong pagpili sa mga kagustuhan ng Windows. Sinusuportahan ng interface ang right-to-left layout para sa kaugnay na mga wika, Windows font fallback, native UI control at light/dark theme. Hindi pinatutunayan ng localization packaging at awtomatikong pagsusuri ang editorial na kalidad ng bawat salin.

## Dokumentasyon at pagbuo ng proyekto

- [Index ng dokumentasyon: kasalukuyan at historikal](../../README.md)
- [Gabay sa gumagamit](../../USER_GUIDE.md)
- [Kasalukuyang architecture](../../ARCHITECTURE_CURRENT.md)
- [Opisyal na 1.0 release at tala ng pagtanggap](../../RELEASE_1_0.md)
- [Kasalukuyang katayuan ng 1.0.0, release at CI evidence](../../RELEASE_STATUS.md)
- [Pagsusuri sa alpha 0.9.36 import at napatunayang saklaw ng test](../../IMPORT_REVIEW_0936.md)
- [Implementasyon ng 0.9.44–0.9.48 at tala ng UI acceptance](../../implementation/final-ui-20261024.md), [translation mapping ng 0.9.47](../../implementation/refinement-20261024.md), [backend regression ng 0.9.43](../../REGRESSION_0943.md) at [kahandaan para sa stable release](../../PRE_RELEASE_CHECKLIST.md)
- [Mga format at limitasyon](../../FORMATS_AND_LIMITS.md)
- [Pag-troubleshoot](../../TROUBLESHOOTING.md)
- [Checklist ng kahandaan para sa stable release](../../PRE_RELEASE_CHECKLIST.md)
- [Tala ng mga pagbabago (stable release at mga historikal na yugto)](../../../CHANGELOG.md)
- [Pag-aambag](../../../CONTRIBUTING.md)
- [Mga historikal na tala ng development](../../HISTORY.md)

## Kaugnayan sa Open in Google

Batay sa / nagmula sa **[Open in Google](https://github.com/SwatiK425/open-in-google)** ni **Swati K (SwatiK425)**. Ang na-audit na upstream reference ay `124419b9ffce1f42c696ab9068fa9db6a4a9c199`. Ang ZagoSheetsWin ay isang independiyenteng pagpapaunlad na may native na C#/.NET Windows application, recovery journal, installer at integration sa Google Sheets. Independiyente ang pinagmulang proyekto at hindi ipinakikitang nag-eendorso sa fork na ito.

---

**ZagoSheetsWin — Zagotools.** Maliit na software para sa totoong mga problema.

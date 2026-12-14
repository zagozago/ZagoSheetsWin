# ZagoSheetsWin

<details>
<summary>🌐 Language wey you wan read · Choose language</summary>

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
- **PCM - Nigerian Pidgin** — Na dis page you dey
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

**Open spreadsheet files wey dey your computer for Google Sheets from Windows.** ZagoSheetsWin na free, open-source Windows app wey **Zagotools** develop from [Open in Google](https://github.com/SwatiK425/open-in-google).

**Status: stable release 1.0.0 — [e don come out for GitHub Releases](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0).** Di app wey dem release still dey work like di final base version 0.9.48. Di release tag point to commit `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`. Di [release record](../../RELEASE_1_0.md) and [current technical documents](../../README.md) explain dis published version.

> Dis Nigerian Pidgin README don follow di English and Brazilian Portuguese documents for version 1.0.0. Pages for other languages fit still get old information; check di version notice for each page. Say di interface get 51 languages no mean say native speakers don review every translation.

## How e dey work

After you don authorize Google account and connect supported file type to di app for Windows, open spreadsheet through di app or double-click di file:

1. ZagoSheetsWin go check di local file and make backup wey you fit recover.
2. Di app go import and convert di file through official Google Drive API to Google Sheets own document format.
3. If replacement get permission and pass verification, di app go make `.url` Internet shortcut **inside di original folder** and remove di original file from there. Di recoverable backup go remain for di app private local storage.
4. Browser go open di Google Sheets document. If you open di same shortcut later, e go carry you straight to di remote document without another upload.

Replacement depend on **wetin user choose and safety checks**. For **CSV/TSV**, if cell values wey Google export no match, dem **go block replacement**. For **XLS/ODS and other supported formats wey no be text**, nobody guarantee say everything for di original spreadsheet go remain exactly di same: if required integrity and remote checks pass, complex formulas, values or features wey dem no fit prove say dem equivalent fit change during conversion, and di original file fit still turn to shortcut. Na di **verified local backup** you go use recover di original bytes. **Check di result for Google Sheets**, especially for XLS or ODS. Choose **Import as copy** (import am as copy) before you open di file if you wan keep di original for where e dey. Synchronization/network protections or serious validation errors fit still preserve di original or block di operation. Windows file wey dem mark **read-only** fit stop removal: di app go report error and preserve di source file and existing backup.

**No two-way synchronization dey**: edits wey you make online later no go write back inside di original Excel/ODS/CSV/TSV file or di original backup. ZagoSheetsWin no go overwrite remote Google Sheets document quietly because local file change.

## Spreadsheet formats wey di app support

| Input | How e dey work now | Important limits |
|---|---|---|
| `.xlsx` | Import to Google Sheets own format; eligible local files fit turn to shortcut | VBA/macros no dey supported; native import no guarantee say appearance or function go match |
| `.xls` | Di app convert binary Excel to XLSX locally; some HTML exports wey get `.xls` name dey read as tables | Some formulas, values and advanced features fit change; successful import fit replace original; use backup recover original bytes; VBA/macros no dey preserved |
| `.ods` | Di app check real OpenDocument packages and import original ODS bytes; sparse empty cells for end no need expand inside memory | Complex formulas, dates, styles and merged cells fit change even if replacement succeed; invalid files or HTML wey dem rename to `.ods` get rejected; end-to-end validation with real Google never finish |
| `.csv` | Strict parser v4: comma, semicolon, TAB, vertical bar, `sep=` hint for first line, one-column/headerless text and literal cell values | Real ambiguity go show contextual choice and preview; unsafe quotation or irregular column count get rejected; remote exported values must match before replacement |
| `.tsv` | Text import with quoted or multiline fields and versioned interpretation | One-column TSV fit dey valid; confirmed difference for values block replacement; old remote sessions keep their parser and upload payload |

Input file limit remain **20 MiB** (normalized upload data must fit too). For **new CSV/TSV v4 imports**, limits na **100,000 logical rows, 2,000,000 cells and 1,000 columns**; v1/v2 keep smaller limits, while v3 and v4 share present row and cell limits but keep their own interpretation and upload data rules. Other formats still get **50,000 rows / 500,000 cells** limits where e apply. Text field limit na **32,767 characters**. For text-only verification, XML/package limits higher (128 MiB per worksheet XML; 160 MiB expanded package), no be for XLS/ODS/XLSX generally. Successful import **no mean** complete visual or functional match. See [formats and limits](../../FORMATS_AND_LIMITS.md).

## How import, recovery and interface dey work now

**Text import (0.9.36–0.9.41):** CSV/TSV support comma, semicolon, TAB, vertical bar, correct handling of quotation and multiline fields, single-column/headerless input, optional `sep=` hint for first line, contextual choice with three-row preview if separator really get ambiguity, and limited fallback to Windows-1252. Interpretation and upload payload get version for each operation; **di app no dey reinterpret existing remote imports quietly**. New CSV/TSV imports fit get up to **100,000 logical rows and 2,000,000 cells**, subject to input/payload size and other limits. **For CSV/TSV, values wey Google export wey no match go block replacement**; fidelity differences for complex XLS/ODS remain warnings under separate 0.9.33 policy.

**Repair wey you choose yourself (0.9.36):** From **Backups → More actions → Reimport into a new document** (backup, more actions, import again inside new document), choose how to interpret CSV/TSV wey dem read wrongly before. Di app read verified original backup and make **separate** Google Sheets document. Old document, e shortcut and original operation remain as dem dey. Original backup must dey available for repair.

**How e handle failure (0.9.36–0.9.39):** Error messages remain visible after you minimize and restore window; progress wey come late no overwrite final failure, and diagnostics separate current attempt from full history. Di app no retry permanently invalid source automatically. Real separator ambiguity show highlighted **Choose separator** action and preview. If nobody sure say remote upload finish, di app reconcile am using **existing** operation marker, no recreate am blindly; e fit safely repair missing shortcut from operation journal without upload again.

**Backup policy (0.9.43):** **Cleaning na manual only.** Completed backups wey expire or qualify for deletion under quota no dey automatically removed, and di app no wait for other imports to free backup space again. If snapshot go pass quota, e fail quickly, preserve original file and direct user to **Backups** to free eligible space. **Clean expired** use configured retention period; user must choose and delete completed backups by hand. Pending/unverified backups remain protected. Retention and quota settings autosave; **no automatic cleanup switch dey**. Different source files fit still import at di same time (no global queue or file count limit).

**Reliability and memory (0.9.43):** Snapshot uploads use one buffer of exact size instead of two full copies inside memory. Remote confirmations record only numeric HTTP status; uncertain creation get rechecked with existing operation marker **without creating another document/session**. Existing Google account folders get validated without unnecessary GET requests. Low-memory errors avoid costly diagnostics and offer **Close**. Home window get fixed size, fit minimize but no fit maximize or resize. Initial client area for 1.0.0 na **540 × 190 px**, before DPI and language-related height adjustments.

**Same icon everywhere (0.9.37):** Di app, installer, native windows, file associations and `.url` shortcuts share di spreadsheet icon wey dem provide. Existing Zagotools logos and original project MIT credits no change.

## Functional improvements wey come from 0.9.44–0.9.48

**Pending operations (0.9.44):** Backups wey never finish still show as **pending**. For **another independent opening later**, if earlier operation don safely resume or reconcile and dem confirm say e Google document no dey, fresh import fit start while previous backup, remote association and history remain. Dis no dey happen for simultaneous opening, ambiguous/failed remote checks, or retry inside di same opening. Pending status no be proof say you fit discard original bytes.

**New Windows interface design (0.9.45–0.9.47):** Consistent visual headers, aligned controls, settings, advanced options, first-use wizard, About/Licenses and backup cards. Recovery sidebar get independent sections wey start collapsed: **Settings**, **Space used** and **Tip**. Checkboxes reflect rows wey user really select; storage figures show real data, no change quota policy. 0.9.47 text improvements use **85 strings across di existing 51 languages** from approved CSV; no language added or removed. First-use wizard still get three steps.

**Final interface adjustments (0.9.48):** Installer language selector size and branded side panel, backup sidebar width and storage meter bounds, smaller *body* text (headings no change), vertical button alignment and local-language error text wrapping. **Select all / Clear selection** work with native UI batches of 32 items and temporary spinner, without changing wetin qualify for deletion. Redundant header selection control removed, but row checkboxes remain. Final visual changes align home folder icon, arrow wrapping for **More actions**, bold prefixes for recovery summaries and shortcut tips. Current RTL hotfix keep physical inner margins for mirrored Home/Settings layouts; e no change file processing.

**Scope and validation:** Published 1.0.0 base on 0.9.48 including [approved RTL hotfix](../../implementation/rtl-insets-20261024.md). [Local core #40164076301](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301) and [protected distribution #40164076287](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287) pass on di release commit (protected build attempt 2). Release record report 407 tests wey pass and 1 wey dem no run; offline CI and recorded maintainer acceptance no prove every real Google conversion or recovery case. See [release status](../../RELEASE_STATUS.md).

## Installation and first use

1. Download `ZagoSheetsWin-Setup-win-x64.exe` from [official 1.0.0 release](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0) with `SHA256SUMS.txt` and `build-info.json`. Verify published SHA-256 and build metadata. Official protected build na [run 40164076287, attempt 2](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287). Di installer **no get Authenticode signature**; Windows fit show unknown publisher or reputation warning. Checksum show whether di bytes match published reference, no be proof of publisher identity or absence of malware. No disable Windows security features; investigate explicit malware detections separately.
2. Run `ZagoSheetsWin-Setup-win-x64.exe` for Windows 11 x64. Installation na per user; you no need manually edit Windows defaults.
3. Complete di three-page first-use assistant, including Google authorization through browser. You no need create your own Google Cloud project for normal distribution builds wey include desktop OAuth configuration.
4. Go **Windows Settings → Apps → Default apps** to choose ZagoSheetsWin for supported extensions wey you wan open by double-click. Di app register as option but no change your defaults quietly.
5. Start with test spreadsheet wey no important and check di resulting Sheets document, local shortcut, backup and restoration.

Di app get native four-page tutorial separate from di three-page first-use assistant. **Help** button for home screen go open Zagotools URL for your language; **dem never verify whether dat web page dey available**. Use versioned GitHub guides for dependable instructions. Default appearance na **light theme**; you fit choose dark theme.

For current procedures use [user guide](../../USER_GUIDE.md) and [troubleshooting](../../TROUBLESHOOTING.md). **No follow `SETUP.md` to install dis app:** dat file explain old PowerShell tool from original project.

## Backups and recovery

Di app keep snapshot of original bytes before replacement, even for conversions wey fidelity no sure. Default policy na **30 days retention** with **200 MB storage quota**, wey you fit set up to **1,000 MB (1 GB)**. **No automatic cleanup dey for 1.0.0** (policy start for 0.9.43): user must deliberately choose backups to delete or run **Clean expired**. Age threshold decide which backups qualify for dat manual action, no be scheduled deletion. No background service or quota rotation switch dey. Retention and quota settings **save automatically**. Full quota **block new snapshot without deleting completed backups or changing original file** and offer manual cleanup guidance. List get sortable **File, Date, Size, Status** columns and narrow selection checkbox column. **Each row checkbox reflect actual native selection** (including Ctrl/Shift); bulk actions use rows wey user really select. **Select all** and **Clear selection** work in short UI-thread batches with temporary spinner, no change backup eligibility. To delete selected backups, confirmation dey necessary, with stronger safeguards for pending operations. After successful replacement, di app show local confirmation with **Backups** button and persistent **Don't show again** option (only one confirmation at a time).

From **Backups/Recovery**, users fit restore to new local destination, continue existing operation as copy, finish eligible replacement, and export diagnostics wey dem filter for privacy. No delete `%LOCALAPPDATA%\SheetsWindows` to troubleshoot: recovery state dey there. Di uninstaller intentionally preserve local state and Google documents.

## Google, security and privacy

Di app use desktop OAuth flow with PKCE and Google Drive scope `https://www.googleapis.com/auth/drive.file`. Windows DPAPI protect user tokens locally. Spreadsheet content go directly to Google APIs, no pass through Zagotools server. Diagnostic files no contain cell contents, OAuth tokens or Google account identifiers. Suggested diagnostic **filename** fit include sanitized local base filename: check filenames before you share.

Source code dey available under **MIT license**, with copyright and attribution for Swati K / [Open in Google](https://github.com/SwatiK425/open-in-google) preserved. Third-party libraries fit get separate license terms; check [LICENSE](../../../LICENSE), [ATTRIBUTION.md](../../../ATTRIBUTION.md), [NOTICE.md](../../../NOTICE.md) and [third-party notices](../../../third-party/NOTICE.md).

Privacy and terms: [Privacy](https://zagotools.top/legal.html#privacidade), [Terms](https://zagotools.top/legal.html#termos), [Licenses](https://zagotools.top/legal.html#licencas). Web help URL dey inside di app but **dem never verify public availability here**; for now use versioned [documentation index](../../README.md).

## Current interface preferences

Advanced Options get Google client setup, folder/synchronization and replacement consent, plus special XLS replacement preference. **Global Formats and Text settings section removed for 0.9.32**; all five formats still dey supported. Existing text preferences still dey available for old operations, while **new 0.9.36 per-import text chooser** show if input ambiguity need decision or during explicit repair. E no bring back di removed global settings section.

## Languages and accessibility

Windows app and installer offer **51 language choices** following canonical T51 order for `i18n/locales.json`. Language wey user select remain saved; automatic selection follow Windows preferences. Interface support right-to-left layouts for relevant languages, Windows fallback fonts, native UI controls and light/dark themes. Localization packaging and automated checks no certify editorial quality of every translation.

## Project documents and development

- [Documentation index: current and historical](../../README.md)
- [User guide](../../USER_GUIDE.md)
- [Current architecture](../../ARCHITECTURE_CURRENT.md)
- [Official 1.0 release and acceptance record](../../RELEASE_1_0.md)
- [Current 1.0.0 status, release and CI evidence](../../RELEASE_STATUS.md)
- [Alpha 0.9.36 import review and verified test scope](../../IMPORT_REVIEW_0936.md)
- [0.9.44–0.9.48 implementation and UI acceptance record](../../implementation/final-ui-20261024.md), [0.9.47 translation mapping](../../implementation/refinement-20261024.md), [0.9.43 backend regression](../../REGRESSION_0943.md) and [stable release readiness](../../PRE_RELEASE_CHECKLIST.md)
- [Formats and limits](../../FORMATS_AND_LIMITS.md)
- [Troubleshooting](../../TROUBLESHOOTING.md)
- [Stable release readiness checklist](../../PRE_RELEASE_CHECKLIST.md)
- [Changelog (stable release and historical development milestones)](../../../CHANGELOG.md)
- [How to contribute](../../../CONTRIBUTING.md)
- [Historical development records](../../HISTORY.md)

## Relationship with Open in Google

Based on / derived from **[Open in Google](https://github.com/SwatiK425/open-in-google)** by **Swati K (SwatiK425)**. Audited reference of di original project na `124419b9ffce1f42c696ab9068fa9db6a4a9c199`. ZagoSheetsWin na independent development with native C#/.NET Windows app, recovery journal, installer and Google Sheets integration. Di original project dey independent and we no claim say e endorse dis fork.

---

**ZagoSheetsWin — Zagotools.** Small software for real problems.

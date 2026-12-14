# ZagoSheetsWin

<details>
<summary>🌐 文件語言 · 揀選語言</summary>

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
- **YUE - 粵語 / Cantonese (yue)** — 目前頁面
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

**喺 Windows 用 Google 試算表開啟本機試算表檔案。** ZagoSheetsWin 係由 **Zagotools** 開發嘅免費開源 Windows 應用程式，源自 [Open in Google](https://github.com/SwatiK425/open-in-google)。

**狀態：穩定版 1.0.0 — [已喺 GitHub Releases 發佈](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0)。** 已發佈嘅應用程式保留最終基準版本 0.9.48 嘅功能行為。發佈標籤指向提交 `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`。[發佈記錄](../../RELEASE_1_0.md) 同 [現行技術文件](../../README.md) 說明已發佈嘅版本。

> 呢份粵語 README 已經同 1.0.0 嘅英文同巴西葡萄牙文文件同步。其他語言頁面可能仍然保留歷史資料；請留意各頁嘅版本提示。提供 51 種介面語言，唔代表每份翻譯都經過母語使用者嘅編輯審閱。

## 運作方式

授權 Google 帳戶，同埋喺 Windows 將支援嘅檔案類型關聯到應用程式之後，可以透過程式開啟試算表，或者雙擊檔案：

1. ZagoSheetsWin 驗證本機檔案，並建立可以還原嘅備份。
2. 程式透過官方 Google Drive API 匯入檔案，轉換成 Google 試算表原生格式文件。
3. 如果容許取代檔案而且驗證成功，程式會**喺原本嘅資料夾入面**建立 `.url` 網際網路捷徑，並將原檔由嗰個位置移除。可還原嘅備份仍然保留喺程式專用嘅本機儲存空間。
4. 瀏覽器開啟 Google 試算表文件。之後開啟同一個捷徑，就會直接進入遠端文件，唔使再次上載。

取代檔案取決於**使用者偏好同安全檢查**。對於 **CSV/TSV**，Google 匯出嘅儲存格數值有差異就會**阻止取代原檔**。對於 **XLS/ODS 同其他支援嘅非文字格式轉換**，唔保證試算表完全保真：即使通過必要嘅完整性同遠端檢查，無法證明等效嘅複雜公式、數值或功能仍然可能經過轉換而改變，原檔亦可能照樣俾捷徑取代。**經驗證嘅本機備份**可以用嚟還原原始位元組。尤其使用 XLS 或 ODS 時，**請喺 Google 試算表檢查結果**。如果想保留原檔喺原位，開啟之前揀 **以副本方式匯入**。同步／網絡保護或者嚴重驗證失敗仍然可能保留原檔或阻止操作。Windows 標記為**唯讀**嘅檔案可能無法移除；程式會報錯，並保留來源檔案同現有備份。

**冇雙向同步**：之後喺網上做嘅修改唔會寫返入原本嘅 Excel/ODS/CSV/TSV 檔案或者原始備份。本機檔案改變之後，ZagoSheetsWin 唔會靜靜雞覆寫遠端 Google 試算表文件。

## 支援嘅試算表格式

| 輸入 | 現行行為 | 重要限制 |
|---|---|---|
| `.xlsx` | 匯入 Google 試算表原生格式；符合條件嘅本機檔案可以由捷徑取代 | 唔支援 VBA／巨集；原生匯入唔保證外觀同功能等效 |
| `.xls` | 二進制 Excel 喺本機轉換成 XLSX；部分以 `.xls` 命名嘅 HTML 匯出檔案會當作表格讀取 | 部分公式、數值同進階功能可能改變；匯入成功都可能取代原檔；用備份還原原始位元組；唔保留 VBA／巨集 |
| `.ods` | 檢查真正嘅 OpenDocument 套件，使用原始 ODS 位元組匯入；尾端稀疏空白儲存格唔會喺記憶體展開 | 即使成功取代，複雜公式、日期、樣式同合併儲存格仍可能改變；無效檔案或改名為 `.ods` 嘅 HTML 會被拒絕；真實 Google 環境端對端驗證仍未完成 |
| `.csv` | 嚴格 v4 剖析器，支援逗號、分號、TAB、直線分隔符、首行 `sep=` 提示、單欄／冇標題文字同原樣儲存格數值 | 真正有歧義時提供按情境選擇同預覽；拒絕不安全嘅引號用法或唔一致嘅欄數；遠端匯出數值必須相符先可以取代 |
| `.tsv` | 支援引號內或多行欄位嘅文字匯入，解析方式按版本管理 | 單欄 TSV 可以係有效檔案；確認數值唔相符就阻止取代；舊有遠端工作階段保留原本剖析器同上載資料 |

輸入檔案大小上限仍然係 **20 MiB**（正規化之後嘅上載資料亦必須符合上限）。**新 CSV/TSV v4 匯入**上限為 **100,000 個邏輯列、2,000,000 個儲存格同 1,000 欄**；v1/v2 保留較低上限，v3 同 v4 共用現行列數／儲存格上限，但保留各自嘅解析同上載資料規則。其他格式喺適用情況下保留 **50,000 列 / 500,000 個儲存格**上限。每個文字欄位最多 **32,767 個字元**。只限文字格式驗證使用較高嘅 XML／套件上限（每張工作表 XML 為 128 MiB；展開套件為 160 MiB），唔係普遍適用於 XLS/ODS/XLSX。匯入成功**唔代表**外觀同功能完全保真。請參閱[格式同限制](../../FORMATS_AND_LIMITS.md)。

## 現行匯入、復原同介面行為

**文字匯入（0.9.36–0.9.41）：** CSV/TSV 支援逗號、分號、TAB、直線分隔符、精確處理引號同多行欄位、單欄／冇標題輸入、可選嘅首行 `sep=` 提示、分隔符確實有歧義時提供按情境選擇同三列預覽，以及有限度使用 Windows-1252 作後備編碼。解析方式同上載資料按操作版本管理；**現有遠端匯入絕對唔會被靜默重新解析**。受輸入／上載大小同其他限制約束，新 CSV/TSV 匯入可包含最多 **100,000 個邏輯列同 2,000,000 個儲存格**。**CSV/TSV 嘅 Google 匯出數值唔相符就阻止取代原檔**；複雜 XLS/ODS 嘅保真差異則按照獨立嘅 0.9.33 政策保留為警告。

**明確修復（0.9.36）：** 喺 **備份 → 更多操作 → 重新匯入新文件** 揀選之前讀錯嘅 CSV/TSV 解析方式。程式讀取經驗證嘅原始備份，建立**另一份獨立** Google 試算表文件。舊文件、佢嘅捷徑同原始操作保持不變。修復需要原始備份仍然存在。

**失敗處理（0.9.36–0.9.39）：** 視窗最小化再還原之後，錯誤訊息仍然可見；遲到嘅進度訊息唔會覆蓋最終失敗狀態，診斷資料會分開當前嘗試同完整歷史。永久無效嘅來源檔案唔會自動重試。分隔符確實有歧義時會突出顯示 **揀選分隔符** 操作同預覽。遠端上載完成狀態不明時，會根據**現有**操作標記重新核對，唔會盲目重建；遺失嘅捷徑可以透過操作日誌安全修復，唔使再次上載。

**備份政策（0.9.43）：** **只可以手動清理。** 已完成而且過期或符合配額刪除條件嘅備份唔會自動移除；程式亦唔再等其他匯入釋放備份容量。如果快照會超出配額，操作會即時失敗、保留原檔，並引導使用者前往 **備份** 釋放符合條件嘅空間。**清理過期備份** 會使用已設定嘅保留期限；揀選同刪除已完成備份必須由使用者明確執行。待處理／未驗證備份仍然受保護。保留期限同配額自動儲存；**冇自動清理開關**。唔同來源檔案仍然可以同時匯入（冇全域匯入佇列或者檔案數目上限）。

**可靠性同記憶體（0.9.43）：** 快照上載使用一個精確大小嘅緩衝區，而唔係喺記憶體保留兩份完整副本。遠端確認只記錄數字 HTTP 狀態；建立結果不明時會根據現有操作標記再檢查，**唔會建立另一份文件／工作階段**。驗證現有 Google 帳戶資料夾時唔會發出多餘 GET 請求。記憶體不足時會避免高成本診斷，並提供 **關閉** 選項。主視窗大小固定，可以最小化，但唔可以最大化或調整大小。1.0.0 初始用戶端區域為 **540 × 190 px**，未計 DPI 同語言相關高度調整。

**統一圖示（0.9.37）：** 程式、安裝程式、原生視窗、檔案關聯同 `.url` 捷徑共用所提供嘅試算表圖示。現有 Zagotools 標誌同上游 MIT 署名保持不變。

## 承接 0.9.44–0.9.48 嘅功能改進

**待處理操作（0.9.44）：** 未完成備份繼續顯示為**待處理**。喺**之後一次獨立開啟檔案**時，如果之前操作已安全繼續或核對，而且確認相關 Google 文件不存在，就可能開始新匯入，同時保留舊備份、遠端關聯同歷史。呢個行為唔適用於同時開啟、遠端檢查有歧義或失敗，或者同一次開啟入面嘅重試。待處理狀態唔係可以丟棄原始位元組嘅證明。

**重新設計 Windows 介面（0.9.45–0.9.47）：** 統一視覺標題、控制項對齊、設定、進階選項、首次使用精靈、關於／授權同備份卡片。復原側欄包含獨立而且初始收合嘅 **設定**、**已用空間** 同 **提示** 區段。核取方格反映真正選中嘅列；儲存空間指標反映實際數據，唔改變配額政策。0.9.47 文字改進使用已核准 CSV 入面**現有 51 種語言嘅 85 個字串**；冇新增或移除語言。首次使用精靈仍然係三個步驟。

**最終介面調整（0.9.48）：** 安裝程式語言選擇器尺寸同品牌側面板、備份側欄闊度同空間量度範圍、縮細*內文*（標題不變）、按鈕垂直對齊同本地化錯誤文字換行。**全選／清除選取** 喺原生 UI 以每批 32 個項目處理，顯示暫時嘅旋轉指示器，唔改變可刪除條件。移除標題上多餘嘅選取控制項，但保留每列核取方格。最後嘅視覺調整包括主畫面資料夾圖示對齊、**更多操作** 箭嘴換行，以及將復原摘要同捷徑提示嘅前綴加粗。現行 RTL 修正保留鏡像主畫面／設定布局嘅實際內距，唔改變檔案處理。

**範圍同驗證：** 已發佈嘅 1.0.0 基於 0.9.48，包括[已核准嘅 RTL 修正](../../implementation/rtl-insets-20261024.md)。[Local core #40164076301](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301) 同 [受保護發佈建置 #40164076287](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287) 喺發佈提交上通過（受保護建置第二次嘗試）。發佈記錄顯示 407 個測試通過、1 個未執行；離線 CI 同維護者已記錄嘅驗收，唔代表已證明所有真實 Google 轉換或復原情況。請參閱[發佈狀態](../../RELEASE_STATUS.md)。

## 安裝同首次使用

1. 由[官方 1.0.0 發佈頁面](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0) 下載 `ZagoSheetsWin-Setup-win-x64.exe`、`SHA256SUMS.txt` 同 `build-info.json`。驗證已公佈嘅 SHA-256 同建置中繼資料。官方受保護建置係 [執行 40164076287，第二次嘗試](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287)。安裝程式**冇 Authenticode 數碼簽署**；可能出現未知發行者或信譽警告。校驗和確認位元組同已公佈參考值相符，唔能夠證明發行者身份或冇惡意程式。唔好停用 Windows 安全功能；明確嘅惡意程式偵測需要另行調查。
2. 喺 Windows 11 x64 執行 `ZagoSheetsWin-Setup-win-x64.exe`。按使用者安裝，唔需要手動編輯 Windows 預設值。
3. 完成三頁首次使用精靈，包括透過瀏覽器授權 Google。內置桌面 OAuth 設定嘅一般發佈建置唔需要自行建立 Google Cloud 專案。
4. 喺 **Windows 設定 → 應用程式 → 預設應用程式**，為想雙擊開啟嘅支援副檔名選擇 ZagoSheetsWin。程式會註冊為可選項，但唔會靜默改變預設值。
5. 先用唔重要嘅測試試算表，驗證結果文件、本機捷徑、備份同還原。

程式有四頁原生教學，獨立於三頁首次使用精靈。主畫面嘅 **說明** 按鈕會開啟對應語言嘅 Zagotools URL；**未驗證嗰個網頁是否可用**。要獲取可靠操作指引，請用 GitHub 上有版本記錄嘅指南。預設外觀係 **淺色主題**；亦可以揀深色主題。

現行操作請參閱[使用者指南](../../USER_GUIDE.md) 同 [疑難排解](../../TROUBLESHOOTING.md)。**唔好跟 `SETUP.md` 安裝呢個程式：** 嗰份檔案記錄嘅係舊上游 PowerShell 工具。

## 備份同復原

取代原檔之前會保留原始位元組快照，即使轉換保真程度未能確定亦一樣。預設政策係 **保留 30 日** 同 **200 MB 儲存配額**，可以設定到 **1,000 MB (1 GB)**。**1.0.0 唔會自動清理**（由 0.9.43 引入嘅政策）：使用者必須明確揀選要刪除嘅備份，或者執行 **清理過期備份**。時間門檻只決定嗰個手動操作嘅資格，唔係排程刪除。冇背景服務或者配額自動輪替開關。保留期限同配額設定**自動儲存**。配額用盡時會**阻止新快照，唔會刪除已完成備份或者改變原檔**，並提供手動清理指引。清單有可排序嘅 **檔案、日期、大小、狀態** 欄同窄身核取方格欄。**每列核取方格反映原生選取狀態**（包括 Ctrl/Shift）；批次操作使用真正選中嘅列。**全選** 同 **清除選取** 喺 UI 執行緒以細批次處理，並顯示暫時旋轉指示器，唔改變備份資格。刪除選中備份需要確認；待處理操作有更強保護。成功取代之後，程式顯示本機確認，附有 **備份** 按鈕同持久嘅 **唔好再顯示** 選項（同一時間只顯示一個確認）。

喺 **備份／復原** 可以還原至新本機位置、以副本方式繼續現有操作、完成符合條件嘅取代，同匯出經私隱過濾嘅診斷資料。唔好為疑難排解而刪除 `%LOCALAPPDATA%\SheetsWindows`：入面包含復原狀態。解除安裝程式特意保留本機狀態同 Google 文件。

## Google、安全同私隱

程式使用有 PKCE 嘅桌面 OAuth 流程，以及 Google Drive 權限範圍 `https://www.googleapis.com/auth/drive.file`。使用者權杖喺本機由 Windows DPAPI 保護。試算表內容直接傳送去 Google API，唔經 Zagotools 伺服器。診斷檔案唔包含儲存格內容、OAuth 權杖或 Google 帳戶識別碼。建議嘅診斷**檔案名稱**可能包含經清理嘅本機基本檔名；分享之前請檢查檔名。

原始碼以 **MIT 授權條款**提供，保留 Swati K / [Open in Google](https://github.com/SwatiK425/open-in-google) 嘅版權同署名。第三方程式庫可能有獨立授權條款；請參閱 [LICENSE](../../../LICENSE)、[ATTRIBUTION.md](../../../ATTRIBUTION.md)、[NOTICE.md](../../../NOTICE.md) 同 [第三方聲明](../../../third-party/NOTICE.md)。

私隱同條款：[私隱](https://zagotools.top/legal.html#privacidade)、[條款](https://zagotools.top/legal.html#termos)、[授權](https://zagotools.top/legal.html#licencas)。程式內已整合網上說明 URL，但**未喺呢度驗證公開可用性**；暫時請使用有版本記錄嘅[文件索引](../../README.md)。

## 現行介面偏好

進階選項包括 Google 用戶端設定、資料夾／同步、取代同意，以及專用 XLS 取代偏好。**全域格式同文字設定區段已喺 0.9.32 移除**；五種格式全部繼續受支援。現有文字偏好仍可供舊操作使用，而 **0.9.36 新增嘅逐次匯入文字選擇器**只會喺輸入歧義需要決定或者明確修復時出現。佢唔會恢復已移除嘅全域設定區段。

## 語言同無障礙

Windows 程式同安裝程式提供 **51 種語言選擇**，遵循 `i18n/locales.json` 入面嘅 T51 標準順序。所選語言會保留；自動選擇跟隨 Windows 偏好。介面支援相關語言嘅由右至左布局、Windows 後備字型、原生 UI 控制項同淺色／深色主題。本地化套件同自動檢查唔能夠認證每份翻譯嘅編輯質素。

## 專案文件同開發

- [文件索引：現行同歷史記錄](../../README.md)
- [使用者指南](../../USER_GUIDE.md)
- [現行架構](../../ARCHITECTURE_CURRENT.md)
- [官方 1.0 發佈同驗收記錄](../../RELEASE_1_0.md)
- [現行 1.0.0 狀態、發佈同 CI 證據](../../RELEASE_STATUS.md)
- [Alpha 0.9.36 匯入審查同已驗證測試範圍](../../IMPORT_REVIEW_0936.md)
- [0.9.44–0.9.48 實作同 UI 驗收記錄](../../implementation/final-ui-20261024.md)、[0.9.47 翻譯對照](../../implementation/refinement-20261024.md)、[0.9.43 後端回歸測試](../../REGRESSION_0943.md) 同 [穩定版發佈準備](../../PRE_RELEASE_CHECKLIST.md)
- [格式同限制](../../FORMATS_AND_LIMITS.md)
- [疑難排解](../../TROUBLESHOOTING.md)
- [穩定版發佈準備清單](../../PRE_RELEASE_CHECKLIST.md)
- [變更記錄（穩定版同歷史開發里程碑）](../../../CHANGELOG.md)
- [參與貢獻](../../../CONTRIBUTING.md)
- [歷史開發記錄](../../HISTORY.md)

## 同 Open in Google 嘅關係

以 **Swati K (SwatiK425)** 嘅 **[Open in Google](https://github.com/SwatiK425/open-in-google)** 為基礎／由佢衍生。已審核嘅上游參考提交為 `124419b9ffce1f42c696ab9068fa9db6a4a9c199`。ZagoSheetsWin 係獨立發展嘅專案，包含原生 C#/.NET Windows 程式、復原日誌、安裝程式同 Google 試算表整合。上游專案保持獨立，並冇聲稱佢認可呢個分支。

---

**ZagoSheetsWin — Zagotools.** 用小型軟件解決實際問題。

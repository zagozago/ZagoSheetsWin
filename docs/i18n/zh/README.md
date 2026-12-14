# ZagoSheetsWin

<details>
<summary>🌐 文档语言 · 选择语言</summary>

- [EN - English](../../../README.md)
- **ZH - 中文 / Chinese (Simplified) (zh)** — 当前页面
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

**在 Windows 中直接用 Google Sheets（Google 表格）打开本地电子表格文件。** ZagoSheetsWin 是由 **Zagotools** 开发的免费开源 Windows 应用程序，源自 [Open in Google](https://github.com/SwatiK425/open-in-google)。

**状态：稳定版 1.0.0 — [已在 GitHub Releases 发布](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0)。** 发布版保留最终 0.9.48 基线的功能行为。发布标签指向提交 `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`。[发布记录](../../RELEASE_1_0.md)和[当前技术文档](../../README.md)描述已发布的版本。

> 本简体中文 README 已与 1.0.0 的英文和巴西葡萄牙文说明同步。其他语言页面可能仍是历史快照，请查看各页版本说明。提供 51 种界面语言并不意味着所有译文均已完成母语编辑审校。

## 工作原理

授权 Google 帐号并在 Windows 中关联受支持的文件类型后，可以通过应用程序打开电子表格，也可以双击文件：

1. ZagoSheetsWin 验证本地文件并创建可恢复的备份。
2. 应用通过官方 Google Drive API 导入文件，将其转换为原生 Google 表格文档。
3. 当允许替换且验证通过时，应用在**原文件夹**创建 `.url` Internet 快捷方式，并移走该处的原始文件。可恢复备份保留在应用的本地私有存储中。
4. 浏览器打开 Google 表格文档。以后打开同一个快捷方式即可直接访问远程文档，无需再次上传。

替换取决于**用户偏好和安全检查**。对于 **CSV/TSV**，Google 导出的单元格值存在差异时，**禁止替换原文件**。对于 **XLS/ODS 和其他受支持的非文本格式**，不保证完整的电子表格保真度：如果必需的完整性检查和远程检查通过，即使复杂公式、值或功能的等效性无法证明，文件也可能完成转换并被快捷方式替换。可通过**已验证的本地备份**恢复原始字节。**请在 Google 表格中检查结果**，尤其是 XLS 或 ODS。若要在原处保留文件，请在打开前选择**作为副本导入**。同步目录、网络位置的保护措施或严重验证失败仍可能保留原文件或阻止操作。Windows 的**只读**属性可能阻止移除文件：应用会报告错误并保留源文件和现有备份。

**不提供双向同步**：此后在线进行的编辑不会回写到原始 Excel/ODS/CSV/TSV 文件或其原始备份。本地文件发生变化后，ZagoSheetsWin 不会静默覆盖远程 Google 表格文档。

## 支持的电子表格格式

| 输入 | 当前行为 | 重要限制 |
|---|---|---|
| `.xlsx` | 导入为原生 Google 表格；符合条件的本地文件可被快捷方式替换 | 不支持 VBA/宏；原生导入不保证视觉或功能等效 |
| `.xls` | 二进制 Excel 文件先在本地转换成 XLSX；部分以 `.xls` 命名的 HTML 导出文件按表格读取 | 部分公式、值和高级功能可能变化；成功导入后仍可能替换原文件；可从备份恢复原始字节；不会保留 VBA/宏 |
| `.ods` | 验证真实 OpenDocument 包并用原始 ODS 字节导入；不在内存中展开尾部重复空单元格 | 复杂公式、日期、样式和合并单元格可能在成功替换后发生变化；拒绝无效或将 HTML 改名为 `.ods` 的文件；真实 Google 端到端验证仍待完成 |
| `.csv` | 严格 v4 解析器，支持逗号、分号、TAB、竖线、首行 `sep=` 提示、单列/无表头文本和字面值单元格 | 真正的歧义会触发按次选择和预览；拒绝不安全的引号结构或不规则列宽；替换前远程导出的值必须匹配 |
| `.tsv` | 支持带引号和多行字段的文本导入，并记录解析版本 | 单列 TSV 可以有效；确认值不匹配时禁止替换；旧远程会话保留原解析器和上传载荷 |

输入文件上限为 **20 MiB**（规范化后的上传载荷也必须符合限制）。**新的 CSV/TSV v4 导入**上限为 **100,000 条逻辑记录、2,000,000 个单元格和 1,000 列**；v1/v2 上限较小，v3/v4 使用相同的当前行数和单元格数上限，同时保留各自的解析及载荷语义。其他格式在适用时仍为 **50,000 行 / 500,000 个单元格**。文本字段上限为 **32,767 个字符**。仅文本校验使用较高的 XML/包上限（每个工作表 XML 128 MiB；展开后的包 160 MiB），并非普遍适用于 XLS/ODS/XLSX。导入成功**不等于**完全保留外观和功能。参见[格式与限制](../../FORMATS_AND_LIMITS.md)。

## 当前导入、恢复及界面行为

**文本导入（0.9.36–0.9.41）：** CSV/TSV 支持逗号、分号、TAB、竖线、精确的引号与多行处理、单列/无表头输入、可选首行 `sep=` 提示、真正存在歧义时的按次选择与三行预览，以及受控的 Windows-1252 回退。每次操作记录解析和上传载荷的版本；**绝不会静默重新解析现有远程导入**。新 CSV/TSV 导入最多 **100,000 条逻辑记录和 2,000,000 个单元格**，还须满足输入、载荷及其他限制。**CSV/TSV 中 Google 导出的值不匹配会禁止替换**；复杂 XLS/ODS 的保真度差异按 0.9.33 的独立策略作为警告。

**显式修复（0.9.36）：** 从**备份 → 更多操作 → 重新导入到新文档**选择此前误读的 CSV/TSV 的解析方式。应用读取已验证的原始备份，创建**独立的** Google 表格文档。旧文档、快捷方式和原操作均不受影响。修复需要原始备份可用。

**故障处理（0.9.36–0.9.39）：** 最小化/还原后仍显示错误，迟到的进度不会覆盖最终错误，诊断区分当前尝试与完整历史。永久无效的源文件不会自动重试。真实分隔符歧义会突出显示**选择分隔符**操作和预览。远程上传结果不确定时，依据**现有**操作标记进行核对，不盲目重建；可利用操作日志安全修复缺失快捷方式，无需重新上传。

**备份策略（0.9.43）：****仅手动清理**。已过期或符合配额清理条件的已完成备份均不会自动删除，应用也不再等待其他导入释放备份容量。如果快照将超出配额，操作会立即失败，保留原文件，并引导用户前往**备份**释放符合条件的空间。**清理过期备份**使用配置的保留期；选择和删除已完成备份须由用户明确执行。待完成或未验证的备份仍受保护。保留期和配额自动保存；**没有自动清理开关**。不同源文件仍可并行导入（没有全局导入队列或文件数量上限）。

**可靠性和内存（0.9.43）：** 快照上传只使用一个精确大小的缓冲区，而非两个完整内存副本。远程确认仅记录数字 HTTP 状态码；创建结果不确定时，通过现有操作标记再次核对，**不创建新文档或会话**。验证 Google 帐号现有文件夹时不进行冗余 GET 请求。内存不足异常避免高开销诊断，并提供**关闭**操作。主页窗口保持固定大小，可最小化，但不能最大化或调整大小。1.0.0 初始客户区为 **540 × 190 px**（DPI 和语言相关高度调整之前）。

**统一图标（0.9.37）：** 应用、安装程序、原生窗口、文件关联和 `.url` 快捷方式共用提供的电子表格图标。现有 Zagotools 标志和上游 MIT 署名不变。

## 继承自 0.9.44–0.9.48 的功能改进

**待完成操作（0.9.44）：** 未完成的备份仍显示为**待完成**。在**后续独立打开**时，如果较早操作已被安全恢复/核对，并确认其 Google 文档不存在，可以启动新的导入，同时保留此前备份、远程关联和历史。并发打开、远程检查失败或不明确、同一次打开内重试时不会触发。待完成状态不证明可丢弃原始字节。

**重新设计的 Windows 界面（0.9.45–0.9.47）：** 统一视觉标题、控件对齐、设置、高级选项、首次使用向导、关于/许可证和备份卡片。恢复侧栏包含相互独立且初始折叠的**设置**、**已用空间**和**提示**区域。复选框反映实际选中的行；存储指标反映真实数据，不改变配额策略。0.9.47 使用已批准 CSV 中的 **85 条文本，覆盖现有 51 种语言**，未增删语言。首次使用向导仍为三个步骤。

**最终界面调整（0.9.48）：** 安装程序语言选择器尺寸及品牌侧板、备份侧栏宽度和容量条边界、较小的正文（标题不变）、垂直对齐的按钮、本地语言错误换行。**全选 / 清除选择**在原生界面中每批处理 32 项并显示临时旋转指示器，不改变可删除范围。移除多余的表头选择控件，保留每行复选框。最终视觉优化对齐主页文件夹图标、控制**更多操作**箭头换行、加粗恢复摘要和快捷键提示的前缀。当前 RTL 修复保留镜像布局中主页/设置的物理边距，不改变文件处理。

**范围和验证：** 已发布的 1.0.0 基于 0.9.48，包括[已批准的 RTL 修复](../../implementation/rtl-insets-20261024.md)。[Local core #40164076301](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301) 和[受保护分发 #40164076287](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287) 在发布提交上通过（受保护构建第 2 次尝试）。发布记录报告 407 项测试通过、1 项未执行；离线 CI 和维护者记录的验收不能证明所有真实 Google 转换和恢复场景均有效。参见[发布状态](../../RELEASE_STATUS.md)。

## 安装和首次使用

1. 从[官方 1.0.0 发布页](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0)下载 `ZagoSheetsWin-Setup-win-x64.exe`、`SHA256SUMS.txt` 和 `build-info.json`。核对发布的 SHA-256 及构建元数据。官方受保护构建是[运行 40164076287，第 2 次尝试](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287)。安装程序**没有 Authenticode 签名**，可能出现未知发布者或信誉警告。校验和只用于对照已发布参考值识别字节，不能证明发布者身份或无恶意软件。不要关闭 Windows 安全功能；明确的恶意软件检测应单独调查。
2. 在 Windows 11 x64 上运行 `ZagoSheetsWin-Setup-win-x64.exe`。按用户安装，无需手动编辑 Windows 默认关联。
3. 完成三页首次使用向导，包括通过浏览器授权 Google。普通分发包内置桌面 OAuth 配置，无需自行创建 Google Cloud 项目。
4. 在 **Windows 设置 → 应用 → 默认应用**中为希望双击打开的受支持扩展名选择 ZagoSheetsWin。应用仅注册为候选项，不会静默更改默认设置。
5. 先使用可丢弃的测试电子表格，验证 Google 表格文档、快捷方式、备份和恢复。

应用有独立于三页首次使用向导的四页原生教程。主页**帮助**按钮打开 Zagotools 的对应语言 URL；**尚未验证该网页是否可访问**。可靠的操作说明请使用 GitHub 中的版本化指南。默认外观为**浅色主题**，可选择深色。

参见[用户指南](../../USER_GUIDE.md)和[故障排除](../../TROUBLESHOOTING.md)。**不要按 `SETUP.md` 安装本应用**：该文件描述的是旧上游 PowerShell 工具。

## 备份和恢复

替换前保留原始字节快照，包括保真度不确定的转换。默认**保留期 30 天、存储配额 200 MB**，最高可设为 **1,000 MB（1 GB）**。**1.0.0 不进行自动清理**（策略自 0.9.43 引入）：用户必须明确选择要删除的备份，或执行**清理过期备份**。时间阈值只决定手动操作的资格，不是定时删除计划。没有后台服务或配额轮换开关。保留期和配额**自动保存**。配额耗尽时**阻止新快照，不删除已完成备份，也不改变原文件**，并提供手动清理指引。列表含可排序的**文件、日期、大小、状态**列，以及窄复选框列。**每行复选框反映原生选择状态**（包括 Ctrl/Shift）；批量操作使用实际选中的行。**全选**和**清除选择**在 UI 线程中分短批处理，显示临时旋转指示器，不改变备份资格。删除所选备份需确认，待完成操作有更严格保护。成功替换后显示本地确认，包含**备份**按钮和持久的**不再显示**选项（一次只显示一条确认）。

在**备份/恢复**中可恢复到新的本地目标、将现有操作继续为副本、完成符合条件的替换，并导出经过隐私过滤的诊断。不要通过删除 `%LOCALAPPDATA%\SheetsWindows` 来排查问题：该目录包含恢复状态。卸载程序有意保留本地状态和 Google 文档。

## Google、安全与隐私

应用采用带 PKCE 的桌面 OAuth 流程及 Google Drive 权限范围 `https://www.googleapis.com/auth/drive.file`。用户令牌在本地由 Windows DPAPI 保护。电子表格内容直接发送到 Google API，不经过 Zagotools 服务器。诊断文件不包含单元格内容、OAuth 令牌或 Google 帐号标识符。建议的诊断**文件名**可能包含经处理的本地基本文件名；分享前请检查。

源代码采用 **MIT 许可证**，保留 Swati K / [Open in Google](https://github.com/SwatiK425/open-in-google) 的版权和署名。第三方库可能有独立许可条款；参见 [LICENSE](../../../LICENSE)、[ATTRIBUTION.md](../../../ATTRIBUTION.md)、[NOTICE.md](../../../NOTICE.md) 和[第三方声明](../../../third-party/NOTICE.md)。

隐私与条款：[隐私政策](https://zagotools.top/legal.html#privacidade)、[使用条款](https://zagotools.top/legal.html#termos)、[许可证](https://zagotools.top/legal.html#licencas)。应用集成了网页帮助 URL，但**此处未验证其公开可用性**；目前请使用版本化的[文档索引](../../README.md)。

## 当前界面偏好设置

高级选项包含 Google 客户端配置、文件夹/同步策略、替换授权和专门的 XLS 替换偏好。**全局“格式和文本”设置区域已在 0.9.32 移除**；五种格式仍受支持。旧文本偏好仍可用于遗留操作；**0.9.36 新增的按次文本选择器**仅在输入歧义需要决策或显式修复时出现。它**不会**恢复已移除的全局设置区域。

## 语言与无障碍

Windows 应用和安装程序提供 **51 种语言选项**，遵循 `i18n/locales.json` 中 T51 的规范顺序。保留已选语言；自动选择遵循 Windows 偏好。界面支持相关语言的从右到左布局、Windows 字体回退、原生控件和浅色/深色主题。本地化打包和自动检查不能证明每种译文的编辑质量。

## 项目文档和开发

- [文档索引：当前与历史](../../README.md)
- [用户指南](../../USER_GUIDE.md)
- [当前架构](../../ARCHITECTURE_CURRENT.md)
- [官方 1.0 发布及验收记录](../../RELEASE_1_0.md)
- [当前 1.0.0 状态、发布与 CI 证据](../../RELEASE_STATUS.md)
- [Alpha 0.9.36 导入审查和已验证测试范围](../../IMPORT_REVIEW_0936.md)
- [0.9.44–0.9.48 实施和界面验收记录](../../implementation/final-ui-20261024.md)、[0.9.47 翻译映射](../../implementation/refinement-20261024.md)、[0.9.43 后端回归](../../REGRESSION_0943.md)和[稳定版发布准备情况](../../PRE_RELEASE_CHECKLIST.md)
- [格式和限制](../../FORMATS_AND_LIMITS.md)
- [故障排除](../../TROUBLESHOOTING.md)
- [稳定版发布准备检查清单](../../PRE_RELEASE_CHECKLIST.md)
- [变更日志（稳定版及历史开发里程碑）](../../../CHANGELOG.md)
- [贡献指南](../../../CONTRIBUTING.md)
- [历史开发记录](../../HISTORY.md)

## 与 Open in Google 的关系

基于/源自 **Swati K (SwatiK425)** 的 **[Open in Google](https://github.com/SwatiK425/open-in-google)**。已审计的上游版本为 `124419b9ffce1f42c696ab9068fa9db6a4a9c199`。ZagoSheetsWin 是独立演进的项目，采用原生 C#/.NET Windows 应用、恢复日志、安装程序和 Google 表格集成。上游项目保持独立，并不意味着其认可本分支。

---

**ZagoSheetsWin — Zagotools。** 用小软件解决实际问题。

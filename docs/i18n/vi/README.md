# ZagoSheetsWin

<details>
<summary>🌐 Ngôn ngữ tài liệu · Chọn ngôn ngữ</summary>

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
- **VI - Tiếng Việt / Vietnamese (vi)** — trang hiện tại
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

**Mở tệp bảng tính cục bộ trong Google Trang tính từ Windows.** ZagoSheetsWin là ứng dụng Windows miễn phí, mã nguồn mở, do **Zagotools** phát triển và bắt nguồn từ [Open in Google](https://github.com/SwatiK425/open-in-google).

**Trạng thái: phiên bản ổn định 1.0.0 — [đã phát hành trên GitHub Releases](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0).** Ứng dụng đã phát hành giữ nguyên hành vi chức năng của phiên bản cơ sở cuối cùng 0.9.48. Thẻ phát hành trỏ đến commit `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4`. [Hồ sơ phát hành](../../RELEASE_1_0.md) và [tài liệu kỹ thuật hiện hành](../../README.md) mô tả phiên bản đã công bố.

> README tiếng Việt này được đồng bộ với tài liệu tiếng Anh và tiếng Bồ Đào Nha Brazil của phiên bản 1.0.0. Các trang ngôn ngữ khác có thể vẫn chứa thông tin lịch sử; hãy kiểm tra thông báo phiên bản của từng trang. Việc hỗ trợ 51 ngôn ngữ giao diện không đồng nghĩa với việc mọi bản dịch đã được người bản ngữ biên tập và rà soát.

## Cách hoạt động

Sau khi cấp quyền cho tài khoản Google và thiết lập liên kết loại tệp được hỗ trợ trong Windows, hãy mở bảng tính qua ứng dụng hoặc nhấp đúp vào tệp:

1. ZagoSheetsWin xác thực tệp cục bộ và tạo bản sao lưu có thể khôi phục.
2. Ứng dụng nhập và chuyển đổi tệp qua API Google Drive chính thức thành tài liệu Google Trang tính ở định dạng gốc.
3. Khi việc thay thế được cho phép và xác minh, ứng dụng tạo lối tắt Internet `.url` **trong thư mục ban đầu** và loại bỏ tệp gốc khỏi vị trí đó. Bản sao lưu có thể khôi phục vẫn nằm trong bộ nhớ cục bộ riêng của ứng dụng.
4. Trình duyệt mở tài liệu Google Trang tính. Những lần mở cùng lối tắt sau đó sẽ truy cập thẳng tài liệu từ xa mà không tải lên lại.

Việc thay thế phụ thuộc vào **tùy chọn của người dùng và kiểm tra an toàn**. Đối với **CSV/TSV**, sự khác biệt giữa các giá trị ô do Google xuất ra **ngăn việc thay thế**. Đối với **XLS/ODS và các chuyển đổi phi văn bản được hỗ trợ khác**, không bảo đảm giữ nguyên toàn bộ bảng tính: khi các kiểm tra tính toàn vẹn và tài liệu từ xa bắt buộc thành công, công thức, giá trị hoặc tính năng phức tạp chưa chứng minh được tính tương đương vẫn có thể bị thay đổi khi chuyển đổi, và tệp gốc vẫn có thể được thay bằng lối tắt. **Bản sao lưu cục bộ đã xác minh** cho phép khôi phục các byte gốc. **Kiểm tra kết quả trong Google Trang tính**, đặc biệt với XLS hoặc ODS. Chọn **Nhập dưới dạng bản sao** trước khi mở nếu muốn giữ tệp gốc tại chỗ. Các cơ chế bảo vệ liên quan đến đồng bộ hóa/mạng hoặc lỗi xác thực nghiêm trọng vẫn có thể giữ nguyên tệp gốc hoặc chặn thao tác. Thuộc tính **chỉ đọc** trong Windows có thể ngăn việc loại bỏ tệp: ứng dụng báo lỗi và giữ nguyên nguồn cùng bản sao lưu hiện có.

**Không có đồng bộ hóa hai chiều**: các chỉnh sửa trực tuyến sau đó không được ghi ngược vào tệp Excel/ODS/CSV/TSV gốc hoặc bản sao lưu ban đầu. ZagoSheetsWin không âm thầm ghi đè tài liệu Google Trang tính từ xa khi tệp cục bộ thay đổi.

## Các định dạng bảng tính được hỗ trợ

| Đầu vào | Hành vi hiện tại | Giới hạn quan trọng |
|---|---|---|
| `.xlsx` | Nhập vào định dạng Google Trang tính gốc; tệp cục bộ đủ điều kiện có thể được thay bằng lối tắt | Không hỗ trợ VBA/macro; việc nhập không bảo đảm tính tương đương về hình thức hoặc chức năng |
| `.xls` | Excel nhị phân được chuyển đổi cục bộ thành XLSX; một số tệp HTML xuất ra có tên `.xls` được đọc như bảng | Một số công thức, giá trị và tính năng nâng cao có thể thay đổi; nhập thành công vẫn có thể thay thế tệp gốc; dùng bản sao lưu để khôi phục byte gốc; VBA/macro không được giữ lại |
| `.ods` | Kiểm tra gói OpenDocument thực sự và nhập bằng byte ODS gốc; xử lý các ô trống thưa ở cuối mà không mở rộng chúng trong bộ nhớ | Công thức phức tạp, ngày tháng, kiểu định dạng và ô hợp nhất có thể thay đổi dù thay thế thành công; từ chối tệp không hợp lệ hoặc HTML đổi tên thành `.ods`; xác thực đầu cuối với Google thực tế vẫn đang chờ thực hiện |
| `.csv` | Bộ phân tích nghiêm ngặt v4 hỗ trợ dấu phẩy, chấm phẩy, TAB, dấu gạch đứng, gợi ý `sep=` ở dòng đầu, văn bản một cột/không tiêu đề và giá trị ô nguyên văn | Khi thực sự có nhiều cách hiểu, hiển thị lựa chọn theo ngữ cảnh và bản xem trước; từ chối dấu ngoặc kép không an toàn hoặc số cột không đều; giá trị xuất từ xa phải khớp để được thay thế |
| `.tsv` | Nhập văn bản với trường trong dấu ngoặc kép hoặc nhiều dòng và cách diễn giải có phiên bản | TSV một cột có thể hợp lệ; khác biệt giá trị đã xác nhận sẽ chặn thay thế; phiên từ xa cũ giữ bộ phân tích và dữ liệu tải lên tương ứng |

Giới hạn tệp đầu vào vẫn là **20 MiB** (dữ liệu tải lên sau chuẩn hóa cũng phải nằm trong giới hạn này). Đối với **lần nhập CSV/TSV v4 mới**, giới hạn là **100.000 dòng logic, 2.000.000 ô và 1.000 cột**; v1/v2 giữ giới hạn thấp hơn, còn v3 và v4 dùng chung giới hạn dòng và ô hiện tại nhưng giữ quy tắc diễn giải và dữ liệu tải lên riêng. Các định dạng khác giữ giới hạn **50.000 dòng / 500.000 ô** khi áp dụng. Mỗi trường văn bản tối đa **32.767 ký tự**. Chỉ đối với xác minh định dạng văn bản, giới hạn XML/gói cao hơn (128 MiB mỗi XML của trang tính; 160 MiB cho gói sau giải nén), không áp dụng chung cho XLS/ODS/XLSX. Nhập thành công **không đồng nghĩa với** giữ nguyên toàn bộ hình thức và chức năng. Xem [định dạng và giới hạn](../../FORMATS_AND_LIMITS.md).

## Hành vi nhập, khôi phục và giao diện hiện tại

**Nhập văn bản (0.9.36–0.9.41):** CSV/TSV hỗ trợ dấu phẩy, chấm phẩy, TAB, dấu gạch đứng, xử lý chính xác dấu ngoặc kép và trường nhiều dòng, đầu vào một cột hoặc không tiêu đề, gợi ý tùy chọn `sep=` ở dòng đầu, lựa chọn theo ngữ cảnh kèm bản xem trước ba dòng khi dấu phân cách thực sự mơ hồ, và phương án dự phòng có giới hạn Windows-1252. Cách diễn giải và dữ liệu tải lên được quản lý phiên bản theo từng thao tác; **các lần nhập từ xa hiện có không bao giờ bị diễn giải lại một cách âm thầm**. Lần nhập CSV/TSV mới có thể chứa tối đa **100.000 dòng logic và 2.000.000 ô**, tùy thuộc kích thước đầu vào, dữ liệu tải lên và các giới hạn khác. **Với CSV/TSV, giá trị ô do Google xuất ra không khớp sẽ chặn thay thế**; khác biệt về độ trung thực trong XLS/ODS phức tạp vẫn là cảnh báo theo chính sách riêng của 0.9.33.

**Sửa chữa chủ động (0.9.36):** Từ **Sao lưu → Thao tác khác → Nhập lại vào tài liệu mới**, chọn cách diễn giải CSV/TSV từng bị đọc sai. Ứng dụng đọc bản sao lưu gốc đã xác minh và tạo một tài liệu Google Trang tính **riêng biệt**. Tài liệu cũ, lối tắt của nó và thao tác ban đầu vẫn nguyên vẹn. Việc sửa chữa yêu cầu bản sao lưu gốc còn khả dụng.

**Xử lý lỗi (0.9.36–0.9.39):** Thông báo lỗi vẫn hiển thị sau khi thu nhỏ/khôi phục cửa sổ; cập nhật tiến trình đến muộn không ghi đè lỗi cuối cùng; chẩn đoán phân biệt lần thử với toàn bộ lịch sử. Nguồn không hợp lệ vĩnh viễn không được thử lại tự động. Khi dấu phân cách thực sự mơ hồ, thao tác **Chọn dấu phân cách** được làm nổi bật và có bản xem trước. Nếu không chắc việc tải lên từ xa đã hoàn tất, ứng dụng đối chiếu theo dấu nhận diện của thao tác **hiện có**, không tạo lại một cách thiếu kiểm chứng; lối tắt bị thiếu có thể được sửa an toàn từ nhật ký thao tác mà không tải lên lại.

**Chính sách sao lưu (0.9.43):** **Chỉ dọn dẹp thủ công.** Các bản sao lưu đã hoàn thành hết hạn hoặc đủ điều kiện xóa theo hạn mức không bị xóa tự động; ứng dụng cũng không còn chờ các lần nhập khác giải phóng dung lượng. Nếu bản chụp vượt hạn mức, thao tác nhanh chóng báo lỗi, giữ nguyên tệp gốc và hướng dẫn người dùng vào **Sao lưu** để giải phóng dung lượng đủ điều kiện. Thao tác **Dọn bản sao lưu hết hạn** sử dụng thời gian lưu giữ đã cấu hình; chọn và xóa bản sao lưu hoàn tất là hành động chủ động của người dùng. Bản sao lưu đang chờ hoặc chưa xác minh vẫn được bảo vệ. Thời gian lưu giữ và hạn mức tự động được lưu; **không có công tắc dọn dẹp tự động**. Các tệp nguồn khác nhau vẫn có thể được nhập đồng thời (không có hàng đợi nhập chung hay giới hạn số lượng tệp).

**Độ tin cậy và bộ nhớ (0.9.43):** Việc tải lên bản chụp dùng một bộ đệm có kích thước chính xác thay vì hai bản sao đầy đủ trong bộ nhớ. Xác nhận từ xa chỉ ghi mã trạng thái HTTP dạng số; việc tạo tài liệu chưa chắc chắn được kiểm tra lại bằng dấu nhận diện thao tác hiện có **mà không tạo thêm tài liệu hoặc phiên mới**. Các thư mục có sẵn trong tài khoản Google được xác thực mà không gửi yêu cầu GET dư thừa. Khi thiếu bộ nhớ, ứng dụng tránh chẩn đoán tốn tài nguyên và cung cấp nút **Đóng**. Cửa sổ chính có kích thước cố định, cho phép thu nhỏ nhưng không thể phóng to tối đa hoặc đổi kích thước. Vùng nội dung ban đầu của 1.0.0 là **540 × 190 px**, trước khi điều chỉnh DPI và chiều cao theo ngôn ngữ.

**Biểu tượng thống nhất (0.9.37):** Ứng dụng, trình cài đặt, cửa sổ gốc, liên kết loại tệp và lối tắt `.url` dùng chung biểu tượng bảng tính được cung cấp. Logo Zagotools và ghi nhận tác giả MIT của dự án gốc không thay đổi.

## Các cải tiến chức năng kế thừa từ 0.9.44–0.9.48

**Thao tác đang chờ (0.9.44):** Bản sao lưu chưa hoàn tất vẫn hiển thị là **đang chờ**. Khi **mở lại độc lập vào lần sau**, nếu thao tác trước đã được tiếp tục hoặc đối chiếu an toàn và xác nhận tài liệu Google tương ứng không tồn tại, có thể bắt đầu lần nhập mới mà vẫn giữ bản sao lưu, liên kết từ xa và lịch sử trước đó. Điều này không áp dụng khi mở đồng thời, kiểm tra từ xa mơ hồ/thất bại hoặc thử lại trong cùng lần mở. Trạng thái đang chờ không chứng minh rằng có thể loại bỏ byte gốc.

**Giao diện Windows được thiết kế lại (0.9.45–0.9.47):** Tiêu đề trực quan nhất quán, căn chỉnh điều khiển, cài đặt, tùy chọn nâng cao, trình hướng dẫn lần đầu, giới thiệu/giấy phép và thẻ sao lưu. Thanh bên khôi phục có ba mục độc lập, ban đầu thu gọn: **Cài đặt**, **Dung lượng đã dùng** và **Mẹo**. Hộp kiểm phản ánh các dòng thực sự được chọn; số liệu dung lượng phản ánh dữ liệu thực và không thay đổi chính sách hạn mức. Bản cải tiến văn bản 0.9.47 dùng **85 chuỗi trong 51 ngôn ngữ hiện có** từ CSV đã phê duyệt; không thêm hoặc bớt ngôn ngữ. Trình hướng dẫn lần đầu vẫn gồm ba bước.

**Điều chỉnh giao diện cuối cùng (0.9.48):** Kích thước bộ chọn ngôn ngữ của trình cài đặt và bảng bên có thương hiệu, chiều rộng thanh bên sao lưu và giới hạn thước đo dung lượng, cỡ chữ *nội dung* nhỏ hơn (tiêu đề giữ nguyên), căn chỉnh nút theo chiều dọc và ngắt dòng lỗi bản địa hóa. **Chọn tất cả / Bỏ chọn** xử lý theo lô 32 mục trong giao diện gốc với chỉ báo xoay tạm thời, không thay đổi điều kiện xóa. Điều khiển chọn dư thừa ở tiêu đề đã được bỏ, giữ hộp kiểm từng dòng. Các cải tiến hình thức cuối cùng căn chỉnh biểu tượng thư mục màn hình chính, điều chỉnh ngắt dòng mũi tên trong **Thao tác khác** và in đậm phần đầu của tóm tắt khôi phục cùng mẹo lối tắt. Bản sửa RTL hiện tại giữ khoảng đệm vật lý ở màn hình chính và cài đặt khi bố cục được phản chiếu; không thay đổi quá trình xử lý tệp.

**Phạm vi và xác minh:** Bản 1.0.0 được phát hành dựa trên 0.9.48, bao gồm [bản sửa RTL đã phê duyệt](../../implementation/rtl-insets-20261024.md). [Local core #40164076301](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301) và [bản phân phối được bảo vệ #40164076287](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287) đã thành công trên commit phát hành (lần thử thứ hai của bản dựng được bảo vệ). Hồ sơ phát hành ghi nhận 407 kiểm thử đạt và 1 chưa chạy; CI ngoại tuyến và nghiệm thu được ghi lại của người bảo trì không chứng minh mọi tình huống chuyển đổi hoặc khôi phục với Google thực tế. Xem [trạng thái phát hành](../../RELEASE_STATUS.md).

## Cài đặt và sử dụng lần đầu

1. Tải `ZagoSheetsWin-Setup-win-x64.exe` từ [bản phát hành chính thức 1.0.0](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0), cùng với `SHA256SUMS.txt` và `build-info.json`. Xác minh SHA-256 đã công bố và siêu dữ liệu bản dựng. Bản dựng được bảo vệ chính thức là [lượt chạy 40164076287, lần thử 2](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287). Trình cài đặt **không có chữ ký Authenticode**; có thể xuất hiện cảnh báo về nhà phát hành không xác định hoặc độ tin cậy. Tổng kiểm tra xác định byte so với giá trị tham chiếu đã công bố, không chứng minh danh tính nhà phát hành hay việc không có mã độc. Không tắt các tính năng bảo mật Windows; điều tra riêng những cảnh báo phát hiện mã độc cụ thể.
2. Chạy `ZagoSheetsWin-Setup-win-x64.exe` trên Windows 11 x64. Cài đặt theo từng người dùng; không cần chỉnh sửa thủ công các liên kết mặc định của Windows.
3. Hoàn tất trình hướng dẫn lần đầu gồm ba trang, bao gồm cấp quyền Google qua trình duyệt. Với bản phân phối thông thường tích hợp cấu hình OAuth cho ứng dụng máy tính, không cần tạo dự án Google Cloud riêng.
4. Trong **Cài đặt Windows → Ứng dụng → Ứng dụng mặc định**, chọn ZagoSheetsWin cho các phần mở rộng được hỗ trợ mà bạn muốn mở bằng nhấp đúp. Ứng dụng đăng ký làm một tùy chọn nhưng không âm thầm thay đổi mặc định.
5. Bắt đầu bằng bảng tính thử nghiệm không quan trọng và xác minh tài liệu Sheets kết quả, lối tắt cục bộ, bản sao lưu và khả năng khôi phục.

Ứng dụng có hướng dẫn gốc bốn trang, riêng biệt với trình hướng dẫn lần đầu ba trang. Nút **Trợ giúp** trên màn hình chính mở URL Zagotools theo ngôn ngữ; **chưa xác minh khả năng truy cập trang web đó**. Để có hướng dẫn đáng tin cậy, sử dụng tài liệu theo phiên bản trên GitHub. Giao diện mặc định là **chủ đề sáng**; có thể chọn chủ đề tối.

Để biết quy trình hiện tại, xem [hướng dẫn người dùng](../../USER_GUIDE.md) và [khắc phục sự cố](../../TROUBLESHOOTING.md). **Không dùng `SETUP.md` để cài đặt ứng dụng này:** tệp đó mô tả công cụ PowerShell cũ của dự án gốc.

## Sao lưu và khôi phục

Bản chụp byte gốc được giữ trước khi thay thế, kể cả khi chuyển đổi có độ trung thực chưa chắc chắn. Chính sách mặc định là **lưu giữ 30 ngày** và **hạn mức 200 MB**, có thể cấu hình đến **1.000 MB (1 GB)**. **1.0.0 không tự động dọn dẹp** (chính sách được đưa vào từ 0.9.43): người dùng phải chủ động chọn bản sao lưu cần xóa hoặc chạy **Dọn bản sao lưu hết hạn**. Ngưỡng tuổi xác định điều kiện của thao tác thủ công đó, không phải lịch xóa tự động. Không có dịch vụ nền hoặc công tắc xoay vòng theo hạn mức. Thời gian lưu giữ và hạn mức **được lưu tự động**. Hạn mức đầy **chặn bản chụp mới mà không xóa bản sao lưu đã hoàn thành hay thay đổi tệp gốc**, đồng thời hướng dẫn dọn dẹp thủ công. Danh sách có các cột **Tệp, Ngày, Kích thước, Trạng thái** có thể sắp xếp và cột hộp kiểm hẹp. **Hộp kiểm từng dòng phản ánh trạng thái chọn gốc của giao diện** (bao gồm Ctrl/Shift); thao tác hàng loạt dùng các dòng thực sự được chọn. **Chọn tất cả** và **Bỏ chọn** chạy theo lô nhỏ trên luồng giao diện với chỉ báo xoay tạm thời, không thay đổi điều kiện xử lý bản sao lưu. Xóa bản sao lưu đã chọn cần xác nhận, với cơ chế bảo vệ mạnh hơn cho thao tác đang chờ. Sau khi thay thế thành công, ứng dụng hiển thị xác nhận cục bộ với nút **Sao lưu** và tùy chọn lưu lâu dài **Không hiển thị lại** (chỉ một xác nhận tại một thời điểm).

Từ **Sao lưu/Khôi phục**, người dùng có thể khôi phục vào vị trí cục bộ mới, tiếp tục thao tác hiện có dưới dạng bản sao, hoàn tất thay thế đủ điều kiện và xuất chẩn đoán đã lọc thông tin riêng tư. Không xóa `%LOCALAPPDATA%\SheetsWindows` để khắc phục sự cố: thư mục này chứa trạng thái khôi phục. Trình gỡ cài đặt chủ động giữ nguyên trạng thái cục bộ và tài liệu Google.

## Google, bảo mật và quyền riêng tư

Ứng dụng dùng luồng OAuth cho ứng dụng máy tính với PKCE và phạm vi Google Drive `https://www.googleapis.com/auth/drive.file`. Token người dùng được bảo vệ cục bộ bằng Windows DPAPI. Nội dung bảng tính đi trực tiếp đến API Google, không qua máy chủ Zagotools. Tệp chẩn đoán không chứa nội dung ô, token OAuth hoặc mã định danh tài khoản Google. **Tên tệp** chẩn đoán được gợi ý có thể chứa tên cơ sở của tệp cục bộ đã được làm sạch; hãy kiểm tra tên trước khi chia sẻ.

Mã nguồn được cung cấp theo **giấy phép MIT**, giữ nguyên bản quyền và ghi nhận Swati K / [Open in Google](https://github.com/SwatiK425/open-in-google). Thư viện bên thứ ba có thể có điều khoản giấy phép riêng; xem [LICENSE](../../../LICENSE), [ATTRIBUTION.md](../../../ATTRIBUTION.md), [NOTICE.md](../../../NOTICE.md) và [thông báo bên thứ ba](../../../third-party/NOTICE.md).

Quyền riêng tư và điều khoản: [Quyền riêng tư](https://zagotools.top/legal.html#privacidade), [Điều khoản](https://zagotools.top/legal.html#termos), [Giấy phép](https://zagotools.top/legal.html#licencas). URL trợ giúp web được tích hợp trong ứng dụng, nhưng **chưa xác minh khả năng truy cập công khai tại đây**; hiện tại hãy sử dụng [mục lục tài liệu](../../README.md) theo phiên bản.

## Tùy chọn giao diện hiện tại

Tùy chọn nâng cao bao gồm thiết lập ứng dụng khách Google, thư mục/đồng bộ hóa và sự đồng ý thay thế, cùng tùy chọn thay thế riêng cho XLS. **Mục cài đặt chung Định dạng và Văn bản đã bị loại bỏ trong 0.9.32**; cả năm định dạng vẫn được hỗ trợ. Các tùy chọn văn bản hiện có vẫn dùng được cho thao tác cũ, còn **bộ chọn văn bản theo từng lần nhập mới trong 0.9.36** xuất hiện khi đầu vào mơ hồ cần quyết định hoặc trong lúc sửa chữa chủ động. Nó không khôi phục mục cài đặt chung đã bị loại bỏ.

## Ngôn ngữ và khả năng tiếp cận

Ứng dụng Windows và trình cài đặt cung cấp **51 tùy chọn ngôn ngữ** theo thứ tự chuẩn T51 trong `i18n/locales.json`. Ngôn ngữ đã chọn được giữ lại; lựa chọn tự động theo tùy chọn Windows. Giao diện hỗ trợ bố cục từ phải sang trái cho ngôn ngữ phù hợp, phông chữ dự phòng Windows, điều khiển giao diện gốc và chủ đề sáng/tối. Việc đóng gói bản địa hóa và kiểm tra tự động không chứng nhận chất lượng biên tập của từng bản dịch.

## Tài liệu và phát triển dự án

- [Mục lục tài liệu: hiện hành và lịch sử](../../README.md)
- [Hướng dẫn người dùng](../../USER_GUIDE.md)
- [Kiến trúc hiện tại](../../ARCHITECTURE_CURRENT.md)
- [Phát hành chính thức 1.0 và hồ sơ nghiệm thu](../../RELEASE_1_0.md)
- [Trạng thái 1.0.0 hiện tại, phát hành và bằng chứng CI](../../RELEASE_STATUS.md)
- [Đánh giá nhập alpha 0.9.36 và phạm vi kiểm thử đã xác minh](../../IMPORT_REVIEW_0936.md)
- [Triển khai 0.9.44–0.9.48 và hồ sơ nghiệm thu giao diện](../../implementation/final-ui-20261024.md), [ánh xạ bản dịch 0.9.47](../../implementation/refinement-20261024.md), [kiểm thử hồi quy backend 0.9.43](../../REGRESSION_0943.md) và [mức độ sẵn sàng phát hành ổn định](../../PRE_RELEASE_CHECKLIST.md)
- [Định dạng và giới hạn](../../FORMATS_AND_LIMITS.md)
- [Khắc phục sự cố](../../TROUBLESHOOTING.md)
- [Danh sách kiểm tra sẵn sàng phát hành ổn định](../../PRE_RELEASE_CHECKLIST.md)
- [Nhật ký thay đổi (bản ổn định và các mốc phát triển lịch sử)](../../../CHANGELOG.md)
- [Đóng góp](../../../CONTRIBUTING.md)
- [Hồ sơ phát triển lịch sử](../../HISTORY.md)

## Quan hệ với Open in Google

Dựa trên / bắt nguồn từ **[Open in Google](https://github.com/SwatiK425/open-in-google)** của **Swati K (SwatiK425)**. Tham chiếu dự án gốc đã được kiểm toán là `124419b9ffce1f42c696ab9068fa9db6a4a9c199`. ZagoSheetsWin là hướng phát triển độc lập với ứng dụng Windows gốc C#/.NET, nhật ký khôi phục, trình cài đặt và tích hợp Google Trang tính. Dự án gốc vẫn độc lập và không được mô tả là bên bảo chứng cho fork này.

---

**ZagoSheetsWin — Zagotools.** Phần mềm nhỏ cho những vấn đề thực tế.

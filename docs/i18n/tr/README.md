# ZagoSheetsWin

<details>
<summary>🌐 Belge dili · Dil seçin</summary>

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
- **TR - Türkçe / Turkish (tr)** — geçerli sayfa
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

**Windows'tan yerel elektronik tablo dosyalarını Google E-Tablolar'da açın.** ZagoSheetsWin, **Zagotools** tarafından geliştirilen, [Open in Google](https://github.com/SwatiK425/open-in-google) projesinden türetilmiş ücretsiz ve açık kaynaklı bir Windows uygulamasıdır.

**Durum: kararlı sürüm 1.0.0 — [GitHub Releases üzerinden yayımlandı](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0).** Yayımlanan uygulama, son temel sürüm olan 0.9.48'in işlevsel davranışını korur. Sürüm etiketi `4a69b10bdad5aeff52dbd316fa45377c77eeb4c4` commit'ini işaret eder. [Sürüm kaydı](../../RELEASE_1_0.md) ve [güncel teknik belgeler](../../README.md), yayımlanan sürümü açıklar.

> Bu Türkçe README, 1.0.0 sürümünün İngilizce ve Brezilya Portekizcesi belgeleriyle uyumludur. Diğer dil sayfalarında eski bilgiler bulunabilir; her sayfanın sürüm bildirimini kontrol edin. Arayüzün 51 dilde sunulması, tüm çevirilerin ana dili konuşan kişilerce editoryal olarak incelendiği anlamına gelmez.

## Nasıl çalışır?

Bir Google hesabına yetki verildikten ve desteklenen dosya türü Windows'ta uygulamayla ilişkilendirildikten sonra, uygulama üzerinden bir elektronik tablo açın veya dosyaya çift tıklayın:

1. ZagoSheetsWin yerel dosyayı doğrular ve geri yüklenebilir bir yedek oluşturur.
2. Uygulama, resmi Google Drive API aracılığıyla dosyayı içe aktarır ve yerel Google E-Tablolar biçiminde bir belgeye dönüştürür.
3. Değiştirmeye izin verildiğinde ve doğrulama tamamlandığında uygulama **orijinal klasörde** bir `.url` internet kısayolu oluşturur ve orijinal dosyayı bu konumdan kaldırır. Geri yüklenebilir yedek, uygulamanın özel yerel depolama alanında kalır.
4. Tarayıcı Google E-Tablolar belgesini açar. Daha sonra aynı kısayol açıldığında tekrar yükleme yapılmadan doğrudan uzak belgeye gidilir.

Dosyanın kısayolla değiştirilmesi **kullanıcı tercihlerine ve güvenlik denetimlerine** bağlıdır. **CSV/TSV** için Google'dan dışa aktarılan hücre değerlerindeki farklılıklar **değiştirmeyi engeller**. **XLS/ODS ve desteklenen diğer metin dışı dönüşümlerde** elektronik tablonun bütünüyle korunması garanti edilmez: gerekli bütünlük ve uzak belge denetimleri başarılı olduğunda, eşdeğerliği kanıtlanamayan karmaşık formüller, değerler veya özellikler dönüşüm sırasında değişebilir ve orijinal dosya yine de kısayolla değiştirilebilir. **Doğrulanmış yerel yedek**, orijinal baytları geri yüklemenizi sağlar. Özellikle XLS veya ODS kullanırken **Google E-Tablolar'daki sonucu kontrol edin**. Orijinal dosyayı yerinde tutmak istiyorsanız açmadan önce **Kopya olarak içe aktar** seçeneğini kullanın. Eşitleme/ağ korumaları veya ciddi doğrulama hataları orijinal dosyanın korunmasına ya da işlemin engellenmesine yol açabilir. Windows'ta **salt okunur** olarak işaretlenmiş bir dosya kaldırılamayabilir; uygulama hata bildirir, kaynak dosyayı ve mevcut yedeği korur.

**Çift yönlü eşitleme yoktur**: daha sonra çevrimiçi yapılan düzenlemeler orijinal Excel/ODS/CSV/TSV dosyasına veya ilk yedeğine geri yazılmaz. ZagoSheetsWin, yerel dosya değiştiğinde uzak Google E-Tablolar belgesinin üzerine sessizce yazmaz.

## Desteklenen elektronik tablo biçimleri

| Girdi | Güncel davranış | Önemli sınırlamalar |
|---|---|---|
| `.xlsx` | Google E-Tablolar'a yerel biçimde içe aktarma; uygun yerel dosyalar kısayolla değiştirilebilir | VBA/makrolar desteklenmez; görsel veya işlevsel eşdeğerlik garanti edilmez |
| `.xls` | İkili Excel dosyaları yerel olarak XLSX'e dönüştürülür; `.xls` adlı bazı HTML dışa aktarımları tablo olarak okunur | Bazı formüller, değerler ve gelişmiş özellikler değişebilir; başarılı içe aktarma orijinal dosyanın değiştirilmesine yol açabilir; orijinal baytlar yedekten geri yüklenir; VBA/makrolar korunmaz |
| `.ods` | Gerçek OpenDocument paketleri denetlenir ve orijinal ODS baytlarıyla içe aktarılır; sondaki seyrek boş hücreler bellekte genişletilmeden işlenir | Başarılı değiştirmeye rağmen karmaşık formüller, tarihler, stiller ve birleştirilmiş hücreler değişebilir; geçersiz dosyalar veya `.ods` olarak yeniden adlandırılan HTML dosyaları reddedilir; gerçek Google ortamında uçtan uca doğrulama henüz tamamlanmamıştır |
| `.csv` | Virgül, noktalı virgül, TAB, dikey çizgi, ilk satırda `sep=` ipucu, tek sütunlu/başlıksız metin ve değişmez hücre değerleriyle katı v4 ayrıştırıcısı | Gerçek belirsizlikte bağlama göre seçim ve önizleme sunulur; güvenli olmayan tırnaklama/düzensiz sütun sayısı reddedilir; değiştirme için uzaktan dışa aktarılan değerler eşleşmelidir |
| `.tsv` | Tırnak içindeki/çok satırlı alanlarla metin içe aktarma ve sürümlendirilmiş yorumlama | Tek sütunlu TSV geçerli olabilir; doğrulanmış değer uyuşmazlığı değiştirmeyi engeller; eski uzak oturumlar kendi ayrıştırıcılarını ve yükleme verilerini korur |

Girdi dosyası sınırı **20 MiB** olarak kalır (normalleştirilmiş yükleme verileri de bu sınıra uymalıdır). **Yeni CSV/TSV v4 içe aktarmalarında** sınırlar **100.000 mantıksal satır, 2.000.000 hücre ve 1.000 sütundur**; v1/v2 daha düşük sınırlarını korur; v3 ve v4 aynı güncel satır/hücre sınırlarını kullanırken kendi yorumlama ve yükleme verisi kurallarını korur. Diğer biçimler, geçerli olduğu durumlarda, **50.000 satır / 500.000 hücre** sınırına tabidir. Metin alanı sınırı **32.767 karakterdir**. XML/paket sınırları yalnızca metin biçimlerinin doğrulanmasında daha yüksektir (çalışma sayfası XML'i başına 128 MiB; açılmış paket için 160 MiB); genel olarak XLS/ODS/XLSX için geçerli değildir. Başarılı içe aktarma, tam görsel/işlevsel eşdeğerlik **anlamına gelmez**. Bkz. [biçimler ve sınırlamalar](../../FORMATS_AND_LIMITS.md).

## Güncel içe aktarma, kurtarma ve arayüz davranışı

**Metin içe aktarma (0.9.36–0.9.41):** CSV/TSV; virgül, noktalı virgül, TAB ve dikey çizgiyi, tırnakların ve çok satırlı alanların doğru işlenmesini, tek sütunlu/başlıksız girdiyi, isteğe bağlı ilk satır `sep=` ipucunu, gerçek ayırıcı belirsizliğinde üç satırlı önizlemeyle bağlamsal seçimi ve sınırlı Windows-1252 geri dönüşünü destekler. Yorumlama ve yükleme verileri işlem başına sürümlendirilir; **mevcut uzak içe aktarmalar hiçbir zaman sessizce yeniden yorumlanmaz**. Yeni CSV/TSV içe aktarmaları girdi/yükleme boyutu ve diğer sınırlara bağlı olarak **100.000 mantıksal satır ve 2.000.000 hücre** içerebilir. **CSV/TSV'de Google'dan dışa aktarılan değerlerin uyuşmaması değiştirmeyi engeller**; karmaşık XLS/ODS dosyalarındaki eşdeğerlik farkları, ayrı 0.9.33 politikası uyarınca uyarı olarak kalır.

**Açık onarım (0.9.36):** **Yedekler → Diğer işlemler → Yeni bir belgeye yeniden aktar** üzerinden daha önce yanlış okunmuş CSV/TSV'nin yorumlama biçimini seçin. Uygulama doğrulanmış orijinal yedeği okur ve **ayrı bir** Google E-Tablolar belgesi oluşturur. Eski belge, kısayolu ve ilk işlem değişmeden kalır. Onarım için orijinal yedek gereklidir.

**Hata yönetimi (0.9.36–0.9.39):** Hata mesajları pencere küçültülüp geri getirildikten sonra görünür kalır; geç gelen ilerleme bildirimleri kesin hata durumunun üzerine yazmaz ve tanılama, mevcut denemeyi tüm geçmişten ayırır. Kalıcı olarak geçersiz bir kaynak otomatik olarak yeniden denenmez. Gerçek ayırıcı belirsizliğinde **Ayırıcı seç** işlemi vurgulanır ve önizleme sunulur. Uzak yüklemenin tamamlanıp tamamlanmadığı belirsizse **mevcut** işlem işaretçisi üzerinden mutabakat yapılır, körü körüne yeni belge oluşturulmaz; eksik bir kısayol yeniden yükleme olmadan işlem günlüğünden güvenle onarılabilir.

**Yedekleme politikası (0.9.43):** **Temizlik yalnızca manueldir.** Süresi dolmuş veya kotaya göre silinebilecek tamamlanmış yedekler otomatik olarak kaldırılmaz; uygulama başka içe aktarmaların alan boşaltmasını da beklemez. Bir anlık görüntü kotayı aşacaksa işlem hızla başarısız olur, orijinal dosyayı korur ve kullanıcıyı uygun alanı boşaltmak için **Yedekler** bölümüne yönlendirir. **Süresi dolanları temizle** işlemi yapılandırılmış saklama süresini kullanır; tamamlanmış yedekleri seçmek/silmek açık bir kullanıcı işlemidir. Bekleyen ve doğrulanmamış yedekler korunur. Saklama süresi ve kota otomatik kaydedilir; **otomatik temizlik anahtarı yoktur**. Farklı kaynak dosyalar eş zamanlı olarak içe aktarılabilir (genel kuyruk veya dosya sayısı sınırı yoktur).

**Güvenilirlik ve bellek (0.9.43):** Anlık görüntü yüklemeleri, bellekte iki tam kopya yerine tam gereken boyutta tek arabellek kullanır. Uzak onaylarda yalnızca sayısal HTTP durumu kaydedilir; belirsiz oluşturma işlemleri mevcut işlem işaretçisi üzerinden **başka belge/oturum oluşturmadan** yeniden denetlenir. Mevcut Google hesap klasörleri gereksiz GET istekleri olmadan doğrulanır. Düşük bellek hatalarında maliyetli tanılamadan kaçınılır ve **Kapat** seçeneği sunulur. Ana pencere sabit boyutludur; küçültülebilir, ancak büyütülemez veya yeniden boyutlandırılamaz. 1.0.0 sürümünün ilk istemci alanı **540 × 190 px** boyutundadır (DPI ve dile bağlı yükseklik ayarlamalarından önce).

**Tutarlı simge (0.9.37):** Uygulama, yükleyici, yerel pencereler, dosya ilişkilendirmeleri ve `.url` kısayolları aynı elektronik tablo simgesini kullanır. Mevcut Zagotools logoları ve kaynak projenin MIT atıfları değişmez.

## 0.9.44–0.9.48 sürümlerinden gelen işlevsel iyileştirmeler

**Bekleyen işlemler (0.9.44):** Tamamlanmamış yedekler **beklemede** olarak görünür. **Daha sonra bağımsız bir açılışta**, önceki işlem güvenle sürdürülmüş veya uzlaştırılmışsa ve ilgili Google belgesinin bulunmadığı doğrulanmışsa, önceki yedek, uzak ilişkilendirme ve geçmiş korunarak yeni içe aktarma başlatılabilir. Eş zamanlı açılışta, belirsiz/başarısız uzak denetimlerde veya aynı açılış içindeki yeniden denemede bu davranış tetiklenmez. Bekleyen durum, orijinal baytların atılabileceğinin kanıtı değildir.

**Yeniden tasarlanan Windows arayüzü (0.9.45–0.9.47):** Tutarlı görsel başlıklar, hizalanmış denetimler, ayarlar, gelişmiş seçenekler, ilk kullanım sihirbazı, Hakkında/Lisanslar ve yedek kartları. Kurtarma kenar çubuğunda birbirinden bağımsız ve başlangıçta daraltılmış **Ayarlar**, **Kullanılan alan** ve **İpucu** bölümleri bulunur. Onay kutuları gerçekten seçilmiş satırları yansıtır; depolama ölçümleri gerçek verileri gösterir ve kota politikasını değiştirmez. 0.9.47 metin düzenlemelerinde onaylı CSV'den **mevcut 51 dilde 85 metin dizesi** kullanılmıştır; dil eklenmemiş veya kaldırılmamıştır. İlk kullanım sihirbazı üç adım olarak kalmıştır.

**Son arayüz düzenlemeleri (0.9.48):** Yükleyicinin dil seçicisinin boyutları ve markalı yan paneli, yedek kenar çubuğu genişliği ve depolama göstergesi sınırları, daha küçük *gövde metni* (başlıklar değişmez), düğmelerin dikey hizası ve yerelleştirilmiş hata metinlerinin satır kaydırması. **Tümünü seç / Seçimi temizle** işlemleri yerel arayüzde 32 öğelik gruplar ve geçici dönen göstergeyle çalışır; silme koşulları değişmez. Başlıktaki gereksiz seçim denetimi kaldırılmış, satırların onay kutuları korunmuştur. Son görsel düzenlemeler ana ekran klasör simgesinin hizasını, **Diğer işlemler** okunun satır kaydırmasını ve kurtarma özetleriyle kısayol ipuçlarının başlangıç bölümlerindeki kalın yazıyı iyileştirir. Güncel RTL düzeltmesi, aynalanmış Ana ekran/Ayarlar düzenlerinde fiziksel iç boşlukları korur; dosya işleme değişmez.

**Kapsam ve doğrulama:** Yayımlanan 1.0.0, [onaylanmış RTL düzeltmesi](../../implementation/rtl-insets-20261024.md) dahil 0.9.48'i temel alır. [Local core #40164076301](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076301) ve [korumalı dağıtım #40164076287](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287), sürüm commit'inde başarılı olmuştur (korumalı derlemenin ikinci denemesi). Sürüm kaydı 407 başarılı test ve çalıştırılmamış 1 test bildirir; çevrimdışı CI ve bakım sorumlusunun kayıtlı kabulü, gerçek Google ortamındaki tüm dönüşüm ve kurtarma senaryolarını kanıtlamaz. Bkz. [sürüm durumu](../../RELEASE_STATUS.md).

## Kurulum ve ilk kullanım

1. [Resmi 1.0.0 sürümünden](https://github.com/zagozago/ZagoSheetsWin/releases/tag/v1.0.0) `ZagoSheetsWin-Setup-win-x64.exe`, `SHA256SUMS.txt` ve `build-info.json` dosyalarını indirin. Yayımlanan SHA-256 değerini ve derleme meta verilerini doğrulayın. Resmi korumalı derleme [40164076287 numaralı çalıştırma, 2. denemedir](https://github.com/zagozago/ZagoSheetsWin/actions/runs/40164076287). Yükleyici **Authenticode ile imzalanmamıştır**; bilinmeyen yayıncı veya itibar uyarısı görülebilir. Sağlama toplamı, yayımlanan referansla baytların eşleşmesini gösterir; yayıncı kimliğini veya kötü amaçlı yazılım bulunmadığını kanıtlamaz. Windows güvenlik özelliklerini devre dışı bırakmayın; açık kötü amaçlı yazılım tespitlerini ayrıca inceleyin.
2. Windows 11 x64 üzerinde `ZagoSheetsWin-Setup-win-x64.exe` dosyasını çalıştırın. Kurulum kullanıcı başına yapılır; Windows varsayılanlarını elle düzenlemek gerekmez.
3. Tarayıcı üzerinden Google yetkilendirmesini de içeren üç sayfalık ilk kullanım sihirbazını tamamlayın. Yerleşik masaüstü OAuth yapılandırmasını içeren olağan dağıtımlar için kendi Google Cloud projenizi oluşturmanız gerekmez.
4. **Windows Ayarları → Uygulamalar → Varsayılan uygulamalar** bölümünden çift tıklayarak açmak istediğiniz desteklenen uzantılar için ZagoSheetsWin'i seçin. Uygulama seçenek olarak kaydedilir, varsayılanlarınızı sessizce değiştirmez.
5. Önemsiz bir test tablosuyla başlayın; oluşan Sheets belgesini, yerel kısayolu, yedeği ve geri yüklemeyi doğrulayın.

Uygulamada üç sayfalık ilk kullanım sihirbazından ayrı, dört sayfalık yerel bir eğitim bulunur. Ana ekrandaki **Yardım** düğmesi dile özgü Zagotools URL'sini açar; **bu web sayfasının erişilebilirliği doğrulanmamıştır**. Güvenilir talimatlar için GitHub'daki sürümlendirilmiş kılavuzları kullanın. Varsayılan görünüm **açık temadır**; koyu tema seçilebilir.

Güncel işlemler için [kullanıcı kılavuzuna](../../USER_GUIDE.md) ve [sorun gidermeye](../../TROUBLESHOOTING.md) bakın. **Bu uygulamayı kurmak için `SETUP.md` dosyasını izlemeyin:** bu dosya kaynak projenin eski PowerShell aracını belgeler.

## Yedekler ve kurtarma

Eşdeğerliği belirsiz dönüşümler dahil olmak üzere, değiştirme öncesinde orijinal baytların anlık görüntüsü saklanır. Varsayılan politika **30 günlük saklama süresi** ve **200 MB depolama kotasıdır**; kota **1.000 MB (1 GB)** düzeyine kadar yapılandırılabilir. **1.0.0'da otomatik temizlik yapılmaz** (0.9.43'te getirilen politika): kullanıcı silinecek yedekleri açıkça seçmeli veya **Süresi dolanları temizle** işlemini çalıştırmalıdır. Yaş eşiği, bu manuel işlemin uygunluk koşulunu belirler; zamanlanmış silme anlamına gelmez. Arka plan hizmeti veya kotaya göre otomatik döngü anahtarı yoktur. Saklama süresi ve kota ayarları **otomatik kaydedilir**. Dolu kota, **tamamlanmış yedekleri silmeden veya orijinali değiştirmeden yeni anlık görüntüyü engeller** ve manuel temizleme yönlendirmesi sunar. Listede sıralanabilir **Dosya, Tarih, Boyut, Durum** sütunları ve dar bir onay kutusu sütunu bulunur. **Her satırın onay kutusu yerel seçim durumunu yansıtır** (Ctrl/Shift dahil); toplu işlemler gerçekten seçilmiş satırlara uygulanır. **Tümünü seç** ve **Seçimi temizle**, arayüz iş parçacığında kısa gruplar halinde geçici dönen göstergeyle çalışır; yedeklerin uygunluk koşullarını değiştirmez. Seçili yedeklerin silinmesi onay gerektirir; bekleyen işlemler daha güçlü korumalara tabidir. Başarılı değiştirmeden sonra **Yedekler** düğmesi ve kalıcı **Bir daha gösterme** seçeneği içeren yerel onay gösterilir (aynı anda yalnızca bir onay).

**Yedekler/Kurtarma** bölümünden yeni yerel hedefe geri yükleme, mevcut işlemi kopya olarak sürdürme, uygun bir değiştirmeyi tamamlama ve gizlilik açısından filtrelenmiş tanılamayı dışa aktarma yapılabilir. Sorun giderme amacıyla `%LOCALAPPDATA%\SheetsWindows` klasörünü silmeyin: kurtarma durumu burada tutulur. Kaldırıcı, yerel durumu ve Google belgelerini bilinçli olarak korur.

## Google, güvenlik ve gizlilik

Uygulama PKCE içeren masaüstü OAuth akışını ve Google Drive'ın `https://www.googleapis.com/auth/drive.file` kapsamını kullanır. Kullanıcı belirteçleri Windows DPAPI ile yerel olarak korunur. Elektronik tablo içerikleri Zagotools sunucusu üzerinden değil, doğrudan Google API'lerine gönderilir. Tanılama dosyaları hücre içeriklerini, OAuth belirteçlerini veya Google hesap tanımlayıcılarını içermez. Önerilen tanılama **dosya adı**, temizlenmiş yerel temel dosya adını içerebilir; paylaşmadan önce adları kontrol edin.

Kaynak kodu, Swati K / [Open in Google](https://github.com/SwatiK425/open-in-google) telif hakkı ve atıfları korunarak **MIT lisansı** altında sunulur. Üçüncü taraf kitaplıkların farklı lisans koşulları olabilir; bkz. [LICENSE](../../../LICENSE), [ATTRIBUTION.md](../../../ATTRIBUTION.md), [NOTICE.md](../../../NOTICE.md) ve [üçüncü taraf bildirimleri](../../../third-party/NOTICE.md).

Gizlilik ve koşullar: [Gizlilik](https://zagotools.top/legal.html#privacidade), [Koşullar](https://zagotools.top/legal.html#termos), [Lisanslar](https://zagotools.top/legal.html#licencas). Uygulamaya web yardım URL'si entegre edilmiştir ancak genel erişilebilirliği **burada doğrulanmamıştır**; şimdilik sürümlendirilmiş [belge dizinini](../../README.md) kullanın.

## Güncel arayüz tercihleri

Gelişmiş Seçenekler; Google istemcisi yapılandırması, klasör/eşitleme ve değiştirme onayı ile özel XLS değiştirme tercihini içerir. **Genel Biçimler ve Metin ayarları bölümü 0.9.32'de kaldırılmıştır**; beş biçimin tamamı desteklenmeye devam eder. Eski işlemler için mevcut metin tercihleri kullanılabilir; **0.9.36'da eklenen içe aktarmaya özel metin seçicisi**, girdi belirsizliğinin karar gerektirdiği durumlarda veya açık onarım sırasında gösterilir. Kaldırılan genel ayarlar bölümünü geri getirmez.

## Diller ve erişilebilirlik

Windows uygulaması ve yükleyici, `i18n/locales.json` içindeki kanonik T51 sırasına göre **51 dil seçeneği** sunar. Seçilen diller korunur; otomatik seçim Windows tercihlerine uyar. Arayüz ilgili diller için sağdan sola düzenleri, Windows yedek yazı tiplerini, yerel arayüz denetimlerini ve açık/koyu temaları destekler. Yerelleştirme paketleri ve otomatik denetimler, her çevirinin editoryal kalitesini belgelemez.

## Proje belgeleri ve geliştirme

- [Belge dizini: güncel ve tarihsel](../../README.md)
- [Kullanıcı kılavuzu](../../USER_GUIDE.md)
- [Güncel mimari](../../ARCHITECTURE_CURRENT.md)
- [Resmi 1.0 sürümü ve kabul kaydı](../../RELEASE_1_0.md)
- [Güncel 1.0.0 durumu, sürüm ve CI kanıtları](../../RELEASE_STATUS.md)
- [0.9.36 alfa içe aktarma incelemesi ve doğrulanmış test kapsamı](../../IMPORT_REVIEW_0936.md)
- [0.9.44–0.9.48 uygulama ve arayüz kabul kaydı](../../implementation/final-ui-20261024.md), [0.9.47 çeviri eşlemesi](../../implementation/refinement-20261024.md), [0.9.43 arka uç regresyonu](../../REGRESSION_0943.md) ve [kararlı sürüme hazırlık](../../PRE_RELEASE_CHECKLIST.md)
- [Biçimler ve sınırlar](../../FORMATS_AND_LIMITS.md)
- [Sorun giderme](../../TROUBLESHOOTING.md)
- [Kararlı sürüm hazırlık kontrol listesi](../../PRE_RELEASE_CHECKLIST.md)
- [Değişiklik günlüğü (kararlı sürüm ve tarihsel geliştirme aşamaları)](../../../CHANGELOG.md)
- [Katkıda bulunma](../../../CONTRIBUTING.md)
- [Tarihsel geliştirme kayıtları](../../HISTORY.md)

## Open in Google ile ilişkisi

**Swati K (SwatiK425)** tarafından geliştirilen **[Open in Google](https://github.com/SwatiK425/open-in-google)** projesine dayanır / ondan türetilmiştir. Denetlenen kaynak proje referansı `124419b9ffce1f42c696ab9068fa9db6a4a9c199` şeklindedir. ZagoSheetsWin, yerel C#/.NET Windows uygulaması, kurtarma günlüğü, yükleyici ve Google E-Tablolar entegrasyonu ile bağımsız bir gelişimdir. Kaynak proje bağımsızdır ve bu fork'u desteklediği ileri sürülmez.

---

**ZagoSheetsWin — Zagotools.** Gerçek sorunlar için küçük yazılımlar.

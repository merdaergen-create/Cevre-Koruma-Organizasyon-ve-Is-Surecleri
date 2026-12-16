# İdari ve Mali İşler — Süreç Kartları ve Birim Sorumlulukları

Bu dosya, Ulaşım Dairesi deposundaki idari-mali süreç yaklaşımını Çevre Koruma ve Kontrol Dairesinin mevcut İdari ve Mali İşler Şefliği ile P01–P23 süreç mimarisine uyarlar. ID-01–ID-07 kodları bu dosyada alt süreç referansıdır; yeni şube kurmaz ve yetki devri anlamına gelmez.

## Süreç sınırları ve ortak kurallar

- İMİŞ idari koordinasyon, dosya tamlığı, takvim, EBYS bağlantısı ve merkezi kayıtları yürütür.
- Talep sahibi teknik şube ihtiyacı, gerekçeyi, teknik şartnameyi, kabul ölçütünü, saha kontrolünü ve teknik gerçekleşme kanıtını üretir.
- Mali Hizmetler bütçe kayıtları, ödeme ve kendisine mevzuatla verilen mali işlemleri yürütür.
- Destek Hizmetleri araç havuzu, merkezi satın alma veya ambar gibi kendi görev alanındaki işleri yürütür; görev sınırı yazılı olarak teyit edilir.
- Harcama yetkilisi, ihale komisyonu, muayene-kabul komisyonu ve yetkili imza makamı yalnız yazılı görevlendirme ve mevzuat kapsamında karar alır.
- EBYS ve yetkili kurumsal sistemler asıl kayıt yeridir. Bu dosyadaki formlar kontrol/izleme yardımcısıdır; resmî sistem kayıtlarının yerine geçmez.

## Alt süreç eşlemesi

| ID | Süreç | Ana süreçle bağlantı | Ana sahip / teknik sahip |
|---|---|---|---|
| ID-01 | Satın alma ihtiyacı ve dosya hazırlığı | P04 | İhale ve Satın Alma Koordinatörü / talep sahibi teknik şube teknik içerik |
| ID-02 | Sözleşme, gerçekleşme, hakediş ve ödeme dosyası | P04, P18 | İMİŞ idari takip / teknik şube ve yetkili komisyon teknik kontrol |
| ID-03 | Bütçe, performans ve faaliyet raporu | P01, P21 | İMİŞ konsolidasyon / SMÇVB ve teknik şubeler veri sahibi |
| ID-04 | EBYS, evrak süresi ve arşiv | P03, P02 | İMİŞ kayıt / konu sahibi şube içerik |
| ID-05 | Taşınır, ambar, zimmet ve sayım | P04 destek adımı | Taşınır Kayıt ve Ambar Sorumlusu / teslim alan birim kullanıcı |
| ID-06 | Kontrollü doküman revizyonu ve dağıtım | P02 | Süreç sahibi birim içerik / İMİŞ kayıt-dağıtım, SMÇVB koordinasyon |
| ID-07 | Daire hizmet aracı görevlendirme ve kapanış | İdari destek | İMİŞ talep kaydı / araç havuzu sahibi birim tahsis |

## ID-01 — Satın alma ihtiyacı ve dosya hazırlığı

**Başlangıç:** Onaylı iş programı/iş ihtiyacı veya mevzuat kaynaklı satın alma gereği.  
**Süreç sahibi:** İdari ve Mali İşler Şefliği Sorumlusu.  
**Teknik sahibi:** İhtiyacı doğuran Atık Yönetimi, Hafriyat Yönetimi, Çevre Yönetimi ve Uyum veya Cadde ve Bulvar Temizlik birimi.  
**Katkı verenler:** Mali Hizmetler, yetkili satın alma/ihale birimi, Hukuk Müşavirliği, Destek Hizmetleri (merkezi alım varsa).  
**Çıktı:** Tam dosyanın yetkili satın alma birimine devri ve izleme numarası. **Formlar:** CKK.FR.016 ve CKK.FR.024.

| Adım | Sorumlu birim/rol | Katkı | Kayıt ve kontrol |
|---|---|---|---|
| 1. İhtiyacı ve hizmet riskini tanımlama | Talep sahibi teknik birim | İMİŞ | CKK.FR.016; mevcut sözleşme/ambar mükerrerlik kontrolü |
| 2. Miktar, şartname, ölçülebilir kabul ölçütü ve teslim programı hazırlama | Talep sahibi teknik birim | İlgili saha/tesis birimi | Teknik ek; teknik sahibi ve sürüm |
| 3. Bütçe/ödenek ve yatırım planı eşleştirme | Bütçe, Performans ve Faaliyet Raporlama Sorumlusu | Mali Hizmetler; SMÇVB | CKK.FR.015/EBYS bütçe referansı |
| 4. İdari dosya tamlığını kontrol etme | İhale ve Satın Alma Koordinatörü | Hukuk ve yetkili satın alma birimi | CKK.FR.024 kontrol listesi |
| 5. Eksik varsa talep sahibine düzeltme için iade | İMİŞ | Talep sahibi teknik birim | Eksik, sorumlu ve termin; dosya kapanmaz |
| 6. Tam dosyayı yetkili satın alma/ihale birimine aktarma | İMİŞ | Yetkili satın alma birimi | EBYS devir no; gerekiyorsa EKAP referansı |
| 7. İhale/temin, teklif değerlendirme ve karar | Yetkili satın alma birimi/komisyon | Talep sahibi teknik şube teknik açıklama sunar | Yetkili dosya ve komisyon kararları |
| 8. Sözleşme/sipariş ve teknik uygulama ekibine devir | Yetkili imza/satın alma makamı | İMİŞ; talep sahibi şube | İmzalı sözleşme/sipariş, iş programı ve kontrol görevlisi |

```mermaid
flowchart TD
    A["Teknik birim ihtiyacı tanımlar"] --> B["Şartname, miktar ve kabul ölçütü"]
    B --> C["İMİŞ ödenek ve dosya kontrolü"]
    C --> D{"Dosya tam mı?"}
    D -->|"Hayır"| E["Eksik için teknik birime iade"]
    E --> B
    D -->|"Evet"| F["Yetkili satın alma birimine devir"]
    F --> G["İhale veya temin ve yetkili karar"]
    G --> H["Sözleşme/sipariş ve uygulama ekibine devir"]
```

**Kontrol noktaları:** Teknik gereksinim ile satın alma kararı ayrıdır; ödenek teyidi dosyada bulunur; yöntem ve ihale kararı yetkili satın alma/harcama makamınca verilir; teklif değerlendirme komisyonu ile talep sahibi arasında görev ayrılığı sağlanır.

## ID-02 — Sözleşme, gerçekleşme, hakediş ve ödeme dosyası

**Başlangıç:** İmzalı sözleşme/sipariş. **İdari takip:** İMİŞ. **Teknik gerçekleşme:** Sözleşme sahibi şube ve görevlendirilmiş kontrol teşkilatı. **Mali işlem:** Harcama yetkilisi ve yetkili Mali Hizmetler. **Formlar:** CKK.FR.025 sözleşme/teminat takibi; CKK.FR.010 teknik gerçekleşme/hakediş; CKK.FR.016 teknik kabul alanları gerektiğinde.

| Adım | Sorumlu birim/rol | Katkı | Kayıt ve kontrol |
|---|---|---|---|
| 1. Sözleşme, iş programı, teminat ve bitiş tarihini kaydetme | Sözleşme ve Teminat Takip Sorumlusu | Yetkili satın alma birimi | CKK.FR.025; teminat/termin uyarıları |
| 2. Başlangıç toplantısı ve teknik kontrol planı | Sözleşme sahibi teknik şube | Yüklenici; İMİŞ | İş emri, kontrol planı ve görevli ataması |
| 3. İşi/teslimi teknik olarak kontrol etme | Görevlendirilmiş kontrol teşkilatı/teknik şube | İMİŞ sözleşme referansı | Ölçüm, metraj, fotoğraf/kanıt; CKK.FR.010 |
| 4. Eksik/ayıp/uygunsuzluk varsa düzeltme isteme | Teknik şube ve yetkili kontrol görevlisi | İMİŞ termin takibi | Tutanak, bildirim ve yeniden kontrol |
| 5. Hakediş veya teslim dosyasını teknik olarak onaylama | Yetkili kontrol/hakediş/muayene-kabul komisyonu | Teknik şube | İmzalı teknik rapor ve kabul dayanağı |
| 6. Fatura ve ödeme eklerinin tamlığını kontrol etme | Hakediş Dosya Koordinatörü | Yetkili birimler | Ek listesi ve eksik kaydı |
| 7. Tam dosyayı yetkili Mali Hizmetlere gönderme | İMİŞ | Harcama yetkilisi; Mali Hizmetler | EBYS gönderi no/tarih; iade takibi |
| 8. Garanti, kesin kabul, kesin hesap ve teminat kapanışını izleme | Sözleşme ve Teminat Takip Sorumlusu | Teknik şube, yetkili satın alma/Mali Hizmetler | CKK.FR.025 kapanış alanları |

```mermaid
flowchart TD
    A["İmzalı sözleşme ve teminat kaydı"] --> B["Teknik şube kontrol planı"]
    B --> C["Uygulama ve gerçekleşme kanıtı"]
    C --> D{"Teknik sonuç uygun mu?"}
    D -->|"Hayır"| E["Düzeltme, termin ve yeniden kontrol"]
    E --> C
    D -->|"Evet"| F["Yetkili kontrol/kabul imzası"]
    F --> G["İMİŞ belge tamlık kontrolü"]
    G --> H{"Ödeme dosyası tam mı?"}
    H -->|"Hayır"| I["Eksik evrakın tamamlanması"]
    I --> G
    H -->|"Evet"| J["EBYS ile Mali Hizmetlere devir"]
    J --> K["Garanti ve sözleşme kapanış takibi"]
```

**P18 özel arayüzü:** SPT ve AMSK güzergâh/iş emri ve saha kanıtını üretir; Cadde ve Bulvar Temizlik Şube Müdürlüğü teknik kontrolü ve yetkili hakediş incelemesini sağlar; İMİŞ yalnız ödeme dosyası tamlığını ve Mali Hizmetlere EBYS devrini izler.

## ID-03 — Bütçe, performans programı ve faaliyet raporu

**Bağlantı:** P01/P21. **Koordinasyon:** İMİŞ; teknik veri sahipliği SMÇVB ve ilgili şubelerde; resmî bütçe ve performans onayı yetkili üst makam/Mali Hizmetlerdedir. **Form:** CKK.FR.015.

| Adım | Sorumlu | Kayıt / kontrol |
|---|---|---|
| 1. Bütçe ve raporlama takvimini duyurma | İMİŞ | EBYS takvim ve şablon sürümü |
| 2. Hedef, faaliyet, bütçe ve KPI verisini hazırlama | Her teknik şube/birim | CKK.FR.015; veri kaynağı/referans |
| 3. Verinin tamlık/tutarlılık ve teknik sahip teyidini alma | İMİŞ ve SMÇVB | Eksik veri listesi; teknik birim teyidi |
| 4. Şube taslaklarını konsolide etme ve geçmiş dönemle karşılaştırma | İMİŞ | Konsolide taslak ve varsayımlar |
| 5. Kaynak, öncelik ve bütçe uyumunu değerlendirme | Daire Başkanı; Mali Hizmetler/Strateji Geliştirme ile | Üst yönetime sunuş kaydı |
| 6. Yetkili takvime göre dosyayı gönderme | İMİŞ | EBYS ve bütçe sistemi kaydı |
| 7. Dönemsel gerçekleşme, sapma ve düzeltici işi izleme | Veri sahibi teknik şube; konsolidasyon İMİŞ/SMÇVB | Sorumlu, termin ve kapanış kanıtı |
| 8. Faaliyet raporu girdisini konsolide etme | İMİŞ ve SMÇVB | Yıl sonu rapor kayıtları |

## ID-04 — EBYS, evrak süresi ve arşiv

**Süreç sahibi:** İMİŞ evrak sorumlusu; yanıt/teknik içerik sahibi konu birimidir. **Asıl kayıt:** EBYS. CKK.FR.026 yalnızca açık iş ve süre takibini destekler; EBYS'nin yerini tutmaz. Vatandaş başvurularında CKK.FR.001 kullanılır.

| Adım | Sorumlu | Kayıt / kontrol |
|---|---|---|
| 1. Gelen/giden evrakı EBYS'de kaydetme ve sınıflandırma | Yazı İşleri/EBYS yetkili kullanıcı; dairede İMİŞ koordinasyonu | EBYS kayıt no; erişim ve dosya planı |
| 2. Konu, süre ve görev alanını belirleme | İMİŞ ile konu sahibi birim | Süre, sorumlu ve eskalasyon tarihi |
| 3. Teknik/hukuki görüş veya cevap taslağı isteme | İMİŞ havale kaydı; içerik sahibi ilgili birim | EBYS havale ve görüş terminleri |
| 4. Görüşleri birleştirme ve taslağı kontrol etme | Konu sahibi teknik birim; gerektiğinde Hukuk | Teknik dayanak ve görüş kaydı |
| 5. Yetkili makam kontrolü ve e-imza | Yetkili imza makamı | EBYS onay/elektronik imza |
| 6. Giden yazı, tebliğ ve ekleri kaydetme | İMİŞ/EBYS yetkili kullanıcı | EBYS giden evrak ve tebliğ kanıtı |
| 7. Süreli açık işleri izleme ve gecikmede bildirim | İMİŞ; cevap sahibi birim | CKK.FR.026 yardımcı takip çizelgesi |
| 8. Dosya planına göre arşiv ve kapanış | İMİŞ/Yazı İşleri | Saklama ve arşiv referansı |

## ID-05 — Taşınır, ambar, zimmet ve sayım

**Süreç yürütücüsü:** Yetkilendirilmiş taşınır kayıt görevlisi. **Kullanıcı/saha sahibi:** Teslim alan teknik birim. **Resmî kayıt:** TİF ve yetkili taşınır sistemi. **Yardımcı form:** CKK.FR.027.

| Adım | Sorumlu | Kayıt / kontrol |
|---|---|---|
| 1. Mal teslimi ve teknik muayene-kabulün tamamlandığını doğrulama | Yetkili kabul görevlisi/komisyon; teknik birim | Kabul tutanağı ve teslim belgesi |
| 2. TİF ve taşınır sistemi kaydını yapma | Taşınır kayıt yetkilisi | Resmî TİF/taşınır kodu |
| 3. Etiket, seri numarası, ambar ve yer bilgisini kaydetme | Taşınır kayıt/ambar görevlisi | Envanter ana kaydı |
| 4. Kullanıcıya zimmet veya ambar stokuna alma | Taşınır kayıt yetkilisi ve teslim alan | İmzalı zimmet/devir; CKK.FR.027 |
| 5. Devir, iade, arıza, kayıp veya hurda bildirimini işleme | Kullanıcı birim bildirir; kayıt görevlisi işler | Olay/devir belgesi; yetkili karar |
| 6. Planlı sayımı ve kayıt eşleştirmesini yapma | Sayım görevlileri/taşınır yetkilisi | Sayım listesi ve fark tutanağı |
| 7. Farkı inceleme ve yetkiliye bildirme | Taşınır kayıt yetkilisi ve birim yöneticisi | Düzeltme/inceleme kararı |
| 8. Dönem sonu kayıtlarını yetkili sisteme iletme | Yetkili kayıt görevlisi | Mutabakat ve cetvel |

## ID-06 — Kontrollü doküman revizyonu ve dağıtım

**Bağlantı:** P02. Mevzuat/teknik içerik sahibi ilgili süreç birimi ve SMÇVB; İMİŞ doküman sürümü, dağıtım ve eski kopyaların arşiv koordinasyonunu yapar. **Form:** CKK.FR.017.

| Adım | Sorumlu | Kayıt / kontrol |
|---|---|---|
| 1. Mevzuat, görev veya süreç değişikliğini kaydetme | SMÇVB veya doküman sahibi; İMİŞ kayda alır | CKK.FR.017 |
| 2. Etkilenen süreç, form, görev ve sistemleri belirleme | Süreç sahibi birim | Etki analizi ve doküman listesi |
| 3. Teknik içerik ve yetki sınırını doğrulama | Teknik sahibi; SMÇVB; gerektiğinde Hukuk | Görüş ve mevzuat/yetki referansı |
| 4. Değişiklik taslağını oluşturma | Süreç sahibi birim | Revizyon taslağı ve değişiklik izi |
| 5. Yetkili kontrol/onay | Yetkili yönetici/kurul | Onay izi ve yürürlük tarihi |
| 6. Kontrollü yayımlama ve etkilenenlere duyuru/eğitim | İMİŞ ve İnsan Kaynakları; içerik sahibi | Dağıtım/katılım kaydı |
| 7. Eski kopyayı kullanımdan çekme ve arşivleme | İMİŞ/QDMS sahibi | Arşiv sürümü ve erişim kontrolü |

## ID-07 — Daire hizmet aracı talebi ve görev kapanışı

**Kapsam sınırı:** Bu süreç daire personelinin hizmet görevi için araç talebi ve kullanım kaydını düzenler. Araç havuzu, bakım, sigorta, yakıt tedariki veya sürücü görevlendirmesi Destek Hizmetleri ya da başka yetkili birimdeyse İMİŞ yalnız talep/devir arayüzünü yürütür. **Yardımcı form:** CKK.FR.028; resmî taşıt emri sistemi varsa o kayıt önceliklidir.

| Adım | Sorumlu | Kayıt / kontrol |
|---|---|---|
| 1. Görev talebini amaç, tarih, güzergâh ve yolcu/yük ihtiyacıyla açma | Talep sahibi teknik şube | CKK.FR.028/EBYS |
| 2. Kurumsal görev ve öncelik uygunluğunu doğrulama | Şube yöneticisi ve yetkili amir | Onay/ret gerekçesi |
| 3. Araç ve sürücü uygunluğu/tahsisini araç havuzundan teyit etme | Araç havuzu sahibi birim; İMİŞ koordinasyonu | Tahsis ve sürücü kaydı |
| 4. Yetkili taşıt görev emrini oluşturma/onaylatma | Yetkili araç/amir birimi | Resmî görev emri |
| 5. Teslim, başlangıç km/yakıt ve görev güvenliği kaydı | Sürücü ve teslim eden | Başlangıç kontrolü |
| 6. Olay/arıza/güzergâh değişikliğini bildirme | Sürücü ve görev sahibi birim | EBYS/olay kaydı; gerekli bildirim |
| 7. Bitiş km/yakıt, araç teslimi ve görev sonucunu kaydetme | Sürücü; İMİŞ ve araç havuzu | CKK.FR.028 kapanış |
| 8. Kayıt eksiklerini tamamlatıp dönem raporunu kapatma | İMİŞ | Kapanmış görev emri ve rapor |

## Süreçler arası kontrol ve uygulama

| Kontrol alanı | Asgari kural |
|---|---|
| Tek kayıt | Resmî EBYS, EKAP, taşınır veya taşıt kaydı varsa ikinci resmî kayıt defteri oluşturulmaz. |
| Görev ayrılığı | Talep, satın alma/ihale kararı, teknik kontrol/kabul ve ödeme farklı yetki noktalarında tutulur. |
| Teknik sahiplik | Hizmeti talep eden teknik şube şartname ve kabul ölçütünü hazırlar, işi doğrular. |
| Kurumlar arası katkı | Mali Hizmetler, Destek Hizmetleri, İnsan Kaynakları, Hukuk ve diğer dairelerin katkısı iş/termin ve kayıt numarasıyla izlenir. |
| İstisna ve gecikme | Eksik evrak, dış kurum bekleme, teknik uygunsuzluk, teminat süresi ve gecikme nedeni sorumlu/terminle kaydedilir. |
| Kişisel veri | Personel ve başvuru sahibi verileri işlem için gerekli en az kapsamda tutulur; erişim rol bazlıdır. |
| Yetki | Taslak formlar harcama, ihale, imza, kabul, taşınır elden çıkarma veya araç tahsis yetkisi vermez. |


## Süreç-form eşlemesi

| Alt süreç | Ana kayıt/form bağlantıları |
|---|---|
| ID-01 Satın alma ihtiyacı ve dosya hazırlığı | [CKK.FR.016 ihtiyaç ve teknik kabul](../04%20Formlar/00_Daire_Ortak/02_Idari_Mali_Isler_Satin_Alma_ve_Egitim/CKK.FR.016_Satin_Alma_Ihtiyac_ve_Teknik_Kabul.md); [CKK.FR.024 dosya tamlık kontrolü](../04%20Formlar/00_Daire_Ortak/02_Idari_Mali_Isler_Satin_Alma_ve_Egitim/CKK.FR.024_Satin_Alma_Dosya_Tamlik_Kontrol.md); CKK.FR.015 bütçe referansı. |
| ID-02 Sözleşme, hakediş ve ödeme | [CKK.FR.025 sözleşme/teminat takibi](../04%20Formlar/00_Daire_Ortak/02_Idari_Mali_Isler_Satin_Alma_ve_Egitim/CKK.FR.025_Sozlesme_Teminat_Takip.md); [CKK.FR.010 teknik gerçekleşme/hakediş](../04%20Formlar/00_Daire_Ortak/02_Idari_Mali_Isler_Satin_Alma_ve_Egitim/CKK.FR.010_Teknik_Gerceklesme_ve_Hakedis.md); resmî kabul ve ödeme kayıtları. |
| ID-03 Bütçe, performans ve raporlama | [CKK.FR.015 yıllık plan ve performans](../04%20Formlar/00_Daire_Ortak/00_Cok_Birimli_Saha_Kontrol_ve_Iyilestirme/CKK.FR.015_Yillik_Plan_Aylik_Performans.md). |
| ID-04 EBYS, evrak süresi ve arşiv | EBYS ana kayıt; [CKK.FR.026 süre ve kapanış takibi](../04%20Formlar/00_Daire_Ortak/02_Idari_Mali_Isler_Satin_Alma_ve_Egitim/CKK.FR.026_EBYS_Evrak_Sure_ve_Kapanis_Takip.md); vatandaş başvurularında [CKK.FR.001 başvuru/havale](../04%20Formlar/00_Daire_Ortak/01_Strateji_Mevzuat_ve_Cevresel_Veri/CKK.FR.001_Basvuru_ve_Is_Havale_Formu.md). |
| ID-05 Taşınır, ambar, zimmet ve sayım | [CKK.FR.027 taşınır kontrolü](../04%20Formlar/00_Daire_Ortak/02_Idari_Mali_Isler_Satin_Alma_ve_Egitim/CKK.FR.027_Tasinir_Zimmet_Devir_Sayim_Kontrol.md); resmî TİF ve taşınır sistemi. |
| ID-06 Kontrollü doküman revizyonu | [CKK.FR.017 mevzuat/yetki/doküman değişikliği](../04%20Formlar/00_Daire_Ortak/01_Strateji_Mevzuat_ve_Cevresel_Veri/CKK.FR.017_Mevzuat_Yetki_Dokuman_Degisikligi.md). |
| ID-07 Daire aracı görev ve kapanış | [CKK.FR.028 görev/kapanış takibi](../04%20Formlar/00_Daire_Ortak/02_Idari_Mali_Isler_Satin_Alma_ve_Egitim/CKK.FR.028_Daire_Araci_Gorev_Emri_Takip.md); varsa resmî taşıt görev emri sistemi. |

## Kaynak eşlemesi

Kaynak süreç mantığı [Ulaşım Dairesi ID-01–ID-06 süreç haritaları](https://github.com/merdaergen-create/Ulasim_Dairesi_Is_Analizi/tree/main/11_yalin_surec_haritalari_sorumlulari_belirtilmis/idari_isler), [ek süreçler](https://github.com/merdaergen-create/Ulasim_Dairesi_Is_Analizi/blob/main/11_yalin_surec_haritalari_sorumlulari_belirtilmis/idari_isler/ek_surecler.md) ve [idari-mali form seti](https://github.com/merdaergen-create/Ulasim_Dairesi_Is_Analizi/blob/main/12_formlar/07_idari_mali_isler_formlari.md) ile karşılaştırılmıştır. ID-01–ID-06 iş adımları uyarlanmış; ID-07 araç görevi akışı yalnız daire içi talep ve kayıt sınırında yeniden tanımlanmıştır. Ulaşımın teknik pozisyonları, yetkileri ve şube isimleri Çevre Koruma yapısına aktarılmamıştır.

# 01 — Çevre-Ulaşım Ortak Süreçler ve Adım Sahipliği

**Belge amacı:** Çevre ve Ulaşım iş analizlerinde ortak yürütülen işleri tek süreç diliyle ve açık daire sınırlarıyla tanımlamak.

## Süreç eşleştirme matrisi

| Ortak süreç | Çevre süreci | Ulaşım süreci | Ana sorumlu | Ortak arayüz |
|---|---|---|---|---|
| Talep/olay kaydı ve doğru birime yönlendirme | P03 | ID-04 Evrak, EBYS, izin ve arşiv | Konunun teknik sahibi olan daire | Tek ana kayıt, karşılıklı görev havalesi, süre ve kapanış kanıtı |
| Trafiği etkileyen planlı çevre saha işi | P17 Hafriyat; P18 Cadde-Bulvar Temizliği | TP-03 Yol kapatma/daraltma; gerektiğinde TP-06 TKM | Çevre saha işinin sahibi; trafik tedbiri/izni için Ulaşım | Çalışma alanı, süre, yol güvenliği, trafik planı ve saha koordinasyonu |
| Trafik olayı veya döküntü sonrası temizlik | P18 ve P20 | TP-06 TKM günlük operasyonu | Çevre temizlik/atık uygulamasının; Ulaşım trafik olay adımının sahibi | Trafik yönlendirme ve normale dönüş; temizlik ve atık teslimi |
| Satın alma ve hizmet sözleşmesi | P04 | ID-01 / ID-02 | Talep sahibi teknik birim ve yetkili idari/mali yapı | Ortak dosya standardı, teknik şartname, sözleşme takvimi, saha kontrolü ve kabul |
| Bütçe ve performans raporu | P01 / P21 | ID-03 | Her gösterge için kendi dairesinin veri sahibi | Ortak takvim ve raporlama alanları; kaynağın sahibi veriyi doğrular |
| Konum, saha kanıtı ve güvenlik koordinasyonu | P17 / P18 / P20 | CBS, trafik planlama, TKM ve İSG rolleri | İlgili teknik işin sahibi | Koordinat, yol/varlık referansı, saha güvenlik kontrolü ve ortak olay kaydı |

## ÇU-01 — Talep, olay ve resmi yazının kaydı/yönlendirilmesi

1. EBYS, çağrı merkezi veya saha bildirimi tek ana kayıt numarasıyla kaydedilir. Konum, konu, risk, geliş zamanı, yasal/kurumsal son tarih ve ekler yazılır.
2. Çevre tarafında EBYS, Evrak ve Süre Takip Sorumlusu idari kaydı ve süre takibini koordine eder; Ulaşım kendi EBYS/idari kayıt rolünü yürütür. Teknik karar ilgili iş sahibi birimdedir.
3. Trafik düzeni, yol kapatma/daraltma, sinyalizasyon veya güzergâh etkisi varsa Ulaşımın teknik birimine; atık, hafriyat, temizlik veya çevre tesis işi ise Çevrenin ilgili süreç sahibine atanır.
4. İki daire gerekiyorsa ana kayıt numarası iki sistemde de referanslanır. Her daire kendi iş adımını, sorumlusunu, son tarihini ve kanıtını kaydeder.
5. Ana iş sahibi bütünleşik yanıtı koordine eder; her dairenin imza ve karar yetkisi kendi yetkili makamında kalır.

**Bağlantı:** Çevre P03; Ulaşım ID-04.

## ÇU-02 — Trafiği etkileyen planlı Çevre saha çalışması

**Uygulama koşulu:** Çevre işi yol/şerit, yaya erişimi, kavşak, toplu taşıma veya trafik akışını etkiliyorsa uygulanır. Trafik etkisi olmayan her çevre işine Ulaşım izni varsayılmaz.

```mermaid
flowchart TD
    A["Çevre saha iş emri"] --> B["Konum, zaman ve trafik etkisi taraması"]
    B --> C{"Trafik etkisi var mı?"}
    C -->|"Hayır"| D["Çevre işi kendi sürecinde yürütür"]
    C -->|"Evet"| E["Ulaşım TP-03 teknik incelemesi"]
    E --> F["Gerekli trafik planı / izin / kurul kararı"]
    F --> G["Ortak saha hazırlığı ve güvenlik kontrolü"]
    G --> H["Ulaşım trafik tedbiri ve izleme"]
    G --> I["Çevre saha işi ve atık yönetimi"]
    H --> J["Kanıt, normale dönüş ve kayıt kapanışı"]
    I --> J
```

| Adım | Sorumlu | Beklenen kayıt/çıktı |
|---|---|---|
| 1. Çevre işinin kapsamı, konumu, zaman aralığı ve saha ekibi belirlenir. | Çevre P17 Hafriyat Birimi veya P18 Saha Programlama ve Temizlik Uygulamaları | İş emri, lokasyon ve çalışma planı |
| 2. Trafik, yaya, toplu taşıma, kavşak ve yol erişimi etkisi taranır. | Çevre iş sahibi; Ulaşım teknik katkı verir | Trafik etkisi kontrolü ve başvuru eki |
| 3. Yol kapatma/daraltma veya geçici trafik düzeni gerekiyorsa teknik inceleme ve karar süreci yürütülür. | Ulaşım Planlama Şube Müdürlüğü (TP-03); gerekli kurul/UKOME süreci ayrıca | Teknik inceleme, trafik planı ve gerekli izin/karar |
| 4. Çalışma öncesi işaretleme, ekipman, güvenli erişim, zaman penceresi ve acil iletişim kontrol edilir. | Ulaşım trafik saha/İSG görevlisi + Çevre saha sorumlusu | Ortak saha hazırlık ve güvenlik kaydı |
| 5. Trafik akışı ve yönlendirme Ulaşımda; çevre temizliği, hafriyat işi ve atıkların uygun yönetimi Çevrede yürütülür. | İlgili dairelerin kendi teknik ekipleri | Ulaşım trafik tedbiri kaydı; Çevre saha uygulama kanıtı |
| 6. Çevre saha işinin bittiğini, atığın/kalıntının kaldırıldığını bildirir; Ulaşım trafik düzeninin normale döndüğünü kontrol eder. | Her daire kendi adımı için; ana kaydın süreç sahibi kapanışı koordine eder | Önce/sonra fotoğrafı, saha kabul, trafik normale dönüş, ortak kayıt kapanışı |

## ÇU-03 — Trafik kazası sonrası döküntü/kirlilik müdahalesi

1. Olay konum, tehlike ve devam durumu bilgisiyle kaydedilir; bilinmeyen madde/atık türü varsayılmaz.
2. Ulaşım TKM olayı doğrular, trafik akışı, güvenli yönlendirme ve gerektiğinde alternatif güzergâh bilgisini yönetir; ilgili acil durum kurumlarına kendi prosedürüyle haber verir.
3. Çevre, görev alanındaki temizlik ve atık müdahalesini planlar. Tehlikeli madde veya uzman müdahale ihtiyacında iş yetkili kuruma yönlendirilir.
4. Çevre temizlik, ekipman/PPE ve atık teslim kanıtını; Ulaşım trafik tedbiri ve normale dönüş kanıtını ana kayda ekler.
5. Ana kayıt sahibi vatandaş/kurum yanıtını, kalan aksiyonları ve kapanışı tamamlar.

**Bağlantı:** Çevre P18/P20; Ulaşım TP-06.

## ÇU-04 — Satın alma, sözleşme, teknik kontrol ve kabul

1. Talep sahibi daire ihtiyaç, miktar, teknik şartname ve ölçülebilir kabul kriterini hazırlar.
2. Çevre İdari ve Mali İşler Şefliğinde İhale ve Satın Alma Koordinatörü dosya tamlığını ve idari akışı takip eder; Ulaşım kendi eşdeğer pozisyonunu görevlendirir. İhale/temin işlemini yetkili satın alma birimi yürütür.
3. İhale/temin yetkili satın alma birimince yürütülür; Çevrede Sözleşme ve Teminat Takip Sorumlusu sözleşme kayıtlarını, süre ve teminat izlemesini koordine eder. Ulaşım kendi karşılık gelen rolünü kullanır.
4. İşin teknik kontrolü ve teknik uygunluk/kabul değerlendirmesi talep sahibi teknik şube ve görevlendirilmiş komisyonlardadır. Hakediş Dosya Koordinatörü dosya bütünlüğü ve idari teslimi izler; teknik kabul kararı vermez.
5. Mali kontrol ve ödeme Mali Hizmetler ve yetkili harcama makamındadır. Teknik kabul, idari sözleşme takibi ve mali kontrol görev ayrılığı korunur.

**Bağlantı:** Çevre P04; Ulaşım ID-01 ve ID-02.

## ÇU-05 — Bütçe, performans ve faaliyet raporu verisi

1. Daireler ortak raporlama takvimi ve alanları belirler.
2. Her daire kendi iş/hizmet verisini üretir, dönem ve kaynak bilgisini doğrular.
3. Çevrede Bütçe, Performans ve Faaliyet Raporlama Sorumlusu biçim, eksik alan ve teslim tarihini koordine eder; Ulaşım kendi raporlama sorumlusunu belirler. Teknik veri sahibinin onayı olmadan içerik değiştirilmez.
4. Konsolide rapor yetkili makama sunulur; veri sözlüğü, onay ve gönderim kanıtları saklanır.

**Bağlantı:** Çevre P01/P21; Ulaşım ID-03.

## Ortak kayıt alanları

Ana kayıt numarası; işin teknik sahibi; katkı veren daire; lokasyon/koordinat ve yol/varlık referansı; risk ve trafik etkisi; tarih-saat; izin/karar referansı; ekip/yüklenici; saha kontrolü; atık teslim bilgisi; fotoğraf/kanıt; gecikme nedeni; daireler arası teslim ve kapanış zamanı.

## Sınırlar

- Ulaşım, Çevrenin temizlik, hafriyat, atık kabul veya çevre tesis kararını üstlenmez. Çevre de Ulaşımın trafik planı, yol izni veya UKOME karar yetkisini üstlenmez.
- İzin, kurul kararı, yaptırım, ihale, kabul ve ödeme yalnızca ilgili mevzuat ve güncel imza/yetki düzenine göre yapılır.
- Bu metin süreç eşleştirme taslağıdır; resmileştirme öncesi ilgili süreç sahipleri ve yetkili makamlarca gözden geçirilmelidir.


## Ortak form ve kayıt eşlemesi

| Ortak süreç | Kullanılacak ortak form | Ulaşımın mevcut kontrollü formu/bağlantısı |
|---|---|---|
| ÇU-01 Talep, olay ve resmi yazı | CKK.FR.001 Başvuru ve İş Havale Formu | ID-04 kayıt/EBYS adımı; kurumun mevcut EBYS kayıt ve başvuru formu korunur |
| ÇU-02 Trafiği etkileyen planlı çevre saha işi | CKK.FR.002 Trafik Etki ve Ortak Saha Koordinasyon Kontrolü | Gerektiğinde D37.FR.099 resmi başvuru ve D37.FR.101 günlük çalışma formu; yerel kopyalar 04 Formlar klasöründe, güncel sürüm kaynak Ulaşım deposundan teyit edilir |
| ÇU-03 Trafik kazası sonrası döküntü/kirlilik | CKK.FR.003 Trafik Olayı ve Döküntü/Kirlilik Müdahale Formu | TP-06/TKM kendi olay kaydı ve trafik normale dönüş kanıtını ayrıca tutar |
| ÇU-04 Satın alma, sözleşme, teknik kontrol ve kabul | CKK.FR.016 ihtiyaç/teknik kabul; CKK.FR.010 hakediş kontrolü | Ulaşım ID-01/ID-02 kendi idari, sözleşme ve mali kayıtlarını sürdürür |
| ÇU-05 Bütçe, performans ve faaliyet raporu | CKK.FR.015 Yıllık Plan ve Aylık Performans İzleme | Ulaşım ID-03 göstergeleri ve kaynak verisi kendi veri sahibi tarafından teyit edilir |

CKK formları ortak koordinasyon ve Çevre iş adımını kaydeder. Ulaşımın resmi başvuru/izin, TKM, UKOME, teknik kabul ve ödeme kayıtlarının yerine geçmez. Kullanımda iki daire aynı ana iş numarasını referans gösterir; her daire kendi adımının kanıtını kendi kayıt sisteminde saklar.


### Ulaşım kaynak formlarının ortak süreçte kullanımı

ÇU-02'de trafik etkisi ve yol daraltma ihtiyacı belirlenirse, Çevre iş sahibi **CKK.FR.002** ile trafik etkisi/saha koordinasyonunu kaydeder; resmi yol daraltma başvurusu için Ulaşım Dairesinin **D37.FR.099** formu, onaylı günlük çalışma takibi gerekiyorsa **D37.FR.101** formu kullanılır. Kopyaları [04 Formlar klasöründe](../04%20Formlar/README.md) bulunmaktadır. D37 formlarının kontrollü kaynağı Ulaşım deposudur; Çevre formu bunların yerine geçmez.

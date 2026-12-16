# İdari ve Mali İşler Süreç Haritaları

Bu bölüm, İMİŞ'in satın alma, sözleşme, bütçe, EBYS, taşınır, doküman ve araç koordinasyonu süreçlerini Ulaşım deposundaki 19 formatına uygun biçimde gösterir. Teknik ihtiyaç ve gerçekleşme ilgili şubenin; idari takip İMİŞ'in; kanuni kararlar yetkili makamların sorumluluğundadır.

---

## ID-01 — Satın alma ihtiyacı ve dosya hazırlığı

**Atanan şube:** İdari ve Mali İşler Şefliği  
**İşlevsel görev kümesi:** İhale ve Satın Alma Koordinasyonu  
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)

**Süreç sahibi:** İdari ve Mali İşler Şefliği Sorumlusu; dosya tamlık adımı İhale ve Satın Alma Koordinatöründedir  
**Teknik sahibi:** İhtiyacı doğuran teknik şube  
**Hesap verebilir:** Harcama yetkilisi ve yetkili satın alma/ihale makamı  
**Girdiler:** Onaylı iş programı/iş ihtiyacı veya mevzuat kaynaklı satın alma gereği; teknik kapsam, miktar ve bütçe girdileri.  
**Çıktılar:** Tam dosyanın yetkili satın alma birimine devri ve izleme numarası.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Teknik birim ihtiyacı tanımlar<br/>Sorumlu:<br/>Talep sahibi teknik şube yöneticisi / teknik uzman<br/>Kullanılan Form:<br/>CKK.FR.016 — Satın Alma İhtiyaç ve Teknik Kabul Formu"]
    A --> B
    B["Şartname, miktar ve kabul ölçütü<br/>Sorumlu:<br/>Talep sahibi teknik şube teknik uzmanı<br/>Kullanılan Form:<br/>CKK.FR.016 — Satın Alma İhtiyaç ve Teknik Kabul Formu"]
    B --> C
    C["İhale ve Satın Alma Koordinatörü (dosya) / Bütçe, Performans ve Faaliyet Raporlama Sorumlusu (ödenek girdisi)<br/>Sorumlu:<br/>Bütçe, Performans ve Faaliyet Raporlama Sorumlusu; İhale ve Satın Alma Koordinatörü<br/>Kullanılan Form:<br/>CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu"]
    C --> D
    D{"Dosya tam mı?<br/>Sorumlu:<br/>İhale ve Satın Alma Koordinatörü<br/>Kullanılan Form:<br/>CKK.FR.024 — Satın Alma Dosya Tamlık Kontrol Formu"}
    D -->|"Hayır"| E
    E["Eksik için teknik birime iade<br/>Sorumlu:<br/>İhale ve Satın Alma Koordinatörü; teknik şube sorumlusu<br/>Kullanılan Form:<br/>CKK.FR.024 — Satın Alma Dosya Tamlık Kontrol Formu"]
    E --> B
    D -->|"Evet"| F
    F["Yetkili satın alma birimine devir<br/>Sorumlu:<br/>EBYS, Evrak ve Süre Takip Sorumlusu; İhale ve Satın Alma Koordinatörü<br/>Kayıt/Sistem:<br/>EBYS devir no / EKAP referansı"]
    F --> G
    G["İhale veya temin ve yetkili karar<br/>Sorumlu:<br/>Yetkili satın alma/ihale personeli; görevlendirilmiş komisyon<br/>Kayıt/Sistem:<br/>İhale dosyası / komisyon kararı"]
    G --> H
    H["Sözleşme/sipariş ve uygulama ekibine devir<br/>Sorumlu:<br/>Yetkili imza makamı; Sözleşme ve Teminat Takip Sorumlusu; Hakediş Dosya Koordinatörü<br/>Kullanılan Form:<br/>CKK.FR.025 — Sözleşme, Teminat ve Kilometre Taşı Takip Formu"]
```

**Görev ayrılığı:** Teknik şartnameyi ve kabul ölçütünü talep sahibi şube hazırlar; ihale/temin kararı yetkili makam ve komisyonlarda kalır.

---

## ID-02 — Sözleşme, gerçekleşme, hakediş ve ödeme dosyası

**Atanan şube:** İdari ve Mali İşler Şefliği  
**İşlevsel görev kümesi:** Sözleşme/Teminat ve Hakediş Dosyası Koordinasyonu  
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)

**Süreç sahibi:** İdari ve Mali İşler Şefliği Sorumlusu; sözleşme ve hakediş adımları ilgili takip pozisyonlarınca yürütülür  
**Teknik kontrol sahibi:** Sözleşme sahibi şube ve görevlendirilmiş kontrol teşkilatı  
**Hesap verebilir:** Harcama yetkilisi ve görevli muayene-kabul/hakediş komisyonu  
**Girdiler:** İmzalı sözleşme/sipariş, iş programı, saha/teslim kayıtları, metraj, fatura ve teminat bilgileri.  
**Çıktılar:** Teknik gerçekleşme/kabul kaydı, tam ödeme dosyasının Mali Hizmetlere devri ve sözleşme kapanış takibi.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["İmzalı sözleşme ve teminat kaydı<br/>Sorumlu:<br/>Sözleşme ve Teminat Takip Sorumlusu<br/>Kullanılan Form:<br/>CKK.FR.025 — Sözleşme, Teminat ve Kilometre Taşı Takip Formu"]
    A --> B
    B["Teknik şube kontrol planı<br/>Sorumlu:<br/>Sözleşme sahibi teknik şube müdürü / kontrol görevlisi<br/>Kayıt/Sistem:<br/>İş emri, kontrol planı ve görevli ataması"]
    B --> C
    C["Uygulama ve gerçekleşme kanıtı<br/>Sorumlu:<br/>Görevlendirilmiş kontrol teşkilatı / teknik uzman<br/>Kullanılan Form:<br/>CKK.FR.010 — Teknik Gerçekleşme ve Hakediş Formu"]
    C --> D
    D{"Teknik sonuç uygun mu?<br/>Sorumlu:<br/>Kontrol teşkilatı / teknik şube yöneticisi<br/>Kullanılan Form:<br/>CKK.FR.010 — Teknik Gerçekleşme ve Hakediş Formu"}
    D -->|"Hayır"| E
    E["Düzeltme, termin ve yeniden kontrol<br/>Sorumlu:<br/>Teknik şube / yetkili kontrol görevlisi<br/>Kullanılan Form:<br/>CKK.FR.010 — Teknik Gerçekleşme ve Hakediş Formu<br/>CKK.FR.013 — Olay, Uygunsuzluk ve Düzeltici Faaliyet Formu"]
    E --> C
    D -->|"Evet"| F
    F["Yetkili kontrol/kabul imzası<br/>Sorumlu:<br/>Yetkili hakediş / muayene-kabul komisyonu<br/>Kullanılan Form:<br/>CKK.FR.010 — Teknik Gerçekleşme ve Hakediş Formu"]
    F --> G
    G["İMİŞ belge tamlık kontrolü<br/>Sorumlu:<br/>Hakediş Dosya Koordinatörü<br/>Kayıt/Sistem:<br/>Fatura ve ödeme eki kontrol listesi"]
    G --> H
    H{"Ödeme dosyası tam mı?<br/>Sorumlu:<br/>Hakediş Dosya Koordinatörü<br/>Kayıt/Sistem:<br/>EBYS ek ve belge kontrol kaydı"}
    H -->|"Hayır"| I
    I["Eksik evrakın tamamlanması<br/>Sorumlu:<br/>Hakediş Dosya Koordinatörü; ilgili teknik birim<br/>Kayıt/Sistem:<br/>Eksik evrak listesi"]
    I --> G
    H -->|"Evet"| J
    J["EBYS ile Mali Hizmetlere devir<br/>Sorumlu:<br/>Hakediş Dosya Koordinatörü; yetkili harcama yetkilisi<br/>Kayıt/Sistem:<br/>EBYS gönderi numarası / iade takibi"]
    J --> K
    K["Garanti ve sözleşme kapanış takibi<br/>Sorumlu:<br/>Sözleşme ve Teminat Takip Sorumlusu<br/>Kullanılan Form:<br/>CKK.FR.025 — Sözleşme, Teminat ve Kilometre Taşı Takip Formu"]
```

**Görev ayrılığı:** Teknik kontrol/kabul, idari evrak tamlığı, harcama onayı ve ödeme farklı yetkili roller tarafından yürütülür.

---

## ID-03 — Bütçe, performans programı ve faaliyet raporu

**Atanan şube:** İdari ve Mali İşler Şefliği
**İşlevsel görev kümesi:** Bütçe, Performans ve Raporlama
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Bütçe, Performans ve Faaliyet Raporlama Sorumlusu; teknik veri sahibi her şube
**Hesap verebilir:** İlgili yetkili yönetici
**Girdiler:** Bütçe ve raporlama takvimini duyurma.
**Çıktılar:** Yıl sonu rapor kayıtları.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Bütçe ve raporlama takvimini duyurma<br/>Sorumlu:<br/>Bütçe, Performans ve Faaliyet Raporlama Sorumlusu<br/>Kayıt/Sistem:<br/>EBYS takvim ve şablon sürümü"]
    B["Hedef, faaliyet, bütçe ve KPI verisini hazırlama<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu"]
    A --> B
    C["Verinin tamlık/tutarlılık ve teknik sahip teyidini alma<br/>Sorumlu:<br/>Bütçe, Performans ve Faaliyet Raporlama Sorumlusu; veri sahibi ilgili teknik birim<br/>Kayıt/Sistem:<br/>Eksik veri listesi; teknik birim teyidi"]
    B --> C
    D["Şube taslaklarını konsolide etme ve geçmiş dönemle karşılaştırma<br/>Sorumlu:<br/>Bütçe, Performans ve Faaliyet Raporlama Sorumlusu<br/>Kayıt/Sistem:<br/>Konsolide taslak ve varsayımlar"]
    C --> D
    E["Kaynak, öncelik ve bütçe uyumunu değerlendirme<br/>Sorumlu:<br/>Daire Başkanı<br/>Kayıt/Sistem:<br/>Üst yönetime sunuş kaydı"]
    D --> E
    F["Yetkili takvime göre dosyayı gönderme<br/>Sorumlu:<br/>Bütçe, Performans ve Faaliyet Raporlama Sorumlusu<br/>Kayıt/Sistem:<br/>EBYS ve bütçe sistemi kaydı"]
    E --> F
    G["Dönemsel gerçekleşme, sapma ve düzeltici işi izleme<br/>Sorumlu:<br/>Bütçe, Performans ve Faaliyet Raporlama Sorumlusu; veri sahibi ilgili teknik birim<br/>Kayıt/Sistem:<br/>Sorumlu, termin ve kapanış kanıtı"]
    F --> G
    H["Faaliyet raporu girdisini konsolide etme<br/>Sorumlu:<br/>Bütçe, Performans ve Faaliyet Raporlama Sorumlusu; veri sahibi ilgili teknik birim<br/>Kayıt/Sistem:<br/>Yıl sonu rapor kayıtları"]
    G --> H
```

## ID-04 — EBYS, evrak süresi ve arşiv

**Atanan şube:** İdari ve Mali İşler Şefliği
**İşlevsel görev kümesi:** EBYS, Evrak ve Süre Takibi
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** İdari ve Mali İşler Şefliği – EBYS/Evrak ve Arşiv
**Hesap verebilir:** İlgili yetkili yönetici
**Girdiler:** Gelen/giden evrakı EBYS'de kaydetme ve sınıflandırma.
**Çıktılar:** Saklama ve arşiv referansı.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Gelen/giden evrakı EBYS'de kaydetme ve sınıflandırma<br/>Sorumlu:<br/>EBYS, Evrak ve Süre Takip Sorumlusu<br/>Kayıt/Sistem:<br/>EBYS kayıt no; erişim ve dosya planı"]
    B["Konu, süre ve görev alanını belirleme<br/>Sorumlu:<br/>EBYS, Evrak ve Süre Takip Sorumlusu<br/>Kayıt/Sistem:<br/>Süre, sorumlu ve eskalasyon tarihi"]
    A --> B
    C["Teknik/hukuki görüş veya cevap taslağı isteme<br/>Sorumlu:<br/>EBYS, Evrak ve Süre Takip Sorumlusu<br/>Kayıt/Sistem:<br/>EBYS havale ve görüş terminleri"]
    B --> C
    D["Görüşleri birleştirme ve taslağı kontrol etme<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kayıt/Sistem:<br/>Teknik dayanak ve görüş kaydı"]
    C --> D
    E["Yetkili makam kontrolü ve e-imza<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kayıt/Sistem:<br/>EBYS onay / elektronik imza"]
    D --> E
    F["Giden yazı, tebliğ ve ekleri kaydetme<br/>Sorumlu:<br/>EBYS, Evrak ve Süre Takip Sorumlusu<br/>Kayıt/Sistem:<br/>EBYS giden evrak ve tebliğ kanıtı"]
    E --> F
    G["Süreli açık işleri izleme ve gecikmede bildirim<br/>Sorumlu:<br/>EBYS, Evrak ve Süre Takip Sorumlusu<br/>Kullanılan Form:<br/>CKK.FR.026 — EBYS Evrak Süre ve Kapanış Takip Formu"]
    F --> G
    H["Dosya planına göre arşiv ve kapanış<br/>Sorumlu:<br/>EBYS, Evrak ve Süre Takip Sorumlusu<br/>Kayıt/Sistem:<br/>Saklama ve arşiv referansı"]
    G --> H
```

## ID-05 — Taşınır, ambar, zimmet ve sayım

**Atanan şube:** İdari ve Mali İşler Şefliği
**İşlevsel görev kümesi:** Taşınır ve Ambar Kayıtları
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Taşınır Kayıt ve Ambar Sorumlusu
**Hesap verebilir:** İlgili yetkili yönetici
**Girdiler:** Mal teslimi ve teknik muayene-kabulün tamamlandığını doğrulama.
**Çıktılar:** Mutabakat ve cetvel.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Mal teslimi ve teknik muayene-kabulün tamamlandığını doğrulama<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kayıt/Sistem:<br/>Kabul tutanağı ve teslim belgesi"]
    B["TİF ve taşınır sistemi kaydını yapma<br/>Sorumlu:<br/>Taşınır Kayıt ve Ambar Sorumlusu<br/>Kayıt/Sistem:<br/>Resmî TİF / taşınır kodu"]
    A --> B
    C["Etiket, seri numarası, ambar ve yer bilgisini kaydetme<br/>Sorumlu:<br/>Taşınır Kayıt ve Ambar Sorumlusu<br/>Kayıt/Sistem:<br/>Envanter ana kaydı"]
    B --> C
    D["Kullanıcıya zimmet veya ambar stokuna alma<br/>Sorumlu:<br/>Taşınır Kayıt ve Ambar Sorumlusu<br/>Kullanılan Form:<br/>CKK.FR.027 — Taşınır, Zimmet, Devir ve Sayım Kontrol Formu"]
    C --> D
    E["Devir, iade, arıza, kayıp veya hurda bildirimini işleme<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kayıt/Sistem:<br/>Olay / devir belgesi; yetkili karar"]
    D --> E
    F["Planlı sayımı ve kayıt eşleştirmesini yapma<br/>Sorumlu:<br/>Taşınır Kayıt ve Ambar Sorumlusu<br/>Kayıt/Sistem:<br/>Sayım listesi ve fark tutanağı"]
    E --> F
    G["Farkı inceleme ve yetkiliye bildirme<br/>Sorumlu:<br/>Taşınır Kayıt ve Ambar Sorumlusu<br/>Kayıt/Sistem:<br/>Düzeltme / inceleme kararı"]
    F --> G
    H["Dönem sonu kayıtlarını yetkili sisteme iletme<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kayıt/Sistem:<br/>Mutabakat ve cetvel"]
    G --> H
```

## ID-06 — Kontrollü doküman revizyonu ve dağıtım

**Atanan şube:** İdari ve Mali İşler Şefliği
**İşlevsel görev kümesi:** Kontrollü Doküman ve Dağıtım
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Süreç sahibi teknik birim; revizyon kaydı/dağıtımı Kontrollü Doküman ve Dağıtım Sorumlusu
**Hesap verebilir:** İlgili yetkili yönetici
**Girdiler:** Mevzuat, görev veya süreç değişikliğini kaydetme; başlangıç kaydı: CKK.FR.017 — Mevzuat, Yetki ve Doküman Değişikliği Formu.
**Çıktılar:** Arşiv sürümü ve erişim kontrolü.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Mevzuat, görev veya süreç değişikliğini kaydetme<br/>Sorumlu:<br/>Kontrollü Doküman ve Dağıtım Sorumlusu; teknik içerik sahibi ilgili süreç birimi/SMÇVB<br/>Kullanılan Form:<br/>CKK.FR.017 — Mevzuat, Yetki ve Doküman Değişikliği Formu"]
    B["Etkilenen süreç, form, görev ve sistemleri belirleme<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kayıt/Sistem:<br/>Etki analizi ve doküman listesi"]
    A --> B
    C["Teknik içerik ve yetki sınırını doğrulama<br/>Sorumlu:<br/>Kontrollü Doküman ve Dağıtım Sorumlusu; teknik içerik sahibi ilgili süreç birimi/SMÇVB<br/>Kayıt/Sistem:<br/>Görüş ve mevzuat / yetki referansı"]
    B --> C
    D["Değişiklik taslağını oluşturma<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kayıt/Sistem:<br/>Revizyon taslağı ve değişiklik izi"]
    C --> D
    E["Yetkili kontrol/onay<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kayıt/Sistem:<br/>Onay izi ve yürürlük tarihi"]
    D --> E
    F["Kontrollü yayımlama ve etkilenenlere duyuru/eğitim<br/>Sorumlu:<br/>Kontrollü Doküman ve Dağıtım Sorumlusu<br/>Kayıt/Sistem:<br/>Dağıtım / katılım kaydı"]
    E --> F
    G["Eski kopyayı kullanımdan çekme ve arşivleme<br/>Sorumlu:<br/>Kontrollü Doküman ve Dağıtım Sorumlusu<br/>Kayıt/Sistem:<br/>Arşiv sürümü ve erişim kontrolü"]
    F --> G
```

## ID-07 — Daire hizmet aracı talebi ve görev kapanışı

**Atanan şube:** İdari ve Mali İşler Şefliği
**İşlevsel görev kümesi:** Daire Aracı ve İdari Destek
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Daire Aracı Görev ve İdari Destek Koordinatörü
**Hesap verebilir:** İlgili yetkili yönetici
**Girdiler:** Görev talebini amaç, tarih, güzergâh ve yolcu/yük ihtiyacıyla açma; başlangıç kaydı: CKK.FR.028 — Daire Aracı Görev ve Kapanış Kaydı.
**Çıktılar:** Kapanmış görev emri ve rapor.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Görev talebini amaç, tarih, güzergâh ve yolcu/yük ihtiyacıyla açma<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.028 — Daire Aracı Görev ve Kapanış Kaydı"]
    B["Kurumsal görev ve öncelik uygunluğunu doğrulama<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kayıt/Sistem:<br/>Onay / ret gerekçesi"]
    A --> B
    C["Araç ve sürücü uygunluğu/tahsisini araç havuzundan teyit etme<br/>Sorumlu:<br/>Daire Aracı Görev ve İdari Destek Koordinatörü<br/>Kayıt/Sistem:<br/>Tahsis ve sürücü kaydı"]
    B --> C
    D["Yetkili taşıt görev emrini oluşturma/onaylatma<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kayıt/Sistem:<br/>Resmî görev emri"]
    C --> D
    E["Teslim, başlangıç km/yakıt ve görev güvenliği kaydı<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kayıt/Sistem:<br/>Başlangıç kontrolü"]
    D --> E
    F["Olay/arıza/güzergâh değişikliğini bildirme<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kayıt/Sistem:<br/>EBYS / olay kaydı; gerekli bildirim"]
    E --> F
    G["Bitiş km/yakıt, araç teslimi ve görev sonucunu kaydetme<br/>Sorumlu:<br/>Daire Aracı Görev ve İdari Destek Koordinatörü<br/>Kullanılan Form:<br/>CKK.FR.028 — Daire Aracı Görev ve Kapanış Kaydı"]
    F --> G
    H["Kayıt eksiklerini tamamlatıp dönem raporunu kapatma<br/>Sorumlu:<br/>Daire Aracı Görev ve İdari Destek Koordinatörü<br/>Kayıt/Sistem:<br/>Kapanmış görev emri ve rapor"]
    G --> H
```
**Görev ayrılığı:** Teknik ihtiyacı ve gerçekleşmeyi teknik şube; idari dosya takibini İMİŞ; ihale, harcama, komisyon ve ödeme kararlarını ilgili yetkili makamlar yürütür.

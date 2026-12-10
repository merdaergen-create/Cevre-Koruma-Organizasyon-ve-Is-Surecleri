# Daire Ortak Süreçler Süreç Haritaları

Bu haritalar 19_surec_haritalari_sorumlular_kullanilan_formlar gösterim düzenine göre düzenlenmiştir. Her süreç kartında şube/birim ataması ve süreç sahibi; her diyagram düğümünde işlem sorumlusu pozisyonu, yalnız ilgili adımda kullanılan form ve gerekiyorsa sistem kaydı yer alır.

---

## P01 — Yıllık iş programı, hedef ve kaynak planlama

**Atanan şube:** Daire Başkanlığı ve daire ortak süreçleri
**Atanan ana birim:** Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi / İdari ve Mali İşler Şefliği
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Daire Başkanı
**Hesap verebilir:** Daire Başkanı
**Girdiler:** Önceki yıl hedef, gecikme, olay ve kapasite verisini toplama; başlangıç kaydı: CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu.
**Çıktılar:** İzleme tablosu, sorumlu ve terminli düzeltici iş.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Önceki yıl hedef, gecikme, olay ve kapasite verisini toplama<br/>Sorumlu:<br/>Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu"]
    B["İlçe, tesis, saha ve mevzuat kaynaklı ihtiyaçları belirleme<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu"]
    A --> B
    C["Şubelerin hedef, işgücü, araç, yatırım ve satın alma taslaklarını birleştirme<br/>Sorumlu:<br/>Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu"]
    B --> C
    D["Bütçe ve performans programıyla eşleştirme<br/>Sorumlu:<br/>İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Kullanılan Form:<br/>CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu"]
    C --> D
    E["Daire planını inceleme ve sunma<br/>Sorumlu:<br/>Daire Başkanı<br/>Kullanılan Form:<br/>CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu"]
    D --> E
    F["Aylık/üç aylık gerçekleşmeyi izleme, sapma işi açma<br/>Sorumlu:<br/>Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu<br/>CKK.FR.013 — Olay, Uygunsuzluk ve Düzeltici Faaliyet Formu"]
    E --> F
```

## P02 — Mevzuat, yetki devri ve kontrollü doküman

**Atanan şube:** Daire Başkanlığı ve daire ortak süreçleri
**Atanan ana birim:** Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi
**Hesap verebilir:** İlgili yetkili yönetici
**Girdiler:** Resmî Gazete, Bakanlık, İl Müdürlüğü, meclis ve protokol değişikliğini izleme; başlangıç kaydı: CKK.FR.017 — Mevzuat, Yetki ve Doküman Değişikliği Formu.
**Çıktılar:** Dağıtım/katılım kaydı ve arşiv.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Resmî Gazete, Bakanlık, İl Müdürlüğü, meclis ve protokol değişikliğini izleme<br/>Sorumlu:<br/>Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.017 — Mevzuat, Yetki ve Doküman Değişikliği Formu"]
    B["Etkilenen görev, süreç, yetki, süre ve yaptırımı belirleme<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.017 — Mevzuat, Yetki ve Doküman Değişikliği Formu"]
    A --> B
    C["Yetki devri/lisans/protokolün güncelliğini yazılı doğrulama<br/>Sorumlu:<br/>Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.017 — Mevzuat, Yetki ve Doküman Değişikliği Formu"]
    B --> C
    D["Süreç, form, görev tanımı ve bilgi sistemi değişiklik taslağını hazırlama<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.017 — Mevzuat, Yetki ve Doküman Değişikliği Formu"]
    C --> D
    E["Hukuk/amir kontrolü ve onay<br/>Sorumlu:<br/>Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.017 — Mevzuat, Yetki ve Doküman Değişikliği Formu"]
    D --> E
    F["Duyuru, eğitim, eski sürümü kaldırma ve arşivleme<br/>Sorumlu:<br/>İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Kullanılan Form:<br/>CKK.FR.017 — Mevzuat, Yetki ve Doküman Değişikliği Formu"]
    E --> F
```

## P03 — Başvuru, ihbar ve kurum yazısının kabulü, yönlendirilmesi, kapanışı

**Atanan şube:** Daire Başkanlığı ve daire ortak süreçleri
**Atanan ana birim:** Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi; teknik cevap sahibi ilgili birim
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi
**Hesap verebilir:** Daire Başkanı
**Girdiler:** EBYS/çağrı merkezi/başvuru kanalından gelen işi kayıt ve süreye bağlama; başlangıç kaydı: CKK.FR.001 — Başvuru ve İş Havale Formu, CKK.FR.026 — EBYS Evrak Süre ve Kapanış Takip Formu.
**Çıktılar:** Gönderim belgesi, çözüm/kapanış kodu.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["EBYS/çağrı merkezi/başvuru kanalından gelen işi kayıt ve süreye bağlama<br/>Sorumlu:<br/>Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.001 — Başvuru ve İş Havale Formu<br/>CKK.FR.026 — EBYS Evrak Süre ve Kapanış Takip Formu"]
    B["Konu, adres, aciliyet, veri ihtiyacı ve yetki alanını sınıflandırma<br/>Sorumlu:<br/>Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.001 — Başvuru ve İş Havale Formu"]
    A --> B
    C["İş emrini doğru teknik birime atama; görev dışıysa gerekçeli sevk<br/>Sorumlu:<br/>Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.001 — Başvuru ve İş Havale Formu<br/>CKK.FR.026 — EBYS Evrak Süre ve Kapanış Takip Formu"]
    B --> C
    D["Saha incelemesi, belge ve teknik yanıtı hazırlama<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.004 — Saha İnceleme ve Kanıt Formu"]
    C --> D
    E["Yanıtı teknik/yetki açısından kontrol edip imzaya sunma<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.026 — EBYS Evrak Süre ve Kapanış Takip Formu"]
    D --> E
    F["Yanıtı gönderme, sonucu ve kapanış kanıtını kaydetme<br/>Sorumlu:<br/>Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.026 — EBYS Evrak Süre ve Kapanış Takip Formu"]
    E --> F
```

## P04 — Satın alma, yapım, hizmet alımı ve sözleşme

**Atanan şube:** Daire Başkanlığı ve daire ortak süreçleri
**Atanan ana birim:** Talep sahibi teknik şube; İdari ve Mali İşler Şefliği dosya koordinasyonu
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Talep sahibi teknik şube
**Hesap verebilir:** Harcama yetkilisi ve görevli komisyonlar (yetki ve görev alanlarına göre)
**Girdiler:** İhtiyaç, miktar, gerekçe ve bütçe ihtiyacını tanımlama; başlangıç kaydı: CKK.FR.016 — Satın Alma İhtiyaç ve Teknik Kabul Formu.
**Çıktılar:** Onaylı hakediş/kabul ve ödeme dayanağı.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["İhtiyaç, miktar, gerekçe ve bütçe ihtiyacını tanımlama<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.016 — Satın Alma İhtiyaç ve Teknik Kabul Formu"]
    B["Teknik şartname, ölçülebilir kabul kriteri ve iş programı hazırlama<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.016 — Satın Alma İhtiyaç ve Teknik Kabul Formu"]
    A --> B
    C["İhale/temin yöntemi, ödenek ve dosya tamlığını kontrol etme<br/>Sorumlu:<br/>İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Kullanılan Form:<br/>CKK.FR.024 — Satın Alma Dosya Tamlık Kontrol Formu"]
    B --> C
    D["İhale, sözleşme, yer teslimi ve başlangıç toplantısını yürütme<br/>Sorumlu:<br/>İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Kullanılan Form:<br/>CKK.FR.025 — Sözleşme, Teminat ve Kilometre Taşı Takip Formu"]
    C --> D
    E["İşin saha/teslim kontrolü ve uygunsuzluğu yönetme<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.010 — Teknik Gerçekleşme ve Hakediş Formu<br/>CKK.FR.013 — Olay, Uygunsuzluk ve Düzeltici Faaliyet Formu"]
    D --> E
    F["Hakediş, muayene-kabul, ödeme eki ve garanti takibi<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.010 — Teknik Gerçekleşme ve Hakediş Formu<br/>CKK.FR.025 — Sözleşme, Teminat ve Kilometre Taşı Takip Formu"]
    E --> F
```

## P05 — Personel yetkinliği ve daire içi eğitim materyali

**Atanan şube:** Daire Başkanlığı ve daire ortak süreçleri
**Atanan ana birim:** İdari ve Mali İşler Şefliği / İnsan Kaynakları; teknik içerik sahibi şube
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** İdari ve Mali İşler Şefliği; eğitim planlamasında İnsan Kaynakları
**Hesap verebilir:** İlgili yetkili yönetici
**Girdiler:** Yetkinlik/mevzuat açığını belirleme; başlangıç kaydı: CKK.FR.014 — Eğitim ve Materyal Talep-Teslim Formu.
**Çıktılar:** Katılım ve yetkinlik kaydı.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Yetkinlik/mevzuat açığını belirleme<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.014 — Eğitim ve Materyal Talep-Teslim Formu"]
    B["Hedef grup, materyal ve teknik şartnameyi tanımlama<br/>Sorumlu:<br/>İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Kullanılan Form:<br/>CKK.FR.014 — Eğitim ve Materyal Talep-Teslim Formu"]
    A --> B
    C["Tasarım gerekiyorsa birim talebini iletişim/tasarım sürecine aktarma<br/>Sorumlu:<br/>İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Kullanılan Form:<br/>CKK.FR.014 — Eğitim ve Materyal Talep-Teslim Formu"]
    B --> C
    D["Satın alma gerekiyorsa satın alma alt sürecini başlatma<br/>Sorumlu:<br/>İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Kullanılan Form:<br/>CKK.FR.014 — Eğitim ve Materyal Talep-Teslim Formu"]
    C --> D
    E["Materyal teslimi, teknik kabul ve dağıtım<br/>Sorumlu:<br/>İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Kullanılan Form:<br/>CKK.FR.014 — Eğitim ve Materyal Talep-Teslim Formu"]
    D --> E
    F["Eğitim, katılım ve yeterlilik değerlendirmesi<br/>Sorumlu:<br/>İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Kullanılan Form:<br/>CKK.FR.014 — Eğitim ve Materyal Talep-Teslim Formu"]
    E --> F
```

## P19 — Çevresel eğitim ve bilgilendirme materyali

**Atanan şube:** Daire Başkanlığı ve daire ortak süreçleri
**Atanan ana birim:** İçerik sahibi teknik birim; koordinasyon İMİŞ/İnsan Kaynakları
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** İçerik sahibi teknik birim; koordinasyon İMİŞ/İnsan Kaynakları
**Hesap verebilir:** İlgili yetkili yönetici
**Girdiler:** Eğitim/iletişim ihtiyacını ve hedef grubu tanımlama; başlangıç kaydı: CKK.FR.014 — Eğitim ve Materyal Talep-Teslim Formu.
**Çıktılar:** Değerlendirme ve revizyon kaydı.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Eğitim/iletişim ihtiyacını ve hedef grubu tanımlama<br/>Sorumlu:<br/>Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.014 — Eğitim ve Materyal Talep-Teslim Formu"]
    B["İçeriği teknik doğruluk ve görev sınırları açısından hazırlama<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.014 — Eğitim ve Materyal Talep-Teslim Formu"]
    A --> B
    C["Materyal ihtiyacı, teknik şartname ve tasarım gereğini belirleme<br/>Sorumlu:<br/>Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.014 — Eğitim ve Materyal Talep-Teslim Formu"]
    B --> C
    D["Tasarım/temin akışını başlatma ve taslak onayı<br/>Sorumlu:<br/>İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Kullanılan Form:<br/>CKK.FR.014 — Eğitim ve Materyal Talep-Teslim Formu"]
    C --> D
    E["Materyal teslimi ve teknik kabul<br/>Sorumlu:<br/>Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.014 — Eğitim ve Materyal Talep-Teslim Formu"]
    D --> E
    F["Eğitim/etkinlik gerçekleştirme, katılım ve geri bildirim alma<br/>Sorumlu:<br/>Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.014 — Eğitim ve Materyal Talep-Teslim Formu"]
    E --> F
    G["Etkiyi değerlendirme ve materyal revizyonu<br/>Sorumlu:<br/>Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.014 — Eğitim ve Materyal Talep-Teslim Formu<br/>CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu"]
    F --> G
```

## P20 — Çevresel olay, tesis arızası ve hizmet sürekliliği

**Atanan şube:** Daire Başkanlığı ve daire ortak süreçleri
**Atanan ana birim:** Olayın konusu olan teknik birim; koordinasyon Daire Başkanı
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Olayın konusu olan teknik şube; Daire Başkanı genel koordinatör
**Hesap verebilir:** İlgili yetkili yönetici
**Girdiler:** İhbar/alarmı kayda alma ve tehlike sınıflama; başlangıç kaydı: CKK.FR.003 — Trafik Olayı ve Döküntü/Kirlilik Müdahale Formu, CKK.FR.013 — Olay, Uygunsuzluk ve Düzeltici Faaliyet Formu.
**Çıktılar:** Yeniden başlatma onayı ve kapanış.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["İhbar/alarmı kayda alma ve tehlike sınıflama<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.003 — Trafik Olayı ve Döküntü/Kirlilik Müdahale Formu<br/>CKK.FR.013 — Olay, Uygunsuzluk ve Düzeltici Faaliyet Formu"]
    B["İnsan/çevre güvenliği için alanı izole etme ve acil kurum çağrısı<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.003 — Trafik Olayı ve Döküntü/Kirlilik Müdahale Formu"]
    A --> B
    C["Kaynağı durdurma, çevresel yayılımı sınırlama ve numune/kayıt alma<br/>Sorumlu:<br/>Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.004 — Saha İnceleme ve Kanıt Formu"]
    B --> C
    D["Yetkili idare ve üst yönetime bildirim; hizmet alternatifini devreye alma<br/>Sorumlu:<br/>Daire Başkanı<br/>Kayıt/Sistem:<br/>EBYS bildirim / süreklilik planı"]
    C --> D
    E["Kök neden, hasar, yükümlülük ve düzeltici faaliyeti belirleme<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.013 — Olay, Uygunsuzluk ve Düzeltici Faaliyet Formu"]
    D --> E
    F["Güvenli hizmete dönüşü kontrol etme ve olayı kapatma<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.013 — Olay, Uygunsuzluk ve Düzeltici Faaliyet Formu"]
    E --> F
```

## P21 — Performans, veri kalitesi ve sürekli iyileştirme

**Atanan şube:** Daire Başkanlığı ve daire ortak süreçleri
**Atanan ana birim:** Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi
**Hesap verebilir:** Daire Başkanı
**Girdiler:** Süreç göstergesi ve veri tanımını oluşturma; başlangıç kaydı: CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu.
**Çıktılar:** Dönem raporu ve karar.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Süreç göstergesi ve veri tanımını oluşturma<br/>Sorumlu:<br/>Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu"]
    B["Aylık süreç verisi, kanıt ve dış kurum beklemesini toplama<br/>Sorumlu:<br/>Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu"]
    A --> B
    C["Tutarlılık, eksik kayıt ve tekrar iş analizi<br/>Sorumlu:<br/>Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu"]
    B --> C
    D["Süre, maliyet, hacim, kapasite ve şikâyet göstergelerini hesaplama<br/>Sorumlu:<br/>Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu"]
    C --> D
    E["Kök neden ve düzeltici iş sahibi/tarihini belirleme<br/>Sorumlu:<br/>İlgili süreç sahibi Şube Müdürü<br/>Kullanılan Form:<br/>CKK.FR.013 — Olay, Uygunsuzluk ve Düzeltici Faaliyet Formu"]
    D --> E
    F["Kapanış kanıtı, hedef revizyonu ve raporlama<br/>Sorumlu:<br/>Daire Başkanı<br/>Kullanılan Form:<br/>CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu"]
    E --> F
```

# Cadde ve Bulvar Temizlik Süreç Haritaları

Bu haritalar 19_surec_haritalari_sorumlular_kullanilan_formlar gösterim düzenine göre düzenlenmiştir. Her süreç kartında şube/birim ataması ve süreç sahibi; her diyagram düğümünde işlem sorumlusu pozisyonu, yalnız ilgili adımda kullanılan form ve gerekiyorsa sistem kaydı yer alır.

---

## P18 — Cadde ve bulvar temizliği, kontrol ve hakediş (30.1.1)

**Atanan şube:** Cadde ve Bulvar Temizlik Şube Müdürlüğü
**Atanan ana birim:** Saha Programlama ve Temizlik Uygulamaları; Araç, Makine ve Saha Kontrol Birimleri
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Cadde ve Bulvar Temizlik Şube Müdürlüğü
**Hesap verebilir:** Cadde ve Bulvar Temizlik Şube Müdürü
**Girdiler:** Vatandaş talebi, etkinlik temizliği veya rutin program ihtiyacını kaydetme; başlangıç kaydı: CKK.FR.001 — Başvuru ve İş Havale Formu.
**Çıktılar:** EBYS gönderi ve ödeme dosyası.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Vatandaş talebi, etkinlik temizliği veya rutin program ihtiyacını kaydetme<br/>Sorumlu:<br/>Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.001 — Başvuru ve İş Havale Formu"]
    B["Yolun Büyükşehir sorumluluğunda ve kapsamda olup olmadığını doğrulama<br/>Sorumlu:<br/>Saha Programlama Birim Sorumlusu / Rota Planlama Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.009 — Cadde-Bulvar Günlük Plan ve Saha Kontrol Formu"]
    A --> B
    C["Saha incelemesi ve güzergâh, iş türü, sıklık belirleme<br/>Sorumlu:<br/>Araç-Makine ve Saha Kontrol Birim Sorumlusu / Saha Kontrol Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.004 — Saha İnceleme ve Kanıt Formu<br/>CKK.FR.009 — Cadde-Bulvar Günlük Plan ve Saha Kontrol Formu"]
    B --> C
    D["İş programı ve rutin/etkinlik planı hazırlayıp uygunluk kontrolü<br/>Sorumlu:<br/>Saha Programlama Birim Sorumlusu / Rota Planlama Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.009 — Cadde-Bulvar Günlük Plan ve Saha Kontrol Formu"]
    C --> D
    E["Temizlik hizmetini PERAŞ/yüklenici veya ekip aracılığıyla plana göre yürütme<br/>Sorumlu:<br/>Saha Programlama Birim Sorumlusu / Rota Planlama Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.009 — Cadde-Bulvar Günlük Plan ve Saha Kontrol Formu"]
    D --> E
    F["Yapılan işi sahada inceleme; yeterli değilse tekrar temizlik emri açma<br/>Sorumlu:<br/>Araç-Makine ve Saha Kontrol Birim Sorumlusu / Saha Kontrol Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.009 — Cadde-Bulvar Günlük Plan ve Saha Kontrol Formu"]
    E --> F
    G["Hakediş miktarını ve gerçekleşme kanıtını hazırlama<br/>Sorumlu:<br/>Saha Programlama Birim Sorumlusu / Rota Planlama Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.010 — Teknik Gerçekleşme ve Hakediş Formu"]
    F --> G
    H["Hakediş inceleme süreci 33.2.2.1 kapsamında doğrulama ve imza<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.010 — Teknik Gerçekleşme ve Hakediş Formu"]
    G --> H
    I["Ödeme dosyasını Mali Hizmetler Dairesine gönderme ve kayıt kapatma<br/>Sorumlu:<br/>İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Kullanılan Form:<br/>CKK.FR.010 — Teknik Gerçekleşme ve Hakediş Formu"]
    H --> I
```

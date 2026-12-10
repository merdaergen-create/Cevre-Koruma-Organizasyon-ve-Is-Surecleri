# Çevre Yönetimi ve Uyum Süreç Haritaları

Bu haritalar 19_surec_haritalari_sorumlular_kullanilan_formlar gösterim düzenine göre düzenlenmiştir. Her süreç kartında şube/birim ataması ve süreç sahibi; her diyagram düğümünde işlem sorumlusu pozisyonu, yalnız ilgili adımda kullanılan form ve gerekiyorsa sistem kaydı yer alır.

---

## P06 — PTD/ÇBD/ÇED kurum görüşü ve belediye projesinin ÇED dosyası takibi

**Atanan şube:** Çevre Yönetimi ve Uyum Şube Müdürlüğü
**Atanan ana birim:** ÇED ve Kurum Görüşleri Birimi
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Çevre Yönetimi ve Uyum Şube Müdürlüğü – ÇED ve Kurum Görüşleri Birimi
**Hesap verebilir:** Çevre Yönetimi ve Uyum Şube Müdürü
**Girdiler:** Görüş talebini veya belediye projesi dosya talebini kaydetme, son tarihi açma; başlangıç kaydı: CKK.FR.018 — ÇED/PTD/ÇBD Görüş Konsolidasyon Formu.
**Çıktılar:** E-ÇED/EBYS takip kaydı ve görev devri.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Görüş talebini veya belediye projesi dosya talebini kaydetme, son tarihi açma<br/>Sorumlu:<br/>ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.018 — ÇED/PTD/ÇBD Görüş Konsolidasyon Formu"]
    B["Dosya özeti, ekler, proje sahibi ve konumu inceleme<br/>Sorumlu:<br/>ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.018 — ÇED/PTD/ÇBD Görüş Konsolidasyon Formu"]
    A --> B
    C["İlgili belediye dairelerine konu bazlı görüş işi açma<br/>Sorumlu:<br/>ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.018 — ÇED/PTD/ÇBD Görüş Konsolidasyon Formu"]
    B --> C
    D["Saha/veri incelemesi ve gerekçeli teknik görüş üretme<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.018 — ÇED/PTD/ÇBD Görüş Konsolidasyon Formu<br/>CKK.FR.004 — Saha İnceleme ve Kanıt Formu"]
    C --> D
    E["Görüşleri birleştirme, gerekiyorsa toplantı/İDK/İDK benzeri oturuma katılımı koordine etme<br/>Sorumlu:<br/>ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.018 — ÇED/PTD/ÇBD Görüş Konsolidasyon Formu"]
    D --> E
    F["Yetki/hukuk ve imza kontrolü sonrası görüşü gönderme<br/>Sorumlu:<br/>Daire Başkanı<br/>Kullanılan Form:<br/>CKK.FR.018 — ÇED/PTD/ÇBD Görüş Konsolidasyon Formu"]
    E --> F
    G["Ek bilgi, olumsuz görüşe yanıt, nihai karar ve belediye koşullarını izleme<br/>Sorumlu:<br/>ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.018 — ÇED/PTD/ÇBD Görüş Konsolidasyon Formu"]
    F --> G
```

## P07 — Çevresel denetim ve yetki devriyle yürütülen izleme

**Atanan şube:** Çevre Yönetimi ve Uyum Şube Müdürlüğü
**Atanan ana birim:** Çevre İzleme ve Yetki Devri Denetimi Birimi
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Çevre Yönetimi ve Uyum Şube Müdürlüğü – Çevre İzleme ve Yetki Devri Denetimi Birimi
**Hesap verebilir:** Çevre Yönetimi ve Uyum Şube Müdürlüğü Müdürü
**Girdiler:** Şikâyet/programı kaydetme, saha ve konu sınıflama; başlangıç kaydı: CKK.FR.001 — Başvuru ve İş Havale Formu.
**Çıktılar:** Sonuç ve kapanış kanıtı.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Şikâyet/programı kaydetme, saha ve konu sınıflama<br/>Sorumlu:<br/>Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.001 — Başvuru ve İş Havale Formu"]
    B["Konu için belediye görevi, yetki devri, protokol ve coğrafi sınırı doğrulama<br/>Sorumlu:<br/>Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.017 — Mevzuat, Yetki ve Doküman Değişikliği Formu"]
    A --> B
    C["Yetki yoksa yetkili idareye sevk ve takibi<br/>Sorumlu:<br/>Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Kayıt/Sistem:<br/>EBYS sevk kaydı"]
    B --> C
    D["Yetki varsa ekip, yöntem, ölçüm ve güvenlik planı hazırlama<br/>Sorumlu:<br/>Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.004 — Saha İnceleme ve Kanıt Formu"]
    C --> D
    E["Saha denetimi, fotoğraf/tutanak/numune zinciri<br/>Sorumlu:<br/>Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.004 — Saha İnceleme ve Kanıt Formu"]
    D --> E
    F["Bulguyu değerlendirme, düzeltici süre/yaptırım teklifini dayanaklandırma<br/>Sorumlu:<br/>Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.013 — Olay, Uygunsuzluk ve Düzeltici Faaliyet Formu"]
    E --> F
    G["Yetkili kararı/uygunluğu doğrulama, ihbar sahibine bildirme, kapatma<br/>Sorumlu:<br/>Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.013 — Olay, Uygunsuzluk ve Düzeltici Faaliyet Formu<br/>CKK.FR.026 — EBYS Evrak Süre ve Kapanış Takip Formu"]
    F --> G
```

## P22 — Belediye tesisleri için çevre yönetimi, izin ve uygunluk takibi (önceki süreç envanterinde açık süreç olarak eksikti)

**Atanan şube:** Çevre Yönetimi ve Uyum Şube Müdürlüğü
**Atanan ana birim:** Çevre Yönetimi ve İzinler Birimi
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Çevre Yönetimi ve Uyum – Çevre Yönetimi ve İzinler Birimi
**Hesap verebilir:** Çevre Yönetimi ve Uyum Şube Müdürlüğü Müdürü
**Girdiler:** Belediyeye ait/işletilen tesis, faaliyet ve izin yükümlülüklerini envantere alma; başlangıç kaydı: CKK.FR.011 — Çevre İzin ve Uygunluk Takip Formu.
**Çıktılar:** Düzeltici faaliyet, yenileme ve kapanış kaydı.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Belediyeye ait/işletilen tesis, faaliyet ve izin yükümlülüklerini envantere alma<br/>Sorumlu:<br/>Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.011 — Çevre İzin ve Uygunluk Takip Formu"]
    B["Her tesis için çevre izin/lisans, beyan, ölçüm ve yenileme takvimini belirleme<br/>Sorumlu:<br/>Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.011 — Çevre İzin ve Uygunluk Takip Formu"]
    A --> B
    C["İzin/lisans başvuru dosyasını ve teknik ekleri hazırlama<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.011 — Çevre İzin ve Uygunluk Takip Formu"]
    B --> C
    D["Başvuruyu yetkili Çevre İl Müdürlüğü/Bakanlık sistemine iletme ve eksikleri yanıtlama<br/>Sorumlu:<br/>Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.011 — Çevre İzin ve Uygunluk Takip Formu"]
    C --> D
    E["İzin koşullarını işletme talimatı, izleme ve sözleşme kontrolüne aktarma<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.011 — Çevre İzin ve Uygunluk Takip Formu"]
    D --> E
    F["Ölçüm, beyan, atık kayıtları ve süreleri doğrulama<br/>Sorumlu:<br/>Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.011 — Çevre İzin ve Uygunluk Takip Formu"]
    E --> F
    G["Sapma, ihlal veya süresi dolan izin için düzeltici iş ve üst yönetim bildirimi<br/>Sorumlu:<br/>Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.011 — Çevre İzin ve Uygunluk Takip Formu"]
    F --> G
```

## P23 — Mahalli Çevre Kurulu gündem, karar ve uygulama takibi (önceki envanterde açık süreç olarak eksikti)

**Atanan şube:** Çevre Yönetimi ve Uyum Şube Müdürlüğü
**Atanan ana birim:** Çevre Yönetimi ve İzinler Birimi; konu sahibi teknik şube
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Çevre Yönetimi ve Uyum Şube Müdürlüğü
**Hesap verebilir:** Çevre Yönetimi ve Uyum Şube Müdürlüğü Müdürü
**Girdiler:** Daireyi ilgilendiren gündem/karar teklifini ve dayanakları belirleme; başlangıç kaydı: CKK.FR.012 — Mahalli Çevre Kurulu Karar Takip Formu.
**Çıktılar:** Takip yazısı ve kapalı karar kaydı.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Daireyi ilgilendiren gündem/karar teklifini ve dayanakları belirleme<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.012 — Mahalli Çevre Kurulu Karar Takip Formu"]
    B["Mevzuat, görev yetkisi ve paydaş etkisini inceleme<br/>Sorumlu:<br/>Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.012 — Mahalli Çevre Kurulu Karar Takip Formu"]
    A --> B
    C["Büyükşehir görüşünü ve sunum eklerini hazırlama<br/>Sorumlu:<br/>Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.012 — Mahalli Çevre Kurulu Karar Takip Formu"]
    B --> C
    D["Kurul sekretaryasına resmi iletim, toplantı/katılım ve tutanak takibi<br/>Sorumlu:<br/>Daire Başkanı<br/>Kullanılan Form:<br/>CKK.FR.012 — Mahalli Çevre Kurulu Karar Takip Formu"]
    C --> D
    E["Kurul kararındaki sorumlu, süre, şart ve belediye görevini ayrıştırma<br/>Sorumlu:<br/>Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.012 — Mahalli Çevre Kurulu Karar Takip Formu"]
    D --> E
    F["Kararı ilgili birimlere iş emri olarak dağıtma ve uygulama kanıtı isteme<br/>Sorumlu:<br/>Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.012 — Mahalli Çevre Kurulu Karar Takip Formu"]
    E --> F
    G["Tamamlanma/uyumsuzluğu kurula veya yetkili kuruma bildirme, arşivleme<br/>Sorumlu:<br/>Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.012 — Mahalli Çevre Kurulu Karar Takip Formu"]
    F --> G
```
**Yetki sınırı:** ÇED görüşü belediyenin teknik görüşüdür; ÇED, çevre izin ve kurul karar yetkileri mevzuatla yetkili Bakanlık, Valilik veya İl Müdürlüğünde kalır.

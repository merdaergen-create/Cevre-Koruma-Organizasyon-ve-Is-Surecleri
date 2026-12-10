# Hafriyat Yönetimi Süreç Haritaları

Bu haritalar 19_surec_haritalari_sorumlular_kullanilan_formlar gösterim düzenine göre düzenlenmiştir. Her süreç kartında şube/birim ataması ve süreç sahibi; her diyagram düğümünde işlem sorumlusu pozisyonu, yalnız ilgili adımda kullanılan form ve gerekiyorsa sistem kaydı yer alır.

---

## P17 — Hafriyat izni, taşıma, saha kontrolü ve geri kazanım

**Atanan şube:** Hafriyat Yönetimi Şube Müdürlüğü
**Atanan ana birim:** Hafriyat İzin ve Bilgi Sistemi; Saha Denetimi; Geri Kazanım ve Depolama Sahaları Birimleri
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Hafriyat Yönetimi Şube Müdürlüğü
**Hesap verebilir:** Hafriyat Yönetimi Şube Müdürü
**Girdiler:** Başvuru/proje, tahmini hafriyat ve döküm/geri kazanım noktasını kaydetme; başlangıç kaydı: CKK.FR.008 — Hafriyat İzin-Taşıma-Teslim Kapanış Formu.
**Çıktılar:** Faaliyet/kapasite raporu.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Başvuru/proje, tahmini hafriyat ve döküm/geri kazanım noktasını kaydetme<br/>Sorumlu:<br/>Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Kullanılan Form:<br/>CKK.FR.008 — Hafriyat İzin-Taşıma-Teslim Kapanış Formu"]
    B["Yetki, izin şartı, taşıyıcı/araç ve saha kapasitesini doğrulama<br/>Sorumlu:<br/>Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Kullanılan Form:<br/>CKK.FR.008 — Hafriyat İzin-Taşıma-Teslim Kapanış Formu"]
    A --> B
    C["İzni ve HYBS/elektronik takip parametrelerini oluşturma<br/>Sorumlu:<br/>Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Kullanılan Form:<br/>CKK.FR.008 — Hafriyat İzin-Taşıma-Teslim Kapanış Formu"]
    B --> C
    D["Rota/taşıma sırasında saha ve kaçak döküm denetimi<br/>Sorumlu:<br/>Saha Denetimi Birim Sorumlusu / Saha Denetçisi<br/>Kullanılan Form:<br/>CKK.FR.004 — Saha İnceleme ve Kanıt Formu"]
    C --> D
    E["Tesiste kabul, kantar ve uygun geri kazanım/depolama<br/>Sorumlu:<br/>Geri Kazanım ve Depolama Sahaları Birim Sorumlusu / Teknik Görevli<br/>Kullanılan Form:<br/>CKK.FR.008 — Hafriyat İzin-Taşıma-Teslim Kapanış Formu<br/>CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu"]
    D --> E
    F["İzin-taşıma-teslim kayıtlarını eşleştirme; farkta inceleme açma<br/>Sorumlu:<br/>Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Kullanılan Form:<br/>CKK.FR.008 — Hafriyat İzin-Taşıma-Teslim Kapanış Formu"]
    E --> F
    G["Kaçak döküm veya ihlalde yetkili idari işlem için dosya hazırlama/sevk<br/>Sorumlu:<br/>Saha Denetimi Birim Sorumlusu / Saha Denetçisi<br/>Kullanılan Form:<br/>CKK.FR.013 — Olay, Uygunsuzluk ve Düzeltici Faaliyet Formu"]
    F --> G
    H["Dönem raporu, sahaların kapasite ve rehabilitasyon ihtiyacını güncelleme<br/>Sorumlu:<br/>Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Kullanılan Form:<br/>CKK.FR.008 — Hafriyat İzin-Taşıma-Teslim Kapanış Formu<br/>CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu"]
    G --> H
```
**Yetki sınırı:** Saha tespiti ve teknik dosya hazırlama, kanunen yetkili idarenin yaptırım kararını kendiliğinden devralmaz.

# Şube ve Birim Bazlı Organizasyon Şeması

## Amaç ve kapsam

Bu şema, [05 Organizasyon Görev Tanımları](../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md) klasöründeki şube müdürü, birim sorumlusu ve uzman/teknik görev profillerini organizasyonel bağlılıklarına göre görselleştirir. Her profil ayrı bir kadro veya personel sayısı anlamına gelmez.

Şube ve birim adları 01_Organizasyon Yapısı'ndaki önerilen teşkilatla uyumludur. İdari ve Mali İşler Şefliği altındaki roller işlevsel görev dağılımıdır; bu görev kümeleri yeni resmî birim, unvan, imza veya harcama yetkisi oluşturmaz. Çevre–Ulaşım ortak görev profilleri süreç bazlı görevlendirmelerdir.

## 1. Daire düzeyi bağlılık

```mermaid
flowchart TB
    DB["Çevre Koruma ve Kontrol Dairesi Başkanı"]
    DB --> IM["İdari ve Mali İşler Şefliği"]
    DB --> SV["Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi"]
    DB --> CY["Çevre Yönetimi ve Uyum Şube Müdürlüğü"]
    DB --> AY["Atık Yönetimi Şube Müdürlüğü"]
    DB --> HY["Hafriyat Yönetimi Şube Müdürlüğü"]
    DB --> CT["Cadde ve Bulvar Temizlik Şube Müdürlüğü"]
    IM --> IMR["İdari ve Mali İşler Şefliği Sorumlusu"]
    SV --> SVR["Koordinasyon Birimi Sorumlusu"]
    SVR --> SV1["Süreç ve Veri Kalitesi Koordinasyon Uzmanı"]
    SVR --> SV2["Çevresel Veri ve Mekânsal Bilgi Uzmanı"]
```

## 2. Çevre Yönetimi ve Uyum Şube Müdürlüğü

```mermaid
flowchart TB
    M["Çevre Yönetimi ve Uyum Şube Müdürü"]
    M --> C1["Çevre Yönetimi ve İzinler Birim Sorumlusu"]
    M --> C2["ÇED ve Kurum Görüşleri Birim Sorumlusu"]
    M --> C3["Çevre İzleme ve Yetki Devri Denetimi Birim Sorumlusu"]
    C1 --> T1["Çevre Uyum ve İzin Teknik Uzmanı"]
    C2 --> T2["ÇED ve Kurum Görüşleri Teknik Uzmanı"]
    C3 --> T3["Çevre Saha İzleme ve Numune Kayıt Uzmanı"]
```

## 3. Atık Yönetimi Şube Müdürlüğü

```mermaid
flowchart TB
    M["Atık Yönetimi Şube Müdürü"]
    M --> A1["Atık Planlama ve Karakterizasyon Birim Sorumlusu"]
    M --> A2["Aktarma İstasyonları ve Lojistik Birim Sorumlusu"]
    M --> A3["Bertaraf Tesisleri İşletme Birim Sorumlusu"]
    M --> A4["Geri Kazanım, Kompost ve Biyogaz Birim Sorumlusu"]
    M --> A5["Tıbbi Atık Hizmetleri Birim Sorumlusu"]
    M --> A6["Vektörle Mücadele ve Biyosidal Uygulama Birim Sorumlusu"]
    A1 --> T1["Atık Planlama ve Karakterizasyon Teknik Uzmanı"]
    A2 --> T2["Aktarma İstasyonu Kantar ve Lojistik Teknik Görevlisi"]
    A3 --> T3["Bertaraf Tesisi Operasyon Teknik Uzmanı"]
    A4 --> T4["Kompost ve Biyogaz Proses Teknik Uzmanı"]
    A5 --> T5["Tıbbi Atık Hizmet Zinciri Teknik Görevlisi"]
    A6 --> T6["Vektör Saha Uygulama Teknik Görevlisi"]
```

**Görev sınırı:** Vektörle mücadele ve biyosidal saha uygulaması bu Dairede, Atık Yönetimi Şubesi altında gösterilmiştir. Hayvan sağlığı, klinik ve veterinerlik hizmetleri Veteriner İşleri Dairesinin görev alanındadır.

## 4. Hafriyat Yönetimi Şube Müdürlüğü

```mermaid
flowchart TB
    M["Hafriyat Yönetimi Şube Müdürü"]
    M --> H1["Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu"]
    M --> H2["Saha Denetimi ve Kaçak Dökümle Mücadele Birim Sorumlusu"]
    M --> H3["Geri Kazanım ve Depolama Sahaları Birim Sorumlusu"]
    H1 --> T1["Hafriyat İzin ve Bilgi Sistemi Teknik Görevlisi"]
    H2 --> T2["Hafriyat Saha Denetim Görevlisi"]
    H3 --> T3["Geri Kazanım ve Depolama Sahası Teknik Görevlisi"]
```

## 5. Cadde ve Bulvar Temizlik Şube Müdürlüğü

```mermaid
flowchart TB
    M["Cadde ve Bulvar Temizlik Şube Müdürü"]
    M --> C1["Saha Programlama ve Temizlik Uygulamaları Birim Sorumlusu"]
    M --> C2["Araç, Makine ve Saha Kontrol Birim Sorumlusu"]
    C1 --> T1["Temizlik Rota ve Saha Planlama Uzmanı"]
    C1 --> T2["Cadde ve Bulvar Temizlik Saha Personeli"]
    C2 --> T3["Temizlik Araç ve Makine Operatörü/Sürücüsü"]
```

## 6. İdari ve Mali İşler Şefliği

Aşağıdaki pozisyonlar şeflik sorumlusuna bağlı işlevsel görev profilleridir. Bunlar ayrı şube veya birim olarak kurulmuş değildir.

```mermaid
flowchart TB
    S["İdari ve Mali İşler Şefliği Sorumlusu"]
    S --> P1["Bütçe, Performans ve Faaliyet Raporlama Sorumlusu"]
    S --> P2["İhale ve Satın Alma Koordinatörü"]
    S --> P3["Sözleşme ve Teminat Takip Sorumlusu"]
    S --> P4["Hakediş Dosya Koordinatörü"]
    S --> P5["Taşınır Kayıt ve Ambar Sorumlusu"]
    S --> P6["EBYS, Evrak ve Süre Takip Sorumlusu"]
    S --> P7["Kontrollü Doküman ve Dağıtım Sorumlusu"]
    S --> P8["İdari Risk ve İç Kontrol Sorumlusu"]
    S --> P9["Eğitim ve Yetkinlik Koordinasyon Sorumlusu"]
    S --> P10["Daire Aracı Görev ve İdari Destek Koordinatörü"]
```

İhale, harcama, komisyon, teknik kabul ve ödeme yetkileri görev tanımlarında belirtilen mevzuat ve yetki düzenine tabidir; bu şema yetki devri anlamına gelmez.

## 7. Süreç bazlı ortak görevlendirme profilleri

Çevre–Ulaşım ortak işlerinde kullanılan aşağıdaki profiller, ana teşkilat şemasına yeni bir şube veya kademe eklemez:

| Görevlendirme profili | Kullanıldığı arayüz |
|---|---|
| Çevre–Ulaşım Ortak İş Süreç Koordinatörü | İki daire arasında iş havalesi, takvim ve kayıt eşgüdümü |
| Çevre Teknik Saha Temsilcisi | Çevre işinin teknik saha adımı ve uygulama kanıtı |
| Ortak Olay ve Saha Kapanış Görevlisi | Ortak olaylarda daireler arası kanıt, teslim ve kapanış koordinasyonu |

Bu rollerin teknik karar, trafik izni, ihale, kabul veya ödeme yetkisi ilgili daire ve yetkili makamlarında kalır.

## Kaynak ve kullanım

- Ana teşkilat ve birim tanımları: [01_Organizasyon Yapısı](../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md)
- Pozisyon görev profilleri: [05 Organizasyon Görev Tanımları](../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
- Ortak görev profilleri: [Çevre–Ulaşım ortak rol tanımları](../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/06_Cevre_Ulasim_Ortak_Roller.md)
- Bu şemanın kapsamı görev tanımlarındaki 48 daire içi profil ile 3 süreç bazlı ortak görevlendirme profilini organizasyon ilişkisine yerleştirmektir. Kişi, kadro sayısı, resmî atama veya yetki onayı göstermez.

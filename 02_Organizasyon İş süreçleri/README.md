# Organizasyon İş Süreçleri
## Daire içi, birimler arası ve kurumlar arası süreç mimarisi

Bu klasör, [01_Organizasyon Yapısı](../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) altında önerilen şube ve birim sahipliğini süreçlere dönüştürür. Depodaki süreç şemaları, yönetmelik/yönerge, görev tanımları, çalışma talimatları, stratejik hedefler ve görev gecikme verileri başlangıç girdisi olarak alınmıştır.

## Süreç kurma yaklaşımı

Her işin başvurudan/ ihtiyaçtan kapanış ve raporlamaya kadar tek bir uçtan uca akışı tanımlanır. Sürecin sahibi bir şube olur; birimler adımları yürütür, diğer daireler ve dış kurumlar ise belirli adımlar için görüş, veri, izin, hizmet veya karar sağlar. İşbirliği, sahipliği belirsizleştirmez.

Her ortak işte aşağıdakiler baştan yazılır:

1. **Süreç sahibi ve tek sorumlu yönetici:** Sonucun takibini yapan Denizli Büyükşehir birimi.
2. **İşlem sahibi:** Her adım için işi fiilen yapan birim/personel.
3. **Ortak kurum/daire ve beklenen katkı:** Görüş, onay, veri, saha desteği veya operasyon.
4. **Karar yetkisi:** Mevzuatla başka makama verilmiş karar belediye içinde alınmış gibi gösterilmez.
5. **Süre ve kayıt:** Başlama olayı, yasal/kurumsal süre, EBYS/ilgili sistem kaydı, çıktı ve kapanış ölçütü.
6. **Gecikme/istisna:** Eksik bilgi, bekleyen dış görüş, saha koşulu veya mevzuat değişikliği gibi nedenler kayda alınır.

## Süreç mimarisi

```mermaid
flowchart LR
    IN["Başvuru / plan / olay"]
    TRI["Kayıt ve yetki-süreç ayrımı"]
    PLAN["Planlama ve kaynak"]
    EXEC["Teknik uygulama / ortak kurum adımları"]
    CTRL["Kontrol, kabul ve kayıt"]
    OUT["Yanıt, hizmet çıktısı ve rapor"]
    IN --> TRI --> PLAN --> EXEC --> CTRL --> OUT
    CTRL -->|"düzeltici iş"| EXEC
```

## Klasör içeriği

- [Görsel süreç akış diyagramları](05_Surec_Akis_Diyagramlari.md): P01–P23 ile ID-01–ID-07 süreçlerini adım, sorumlu birim, görevli pozisyon, kullanılan form/kayıt ve adım çıktısı ile görselleştirir.
- [19 formatında süreç haritaları, sorumlular ve kullanılan formlar](../19_surec_haritalari_sorumlular_kullanilan_formlar/README.md): Her süreç için süreç kartı ve adım kutularında sorumlu pozisyon/form eşleştirmesi; toplu eşleştirme listesiyle birlikte.

- [Süreç Kataloğu](02_Surec_Katalogu.md): Daire görevlerinin tamamı için süreç sahibi, tetikleyici, ana adımlar, ortak kurumlar ve kapanış çıktısı.
- [05 Organizasyon Görev Tanımları](../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md): P01–P23 ve ID-01–ID-07 adımlarındaki pozisyon sorumlulukları, yetki sınırları ve süreç-form eşlemesi.
- [İdari ve Mali İşler süreç kartları](07_Idari_Mali_Isler_Surecleri.md): ID-01–ID-07 süreçleri; şeflik, teknik birim, İnsan Kaynakları, Destek Hizmetleri ve Mali Hizmetler arasındaki adım ve yetki sınırları.
- [Birimler ve kurumlar arası ortak iş akışları](03_Ortak_Is_ve_Kurumlar_Arasi_Akislar.md): Şubeler, diğer daireler, il müdürlükleri, Bakanlıklar ve diğer paydaşlarla çalışmanın arayüzleri.
- [Süreç kontrolü, göstergeler ve uygulama sırası](04_Surec_Kontrol_KPI_ve_Uygulama.md): Süreç formları, kontrol kapıları, performans göstergeleri, gecikme yönetimi ve uygulanabilir geçiş planı.
- [Çevre-Ulaşım ortak işleri](../03%20%C3%87evre-Ula%C5%9F%C4%B1m%20Ortak/README.md): Ulaşım süreç kodları ve pozisyonlarıyla ayrıntılı eşleştirme.

## Neden bu şekilde tasarlandı?

- **Tek süreç sahibi:** Aynı işin iki şube arasında kalmasını ve “ortak iş” gerekçesiyle sahipsizleşmesini önler.
- **İşlevsel uzmanlaşma:** Atık tesisi, hafriyat, çevresel görüş/uyum ve cadde temizliği farklı teknik uzmanlık ve saha düzeni gerektirir.
- **Görüş ile kararın ayrılması:** ÇED dosyasında belediyenin kurumsal görüşü hazırlanır; ÇED kararını yetkili Bakanlık/Valilik makamı verir. İzin ve yaptırım süreçlerinde de güncel yetki devri kontrol edilir.
- **Daire sınırlarının korunması:** Hayvan sağlığı ve klinik hizmetleri Veteriner İşleri Dairesinde kalır; vektörle mücadele Çevre Koruma ve Kontrol Dairesi içinde sürer. İklim ve sıfır atık politikası ilgili daireyle eşgüdümlenir.
- **Çok kurumlu işlerde izlenebilirlik:** İl müdürlüğü, Bakanlık, ilçe belediyesi veya başka daireden beklenen yanıt ve kararın sahibi/tarihi görünür olur.
- **Veri temelli iyileştirme:** Depodaki görev tipleri, gecikme sebepleri ve stratejik hedefler; iş yükü, süre ve kapasite ölçümünde kullanılır.

## En verimli çalışma sırası

1. Süreç envanterini ve yürürlükteki yetki/süre sınırlarını onayla.
2. Süreç sahibi ve ortak kurumları atayıp tetikleyici, girdi, adım, karar noktası, çıktı ve kayıtları yaz.
3. Süreçleri önce yüksek risk ve yüksek hacimdeki alanlarda birlikte tasarla: vektör uygulamaları, tıbbi atık, aktarma/bertaraf tesisleri, hafriyat denetimi, cadde temizliği ve ÇED görüşleri.
4. Mevcut formlar, HYBS, EBYS, Bridge360, kantar ve QDMS kayıtlarını süreç adımlarına bağla; aynı veriyi tekrar isteme.
5. İlçe belediyeleri, ilgili daireler, il müdürlükleri ve Bakanlık birimleriyle yalnızca kendilerini ilgilendiren arayüzleri doğrula.
6. İlk uygulama döneminde süre, bekleme, tekrar iş, eksik kayıt ve şikâyet kapanışını ölç; ardından kaynak ve sorumluluk dağılımını güncelle.
7. Onaylanan süreç sürümünü yayımla; her mevzuat veya teşkilat değişikliğinde etki analiziyle güncelle.

**Önemli:** Bu dosyalar operasyon tasarımıdır. Şube kurulması, yetki devri, imza/harcama yetkisi ve mevzuat değişikliği ayrı resmî onay süreçleri gerektirir.


## Denetim sonrası sürüm ve sorumluluk matrisi

Süreç seti P01–P23 olarak güncellenmiştir. Her adımın sorumlu şube/birim, katkı veren iç/dış paydaş, üretilmesi gereken kayıt ve karar kapısı [Süreç Adımları ve Sorumluluk Matrisi](06_Surec_Adim_Sorumluluk_Matrisi.md) dosyasındadır. P22 belediye tesislerinin çevre yönetimi/izin uyumunu; P23 Mahalli Çevre Kurulu gündem ve karar uygulama takibini kapsar.

- [Süreç adımları ve sorumluluk matrisi](06_Surec_Adim_Sorumluluk_Matrisi.md): P01–P23 için adım bazında görev, paydaş, kayıt ve karar sınırı.
- [Pozisyon ve form bilgili görsel süreç akışları](05_Surec_Akis_Diyagramlari.md): P12, P14, P15, P16, P18, P22 ve P23'ün operasyonel karar yolları birim adıyla gösterilir.

**Okuma sırası:** 02 katalog (sürecin amacı ve kapsamı) → 06 matris (her adımın sahibi ve kaydı) → 05 görseller (karar ve geri dönüş yolları) → 03 kurum arayüzleri (ortakların görev/karar sınırı) → 04 KPI/uygulama (ölçme ve devreye alma).


## Süreç formları

P01–P23 süreç adımlarına ve ilgili idari-mali alt süreçlere bağlı doldurulabilir form taslakları [04 Formlar](../04%20Formlar/README.md) klasöründedir. Form kataloğu her formu süreç kodu, kullanım adımı, sorumlu birim ve kayıt çıktısıyla eşleştirir. Taslak kodları resmi doküman numarası değildir; yayımlamadan önce mevcut D30.FR kayıtları ve doküman kontrol sistemiyle mükerrerlik kontrolü yapılmalıdır.

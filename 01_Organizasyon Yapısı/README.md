# Çevre Koruma ve Kontrol Dairesi Başkanlığı
## Önerilen şube ve birim organizasyonu

**Durum:** Mevzuat, depo süreçleri ve büyükşehir belediyesi karşılaştırmaları temel alınarak hazırlanmış öneri  
**Tarih:** 9 Aralık 2026  
**Veri kaynağı:** [Cevre-Koruma-Organizasyon-ve-Is-Surecleri deposu](https://github.com/merdaergen-create/Cevre-Koruma-Organizasyon-ve-Is-Surecleri)

Bu yapı, Denizli Büyükşehir Belediyesinin daireye verdiği görevleri ve depoda bulunan süreçleri sorumlusu belli, izlenebilir bir teşkilata yerleştirmek için hazırlanmıştır. Birim ve şube adları öneridir; resmileştirme öncesi yürürlükteki yerel yönetmelik, norm kadro, meclis kararı ve hukuk görüşüyle uyumlandırılmalıdır.

## Tasarım ilkeleri

- Her süreç için tek bir birincil sorumlu şube ve birim tanımlanır.
- Atık tesisi işletimi, hafriyat yönetimi, çevre uyumu ve cadde-bulvar temizliği ayrı uzmanlık alanlarında yürütülür.
- **Vektörle mücadele Çevre Koruma ve Kontrol Dairesinde kalır.** Sağlık ve veterinerlik hizmetleri bu yapıya aktarılmaz.
- Hayvan sağlığı, klinik ve sahipsiz hayvan rehabilitasyonu Veteriner İşleri Dairesiyle; iklim değişikliği ve sıfır atık politikası ilgili daireyle eşgüdümlenir.
- Belediyeye verilmeyen veya yetki devri bulunmayan izin, denetim ve yaptırım yetkileri üstlenilmiş gibi gösterilmez.

## Organizasyon şeması

```mermaid
flowchart TB
    DB["Daire Başkanı"]
    DB --> ID["İdari ve Mali İşler Şefliği"]
    DB --> SV["Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi"]
    DB --> C["Çevre Yönetimi ve Uyum Şube Müdürlüğü"]
    DB --> A["Atık Yönetimi Şube Müdürlüğü"]
    DB --> H["Hafriyat Yönetimi Şube Müdürlüğü"]
    DB --> T["Cadde ve Bulvar Temizlik Şube Müdürlüğü"]
    C --> C1["Çevre Yönetimi ve İzinler Birimi"]
    C --> C2["ÇED ve Kurum Görüşleri Birimi"]
    C --> C3["Çevre İzleme ve Yetki Devri Denetimi Birimi"]
    A --> A1["Atık Planlama ve Karakterizasyon Birimi"]
    A --> A2["Aktarma İstasyonları ve Lojistik Birimi"]
    A --> A3["Bertaraf Tesisleri İşletme Birimi"]
    A --> A4["Geri Kazanım, Kompost ve Biyogaz Birimi"]
    A --> A5["Tıbbi Atık Hizmetleri Birimi"]
    A --> A6["Vektörle Mücadele ve Biyosidal Uygulama Birimi"]
    H --> H1["Hafriyat İzin ve Bilgi Sistemi Birimi"]
    H --> H2["Saha Denetimi ve Kaçak Dökümle Mücadele Birimi"]
    H --> H3["Geri Kazanım ve Depolama Sahaları Birimi"]
    T --> T1["Saha Programlama ve Temizlik Uygulamaları Birimi"]
    T --> T2["Araç, Makine ve Saha Kontrol Birimi"]
```

## Şube müdürlükleri ve kapsamları

### 1. Çevre Yönetimi ve Uyum Şube Müdürlüğü

Dairenin çevre yönetimi, kurum görüşü ve çevresel mevzuat işlerini yürütür. ÇED dosyalarına belediye görüşü hazırlanmasını, ilgili toplantılara katılımı, Mahalli Çevre Kurulu kararlarının daire görevleri yönünden takibini ve çevre başvuru/şikâyetlerinin teknik birimlere yönlendirilmesini sağlar. Yetki devriyle verilen denetimlerde konu, alan ve yaptırım sınırına göre hareket eder. ÇED belgesini düzenleyen makam gibi işlem yapmaz.

### 2. Atık Yönetimi Şube Müdürlüğü

Katı atık planlaması ve karakterizasyonu, aktarma istasyonları, atık lojistiği, bertaraf ve düzenli depolama tesisleri, düzensiz saha ıslahı, sızıntı suyu kontrolleri, kompost ve biyogaz işlerini yürütür. Belediyenin tıbbi atık toplama, taşıma, sterilizasyon ve bertaraf hizmetlerini ilgili kuruluşlarla koordine eder. **Vektörle Mücadele ve Biyosidal Uygulama Birimi** bu şubede ayrı uzmanlık olarak yer alır; hizmetin Dairedeki sahibi değişmez.

### 3. Hafriyat Yönetimi Şube Müdürlüğü

Hafriyat toprağı ile inşaat/yıkıntı atıklarının planlama, izin, nakliye kayıtları, bilgi sistemi, geri kazanım ve depolama sahaları, saha denetimi ve kaçak döküm takibini yapar. Doğal afet atıklarında Afet İşleri ve Risk Yönetimi Dairesi, ilçe belediyeleri ve ilgili kurumlarla teknik görev paylaşımını kurar.

### 4. Cadde ve Bulvar Temizlik Şube Müdürlüğü

Büyükşehir sorumluluk alanındaki cadde ve bulvarların temizlik programını ve saha hizmetini yürütür. Elle/makineyle süpürme, güzergâh ve vardiya planı, ekipman kullanımı, yüklenici kontrolü, saha kalitesi ve talep/şikâyet kapanışını izler.

## Daire Başkanına bağlı koordinasyon birimleri

### İdari ve Mali İşler Şefliği

Evrak, bütçe-performans, satın alma dosyası koordinasyonu, sözleşme takibi, taşınır kayıtları ve idari destek işlevlerini yürütür. İşler bütçe-performans; satın alma-sözleşme-ödeme dosyası; EBYS-arşiv-taşınır-personel koordinasyonu kümelerinde dağıtılır. Bunlar ayrı şube/birim kuruluşu değil, işlevsel görev alanlarıdır. Teknik ihtiyaç, şartname, işin kontrolü ve teknik kabul talep sahibi teknik şubede; ihale/harcama onayı, komisyon kararı ve ödeme ise mevzuata göre yetkili makam/komisyon/Mali Hizmetlerdedir. Ayrıntılı görevler için [pozisyon görev tanımları](04_Idari_Mali_Isler_Pozisyon_Gorev_Tanimlari.md) ve [idari-mali süreç kartları](../02%20Organizasyon%20%C4%B0%C5%9F%20s%C3%BCre%C3%A7leri/07_Idari_Mali_Isler_Surecleri.md) esas alınır.

### Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi

Mevzuat takip çizelgesi, daire geneli iş programı, performans göstergeleri, faaliyet raporu, risk kayıtları, süreç envanteri, çevresel veri ve coğrafi bilgi sistemi koordinasyonunu sağlar. Başvuru ve şikâyetleri ilgili teknik şubeye yönlendirip sonuçlanma süresini takip eder; operasyonel karar ilgili şubededir.

## Diğer dairelerle görev sınırı

- **Veteriner İşleri Dairesi:** Hayvan sağlığı, klinik, rehabilitasyon ve sahipsiz hayvan hizmetleri.
- **İklim Değişikliği ve Sıfır Atık Dairesi:** Belediye genelinde iklim ve sıfır atık politikası. Çevre Koruma ve Kontrol, atık tesisleri ve bertaraf operasyonlarını kendi görevleri kapsamında yürütür.
- **Afet İşleri ve Risk Yönetimi Dairesi:** Afet planlama ve koordinasyonu. Hafriyat Yönetimi, afet atıklarının taşınması ve bertarafı için teknik hizmet sağlar.
- **Sağlık kuruluşları ve ilgili kamu birimleri:** Tıbbi atık sürecinin sağlık hizmeti boyutunda koordinasyon kurulur; klinik/sağlık hizmeti bu dairenin görevi değildir.
- Gürültü, hava kirliliği ve diğer özel çevre denetimleri için belediyeye verilmiş yetki ve güncel yerel görev düzenlemesi doğrulanır; mevzuat belgesinin depoda bulunması tek başına yetki oluşturmaz.

## Depodaki süreçlerin yerleşimi

| Süreç / iş | Önerilen sorumlu |
|---|---|
| Cadde temizliği, süpürme | Cadde ve Bulvar Temizlik Şube Müdürlüğü |
| Tehlikeli olmayan katı atıkların bertarafı | Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi |
| Tıbbi atıkların toplanması, sterilizasyonu ve bertarafı | Atık Yönetimi – Tıbbi Atık Hizmetleri Birimi |
| Biyogaz ve kompost | Atık Yönetimi – Geri Kazanım, Kompost ve Biyogaz Birimi |
| Düzensiz çöp sahalarının ıslahı | Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi |
| Katı atık aktarma istasyonları | Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi |
| PTD/ÇBD/ÇED kurum görüşleri | Çevre Yönetimi ve Uyum – ÇED ve Kurum Görüşleri Birimi |
| Belediye alanlarında vektör mücadelesi | Atık Yönetimi – Vektörle Mücadele ve Biyosidal Uygulama Birimi |
| Hafriyat, inşaat/yıkıntı ve afet atıkları | Hafriyat Yönetimi Şube Müdürlüğü |

## Karşılaştırma yaklaşımı ve dayanaklar

İstanbul Büyükşehir Belediyesinin resmî çevre ve atık sayfalarında çevre koruma ile atık işletimi uzmanlıklarının ayrı şube işlevleri olarak örgütlendiği görülür. Ankara Büyükşehir Belediyesinin teşkilat sayfası ise farklı çevre/yeşil alan hizmetleri ile idari-mali desteği ayrı sorumluluklarda göstermektedir. Bu adlar Denizli'ye kopyalanmamış; Denizli'nin atık, hafriyat, tesis, temizlik ve vektör süreçlerine uyarlanmıştır.

- [Denizli Teşkilat Yönetmeliği – Çevre Koruma ve Kontrol, Madde 12](https://www2.denizli.bel.tr/userfiles/file/TeskilatYonetmeligi/Denizli%20B%C3%BCy%C3%BCk%C5%9Fehir%20Belediyesi%20Te%C5%9Fkilat%20Y%C3%B6netmeli%C4%9Fi.pdf?v5=#page=6)
- [Denizli Çevre Koruma ve Kontrol yönetmelik değişikliği duyurusu](https://www.denizli.bel.tr/Default.aspx?id=23754&k=haber-detay)
- [Denizli kurumsal mevzuat](https://www.denizli.bel.tr/kurumsal/belgeler/kurumsal-mevzuat)
- [5216 sayılı Kanun – TBMM](https://cdn.tbmm.gov.tr/KKBSPublicFile/D22/Y2/T1/KanunMetni/ca8a41e2-7802-4fbc-8441-20d203d878a1.html)
- [TİTCK biyosidal mevzuatı](https://www.titck.gov.tr/faaliyetalanlari/biyosidal/mevzuat)
- [İBB Atık Yönetimi Şube Müdürlüğü](https://cevre.ibb.istanbul/atik-yonetimi-mudurlugu-sube-mudurlugu/mudurlugumuz/)
- [İBB Çevre Koruma Şube Müdürlüğü görevleri](https://cevre.ibb.istanbul/hava-kalitesi/cevre-koruma-sube-mudurlugu-gorevleri/)
- [ABB Çevre Koruma ve Kontrol teşkilat sayfası](https://www.ankara.bel.tr/teskilat-semasi/cevre-koruma-ve-kontrol-dairesi-baskanligi-14)

Detaylı görev, mevzuat sınırları ve resmileştirme kontrol listesi: [Görev sınırları ve mevzuat matrisi](03_Gorev_Sinirları_ve_Mevzuat_Matrisi.md).


## Görev tanımları

Organizasyon şeması, süreç sahipliği ve birim görevleri için [05 Organizasyon Görev Tanımları](../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md) klasöründeki rol profilleri esas alınır. Bu profiller işlevsel öneridir; teşkilat, kadro ve imza yetkisi resmî onayla belirlenir.

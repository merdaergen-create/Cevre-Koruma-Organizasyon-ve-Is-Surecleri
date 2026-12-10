# Atık Yönetimi Süreç Haritaları

Bu haritalar 19_surec_haritalari_sorumlular_kullanilan_formlar gösterim düzenine göre düzenlenmiştir. Her süreç kartında şube/birim ataması ve süreç sahibi; her diyagram düğümünde işlem sorumlusu pozisyonu, yalnız ilgili adımda kullanılan form ve gerekiyorsa sistem kaydı yer alır.

---

## P08 — Atık planı, karakterizasyon ve kapasite yönetimi

**Atanan şube:** Atık Yönetimi Şube Müdürlüğü
**Atanan ana birim:** Atık Planlama ve Karakterizasyon Birimi
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Atık Yönetimi – Atık Planlama ve Karakterizasyon Birimi
**Hesap verebilir:** Atık Yönetimi Şube Müdürü
**Girdiler:** Veri sözlüğü, dönem ve kaynak listesi açma; başlangıç kaydı: CKK.FR.019 — Atık Karakterizasyonu, Numune ve Kapasite Formu.
**Çıktılar:** Onaylı plan ve dönemsel revizyon.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Veri sözlüğü, dönem ve kaynak listesi açma<br/>Sorumlu:<br/>Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Kullanılan Form:<br/>CKK.FR.019 — Atık Karakterizasyonu, Numune ve Kapasite Formu"]
    B["İlçe, kantar, transfer ve tesis verisini toplama, aykırılık sorgulama<br/>Sorumlu:<br/>Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Kullanılan Form:<br/>CKK.FR.019 — Atık Karakterizasyonu, Numune ve Kapasite Formu"]
    A --> B
    C["Numune/karakterizasyon planlama ve sonuçları değerlendirme<br/>Sorumlu:<br/>Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Kullanılan Form:<br/>CKK.FR.019 — Atık Karakterizasyonu, Numune ve Kapasite Formu"]
    B --> C
    D["Miktar, mevsimsellik, kapasite, risk ve yatırım ihtiyacını hesaplama<br/>Sorumlu:<br/>Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Kullanılan Form:<br/>CKK.FR.019 — Atık Karakterizasyonu, Numune ve Kapasite Formu"]
    C --> D
    E["Yetki/görev paylaşımını ilçe ve İklim-Sıfır Atık Dairesiyle doğrulama<br/>Sorumlu:<br/>Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Kullanılan Form:<br/>CKK.FR.019 — Atık Karakterizasyonu, Numune ve Kapasite Formu"]
    D --> E
    F["Plan/hedefi onaya sunma, gerçekleşmeyi izleme<br/>Sorumlu:<br/>İlgili Şube Müdürü<br/>Kullanılan Form:<br/>CKK.FR.015 — Yıllık Plan ve Aylık Performans Formu"]
    E --> F
```

## P09 — Aktarma istasyonu planlama, proje, yapım ve devreye alma

**Atanan şube:** Atık Yönetimi Şube Müdürlüğü
**Atanan ana birim:** Aktarma İstasyonları ve Lojistik Birimi
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi
**Hesap verebilir:** Atık Yönetimi Şube Müdürlüğü Müdürü
**Girdiler:** İlçe ihtiyacı ve yatırım kararını doğrulama; başlangıç kaydı: CKK.FR.020 — Atık Tesisi Proje ve Devreye Alma Formu.
**Çıktılar:** Kabul tutanağı ve işletmeye alma izni.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["İlçe ihtiyacı ve yatırım kararını doğrulama<br/>Sorumlu:<br/>Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.020 — Atık Tesisi Proje ve Devreye Alma Formu"]
    B["İlçe ve alternatif uygun alanı belirleme<br/>Sorumlu:<br/>Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.020 — Atık Tesisi Proje ve Devreye Alma Formu"]
    A --> B
    C["Alan tahsis yazısını isteme, gelen tahsisi kontrol etme<br/>Sorumlu:<br/>Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.020 — Atık Tesisi Proje ve Devreye Alma Formu"]
    B --> C
    D["Proje istemini Etüt ve Projeler/Fen İşlerine iletme ve tasarımı inceleme<br/>Sorumlu:<br/>Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.020 — Atık Tesisi Proje ve Devreye Alma Formu"]
    C --> D
    E["ÇED/izin ihtiyacını ve kurum onayını tamamlama<br/>Sorumlu:<br/>ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.020 — Atık Tesisi Proje ve Devreye Alma Formu"]
    D --> E
    F["Dosya onayı, yatırım bütçesi, ihale ve yapım kontrolü<br/>Sorumlu:<br/>Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.016 — Satın Alma İhtiyaç ve Teknik Kabul Formu<br/>CKK.FR.024 — Satın Alma Dosya Tamlık Kontrol Formu"]
    E --> F
    G["Geçici/kesin kabul, işletme hazırlığı ve tesis devri<br/>Sorumlu:<br/>Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.020 — Atık Tesisi Proje ve Devreye Alma Formu<br/>CKK.FR.010 — Teknik Gerçekleşme ve Hakediş Formu"]
    F --> G
```

## P10 — Aktarma istasyonu günlük işletme ve sevk

**Atanan şube:** Atık Yönetimi Şube Müdürlüğü
**Atanan ana birim:** Aktarma İstasyonları ve Lojistik Birimi
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi
**Hesap verebilir:** Atık Yönetimi Şube Müdürlüğü Müdürü
**Girdiler:** İlçe kabul takvimi ve araç yetkisini doğrulama; başlangıç kaydı: CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu.
**Çıktılar:** Olay/bakım kaydı.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["İlçe kabul takvimi ve araç yetkisini doğrulama<br/>Sorumlu:<br/>Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu"]
    B["Araç girişi, yük kaynağı/tür ve ilk görsel kontrol<br/>Sorumlu:<br/>Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu<br/>CKK.FR.021 — Atık Tesisi Günlük İşletme ve Çevre Kontrol Formu"]
    A --> B
    C["Kantar tartımı, boşaltım alanı yönlendirme ve güvenlik<br/>Sorumlu:<br/>Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu<br/>CKK.FR.021 — Atık Tesisi Günlük İşletme ve Çevre Kontrol Formu"]
    B --> C
    D["Yükü çıkış aracına aktarma, çıkış tartımı/mühür ve hedefe sevk<br/>Sorumlu:<br/>Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu"]
    C --> D
    E["Giriş-çıkış, hedef tesis kabulü ve tonaj mutabakatı<br/>Sorumlu:<br/>Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu"]
    D --> E
    F["Fark, ret, arıza ve duruşu soruşturup düzeltici iş açma<br/>Sorumlu:<br/>Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.021 — Atık Tesisi Günlük İşletme ve Çevre Kontrol Formu<br/>CKK.FR.013 — Olay, Uygunsuzluk ve Düzeltici Faaliyet Formu"]
    E --> F
```

## P11 — Düzenli depolama sahası yatırım ve işletme yaşam döngüsü

**Atanan şube:** Atık Yönetimi Şube Müdürlüğü
**Atanan ana birim:** Bertaraf Tesisleri İşletme Birimi
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi
**Hesap verebilir:** Atık Yönetimi Şube Müdürlüğü Müdürü
**Girdiler:** Gelecek dönem kapasite ve yeni saha ihtiyacını belirleme; başlangıç kaydı: CKK.FR.020 — Atık Tesisi Proje ve Devreye Alma Formu.
**Çıktılar:** Onaylı kapanış/izleme dosyası.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Gelecek dönem kapasite ve yeni saha ihtiyacını belirleme<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.020 — Atık Tesisi Proje ve Devreye Alma Formu"]
    B["Uygunluk, mülkiyet, plan ve yer seçimini yürütme<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.020 — Atık Tesisi Proje ve Devreye Alma Formu"]
    A --> B
    C["Proje ve çevresel izin dosyasını hazırlama/takip etme<br/>Sorumlu:<br/>ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.020 — Atık Tesisi Proje ve Devreye Alma Formu<br/>CKK.FR.011 — Çevre İzin ve Uygunluk Takip Formu"]
    B --> C
    D["Yapım ihalesi, saha kontrollüğü ve geçici/kesin kabul<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.020 — Atık Tesisi Proje ve Devreye Alma Formu<br/>CKK.FR.010 — Teknik Gerçekleşme ve Hakediş Formu"]
    C --> D
    E["Hücre, kantar, kabul, sızıntı suyu, gaz ve güvenlik operasyonu<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.021 — Atık Tesisi Günlük İşletme ve Çevre Kontrol Formu"]
    D --> E
    F["İzin koşulları ve çevresel izleme sonuçlarını takip etme<br/>Sorumlu:<br/>Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.011 — Çevre İzin ve Uygunluk Takip Formu"]
    E --> F
    G["Kapasite sonu kapanış ve kapanış sonrası izlemeyi yürütme<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.011 — Çevre İzin ve Uygunluk Takip Formu"]
    F --> G
```

## P12 — Tehlikeli olmayan katı atık kabulü ve bertarafı (30.1.2.1)

**Atanan şube:** Atık Yönetimi Şube Müdürlüğü
**Atanan ana birim:** Bertaraf Tesisleri İşletme Birimi
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi
**Hesap verebilir:** Atık Yönetimi Şube Müdürlüğü Müdürü
**Girdiler:** Bertaraf talebi ve gerekiyorsa arıtma çamuru analiz raporunu alma; başlangıç kaydı: CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu.
**Çıktılar:** Kompost kabulü ve bertaraf kaydı.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Bertaraf talebi ve gerekiyorsa arıtma çamuru analiz raporunu alma<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu"]
    B["Analiz uygun değilse yükü kabul etmeme ve gerekçeyi bildirme<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu"]
    A --> B
    C["Uygunsa sözleşme/kabul şartlarını düzenleme<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu<br/>CKK.FR.025 — Sözleşme, Teminat ve Kilometre Taşı Takip Formu"]
    B --> C
    D["Bölgesel aktarma varsa en yakın uygun istasyonu kontrol etme ve küçük araçla tesise nakil<br/>Sorumlu:<br/>Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu"]
    C --> D
    E["Araç giriş kontrolü, atık kabul kriteri ve türünü doğrulama<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu"]
    D --> E
    F["Atık türüne göre tehlikesiz sanayi/evsel/organik akışı ayırma; uygunsuz yükü reddetme<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu"]
    E --> F
    G["Sanayi atığında makbuz/ücret işlemi; evsel atıkta boşaltma ve iki tartım ile miktar belirleme<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu"]
    F --> G
    H["Organik atığı kompost tesisine yönlendirme, nihai miktar/bertaraf kaydını kapatma<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu<br/>CKK.FR.022 — Kompost Parti İşletme ve Olgunlaşma Formu"]
    G --> H
```

## P13 — Düzensiz döküm sahası tespit ve ıslahı (30.1.3.1)

**Atanan şube:** Atık Yönetimi Şube Müdürlüğü
**Atanan ana birim:** Bertaraf Tesisleri İşletme Birimi
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi
**Hesap verebilir:** Atık Yönetimi Şube Müdürlüğü Müdürü
**Girdiler:** İlçelerdeki vahşi depolama alanlarını envantere alma, tespit-kontrol programı kurma; başlangıç kaydı: CKK.FR.021 — Atık Tesisi Günlük İşletme ve Çevre Kontrol Formu.
**Çıktılar:** Islah kapanış ve izleme kaydı.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["İlçelerdeki vahşi depolama alanlarını envantere alma, tespit-kontrol programı kurma<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.021 — Atık Tesisi Günlük İşletme ve Çevre Kontrol Formu"]
    B["Saha incelemesi, alan sınırı, atık ve risk tespiti<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.004 — Saha İnceleme ve Kanıt Formu"]
    A --> B
    C["Alanı kapatma kararı mı, geçici düzenleme mi gerektiğini belirleme<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.013 — Olay, Uygunsuzluk ve Düzeltici Faaliyet Formu"]
    B --> C
    D["Kapatma halinde erişimi kesme; açık alanda geçici düzenleme ve makine/araç temini<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.013 — Olay, Uygunsuzluk ve Düzeltici Faaliyet Formu"]
    C --> D
    E["Düzenleme, atık kaldırma ve gerekiyorsa uygun örtü toprağını belirleme/serme<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.004 — Saha İnceleme ve Kanıt Formu<br/>CKK.FR.021 — Atık Tesisi Günlük İşletme ve Çevre Kontrol Formu"]
    D --> E
    F["Gaz bacası ihtiyacını teknik olarak belirleme; gerekiyorsa satın alma ve montaj<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.016 — Satın Alma İhtiyaç ve Teknik Kabul Formu<br/>CKK.FR.010 — Teknik Gerçekleşme ve Hakediş Formu"]
    E --> F
    G["Uyarı levhası/erişim kontrolü, bitiş ve takip planı<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.004 — Saha İnceleme ve Kanıt Formu<br/>CKK.FR.013 — Olay, Uygunsuzluk ve Düzeltici Faaliyet Formu"]
    F --> G
```

## P14 — Kompost tesisi işletimi ve biyogazın değerlendirilmesi

**Atanan şube:** Atık Yönetimi Şube Müdürlüğü
**Atanan ana birim:** Geri Kazanım, Kompost ve Biyogaz Birimi
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Atık Yönetimi – Geri Kazanım, Kompost ve Biyogaz Birimi
**Hesap verebilir:** Atık Yönetimi Şube Müdürlüğü Müdürü
**Girdiler:** Yeşil atık ve pazar atığını kaynağında/tesiste kabul, tür ve kirletici kontrolü; başlangıç kaydı: CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu, CKK.FR.022 — Kompost Parti İşletme ve Olgunlaşma Formu.
**Çıktılar:** Tahakkuk, gelir ve mutabakat kaydı.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Yeşil atık ve pazar atığını kaynağında/tesiste kabul, tür ve kirletici kontrolü<br/>Sorumlu:<br/>Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu<br/>CKK.FR.022 — Kompost Parti İşletme ve Olgunlaşma Formu"]
    B["Ayıklama, parçalama, yığın altı malzeme ve yığın oluşturma<br/>Sorumlu:<br/>Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.022 — Kompost Parti İşletme ve Olgunlaşma Formu"]
    A --> B
    C["Homojenleştirme, günlük sıcaklık ölçümü, yığın yükseltme/haftalık aktarma<br/>Sorumlu:<br/>Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.022 — Kompost Parti İşletme ve Olgunlaşma Formu"]
    B --> C
    D["Eleme ve tane boyutu kontrolü; 30 mm üstü malzeme uygun hatta geri döndürme<br/>Sorumlu:<br/>Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.022 — Kompost Parti İşletme ve Olgunlaşma Formu"]
    C --> D
    E["İkinci aşama yığın, günlük sıcaklık ve haftalık aktarma; 20 mm üstü kontrol<br/>Sorumlu:<br/>Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.022 — Kompost Parti İşletme ve Olgunlaşma Formu"]
    D --> E
    F["Uygun ürünü kompost gübresi olarak kaydetme; kalıntı/uygunsuzluğu uygun bertarafa yönlendirme<br/>Sorumlu:<br/>Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Kullanılan Form:<br/>CKK.FR.022 — Kompost Parti İşletme ve Olgunlaşma Formu"]
    E --> F
    G["Depo biyogazını sözleşmeye uygun toplama ve tesise transfer<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.021 — Atık Tesisi Günlük İşletme ve Çevre Kontrol Formu"]
    F --> G
    H["Elektrik üretimi ve ulusal şebekeye verme; aylık üretim miktarını ölçme<br/>Sorumlu:<br/>İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Kullanılan Form:<br/>CKK.FR.023 — Biyogaz Aylık Ölçüm, Üretim ve Tahakkuk Formu"]
    G --> H
    I["Aylık miktar/tahakkuku hesaplayıp Mali Hizmetlere bildirme; firmaya bildirim ve mutabakat<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.023 — Biyogaz Aylık Ölçüm, Üretim ve Tahakkuk Formu"]
    H --> I
```

## P15 — Tıbbi atık talep, toplama, sterilizasyon ve bertaraf (30.1.2.2)

**Atanan şube:** Atık Yönetimi Şube Müdürlüğü
**Atanan ana birim:** Tıbbi Atık Hizmetleri Birimi
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Atık Yönetimi – Tıbbi Atık Hizmetleri Birimi
**Hesap verebilir:** Atık Yönetimi Şube Müdürlüğü Müdürü
**Girdiler:** Sağlık kuruluşu/üreticiden hizmet talebini ve üretici bilgilerini alma; başlangıç kaydı: CKK.FR.006 — Tıbbi Atık Üretici ve Hizmet Zinciri Formu.
**Çıktılar:** Mutabakat ve hizmet raporu.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Sağlık kuruluşu/üreticiden hizmet talebini ve üretici bilgilerini alma<br/>Sorumlu:<br/>Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.006 — Tıbbi Atık Üretici ve Hizmet Zinciri Formu"]
    B["Kurum, yüklenici ve idare sözleşmesini kurma; ücret/hizmet koşulunu tanımlama<br/>Sorumlu:<br/>Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.006 — Tıbbi Atık Üretici ve Hizmet Zinciri Formu<br/>CKK.FR.025 — Sözleşme, Teminat ve Kilometre Taşı Takip Formu"]
    A --> B
    C["Toplama talebini atık toplama planına alma ve lisanslı araç/rota planı yapma<br/>Sorumlu:<br/>Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.006 — Tıbbi Atık Üretici ve Hizmet Zinciri Formu"]
    B --> C
    D["Üreticiden atığı alma; uygun ambalaj, ayırma ve taşınabilirlik kriterini kontrol etme<br/>Sorumlu:<br/>Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.006 — Tıbbi Atık Üretici ve Hizmet Zinciri Formu"]
    C --> D
    E["Uygun değilse kabul etmeme; üreticinin taşınabilir koşula getirmesini isteyip tekrar kontrol etme<br/>Sorumlu:<br/>Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.006 — Tıbbi Atık Üretici ve Hizmet Zinciri Formu"]
    D --> E
    F["Lisanslı araçla lisanslı sterilizasyon tesisine taşıma ve teslim<br/>Sorumlu:<br/>Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.006 — Tıbbi Atık Üretici ve Hizmet Zinciri Formu"]
    E --> F
    G["Sterilizasyon, etkinlik doğrulama ve uygun değilse tekrar işlem<br/>Sorumlu:<br/>Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.006 — Tıbbi Atık Üretici ve Hizmet Zinciri Formu"]
    F --> G
    H["Uygun işlem sonrası kalıntıyı P12 tehlikesiz katı atık bertaraf akışına bağlama<br/>Sorumlu:<br/>Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.006 — Tıbbi Atık Üretici ve Hizmet Zinciri Formu<br/>CKK.FR.005 — Atık Kabul, Tartım ve Sevk-Teslim Formu"]
    G --> H
    I["Dönemsel tonaj, fatura, hizmet ve uygunsuzluk mutabakatı<br/>Sorumlu:<br/>Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.006 — Tıbbi Atık Üretici ve Hizmet Zinciri Formu"]
    H --> I
```

## P16 — Vektörle mücadele ve biyosidal uygulama (30.1.5)

**Atanan şube:** Atık Yönetimi Şube Müdürlüğü
**Atanan ana birim:** Vektörle Mücadele ve Biyosidal Uygulama Birimi
**Organizasyon kaynağı:** [01_Organizasyon Yapısı](../../01_Organizasyon%20Yap%C4%B1s%C4%B1/README.md) ve [05 Organizasyon Görev Tanımları](../../05%20Organizasyon%20G%C3%B6rev%20Tan%C4%B1mlar%C4%B1/README.md)
**Süreç sahibi:** Atık Yönetimi – Vektörle Mücadele ve Biyosidal Uygulama Birimi
**Hesap verebilir:** Atık Yönetimi Şube Müdürlüğü Müdürü
**Girdiler:** Belediye mülkiyetindeki bina, lojman ve sosyal tesis listesini güncel alma; başlangıç kaydı: CKK.FR.007 — Vektör Aylık Program ve Uygulama Formu.
**Çıktılar:** Sonuç ve yeni program.

```mermaid
%%{init: {"themeVariables": {"fontSize": "11px", "fontFamily": "Arial, sans-serif"}, "flowchart": {"htmlLabels": true, "nodeSpacing": 42, "rankSpacing": 52, "diagramPadding": 16, "useMaxWidth": false}}}%%
flowchart TD
    A["Belediye mülkiyetindeki bina, lojman ve sosyal tesis listesini güncel alma<br/>Sorumlu:<br/>Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.007 — Vektör Aylık Program ve Uygulama Formu"]
    B["Mevsimsel ihtiyaç ve dairelerden gelen talebi kayda alma<br/>Sorumlu:<br/>Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.007 — Vektör Aylık Program ve Uygulama Formu"]
    A --> B
    C["Aylık ilaçlama/dezenfeksiyon programını hazırlama ve uygunluk kontrolü<br/>Sorumlu:<br/>Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.007 — Vektör Aylık Program ve Uygulama Formu"]
    B --> C
    D["Ürün, ekip, uygulayıcı yeterliliği, doz/etiket, kişisel koruyucu donanım ve saha bildirimi kontrolü<br/>Sorumlu:<br/>Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.007 — Vektör Aylık Program ve Uygulama Formu"]
    C --> D
    E["Program/talebi uygulama sırasına alma ve saha erişimini koordine etme<br/>Sorumlu:<br/>Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.007 — Vektör Aylık Program ve Uygulama Formu"]
    D --> E
    F["İlaçlama/dezenfeksiyon uygulamasını yürütme<br/>Sorumlu:<br/>Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.007 — Vektör Aylık Program ve Uygulama Formu"]
    E --> F
    G["İlgili formu doldurma; olağanüstü hallerde değişikliği belirtme<br/>Sorumlu:<br/>Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.007 — Vektör Aylık Program ve Uygulama Formu"]
    F --> G
    H["Etkinlik, tekrar ihtiyacı, olay ve sezon verisini değerlendirme<br/>Sorumlu:<br/>Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Kullanılan Form:<br/>CKK.FR.007 — Vektör Aylık Program ve Uygulama Formu"]
    G --> H
```
**Görev sınırı:** Vektörle mücadele ve biyosidal saha uygulaması Çevre Koruma ve Kontrol Dairesinde, Atık Yönetimi Şubesi içindeki Vektör Birimindedir. Klinik ve veteriner sağlık hizmetleri Veteriner İşleri Dairesinde kalır.

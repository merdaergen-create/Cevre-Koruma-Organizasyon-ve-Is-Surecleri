# Süreç Akış Diyagramları
## Organizasyon İş Süreçleri — görsel görünüm

Bu haritalar [süreç kataloğundaki](02_Surec_Katalogu.md) P01–P23 kayıtlarını görsel olarak tamamlar. Her akışta süreç sahibi ilgili süreç kartındaki şubedir. İMİŞ'in ID-01–ID-07 alt süreçleri ile rol bazlı görseller [İdari ve Mali İşler Süreç Kartları](07_Idari_Mali_Isler_Surecleri.md) dosyasındadır. İç veya dış kurum katkısı karar yetkisini kendiliğinden devretmez.

## 1. Ortak başvuru, yetki kontrolü ve kapanış
**Kapsam:** P03, P06, P07. **Süreç sahibi:** Başvurunun konusundaki teknik şube; başvuru kaydı ve süre takibi koordinasyon biriminde.

```mermaid
flowchart TB
    A["Başvuru / yazı / olay"] --> B["EBYS veya Bridge360 kaydı"]
    B --> C{"Görev ve yetki kontrolü"}
    C -->|"Daire görevi"| D["İlgili süreç sahibine iş emri"]
    C -->|"Başka idare yetkisi"| E["Yetkili daire veya İl Müdürlüğüne sevk"]
    D --> F["Teknik inceleme ve ortak görüşler"]
    E --> G["Sevk ve yanıt süresi takibi"]
    F --> H["Onaylı yanıt / uygulama"]
    G --> H
    H --> I["Başvuru sahibine bildirim ve kayıt kapatma"]
```

## 2. Yıllık planlama, satın alma ve hizmete alma
**Kapsam:** P01, P04, P09, P11. **Süreç sahibi:** Yatırımı/hizmeti talep eden şube.

```mermaid
flowchart TB
    A["İhtiyaç, kapasite veya mevzuat yükümlülüğü"] --> B["İş programı ve bütçe talebi"]
    B --> C["Teknik kapsam, saha ve performans şartı"]
    C --> D["İmar, Fen, Ulaşım, Etüt-Proje ve altyapı görüşleri"]
    D --> E["ÇED, izin ve yetkili kurum süreçleri"]
    E --> F["İhale / sözleşme / yapım veya hizmet alımı"]
    F --> G["Kontrol, test, muayene-kabul"]
    G --> H["İşletme birimine devir ve takip göstergeleri"]
```

## 3. Belediye katı atık hizmet zinciri
**Kapsam:** P08–P14. İlçe belediyelerinin kaynağında toplama sorumluluğu ile Büyükşehir tesis/aktarma hizmeti protokol ve mevzuat sınırlarında ayrılır.

```mermaid
flowchart TB
    A["Atık planı, miktar ve karakterizasyon"] --> B["İlçe belediyesinde kaynağında toplama"]
    B --> C["Aktarma istasyonunda tartım ve kabul"]
    C --> D{"Atık türü ve kabul uygunluğu"}
    D -->|"Uygun, bertaraf"| E["Düzenli depolama / bertaraf"]
    D -->|"Uygun, organik"| F["Kompost / biyogaz geri kazanımı"]
    D -->|"Uygun değil"| G["Ret, güvenli ayırma ve bildirim"]
    E --> H["Tesis izleme, çevre kaydı ve raporlama"]
    F --> H
    G --> H
```

## 4. Aktarma istasyonu ve düzenli depolama tesisi yaşam döngüsü
**Kapsam:** P09–P11. **Süreç sahibi:** Atık Yönetimi Şube Müdürlüğü.

```mermaid
flowchart TB
    A["İlçe ve kapasite ihtiyacını doğrula"] --> B["Alternatif saha, mülkiyet ve imar incele"]
    B --> C["Fen, Etüt-Proje, Ulaşım, altyapı görüşleri"]
    C --> D["ÇED / çevre izni / yetkili idare kararları"]
    D --> E["Bütçe, ihale ve yapım"]
    E --> F["Kontrol, test ve kabul"]
    F --> G["İşletme talimatı, personel ve sistemleri hazırla"]
    G --> H["Tartım, kabul, çevre izleme ve kapasite takibi"]
    H --> I["Kapanış, ıslah ve kapanış sonrası izleme"]
```

## 5. Tıbbi atık hizmet zinciri
**Kapsam:** P15. **Süreç sahibi:** Atık Yönetimi – Tıbbi Atık Hizmetleri Birimi.

```mermaid
flowchart TB
    A["Sağlık kuruluşu / klinik atığı üretir"] --> B["Kaynağında ayırma ve uygun ambalaj"]
    B --> C["Belediye hizmet planı ve lisanslı taşıma"]
    C --> D["Teslim, tartım ve taşıma zinciri kaydı"]
    D --> E["Yetkili işleme / sterilizasyon tesisi kabulü"]
    E --> F["İşleme sonucu ve nihai bertaraf kaydı"]
    F --> G["Dönemsel mutabakat, ücret ve uygunsuzluk kapanışı"]
```

**Sınır:** Belediyenin atık toplama/taşıma/işleme hizmeti, sağlık veya veteriner klinik hizmetinden ayrıdır. Üretici kuruluşun kaynağında doğru ayırma yükümlülüğü süreçte ayrıca kontrol edilir.

## 6. ÇED dosyası ve belediye kurum görüşü
**Kapsam:** P06. **Süreç sahibi:** Çevre Yönetimi ve Uyum Şube Müdürlüğü.

```mermaid
flowchart TB
    A["Bakanlık / İl Müdürlüğü talebi"] --> B["EBYS kaydı, dosya tamlığı ve son tarih"]
    B --> C["Atık, hafriyat, imar, ulaşım ve ilgili şubelere görev"]
    C --> D["Teknik veri, saha incelemesi ve gerekçeli görüş"]
    D --> E["Hukuk / yetki kontrolü ve imza"]
    E --> F["Valilik / Bakanlığa resmî gönderim"]
    F --> G["Ek bilgi, komisyon ve karar takibi"]
    G --> H["Karar ve belediyeye düşen yükümlülükleri şubeye aktar"]
```

## 7. Vektörle mücadele ve biyosidal uygulama
**Kapsam:** P16. **Süreç sahibi:** Çevre Koruma ve Kontrol Dairesi içindeki Vektörle Mücadele Birimi.

```mermaid
flowchart TB
    A["Mevsimsel risk, saha verisi ve bildirimler"] --> B["Üreme alanı keşfi ve risk sınıflaması"]
    B --> C["Uygun entegre yöntem ve ürün seçimi"]
    C --> D["Ürün, uygulayıcı, eğitim ve koruyucu donanım kontrolü"]
    D --> E["İl Sağlık / tesis sahibi / ilçe ile gerekli koordinasyon"]
    E --> F["Onaylı saha programı ve uygulama"]
    F --> G["Konum, tarih, ürün, ekip ve doz kaydı"]
    G --> H["Etkinlik/yan etki incelemesi ve yeni plan"]
    H --> A
```

## 8. Hafriyat ve inşaat/yıkıntı atığının izlenebilir yönetimi
**Kapsam:** P17. **Süreç sahibi:** Hafriyat Yönetimi Şube Müdürlüğü.

```mermaid
flowchart TB
    A["İş/proje ve atık miktarı kaydı"] --> B["İzin, taşıyıcı ve araç doğrulama"]
    B --> C["HYBS taşıma/rota kaydı"]
    C --> D["Saha denetimi ve sevk takibi"]
    D --> E["Yetkili tesiste tartım ve kabul"]
    E --> F{"Taşıma ve teslim kayıtları eşleşiyor mu?"}
    F -->|"Evet"| G["Raporla ve işi kapat"]
    F -->|"Hayır"| H["Kaçak döküm/uygunsuzluk incelemesi"]
    H --> I["Zabıta, İlçe, İl Müdürlüğü ile yetkili işlem"]
    I --> G
```

## 9. Cadde ve bulvar temizliği
**Kapsam:** P18. **Süreç sahibi:** Cadde ve Bulvar Temizlik Şube Müdürlüğü.

```mermaid
flowchart TB
    A["Güzergâh, sıklık ve hizmet standardı"] --> B["Vardiya, ekip ve araç planı"]
    B --> C["Ulaşım / Zabıta / yol çalışması koordinasyonu"]
    C --> D["Saha temizliği ve günlük iş emri kaydı"]
    D --> E["Saha kontrolü ve güzergâh tamamlama doğrulaması"]
    E --> F{"Eksik veya şikâyet var mı?"}
    F -->|"Evet"| G["Tekrar iş emri ve düzeltici müdahale"]
    F -->|"Hayır"| H["Aylık kalite ve performans raporu"]
    G --> E
```

## 10. Çevresel olay ve hizmet sürekliliği
**Kapsam:** P20. **Süreç sahibi:** Olayın kaynağına göre ilgili teknik şube; Daire Başkanı genel koordinatör.

```mermaid
flowchart TB
    A["İhbar, alarm veya tesis arızası"] --> B["İnsan/çevre riski ve aciliyet sınıflaması"]
    B --> C["İtfaiye, AFAD, İl Müdürlüğü ve ilgili birimlere bildirim"]
    C --> D["Alan güvenliği ve ilk teknik müdahale"]
    D --> E["Etki tespiti, numune/kayıt ve geçici çözüm"]
    E --> F["Kalıcı düzeltme ve hizmete dönüş kontrolü"]
    F --> G["Olay raporu, kök neden ve iyileştirme"]
```

## 11. Eğitim, performans ve sürekli iyileştirme
**Kapsam:** P05, P19, P21. **Süreç sahipleri:** İç eğitimde İdari/İnsan Kaynakları; çevresel içerikte ilgili teknik şube; performansta Daire Başkanı.

```mermaid
flowchart TB
    A["İhtiyaç, gecikme ve performans verisi"] --> B["Eğitim veya süreç iyileştirme ihtiyacını tanımla"]
    B --> C["Teknik içeriği ve hedef grubu doğrula"]
    C --> D["Materyal / eylem / sorumlu ve tarih belirle"]
    D --> E["Uygula ve kayıt altına al"]
    E --> F["Sonuç, yetkinlik ve göstergeyi ölç"]
    F --> G{"Hedefe ulaşıldı mı?"}
    G -->|"Evet"| H["Süreci yayımla ve düzenli izle"]
    G -->|"Hayır"| I["Düzeltici iş aç, sorumlu ve tarih ata"]
    I --> E
```

## Haritaların kullanımı

- Her diyagram, süreç kataloğundaki P kodlarıyla eşleştirilmiştir.
- Süreç kartındaki ayrıntılı adımlar, belgeler ve ortaklar esas alınır; diyagram kısa görsel özettir.
- Uygulamaya geçerken diyagramın her kutusu için işlem sahibi, form/sistem kaydı, karar/onay makamı, süre ve istisna yolu yazılmalıdır.
- Dış kurumun görüş/izin/karar adımı bekleniyorsa bekleme başlangıç ve bitiş tarihi ayrıca kaydedilmelidir.


## 12. Diyagram kutularının birim sahipliği

Aşağıdaki akışlar depo süreç görsellerinde bulunan karar adımlarını korur; her kutuda sorumlu birim yazılıdır. Adımların kayıt, ortak ve onay ayrıntısı için [sorumluluk matrisi](06_Surec_Adim_Sorumluluk_Matrisi.md) esas alınır.

### P12 — Tehlikeli olmayan katı atık kabul ve bertaraf

```mermaid
flowchart TB
    A["Talep ve analiz: Bertaraf Tesisleri İşletme"] --> B{"Analiz/kabul uygun mu? BTİ"}
    B -->|"Hayır"| C["Ret gerekçesi ve bildirim: BTİ"]
    B -->|"Evet"| D["Sözleşme/kabul koşulu: BTİ + İdari-Mali"]
    D --> E{"Aktarma gerekiyor mu? AİL"}
    E -->|"Evet"| F["En yakın istasyonda kontrol ve transfer: AİL"]
    E -->|"Hayır"| G["Araç tesise giriş kontrolü: BTİ"]
    F --> G
    G --> H{"Atık türü ve kriter uygun mu? BTİ"}
    H -->|"Hayır"| C
    H -->|"Sanayi"| I["Makbuz/ücret ve tartım: BTİ + İdari-Mali"]
    H -->|"Evsel"| J["Boşaltım ve brüt-dara-net tartım: BTİ"]
    H -->|"Organik"| K["Kompost kabulüne yönlendir: GKB"]
```

### P14 — Kompost ve biyogaz

```mermaid
flowchart TB
    A["Girdi kabulü ve ayıklama: GKB"] --> B["Parçalama, yığın oluşturma ve homojenleştirme: GKB"]
    B --> C["Günlük sıcaklık ve yığın yönetimi: GKB"]
    C --> D["Eleme ve 30 mm kontrolü: GKB"]
    D --> E{"30 mm üstü mü?"}
    E -->|"Evet"| B
    E -->|"Hayır"| F["İkinci aşama yığın, sıcaklık ve haftalık aktarma: GKB"]
    F --> G{"20 mm üstü mü?"}
    G -->|"Evet"| F
    G -->|"Hayır"| H["Kompost ürün kaydı ve kalite kontrolü: GKB"]
    I["Depo gazı toplama: BTİ + yüklenici"] --> J["Elektrik üretimi/şebeke: yüklenici"]
    J --> K["Aylık ölçüm ve üretim raporu: yüklenici"]
    K --> L["Tahakkuk ve Mali Hizmetlere bildirim: BTİ"]
```

### P15 — Tıbbi atık

```mermaid
flowchart TB
    A["Talep ve sözleşme: Tıbbi Atık Hizmetleri"] --> B["Toplama planına ekle: Tıbbi Atık Hizmetleri"]
    B --> C["Atığı üreticiden al: lisanslı yüklenici"]
    C --> D{"Ambalaj ve taşıma koşulu uygun mu? TAH kontrolü"}
    D -->|"Hayır"| E["Ret ve üreticiye düzeltme: TAH"]
    E --> C
    D -->|"Evet"| F["Lisanslı araçla sterilizasyona taşı: yüklenici"]
    F --> G["Sterilize et ve doğrula: lisanslı tesis"]
    G --> H{"Sterilizasyon uygun mu? TAH doğrular"}
    H -->|"Hayır"| G
    H -->|"Evet"| I["Kalıntıyı P12 bertaraf akışına aktar: TAH + BTİ"]
```

### P16 — Aylık vektör ve dezenfeksiyon programı

```mermaid
flowchart TB
    A["Tesis listesi ve daire talepleri: VM"] --> B["Aylık program: VM"]
    B --> C["Ürün, ekip ve güvenlik kontrolü: VM"]
    C --> D["Saha erişimi ve uygulama emri: VM + tesis sahibi"]
    D --> E["İlaçlama/dezenfeksiyon: VM ekibi"]
    E --> F["İşlem formu ve değişiklik kaydı: VM"]
    F --> G["Etkinlik değerlendirmesi: VM + ilgili kurum"]
```

### P18 — Cadde temizliği, saha yeterliliği ve hakediş

```mermaid
flowchart TB
    A["Talep/rutin/etkinlik kaydı: SMÇVB"] --> B["Yol ve görev alanı kontrolü: SPT"]
    B --> C["Saha inceleme ve güzergâh: AMSK"]
    C --> D["Temizlik programı ve uygunluk kontrolü: SPT"]
    D --> E["Plana göre temizlik: PERAŞ/yüklenici"]
    E --> F{"Saha işi yeterli mi? AMSK"}
    F -->|"Hayır"| G["Tekrar iş emri: SPT"]
    G --> E
    F -->|"Evet"| H["Hakediş ve gerçekleşme eki: SPT + AMSK"]
    H --> I["Hakediş inceleme/imza: yetkili kontrol ve CBTŞ Müdürü"]
    I --> J["Ödeme dosyası: İdari-Mali → Mali Hizmetler"]
```

### P22 — Belediye tesisleri çevre izin/uyum takibi

```mermaid
flowchart TB
    A["Tesis envanteri ve izin takvimi: ÇYİ"] --> B["Teknik dosya: tesis sahibi birim + ÇYİ"]
    B --> C["Başvuru ve ek bilgi takibi: ÇYİ"]
    C --> D["İzin/lisans kararı: yetkili İl Müdürlüğü/Bakanlık"]
    D --> E["Koşulları işletmeye aktar: tesis sahibi birim"]
    E --> F["Ölçüm, beyan ve kayıt kontrolü: tesis sahibi + ÇYİ"]
    F --> G{"Uygunsuzluk var mı?"}
    G -->|"Evet"| H["Düzeltici iş ve kapanış kanıtı: tesis sahibi + ÇYİ"]
    H --> F
    G -->|"Hayır"| I["Uyum kaydını kapat: ÇYİ"]
```

### P23 — Mahalli Çevre Kurulu kararı

```mermaid
flowchart TB
    A["Gündem ihtiyacı ve teknik dayanak: konu sahibi birim"] --> B["Yetki/hukuk incelemesi: ÇYİ + Hukuk"]
    B --> C["Belediye görüşü ve resmi iletim: ÇYİ"]
    C --> D["Kurul/sekretarya kararı: yetkili Valilik/İl Müdürlüğü"]
    D --> E["Belediye yükümlülüğü ve sorumlu/termin: ÇYİ + SMÇVB"]
    E --> F["Uygulama kanıtı: atanmış teknik birim"]
    F --> G["Sonuç bildirimi ve arşiv: ÇYİ"]
```

### Süreç sorumluluğu kontrol notları
- P01–P23 kodlarının tüm adım sahipleri matriste tanımlıdır; yukarıdaki Mermaid akışları görsel özettir.
- Dış idare kutuları, belediyenin karar yetkisini temsil etmez. İzin/karar/kurul sekretaryası yetkisi ilgili kurumda kalır.
- İsim bazlı görevlendirme yerine birim rolü yazılmıştır; resmi görev tanımı ve imza yönergesi yürürlüğe girince personel atamaları ayrıca yapılır.


## 13. Adım, pozisyon ve form bilgisi eklenmiş süreç diyagramları

Bu ek diyagramlarda her adım, sorumluluk matrisindeki sırayla gösterilir. Her kutuda birim, ilgili görev tanımındaki pozisyon(lar), bu sürece ait form/kayıt ve adım çıktısı yer alır. Süreç sahibi her akışın başında belirtilmiştir. Bir form kodu, yalnız ilgili iş adımlarında doldurulur; kodu bulunmayan adımda mevcut EBYS, HYBS, kantar, izin veya işletme kaydı kullanılır.

### P01 — Yıllık iş programı, hedef ve kaynak planlama
**Süreç sahibi:** Daire Başkanı.
```mermaid
flowchart TB
    N1["P01.1: Önceki yıl hedef, gecikme, olay ve kapasite verisini toplama<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Doğrulanmış baz veri ve açık veri listesi"]
    N2["P01.2: İlçe, tesis, saha ve mevzuat kaynaklı ihtiyaçları belirleme<br/>Sorumlu birim: İlgili teknik birim<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: İhtiyaç ve risk kaydı"]
    N1 --> N2
    N3["P01.3: Şubelerin hedef, işgücü, araç, yatırım ve satın alma taslaklarını birleştirme<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Şube bazlı hedef/kaynak tablosu"]
    N2 --> N3
    N4["P01.4: Bütçe ve performans programıyla eşleştirme<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Bütçe teklifi ve performans göstergeleri"]
    N3 --> N4
    N5["P01.5: Daire planını inceleme ve sunma<br/>Sorumlu birim: DB<br/>Pozisyon: Daire Başkanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Daire Başkanlığı onay/üst makama sunuş"]
    N4 --> N5
    N6["P01.6: Aylık/üç aylık gerçekleşmeyi izleme, sapma işi açma<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: İzleme tablosu, sorumlu ve terminli düzeltici iş"]
    N5 --> N6
```

### P02 — Mevzuat, yetki devri ve kontrollü doküman
**Süreç sahibi:** Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi.
```mermaid
flowchart TB
    N1["P02.1: Resmî Gazete, Bakanlık, İl Müdürlüğü, meclis ve protokol değişikliğini izleme<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.017<br/>Adım çıktısı: Mevzuat takip kaydı ve tarih"]
    N2["P02.2: Etkilenen görev, süreç, yetki, süre ve yaptırımı belirleme<br/>Sorumlu birim: Konu sahibi teknik birim<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.017<br/>Adım çıktısı: Etki analizi; belirsiz yetki işaretlenir"]
    N1 --> N2
    N3["P02.3: Yetki devri/lisans/protokolün güncelliğini yazılı doğrulama<br/>Sorumlu birim: ÇİYD veya ilgili teknik birim<br/>Pozisyon: Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.017<br/>Adım çıktısı: Yetki dayanak dosyası"]
    N2 --> N3
    N4["P02.4: Süreç, form, görev tanımı ve bilgi sistemi değişiklik taslağını hazırlama<br/>Sorumlu birim: Süreç sahibi şube<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.017<br/>Adım çıktısı: Revizyon talebi ve değişiklik izi"]
    N3 --> N4
    N5["P02.5: Hukuk/amir kontrolü ve onay<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: Daire Başkanı<br/>Form/kayıt: CKK.FR.017<br/>Adım çıktısı: Onaylı kontrollü sürüm"]
    N4 --> N5
    N6["P02.6: Duyuru, eğitim, eski sürümü kaldırma ve arşivleme<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.017<br/>Adım çıktısı: Dağıtım/katılım kaydı ve arşiv"]
    N5 --> N6
```

### P03 — Başvuru, ihbar ve kurum yazısının kabulü, yönlendirilmesi, kapanışı
**Süreç sahibi:** Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi.
```mermaid
flowchart TB
    N1["P03.1: EBYS/çağrı merkezi/başvuru kanalından gelen işi kayıt ve süreye bağlama<br/>Sorumlu birim: SMÇVB (süreç koordinasyonu)<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.001 / CKK.FR.026 / EBYS-Bridge360<br/>Adım çıktısı: Başvuru no, geliş tarihi, yasal süre"]
    N2["P03.2: Konu, adres, aciliyet, veri ihtiyacı ve yetki alanını sınıflandırma<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili şube müdürü / birim sorumlusu / teknik uzman<br/>Form/kayıt: CKK.FR.001 / CKK.FR.026 / EBYS-Bridge360<br/>Adım çıktısı: Yetki-süre sınıflama kaydı"]
    N1 --> N2
    N3["P03.3: İş emrini doğru teknik birime atama; görev dışıysa gerekçeli sevk<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.001 / CKK.FR.026 / EBYS-Bridge360<br/>Adım çıktısı: Atama/sevk ve teslim izi"]
    N2 --> N3
    N4["P03.4: Saha incelemesi, belge ve teknik yanıtı hazırlama<br/>Sorumlu birim: Konu sahibi birim<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.001 / CKK.FR.026 / EBYS-Bridge360<br/>Adım çıktısı: Tutanak, fotoğraf, veri ve taslak yanıt"]
    N3 --> N4
    N5["P03.5: Yanıtı teknik/yetki açısından kontrol edip imzaya sunma<br/>Sorumlu birim: İlgili şube müdürü<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.001 / CKK.FR.026 / EBYS-Bridge360<br/>Adım çıktısı: Kontrol edilmiş cevap ve imza rotası"]
    N4 --> N5
    N6["P03.6: Yanıtı gönderme, sonucu ve kapanış kanıtını kaydetme<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.001 / CKK.FR.026 / EBYS-Bridge360<br/>Adım çıktısı: Gönderim belgesi, çözüm/kapanış kodu"]
    N5 --> N6
```

### P04 — Satın alma, yapım, hizmet alımı ve sözleşme
**Süreç sahibi:** Talep sahibi teknik şube.
```mermaid
flowchart TB
    N1["P04.1: İhtiyaç, miktar, gerekçe ve bütçe ihtiyacını tanımlama<br/>Sorumlu birim: Talep sahibi teknik birim<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.016 / CKK.FR.024 / CKK.FR.025 / CKK.FR.010<br/>Adım çıktısı: İhtiyaç talep dosyası"]
    N2["P04.2: Teknik şartname, ölçülebilir kabul kriteri ve iş programı hazırlama<br/>Sorumlu birim: Talep sahibi teknik birim<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.016 / CKK.FR.024 / CKK.FR.025 / CKK.FR.010<br/>Adım çıktısı: Şartname teknik kontrolü"]
    N1 --> N2
    N3["P04.3: İhale/temin yöntemi, ödenek ve dosya tamlığını kontrol etme<br/>Sorumlu birim: İMİŞ ve yetkili satın alma birimi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.016 / CKK.FR.024 / CKK.FR.025 / CKK.FR.010<br/>Adım çıktısı: Usul ve ödenek kontrol listesi"]
    N2 --> N3
    N4["P04.4: İhale, sözleşme, yer teslimi ve başlangıç toplantısını yürütme<br/>Sorumlu birim: Yetkili satın alma/ihale birimi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.016 / CKK.FR.024 / CKK.FR.025 / CKK.FR.010<br/>Adım çıktısı: İhale ve sözleşme dosyası"]
    N3 --> N4
    N5["P04.5: İşin saha/teslim kontrolü ve uygunsuzluğu yönetme<br/>Sorumlu birim: Teknik kontrol görevlisi, talep sahibi şube<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.016 / CKK.FR.024 / CKK.FR.025 / CKK.FR.010<br/>Adım çıktısı: Günlük kontrol, uygunsuzluk ve düzeltme"]
    N4 --> N5
    N6["P04.6: Hakediş, muayene-kabul, ödeme eki ve garanti takibi<br/>Sorumlu birim: Teknik kabul komisyonu/şube<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.016 / CKK.FR.024 / CKK.FR.025 / CKK.FR.010<br/>Adım çıktısı: Onaylı hakediş/kabul ve ödeme dayanağı"]
    N5 --> N6
```

### P05 — Personel yetkinliği ve daire içi eğitim materyali
**Süreç sahibi:** İdari ve Mali İşler Şefliği; eğitim planlamasında İnsan Kaynakları.
```mermaid
flowchart TB
    N1["P05.1: Yetkinlik/mevzuat açığını belirleme<br/>Sorumlu birim: Şube müdürlükleri<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.014 / İnsan Kaynakları eğitim kaydı<br/>Adım çıktısı: Eğitim ihtiyaç analizi"]
    N2["P05.2: Hedef grup, materyal ve teknik şartnameyi tanımlama<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.014 / İnsan Kaynakları eğitim kaydı<br/>Adım çıktısı: Eğitim materyali talebi"]
    N1 --> N2
    N3["P05.3: Tasarım gerekiyorsa birim talebini iletişim/tasarım sürecine aktarma<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.014 / İnsan Kaynakları eğitim kaydı<br/>Adım çıktısı: Tasarım talebi ve onaylı prova"]
    N2 --> N3
    N4["P05.4: Satın alma gerekiyorsa satın alma alt sürecini başlatma<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.014 / İnsan Kaynakları eğitim kaydı<br/>Adım çıktısı: Onaylı temin dosyası"]
    N3 --> N4
    N5["P05.5: Materyal teslimi, teknik kabul ve dağıtım<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.014 / İnsan Kaynakları eğitim kaydı<br/>Adım çıktısı: Teslim/kabul ve sürüm kaydı"]
    N4 --> N5
    N6["P05.6: Eğitim, katılım ve yeterlilik değerlendirmesi<br/>Sorumlu birim: İnsan Kaynakları ile İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.014 / İnsan Kaynakları eğitim kaydı<br/>Adım çıktısı: Katılım ve yetkinlik kaydı"]
    N5 --> N6
```

### P06 — PTD/ÇBD/ÇED kurum görüşü ve belediye projesinin ÇED dosyası takibi
**Süreç sahibi:** Çevre Yönetimi ve Uyum Şube Müdürlüğü – ÇED ve Kurum Görüşleri Birimi.
```mermaid
flowchart TB
    N1["P06.1: Görüş talebini veya belediye projesi dosya talebini kaydetme, son tarihi açma<br/>Sorumlu birim: ÇED Birimi<br/>Pozisyon: ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.018 / EBYS-E-ÇED<br/>Adım çıktısı: EBYS kaydı ve takvim"]
    N2["P06.2: Dosya özeti, ekler, proje sahibi ve konumu inceleme<br/>Sorumlu birim: ÇED Birimi<br/>Pozisyon: ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Katkı pozisyonu: İlgili şube müdürü / birim sorumlusu / teknik uzman<br/>Form/kayıt: CKK.FR.018 / EBYS-E-ÇED<br/>Adım çıktısı: Tamlık/eksik belge listesi"]
    N1 --> N2
    N3["P06.3: İlgili belediye dairelerine konu bazlı görüş işi açma<br/>Sorumlu birim: ÇED Birimi<br/>Pozisyon: ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.018 / EBYS-E-ÇED<br/>Adım çıktısı: Görüş dağıtım çizelgesi ve termin"]
    N2 --> N3
    N4["P06.4: Saha/veri incelemesi ve gerekçeli teknik görüş üretme<br/>Sorumlu birim: Görevlendirilen teknik birim<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.018 / EBYS-E-ÇED<br/>Adım çıktısı: Dayanaklı birim görüşü, çekince/koşul"]
    N3 --> N4
    N5["P06.5: Görüşleri birleştirme, gerekiyorsa toplantı/İDK/İDK benzeri oturuma katılımı koordine etme<br/>Sorumlu birim: ÇED Birimi<br/>Pozisyon: ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.018 / EBYS-E-ÇED<br/>Adım çıktısı: Konsolide görüş ve toplantı tutanağı"]
    N4 --> N5
    N6["P06.6: Yetki/hukuk ve imza kontrolü sonrası görüşü gönderme<br/>Sorumlu birim: Şube Müdürü/DB yetki-imza düzenine göre<br/>Pozisyon: Daire Başkanı<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.018 / EBYS-E-ÇED<br/>Adım çıktısı: İmzalı resmî kurum görüşü"]
    N5 --> N6
    N7["P06.7: Ek bilgi, olumsuz görüşe yanıt, nihai karar ve belediye koşullarını izleme<br/>Sorumlu birim: ÇED Birimi<br/>Pozisyon: ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.018 / EBYS-E-ÇED<br/>Adım çıktısı: E-ÇED/EBYS takip kaydı ve görev devri"]
    N6 --> N7
```

### P07 — Çevresel denetim ve yetki devriyle yürütülen izleme
**Süreç sahibi:** Çevre Yönetimi ve Uyum Şube Müdürlüğü – yetki devri/izleme sürecini yürüten birim.
```mermaid
flowchart TB
    N1["P07.1: Şikâyet/programı kaydetme, saha ve konu sınıflama<br/>Sorumlu birim: ÇİYD<br/>Pozisyon: Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.004 / CKK.FR.013 / EBYS-yetki kaydı<br/>Adım çıktısı: Denetim/ihbar dosyası"]
    N2["P07.2: Konu için belediye görevi, yetki devri, protokol ve coğrafi sınırı doğrulama<br/>Sorumlu birim: ÇİYD<br/>Pozisyon: Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.004 / CKK.FR.013 / EBYS-yetki kaydı<br/>Adım çıktısı: Yetki kontrol listesi"]
    N1 --> N2
    N3["P07.3: Yetki yoksa yetkili idareye sevk ve takibi<br/>Sorumlu birim: ÇİYD<br/>Pozisyon: Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.004 / CKK.FR.013 / EBYS-yetki kaydı<br/>Adım çıktısı: Sevk yazısı ve takip tarihi"]
    N2 --> N3
    N4["P07.4: Yetki varsa ekip, yöntem, ölçüm ve güvenlik planı hazırlama<br/>Sorumlu birim: ÇİYD<br/>Pozisyon: Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.004 / CKK.FR.013 / EBYS-yetki kaydı<br/>Adım çıktısı: Denetim görevlendirme ve ölçüm planı"]
    N3 --> N4
    N5["P07.5: Saha denetimi, fotoğraf/tutanak/numune zinciri<br/>Sorumlu birim: ÇİYD<br/>Pozisyon: Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.004 / CKK.FR.013 / EBYS-yetki kaydı<br/>Adım çıktısı: Tutanak ve delil zinciri"]
    N4 --> N5
    N6["P07.6: Bulguyu değerlendirme, düzeltici süre/yaptırım teklifini dayanaklandırma<br/>Sorumlu birim: ÇİYD<br/>Pozisyon: Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Katkı pozisyonu: İlgili şube müdürü / birim sorumlusu / teknik uzman<br/>Form/kayıt: CKK.FR.004 / CKK.FR.013 / EBYS-yetki kaydı<br/>Adım çıktısı: Teknik değerlendirme ve yetkili makama sevk"]
    N5 --> N6
    N7["P07.7: Yetkili kararı/uygunluğu doğrulama, ihbar sahibine bildirme, kapatma<br/>Sorumlu birim: ÇİYD<br/>Pozisyon: Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.004 / CKK.FR.013 / EBYS-yetki kaydı<br/>Adım çıktısı: Sonuç ve kapanış kanıtı"]
    N6 --> N7
```

### P22 — Belediye tesisleri için çevre yönetimi, izin ve uygunluk takibi (önceki süreç envanterinde açık süreç olarak eksikti)
**Süreç sahibi:** Çevre Yönetimi ve Uyum Şube Müdürlüğü – Çevre Yönetimi ve İzinler Birimi.
```mermaid
flowchart TB
    N1["P22.1: Belediyeye ait/işletilen tesis, faaliyet ve izin yükümlülüklerini envantere alma<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.011 / izin-ölçüm-beyan kayıtları<br/>Adım çıktısı: Tesis-faaliyet-izin envanteri"]
    N2["P22.2: Her tesis için çevre izin/lisans, beyan, ölçüm ve yenileme takvimini belirleme<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Form/kayıt: CKK.FR.011 / izin-ölçüm-beyan kayıtları<br/>Adım çıktısı: Tesis bazlı uyum takvimi"]
    N1 --> N2
    N3["P22.3: İzin/lisans başvuru dosyasını ve teknik ekleri hazırlama<br/>Sorumlu birim: İzin sahibi teknik birim<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.011 / izin-ölçüm-beyan kayıtları<br/>Adım çıktısı: Başvuru kontrol listesi"]
    N2 --> N3
    N4["P22.4: Başvuruyu yetkili Çevre İl Müdürlüğü/Bakanlık sistemine iletme ve eksikleri yanıtlama<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.011 / izin-ölçüm-beyan kayıtları<br/>Adım çıktısı: Başvuru/ek bilgi yazışması"]
    N3 --> N4
    N5["P22.5: İzin koşullarını işletme talimatı, izleme ve sözleşme kontrolüne aktarma<br/>Sorumlu birim: Tesis sahibi şube<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.011 / izin-ölçüm-beyan kayıtları<br/>Adım çıktısı: Koşul-işletme eşleme çizelgesi"]
    N4 --> N5
    N6["P22.6: Ölçüm, beyan, atık kayıtları ve süreleri doğrulama<br/>Sorumlu birim: Tesis sahibi şube; mevzuat koordinasyonu ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.011 / izin-ölçüm-beyan kayıtları<br/>Adım çıktısı: Ölçüm/beyan ve uyum kanıtı"]
    N5 --> N6
    N7["P22.7: Sapma, ihlal veya süresi dolan izin için düzeltici iş ve üst yönetim bildirimi<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: Daire Başkanı<br/>Form/kayıt: CKK.FR.011 / izin-ölçüm-beyan kayıtları<br/>Adım çıktısı: Düzeltici faaliyet, yenileme ve kapanış kaydı"]
    N6 --> N7
```

### P23 — Mahalli Çevre Kurulu gündem, karar ve uygulama takibi (önceki envanterde açık süreç olarak eksikti)
**Süreç sahibi:** Çevre Yönetimi ve Uyum Şube Müdürlüğü.
```mermaid
flowchart TB
    N1["P23.1: Daireyi ilgilendiren gündem/karar teklifini ve dayanakları belirleme<br/>Sorumlu birim: Konu sahibi teknik birim<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.012 / EBYS-kurul karar kaydı<br/>Adım çıktısı: Gündem önerisi ve teknik gerekçe"]
    N2["P23.2: Mevzuat, görev yetkisi ve paydaş etkisini inceleme<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.012 / EBYS-kurul karar kaydı<br/>Adım çıktısı: Yetki ve etki notu"]
    N1 --> N2
    N3["P23.3: Büyükşehir görüşünü ve sunum eklerini hazırlama<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.012 / EBYS-kurul karar kaydı<br/>Adım çıktısı: Kurul dosyası ve görüş metni"]
    N2 --> N3
    N4["P23.4: Kurul sekretaryasına resmi iletim, toplantı/katılım ve tutanak takibi<br/>Sorumlu birim: ÇYİ/DB tarafından görevlendirilen temsilci<br/>Pozisyon: Daire Başkanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.012 / EBYS-kurul karar kaydı<br/>Adım çıktısı: Resmî yazı, katılım ve tutanak"]
    N3 --> N4
    N5["P23.5: Kurul kararındaki sorumlu, süre, şart ve belediye görevini ayrıştırma<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İlgili şube müdürü / birim sorumlusu / teknik uzman<br/>Form/kayıt: CKK.FR.012 / EBYS-kurul karar kaydı<br/>Adım çıktısı: Karar yükümlülüğü çizelgesi"]
    N4 --> N5
    N6["P23.6: Kararı ilgili birimlere iş emri olarak dağıtma ve uygulama kanıtı isteme<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili şube müdürü / birim sorumlusu / teknik uzman<br/>Form/kayıt: CKK.FR.012 / EBYS-kurul karar kaydı<br/>Adım çıktısı: Atama, termin ve kanıt"]
    N5 --> N6
    N7["P23.7: Tamamlanma/uyumsuzluğu kurula veya yetkili kuruma bildirme, arşivleme<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: Daire Başkanı<br/>Form/kayıt: CKK.FR.012 / EBYS-kurul karar kaydı<br/>Adım çıktısı: Takip yazısı ve kapalı karar kaydı"]
    N6 --> N7
```

### P08 — Atık planı, karakterizasyon ve kapasite yönetimi
**Süreç sahibi:** Atık Yönetimi Şube Müdürlüğü – Atık Planlama ve Karakterizasyon Birimi.
```mermaid
flowchart TB
    N1["P08.1: Veri sözlüğü, dönem ve kaynak listesi açma<br/>Sorumlu birim: APK<br/>Pozisyon: Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.019 / kantar-laboratuvar kaydı<br/>Adım çıktısı: Veri talep/şema"]
    N2["P08.2: İlçe, kantar, transfer ve tesis verisini toplama, aykırılık sorgulama<br/>Sorumlu birim: APK<br/>Pozisyon: Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Katkı pozisyonu: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Form/kayıt: CKK.FR.019 / kantar-laboratuvar kaydı<br/>Adım çıktısı: Veri doğrulama ve fark listesi"]
    N1 --> N2
    N3["P08.3: Numune/karakterizasyon planlama ve sonuçları değerlendirme<br/>Sorumlu birim: APK<br/>Pozisyon: Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.019 / kantar-laboratuvar kaydı<br/>Adım çıktısı: Numune zinciri ve karakterizasyon raporu"]
    N2 --> N3
    N4["P08.4: Miktar, mevsimsellik, kapasite, risk ve yatırım ihtiyacını hesaplama<br/>Sorumlu birim: APK<br/>Pozisyon: Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Katkı pozisyonu: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Form/kayıt: CKK.FR.019 / kantar-laboratuvar kaydı<br/>Adım çıktısı: Kapasite tahmini"]
    N3 --> N4
    N5["P08.5: Yetki/görev paylaşımını ilçe ve İklim-Sıfır Atık Dairesiyle doğrulama<br/>Sorumlu birim: APK<br/>Pozisyon: Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.019 / kantar-laboratuvar kaydı<br/>Adım çıktısı: Görev ve veri protokolü"]
    N4 --> N5
    N6["P08.6: Plan/hedefi onaya sunma, gerçekleşmeyi izleme<br/>Sorumlu birim: AYŞ Müdürü; veri takibi APK<br/>Pozisyon: İlgili Şube Müdürü<br/>Katkı pozisyonu: Daire Başkanı<br/>Form/kayıt: CKK.FR.019 / kantar-laboratuvar kaydı<br/>Adım çıktısı: Onaylı plan ve dönemsel revizyon"]
    N5 --> N6
```

### P09 — Aktarma istasyonu planlama, proje, yapım ve devreye alma
**Süreç sahibi:** Atık Yönetimi Şube Müdürlüğü – Aktarma İstasyonları ve Lojistik Birimi.
```mermaid
flowchart TB
    N1["P09.1: İlçe ihtiyacı ve yatırım kararını doğrulama<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.020 / proje-izin-kabul kaydı<br/>Adım çıktısı: İhtiyaç/kapasite gerekçesi"]
    N2["P09.2: İlçe ve alternatif uygun alanı belirleme<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.020 / proje-izin-kabul kaydı<br/>Adım çıktısı: Yer ve mülkiyet incelemesi"]
    N1 --> N2
    N3["P09.3: Alan tahsis yazısını isteme, gelen tahsisi kontrol etme<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.020 / proje-izin-kabul kaydı<br/>Adım çıktısı: Tahsis yazısı"]
    N2 --> N3
    N4["P09.4: Proje istemini Etüt ve Projeler/Fen İşlerine iletme ve tasarımı inceleme<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.020 / proje-izin-kabul kaydı<br/>Adım çıktısı: Onaylı teknik proje"]
    N3 --> N4
    N5["P09.5: ÇED/izin ihtiyacını ve kurum onayını tamamlama<br/>Sorumlu birim: ÇYİ/ÇED (izin ve görüş); AİL (proje sahibi)<br/>Pozisyon: ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.020 / proje-izin-kabul kaydı<br/>Adım çıktısı: İzin/karar dosyası"]
    N4 --> N5
    N6["P09.6: Dosya onayı, yatırım bütçesi, ihale ve yapım kontrolü<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.020 / proje-izin-kabul kaydı<br/>Adım çıktısı: Onay, ihale ve saha kontrol kaydı"]
    N5 --> N6
    N7["P09.7: Geçici/kesin kabul, işletme hazırlığı ve tesis devri<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Form/kayıt: CKK.FR.020 / proje-izin-kabul kaydı<br/>Adım çıktısı: Kabul tutanağı ve işletmeye alma izni"]
    N6 --> N7
```

### P10 — Aktarma istasyonu günlük işletme ve sevk
**Süreç sahibi:** Atık Yönetimi Şube Müdürlüğü – Aktarma İstasyonları ve Lojistik Birimi.
```mermaid
flowchart TB
    N1["P10.1: İlçe kabul takvimi ve araç yetkisini doğrulama<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021 / kantar-sevk kaydı<br/>Adım çıktısı: Günlük kabul planı"]
    N2["P10.2: Araç girişi, yük kaynağı/tür ve ilk görsel kontrol<br/>Sorumlu birim: AİL saha operatörü<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021 / kantar-sevk kaydı<br/>Adım çıktısı: Giriş ve uygunsuzluk kaydı"]
    N1 --> N2
    N3["P10.3: Kantar tartımı, boşaltım alanı yönlendirme ve güvenlik<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021 / kantar-sevk kaydı<br/>Adım çıktısı: Kantar fişi ve saha kontrolü"]
    N2 --> N3
    N4["P10.4: Yükü çıkış aracına aktarma, çıkış tartımı/mühür ve hedefe sevk<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021 / kantar-sevk kaydı<br/>Adım çıktısı: Sevk irsaliyesi ve araç bilgisi"]
    N3 --> N4
    N5["P10.5: Giriş-çıkış, hedef tesis kabulü ve tonaj mutabakatı<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021 / kantar-sevk kaydı<br/>Adım çıktısı: Eşleşme raporu"]
    N4 --> N5
    N6["P10.6: Fark, ret, arıza ve duruşu soruşturup düzeltici iş açma<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021 / kantar-sevk kaydı<br/>Adım çıktısı: Olay/bakım kaydı"]
    N5 --> N6
```

### P11 — Düzenli depolama sahası yatırım ve işletme yaşam döngüsü
**Süreç sahibi:** Atık Yönetimi Şube Müdürlüğü – Bertaraf Tesisleri İşletme Birimi.
```mermaid
flowchart TB
    N1["P11.1: Gelecek dönem kapasite ve yeni saha ihtiyacını belirleme<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Form/kayıt: CKK.FR.020 / CKK.FR.021 / CKK.FR.011<br/>Adım çıktısı: Kapasite/yatırım kararı"]
    N2["P11.2: Uygunluk, mülkiyet, plan ve yer seçimini yürütme<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.020 / CKK.FR.021 / CKK.FR.011<br/>Adım çıktısı: Yer seçimi ve kurum görüşü"]
    N1 --> N2
    N3["P11.3: Proje ve çevresel izin dosyasını hazırlama/takip etme<br/>Sorumlu birim: BTİ (proje sahibi); ÇYİ/ÇED (izin koordinasyonu)<br/>Pozisyon: ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.020 / CKK.FR.021 / CKK.FR.011<br/>Adım çıktısı: Onaylı proje ve izin dosyası"]
    N2 --> N3
    N4["P11.4: Yapım ihalesi, saha kontrollüğü ve geçici/kesin kabul<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.020 / CKK.FR.021 / CKK.FR.011<br/>Adım çıktısı: Kontrol, deney ve kabul kayıtları"]
    N3 --> N4
    N5["P11.5: Hücre, kantar, kabul, sızıntı suyu, gaz ve güvenlik operasyonu<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.020 / CKK.FR.021 / CKK.FR.011<br/>Adım çıktısı: Günlük işletme ve çevre kayıtları"]
    N4 --> N5
    N6["P11.6: İzin koşulları ve çevresel izleme sonuçlarını takip etme<br/>Sorumlu birim: ÇYİ/ÇİYD<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Form/kayıt: CKK.FR.020 / CKK.FR.021 / CKK.FR.011<br/>Adım çıktısı: İzleme sonuçları ve uygunsuzluk"]
    N5 --> N6
    N7["P11.7: Kapasite sonu kapanış ve kapanış sonrası izlemeyi yürütme<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.020 / CKK.FR.021 / CKK.FR.011<br/>Adım çıktısı: Onaylı kapanış/izleme dosyası"]
    N6 --> N7
```

### P12 — Tehlikeli olmayan katı atık kabulü ve bertarafı (30.1.2.1)
**Süreç sahibi:** Atık Yönetimi Şube Müdürlüğü – Bertaraf Tesisleri İşletme Birimi.
```mermaid
flowchart TB
    N1["P12.1: Bertaraf talebi ve gerekiyorsa arıtma çamuru analiz raporunu alma<br/>Sorumlu birim: BTİ kabul birimi<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021<br/>Adım çıktısı: Talep ve analiz uygunluk kontrolü"]
    N2["P12.2: Analiz uygun değilse yükü kabul etmeme ve gerekçeyi bildirme<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021<br/>Adım çıktısı: Ret kaydı ve bildirim"]
    N1 --> N2
    N3["P12.3: Uygunsa sözleşme/kabul şartlarını düzenleme<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021<br/>Adım çıktısı: Sözleşme/kabul koşulu"]
    N2 --> N3
    N4["P12.4: Bölgesel aktarma varsa en yakın uygun istasyonu kontrol etme ve küçük araçla tesise nakil<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021<br/>Adım çıktısı: Transfer ve taşıma kaydı"]
    N3 --> N4
    N5["P12.5: Araç giriş kontrolü, atık kabul kriteri ve türünü doğrulama<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021<br/>Adım çıktısı: Giriş/kantar ve kabul kararı"]
    N4 --> N5
    N6["P12.6: Atık türüne göre tehlikesiz sanayi/evsel/organik akışı ayırma; uygunsuz yükü reddetme<br/>Sorumlu birim: BTİ; organikse GKB<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021<br/>Adım çıktısı: Tür ve ret/ayırma kaydı"]
    N5 --> N6
    N7["P12.7: Sanayi atığında makbuz/ücret işlemi; evsel atıkta boşaltma ve iki tartım ile miktar belirleme<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021<br/>Adım çıktısı: Tahsilat/makbuz, brüt-dara-net kantar"]
    N6 --> N7
    N8["P12.8: Organik atığı kompost tesisine yönlendirme, nihai miktar/bertaraf kaydını kapatma<br/>Sorumlu birim: GKB ve BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021<br/>Adım çıktısı: Kompost kabulü ve bertaraf kaydı"]
    N7 --> N8
```

### P13 — Düzensiz döküm sahası tespit ve ıslahı (30.1.3.1)
**Süreç sahibi:** Atık Yönetimi Şube Müdürlüğü – Bertaraf Tesisleri İşletme Birimi.
```mermaid
flowchart TB
    N1["P13.1: İlçelerdeki vahşi depolama alanlarını envantere alma, tespit-kontrol programı kurma<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.004 / CKK.FR.013 / CKK.FR.021<br/>Adım çıktısı: Alan envanteri ve program"]
    N2["P13.2: Saha incelemesi, alan sınırı, atık ve risk tespiti<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Saha Denetimi Birim Sorumlusu / Saha Denetçisi<br/>Form/kayıt: CKK.FR.004 / CKK.FR.013 / CKK.FR.021<br/>Adım çıktısı: Fotoğraflı saha tutanağı"]
    N1 --> N2
    N3["P13.3: Alanı kapatma kararı mı, geçici düzenleme mi gerektiğini belirleme<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.004 / CKK.FR.013 / CKK.FR.021<br/>Adım çıktısı: Teknik karar ve yetki dayanağı"]
    N2 --> N3
    N4["P13.4: Kapatma halinde erişimi kesme; açık alanda geçici düzenleme ve makine/araç temini<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.004 / CKK.FR.013 / CKK.FR.021<br/>Adım çıktısı: Kapatma/geçici çalışma kaydı"]
    N3 --> N4
    N5["P13.5: Düzenleme, atık kaldırma ve gerekiyorsa uygun örtü toprağını belirleme/serme<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.004 / CKK.FR.013 / CKK.FR.021<br/>Adım çıktısı: Metraj ve saha kontrol"]
    N4 --> N5
    N6["P13.6: Gaz bacası ihtiyacını teknik olarak belirleme; gerekiyorsa satın alma ve montaj<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.004 / CKK.FR.013 / CKK.FR.021<br/>Adım çıktısı: Karar, montaj ve kabul kaydı"]
    N5 --> N6
    N7["P13.7: Uyarı levhası/erişim kontrolü, bitiş ve takip planı<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.004 / CKK.FR.013 / CKK.FR.021<br/>Adım çıktısı: Islah kapanış ve izleme kaydı"]
    N6 --> N7
```

### P14 — Kompost tesisi işletimi ve biyogazın değerlendirilmesi
**Süreç sahibi:** Atık Yönetimi Şube Müdürlüğü – Geri Kazanım, Kompost ve Biyogaz Birimi.
```mermaid
flowchart TB
    N1["P14.1: Yeşil atık ve pazar atığını kaynağında/tesiste kabul, tür ve kirletici kontrolü<br/>Sorumlu birim: GKB<br/>Pozisyon: Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.022 / CKK.FR.023 / CKK.FR.005<br/>Adım çıktısı: Girdi ve ret kaydı"]
    N2["P14.2: Ayıklama, parçalama, yığın altı malzeme ve yığın oluşturma<br/>Sorumlu birim: GKB<br/>Pozisyon: Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.022 / CKK.FR.023 / CKK.FR.005<br/>Adım çıktısı: Günlük proses kartı"]
    N1 --> N2
    N3["P14.3: Homojenleştirme, günlük sıcaklık ölçümü, yığın yükseltme/haftalık aktarma<br/>Sorumlu birim: GKB<br/>Pozisyon: Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.022 / CKK.FR.023 / CKK.FR.005<br/>Adım çıktısı: Tarihli sıcaklık/işlem çizelgesi"]
    N2 --> N3
    N4["P14.4: Eleme ve tane boyutu kontrolü; 30 mm üstü malzeme uygun hatta geri döndürme<br/>Sorumlu birim: GKB<br/>Pozisyon: Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.022 / CKK.FR.023 / CKK.FR.005<br/>Adım çıktısı: Elek kontrolü ve yeniden işlem kaydı"]
    N3 --> N4
    N5["P14.5: İkinci aşama yığın, günlük sıcaklık ve haftalık aktarma; 20 mm üstü kontrol<br/>Sorumlu birim: GKB<br/>Pozisyon: Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.022 / CKK.FR.023 / CKK.FR.005<br/>Adım çıktısı: Olgunlaşma ve kalite kayıtları"]
    N4 --> N5
    N6["P14.6: Uygun ürünü kompost gübresi olarak kaydetme; kalıntı/uygunsuzluğu uygun bertarafa yönlendirme<br/>Sorumlu birim: GKB<br/>Pozisyon: Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Katkı pozisyonu: Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Form/kayıt: CKK.FR.022 / CKK.FR.023 / CKK.FR.005<br/>Adım çıktısı: Ürün kalite/çıktı miktarı ve sevk"]
    N5 --> N6
    N7["P14.7: Depo biyogazını sözleşmeye uygun toplama ve tesise transfer<br/>Sorumlu birim: BTİ (saha gazı); yüklenici işletme<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.022 / CKK.FR.023 / CKK.FR.005<br/>Adım çıktısı: Ölçüm ve sözleşme kaydı"]
    N6 --> N7
    N8["P14.8: Elektrik üretimi ve ulusal şebekeye verme; aylık üretim miktarını ölçme<br/>Sorumlu birim: Yüklenici<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.022 / CKK.FR.023 / CKK.FR.005<br/>Adım çıktısı: Sayaç ve üretim raporu"]
    N7 --> N8
    N9["P14.9: Aylık miktar/tahakkuku hesaplayıp Mali Hizmetlere bildirme; firmaya bildirim ve mutabakat<br/>Sorumlu birim: BTİ/ilgili sözleşme yöneticisi<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.022 / CKK.FR.023 / CKK.FR.005<br/>Adım çıktısı: Tahakkuk, gelir ve mutabakat kaydı"]
    N8 --> N9
```

### P15 — Tıbbi atık talep, toplama, sterilizasyon ve bertaraf (30.1.2.2)
**Süreç sahibi:** Atık Yönetimi Şube Müdürlüğü – Tıbbi Atık Hizmetleri Birimi.
```mermaid
flowchart TB
    N1["P15.1: Sağlık kuruluşu/üreticiden hizmet talebini ve üretici bilgilerini alma<br/>Sorumlu birim: TAH<br/>Pozisyon: Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.006 / lisanslı taşıma-sterilizasyon kaydı<br/>Adım çıktısı: Üretici ve talep kaydı"]
    N2["P15.2: Kurum, yüklenici ve idare sözleşmesini kurma; ücret/hizmet koşulunu tanımlama<br/>Sorumlu birim: TAH<br/>Pozisyon: Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.006 / lisanslı taşıma-sterilizasyon kaydı<br/>Adım çıktısı: İmzalı sözleşme"]
    N1 --> N2
    N3["P15.3: Toplama talebini atık toplama planına alma ve lisanslı araç/rota planı yapma<br/>Sorumlu birim: TAH<br/>Pozisyon: Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.006 / lisanslı taşıma-sterilizasyon kaydı<br/>Adım çıktısı: Takvim ve araç/lisans kontrolü"]
    N2 --> N3
    N4["P15.4: Üreticiden atığı alma; uygun ambalaj, ayırma ve taşınabilirlik kriterini kontrol etme<br/>Sorumlu birim: Yüklenici (operasyon); TAH (hizmet kontrolü)<br/>Pozisyon: Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.006 / lisanslı taşıma-sterilizasyon kaydı<br/>Adım çıktısı: Teslim/uygunluk fişi"]
    N3 --> N4
    N5["P15.5: Uygun değilse kabul etmeme; üreticinin taşınabilir koşula getirmesini isteyip tekrar kontrol etme<br/>Sorumlu birim: TAH<br/>Pozisyon: Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.006 / lisanslı taşıma-sterilizasyon kaydı<br/>Adım çıktısı: Ret/düzeltme kaydı"]
    N4 --> N5
    N6["P15.6: Lisanslı araçla lisanslı sterilizasyon tesisine taşıma ve teslim<br/>Sorumlu birim: Yüklenici; TAH izler<br/>Pozisyon: Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.006 / lisanslı taşıma-sterilizasyon kaydı<br/>Adım çıktısı: Taşıma ve tartım zinciri"]
    N5 --> N6
    N7["P15.7: Sterilizasyon, etkinlik doğrulama ve uygun değilse tekrar işlem<br/>Sorumlu birim: Lisanslı tesis; TAH doğrular<br/>Pozisyon: Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.006 / lisanslı taşıma-sterilizasyon kaydı<br/>Adım çıktısı: Sterilizasyon doğrulama"]
    N6 --> N7
    N8["P15.8: Uygun işlem sonrası kalıntıyı P12 tehlikesiz katı atık bertaraf akışına bağlama<br/>Sorumlu birim: TAH ve BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.006 / lisanslı taşıma-sterilizasyon kaydı<br/>Adım çıktısı: Bertaraf kabul ve çevrim içi kayıt"]
    N7 --> N8
    N9["P15.9: Dönemsel tonaj, fatura, hizmet ve uygunsuzluk mutabakatı<br/>Sorumlu birim: TAH<br/>Pozisyon: Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.006 / lisanslı taşıma-sterilizasyon kaydı<br/>Adım çıktısı: Mutabakat ve hizmet raporu"]
    N8 --> N9
```

### P16 — Vektörle mücadele ve biyosidal uygulama (30.1.5)
**Süreç sahibi:** Atık Yönetimi Şube Müdürlüğü – Vektörle Mücadele ve Biyosidal Uygulama Birimi.
```mermaid
flowchart TB
    N1["P16.1: Belediye mülkiyetindeki bina, lojman ve sosyal tesis listesini güncel alma<br/>Sorumlu birim: VM<br/>Pozisyon: Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.007 / uygulayıcı-ürün saha kaydı<br/>Adım çıktısı: Tesis listesi"]
    N2["P16.2: Mevsimsel ihtiyaç ve dairelerden gelen talebi kayda alma<br/>Sorumlu birim: VM<br/>Pozisyon: Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.007 / uygulayıcı-ürün saha kaydı<br/>Adım çıktısı: Talep/öncelik listesi"]
    N1 --> N2
    N3["P16.3: Aylık ilaçlama/dezenfeksiyon programını hazırlama ve uygunluk kontrolü<br/>Sorumlu birim: VM<br/>Pozisyon: Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.007 / uygulayıcı-ürün saha kaydı<br/>Adım çıktısı: Onaylı aylık program"]
    N2 --> N3
    N4["P16.4: Ürün, ekip, uygulayıcı yeterliliği, doz/etiket, kişisel koruyucu donanım ve saha bildirimi kontrolü<br/>Sorumlu birim: VM<br/>Pozisyon: Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.007 / uygulayıcı-ürün saha kaydı<br/>Adım çıktısı: Uygulama öncesi kontrol listesi"]
    N3 --> N4
    N5["P16.5: Program/talebi uygulama sırasına alma ve saha erişimini koordine etme<br/>Sorumlu birim: VM<br/>Pozisyon: Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.007 / uygulayıcı-ürün saha kaydı<br/>Adım çıktısı: Günlük iş emri"]
    N4 --> N5
    N6["P16.6: İlaçlama/dezenfeksiyon uygulamasını yürütme<br/>Sorumlu birim: VM<br/>Pozisyon: Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.007 / uygulayıcı-ürün saha kaydı<br/>Adım çıktısı: Uygulama kaydı"]
    N5 --> N6
    N7["P16.7: İlgili formu doldurma; olağanüstü hallerde değişikliği belirtme<br/>Sorumlu birim: VM<br/>Pozisyon: Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.007 / uygulayıcı-ürün saha kaydı<br/>Adım çıktısı: Form, lokasyon, tarih, ürün/miktar, ekip"]
    N6 --> N7
    N8["P16.8: Etkinlik, tekrar ihtiyacı, olay ve sezon verisini değerlendirme<br/>Sorumlu birim: VM<br/>Pozisyon: Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.007 / uygulayıcı-ürün saha kaydı<br/>Adım çıktısı: Sonuç ve yeni program"]
    N7 --> N8
```

### P17 — Hafriyat izni, taşıma, saha kontrolü ve geri kazanım
**Süreç sahibi:** Hafriyat Yönetimi Şube Müdürlüğü.
```mermaid
flowchart TB
    N1["P17.1: Başvuru/proje, tahmini hafriyat ve döküm/geri kazanım noktasını kaydetme<br/>Sorumlu birim: HİBS<br/>Pozisyon: Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.008 / CKK.FR.004 / CKK.FR.013 / HYBS<br/>Adım çıktısı: Başvuru dosyası"]
    N2["P17.2: Yetki, izin şartı, taşıyıcı/araç ve saha kapasitesini doğrulama<br/>Sorumlu birim: HİBS<br/>Pozisyon: Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Katkı pozisyonu: Geri Kazanım ve Depolama Sahaları Birim Sorumlusu / Teknik Görevli<br/>Form/kayıt: CKK.FR.008 / CKK.FR.004 / CKK.FR.013 / HYBS<br/>Adım çıktısı: İzin kontrol listesi"]
    N1 --> N2
    N3["P17.3: İzni ve HYBS/elektronik takip parametrelerini oluşturma<br/>Sorumlu birim: HİBS<br/>Pozisyon: Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.008 / CKK.FR.004 / CKK.FR.013 / HYBS<br/>Adım çıktısı: İzin ve sistem kaydı"]
    N2 --> N3
    N4["P17.4: Rota/taşıma sırasında saha ve kaçak döküm denetimi<br/>Sorumlu birim: Saha Denetimi ve Kaçak Dökümle Mücadele Birimi<br/>Pozisyon: Saha Denetimi Birim Sorumlusu / Saha Denetçisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.008 / CKK.FR.004 / CKK.FR.013 / HYBS<br/>Adım çıktısı: Denetim tutanağı/fotoğraf"]
    N3 --> N4
    N5["P17.5: Tesiste kabul, kantar ve uygun geri kazanım/depolama<br/>Sorumlu birim: GDS<br/>Pozisyon: Geri Kazanım ve Depolama Sahaları Birim Sorumlusu / Teknik Görevli<br/>Katkı pozisyonu: Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Form/kayıt: CKK.FR.008 / CKK.FR.004 / CKK.FR.013 / HYBS<br/>Adım çıktısı: Teslim/kantar ve kapasite kaydı"]
    N4 --> N5
    N6["P17.6: İzin-taşıma-teslim kayıtlarını eşleştirme; farkta inceleme açma<br/>Sorumlu birim: HİBS<br/>Pozisyon: Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Katkı pozisyonu: Saha Denetimi Birim Sorumlusu / Saha Denetçisi<br/>Form/kayıt: CKK.FR.008 / CKK.FR.004 / CKK.FR.013 / HYBS<br/>Adım çıktısı: HYBS mutabakat raporu"]
    N5 --> N6
    N7["P17.7: Kaçak döküm veya ihlalde yetkili idari işlem için dosya hazırlama/sevk<br/>Sorumlu birim: Saha Denetimi<br/>Pozisyon: Saha Denetimi Birim Sorumlusu / Saha Denetçisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.008 / CKK.FR.004 / CKK.FR.013 / HYBS<br/>Adım çıktısı: Delil dosyası ve sevk/işlem takibi"]
    N6 --> N7
    N8["P17.8: Dönem raporu, sahaların kapasite ve rehabilitasyon ihtiyacını güncelleme<br/>Sorumlu birim: GDS ve HİBS<br/>Pozisyon: Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.008 / CKK.FR.004 / CKK.FR.013 / HYBS<br/>Adım çıktısı: Faaliyet/kapasite raporu"]
    N7 --> N8
```

### P18 — Cadde ve bulvar temizliği, kontrol ve hakediş (30.1.1)
**Süreç sahibi:** Cadde ve Bulvar Temizlik Şube Müdürlüğü.
```mermaid
flowchart TB
    N1["P18.1: Vatandaş talebi, etkinlik temizliği veya rutin program ihtiyacını kaydetme<br/>Sorumlu birim: SMÇVB (başvuru/süre takibi)<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.001 / CKK.FR.009 / CKK.FR.010; ortak yol çalışmasında CKK.FR.002 ve D37.FR.099/.101<br/>Adım çıktısı: Talep/etkinlik kaydı"]
    N2["P18.2: Yolun Büyükşehir sorumluluğunda ve kapsamda olup olmadığını doğrulama<br/>Sorumlu birim: SPT<br/>Pozisyon: Saha Programlama Birim Sorumlusu / Rota Planlama Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.001 / CKK.FR.009 / CKK.FR.010; ortak yol çalışmasında CKK.FR.002 ve D37.FR.099/.101<br/>Adım çıktısı: Güzergâh/yetki doğrulaması"]
    N1 --> N2
    N3["P18.3: Saha incelemesi ve güzergâh, iş türü, sıklık belirleme<br/>Sorumlu birim: AMSK<br/>Pozisyon: Araç-Makine ve Saha Kontrol Birim Sorumlusu / Saha Kontrol Görevlisi<br/>Katkı pozisyonu: Saha Programlama Birim Sorumlusu / Rota Planlama Uzmanı<br/>Form/kayıt: CKK.FR.001 / CKK.FR.009 / CKK.FR.010; ortak yol çalışmasında CKK.FR.002 ve D37.FR.099/.101<br/>Adım çıktısı: Saha kontrol formu"]
    N2 --> N3
    N4["P18.4: İş programı ve rutin/etkinlik planı hazırlayıp uygunluk kontrolü<br/>Sorumlu birim: SPT<br/>Pozisyon: Saha Programlama Birim Sorumlusu / Rota Planlama Uzmanı<br/>Katkı pozisyonu: Araç-Makine ve Saha Kontrol Birim Sorumlusu / Saha Kontrol Görevlisi<br/>Form/kayıt: CKK.FR.001 / CKK.FR.009 / CKK.FR.010; ortak yol çalışmasında CKK.FR.002 ve D37.FR.099/.101<br/>Adım çıktısı: Onaylı plan; uygunsuzsa revizyon"]
    N3 --> N4
    N5["P18.5: Temizlik hizmetini PERAŞ/yüklenici veya ekip aracılığıyla plana göre yürütme<br/>Sorumlu birim: SPT (operasyon sahibi)<br/>Pozisyon: Saha Programlama Birim Sorumlusu / Rota Planlama Uzmanı<br/>Katkı pozisyonu: Araç-Makine ve Saha Kontrol Birim Sorumlusu / Saha Kontrol Görevlisi<br/>Form/kayıt: CKK.FR.001 / CKK.FR.009 / CKK.FR.010; ortak yol çalışmasında CKK.FR.002 ve D37.FR.099/.101<br/>Adım çıktısı: Günlük ekip/araç/güzergâh çizelgesi"]
    N4 --> N5
    N6["P18.6: Yapılan işi sahada inceleme; yeterli değilse tekrar temizlik emri açma<br/>Sorumlu birim: AMSK<br/>Pozisyon: Araç-Makine ve Saha Kontrol Birim Sorumlusu / Saha Kontrol Görevlisi<br/>Katkı pozisyonu: Saha Programlama Birim Sorumlusu / Rota Planlama Uzmanı<br/>Form/kayıt: CKK.FR.001 / CKK.FR.009 / CKK.FR.010; ortak yol çalışmasında CKK.FR.002 ve D37.FR.099/.101<br/>Adım çıktısı: Saha kabul/tekrar iş kaydı"]
    N5 --> N6
    N7["P18.7: Hakediş miktarını ve gerçekleşme kanıtını hazırlama<br/>Sorumlu birim: SPT<br/>Pozisyon: Saha Programlama Birim Sorumlusu / Rota Planlama Uzmanı<br/>Katkı pozisyonu: Araç-Makine ve Saha Kontrol Birim Sorumlusu / Saha Kontrol Görevlisi<br/>Form/kayıt: CKK.FR.001 / CKK.FR.009 / CKK.FR.010; ortak yol çalışmasında CKK.FR.002 ve D37.FR.099/.101<br/>Adım çıktısı: Hakediş eki, fotoğraf/çizelge"]
    N6 --> N7
    N8["P18.8: Hakediş inceleme süreci 33.2.2.1 kapsamında doğrulama ve imza<br/>Sorumlu birim: Yetkili hakediş kontrol/komisyonu; CBTŞ Müdürü<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: Araç-Makine ve Saha Kontrol Birim Sorumlusu / Saha Kontrol Görevlisi<br/>Form/kayıt: CKK.FR.001 / CKK.FR.009 / CKK.FR.010; ortak yol çalışmasında CKK.FR.002 ve D37.FR.099/.101<br/>Adım çıktısı: İnceleme ve imzalı hakediş"]
    N7 --> N8
    N9["P18.9: Ödeme dosyasını Mali Hizmetler Dairesine gönderme ve kayıt kapatma<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.001 / CKK.FR.009 / CKK.FR.010; ortak yol çalışmasında CKK.FR.002 ve D37.FR.099/.101<br/>Adım çıktısı: EBYS gönderi ve ödeme dosyası"]
    N8 --> N9
```

### P19 — Çevresel eğitim ve bilgilendirme materyali
**Süreç sahibi:** İçerik sahibi teknik birim; koordinasyon İMİŞ/İnsan Kaynakları.
```mermaid
flowchart TB
    N1["P19.1: Eğitim/iletişim ihtiyacını ve hedef grubu tanımlama<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.014 / katılım-geribildirim kaydı<br/>Adım çıktısı: İhtiyaç/etkinlik önerisi"]
    N2["P19.2: İçeriği teknik doğruluk ve görev sınırları açısından hazırlama<br/>Sorumlu birim: Konu sahibi teknik birim<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.014 / katılım-geribildirim kaydı<br/>Adım çıktısı: İçerik taslağı"]
    N1 --> N2
    N3["P19.3: Materyal ihtiyacı, teknik şartname ve tasarım gereğini belirleme<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.014 / katılım-geribildirim kaydı<br/>Adım çıktısı: Materyal planı"]
    N2 --> N3
    N4["P19.4: Tasarım/temin akışını başlatma ve taslak onayı<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.014 / katılım-geribildirim kaydı<br/>Adım çıktısı: Prova ve temin kaydı"]
    N3 --> N4
    N5["P19.5: Materyal teslimi ve teknik kabul<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.014 / katılım-geribildirim kaydı<br/>Adım çıktısı: Teslim/kabul formu"]
    N4 --> N5
    N6["P19.6: Eğitim/etkinlik gerçekleştirme, katılım ve geri bildirim alma<br/>Sorumlu birim: ÇYİ veya ilgili teknik birim<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.014 / katılım-geribildirim kaydı<br/>Adım çıktısı: Etkinlik ve katılım kaydı"]
    N5 --> N6
    N7["P19.7: Etkiyi değerlendirme ve materyal revizyonu<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.014 / katılım-geribildirim kaydı<br/>Adım çıktısı: Değerlendirme ve revizyon kaydı"]
    N6 --> N7
```

### P20 — Çevresel olay, tesis arızası ve hizmet sürekliliği
**Süreç sahibi:** Olayın konusu olan teknik şube; genel koordinasyon Daire Başkanı.
```mermaid
flowchart TB
    N1["P20.1: İhbar/alarmı kayda alma ve tehlike sınıflama<br/>Sorumlu birim: Olayın gerçekleştiği tesis/saha birimi<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.003 (trafik olayı) / CKK.FR.004 / CKK.FR.013 / EBYS<br/>Adım çıktısı: Olay numarası ve risk seviyesi"]
    N2["P20.2: İnsan/çevre güvenliği için alanı izole etme ve acil kurum çağrısı<br/>Sorumlu birim: Olay yeri teknik birimi<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.003 (trafik olayı) / CKK.FR.004 / CKK.FR.013 / EBYS<br/>Adım çıktısı: İlk müdahale ve çağrı kaydı"]
    N1 --> N2
    N3["P20.3: Kaynağı durdurma, çevresel yayılımı sınırlama ve numune/kayıt alma<br/>Sorumlu birim: İlgili uzman birim (BTİ/GKB/AİL/TAH/VM/CBTŞ/HYŞ/ÇYUB)<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.003 (trafik olayı) / CKK.FR.004 / CKK.FR.013 / EBYS<br/>Adım çıktısı: Teknik müdahale ve delil/numune zinciri"]
    N2 --> N3
    N4["P20.4: Yetkili idare ve üst yönetime bildirim; hizmet alternatifini devreye alma<br/>Sorumlu birim: ÇYİ/ÇİYD koordinasyonu; DB<br/>Pozisyon: Daire Başkanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.003 (trafik olayı) / CKK.FR.004 / CKK.FR.013 / EBYS<br/>Adım çıktısı: Bildirim ve süreklilik planı"]
    N3 --> N4
    N5["P20.5: Kök neden, hasar, yükümlülük ve düzeltici faaliyeti belirleme<br/>Sorumlu birim: Olay sahibi şube<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.003 (trafik olayı) / CKK.FR.004 / CKK.FR.013 / EBYS<br/>Adım çıktısı: Olay raporu ve aksiyon listesi"]
    N4 --> N5
    N6["P20.6: Güvenli hizmete dönüşü kontrol etme ve olayı kapatma<br/>Sorumlu birim: Olay sahibi şube müdürü<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: Daire Başkanı<br/>Form/kayıt: CKK.FR.003 (trafik olayı) / CKK.FR.004 / CKK.FR.013 / EBYS<br/>Adım çıktısı: Yeniden başlatma onayı ve kapanış"]
    N5 --> N6
```

### P21 — Performans, veri kalitesi ve sürekli iyileştirme
**Süreç sahibi:** Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi.
```mermaid
flowchart TB
    N1["P21.1: Süreç göstergesi ve veri tanımını oluşturma<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: KPI sözlüğü"]
    N2["P21.2: Aylık süreç verisi, kanıt ve dış kurum beklemesini toplama<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Aylık veri seti"]
    N1 --> N2
    N3["P21.3: Tutarlılık, eksik kayıt ve tekrar iş analizi<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Veri kalite kontrolü"]
    N2 --> N3
    N4["P21.4: Süre, maliyet, hacim, kapasite ve şikâyet göstergelerini hesaplama<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Performans panosu"]
    N3 --> N4
    N5["P21.5: Kök neden ve düzeltici iş sahibi/tarihini belirleme<br/>Sorumlu birim: Süreç sahibi şube müdürü<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: Daire Başkanı<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Terminli iyileştirme kaydı"]
    N4 --> N5
    N6["P21.6: Kapanış kanıtı, hedef revizyonu ve raporlama<br/>Sorumlu birim: DB<br/>Pozisyon: Daire Başkanı<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Dönem raporu ve karar"]
    N5 --> N6
    N7["P21.7: Alt süreç<br/>Sorumlu birim: Süreç yürütücüsü<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Yetkili karar veya onay"]
    N6 --> N7
    N8["P21.8: ID-01 Satın alma dosyası<br/>Sorumlu birim: İMİŞ satın alma koordinasyonu<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili şube müdürü / birim sorumlusu / teknik uzman<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Harcama yetkilisi, ihale/satın alma yetkilisi ve komisyon (görevine göre)"]
    N7 --> N8
    N9["P21.9: ID-02 Sözleşme, hakediş ve ödeme dosyası<br/>Sorumlu birim: İMİŞ sözleşme ve ödeme evrak takibi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Muayene-kabul/hakediş komisyonu; harcama yetkilisi; ödeme Mali Hizmetler"]
    N8 --> N9
    N10["P21.10: ID-03 Bütçe, performans ve faaliyet raporu<br/>Sorumlu birim: İMİŞ konsolidasyon<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Daire Başkanı ve yetkili üst mali/stratejik makamlar"]
    N9 --> N10
    N11["P21.11: ID-04 EBYS, evrak ve arşiv<br/>Sorumlu birim: İMİŞ kayıt ve süre takibi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Yetkili imza makamı"]
    N10 --> N11
    N12["P21.12: ID-05 Taşınır ve zimmet<br/>Sorumlu birim: İMİŞ taşınır kayıt yetkilisi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili şube müdürü / birim sorumlusu / teknik uzman<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Taşınır mevzuatına göre yetkili kişiler"]
    N11 --> N12
    N13["P21.13: ID-06 Kontrollü doküman revizyonu<br/>Sorumlu birim: İMİŞ sürüm ve dağıtım kaydı<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Mevzuat ve imza/onay düzenine göre yetkili makam"]
    N12 --> N13
    N14["P21.14: ID-07 Daire aracı görevi<br/>Sorumlu birim: İMİŞ talep ve görev emri takibi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili şube müdürü / birim sorumlusu / teknik uzman<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: Yetkili amir ve araç tahsis yetkilisi"]
    N13 --> N14
```

### ID-01 — Satın alma ihtiyacı ve dosya hazırlığı
**Süreç sahibi:** İdari ve Mali İşler Şefliği – Satın Alma Dosyası Koordinasyonu.
**Not:** Teknik/kanuni karar, harcama ve ödeme yetkileri ilgili yetkili makam ve komisyonlarda kalır.
```mermaid
flowchart TB
    N1["ID-01.1: Talep sahibi teknik birim<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: Süreç kartındaki ilgili CKK.FR formu ve resmî EBYS/EKAP/TİF/taşıt sistemi kaydı<br/>Adım çıktısı: EBYS/sistem kaydı"]
    N2["ID-01.2: Talep sahibi teknik birim<br/>Sorumlu birim: İlgili saha/tesis birimi<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: Süreç kartındaki ilgili CKK.FR formu ve resmî EBYS/EKAP/TİF/taşıt sistemi kaydı<br/>Adım çıktısı: EBYS/sistem kaydı"]
    N1 --> N2
    N3["ID-01.3: İMİŞ bütçe rolü<br/>Sorumlu birim: Mali Hizmetler; SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: Süreç kartındaki ilgili CKK.FR formu ve resmî EBYS/EKAP/TİF/taşıt sistemi kaydı<br/>Adım çıktısı: EBYS/sistem kaydı"]
    N2 --> N3
    N4["ID-01.4: İMİŞ satın alma koordinatörü<br/>Sorumlu birim: Hukuk ve yetkili satın alma birimi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: Süreç kartındaki ilgili CKK.FR formu ve resmî EBYS/EKAP/TİF/taşıt sistemi kaydı<br/>Adım çıktısı: EBYS/sistem kaydı"]
    N3 --> N4
    N5["ID-01.5: İMİŞ<br/>Sorumlu birim: Talep sahibi teknik birim<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: Süreç kartındaki ilgili CKK.FR formu ve resmî EBYS/EKAP/TİF/taşıt sistemi kaydı<br/>Adım çıktısı: EBYS/sistem kaydı"]
    N4 --> N5
    N6["ID-01.6: İMİŞ<br/>Sorumlu birim: Yetkili satın alma birimi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: Süreç kartındaki ilgili CKK.FR formu ve resmî EBYS/EKAP/TİF/taşıt sistemi kaydı<br/>Adım çıktısı: EBYS/sistem kaydı"]
    N5 --> N6
    N7["ID-01.7: Yetkili satın alma birimi/komisyon<br/>Sorumlu birim: Talep sahibi teknik şube teknik açıklama sunar<br/>Pozisyon: İlgili şube müdürü / birim sorumlusu / teknik uzman<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: Süreç kartındaki ilgili CKK.FR formu ve resmî EBYS/EKAP/TİF/taşıt sistemi kaydı<br/>Adım çıktısı: EBYS/sistem kaydı"]
    N6 --> N7
    N8["ID-01.8: Yetkili imza/satın alma makamı<br/>Sorumlu birim: İMİŞ; talep sahibi şube<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: Süreç kartındaki ilgili CKK.FR formu ve resmî EBYS/EKAP/TİF/taşıt sistemi kaydı<br/>Adım çıktısı: EBYS/sistem kaydı"]
    N7 --> N8
```

### ID-02 — Sözleşme, gerçekleşme, hakediş ve ödeme dosyası
**Süreç sahibi:** İdari ve Mali İşler Şefliği – Sözleşme ve Hakediş Dosyası Takibi.
**Not:** Teknik/kanuni karar, harcama ve ödeme yetkileri ilgili yetkili makam ve komisyonlarda kalır.
```mermaid
flowchart TB
    N1["ID-02.1: İMİŞ sözleşme takip rolü<br/>Sorumlu birim: Yetkili satın alma birimi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: Süreç kartındaki ilgili CKK.FR formu ve resmî EBYS/EKAP/TİF/taşıt sistemi kaydı<br/>Adım çıktısı: EBYS/sistem kaydı"]
    N2["ID-02.2: Sözleşme sahibi teknik şube<br/>Sorumlu birim: Yüklenici; İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: Süreç kartındaki ilgili CKK.FR formu ve resmî EBYS/EKAP/TİF/taşıt sistemi kaydı<br/>Adım çıktısı: EBYS/sistem kaydı"]
    N1 --> N2
    N3["ID-02.3: Görevlendirilmiş kontrol teşkilatı/teknik şube<br/>Sorumlu birim: İMİŞ sözleşme referansı<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: Süreç kartındaki ilgili CKK.FR formu ve resmî EBYS/EKAP/TİF/taşıt sistemi kaydı<br/>Adım çıktısı: EBYS/sistem kaydı"]
    N2 --> N3
    N4["ID-02.4: Teknik şube ve yetkili kontrol görevlisi<br/>Sorumlu birim: İMİŞ termin takibi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: Süreç kartındaki ilgili CKK.FR formu ve resmî EBYS/EKAP/TİF/taşıt sistemi kaydı<br/>Adım çıktısı: EBYS/sistem kaydı"]
    N3 --> N4
    N5["ID-02.5: Yetkili kontrol/hakediş/muayene-kabul komisyonu<br/>Sorumlu birim: Teknik şube<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: Süreç kartındaki ilgili CKK.FR formu ve resmî EBYS/EKAP/TİF/taşıt sistemi kaydı<br/>Adım çıktısı: EBYS/sistem kaydı"]
    N4 --> N5
    N6["ID-02.6: İMİŞ ödeme dosyası rolü<br/>Sorumlu birim: Yetkili birimler<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: Süreç kartındaki ilgili CKK.FR formu ve resmî EBYS/EKAP/TİF/taşıt sistemi kaydı<br/>Adım çıktısı: EBYS/sistem kaydı"]
    N5 --> N6
    N7["ID-02.7: İMİŞ<br/>Sorumlu birim: Harcama yetkilisi; Mali Hizmetler<br/>Pozisyon: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü<br/>Form/kayıt: Süreç kartındaki ilgili CKK.FR formu ve resmî EBYS/EKAP/TİF/taşıt sistemi kaydı<br/>Adım çıktısı: EBYS/sistem kaydı"]
    N6 --> N7
    N8["ID-02.8: İMİŞ sözleşme rolü<br/>Sorumlu birim: Teknik şube, yetkili satın alma/Mali Hizmetler<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü<br/>Katkı pozisyonu: İlgili birim sorumlusu ve görevlendirilen teknik uzman/teknik görevli<br/>Form/kayıt: Süreç kartındaki ilgili CKK.FR formu ve resmî EBYS/EKAP/TİF/taşıt sistemi kaydı<br/>Adım çıktısı: EBYS/sistem kaydı"]
    N7 --> N8
```

### Okuma ve yetki notları

- Form kodları 04 Formlar klasöründeki taslak referans kodlarıdır; resmî yayımdan önce D30.FR/QDMS mükerrerlik kontrolü yapılmalıdır.
- Pozisyonlar 05 Organizasyon Görev Tanımları klasöründeki işlevsel profillere dayanır; kişi, kadro sayısı veya imza yetkisi ataması değildir.
- Dış kurum/daire katkısı, ilgili pozisyonun kendi görev alanındaki bilgi, görüş, saha desteği veya kararı ifade eder. Yetkili idarenin izin ve karar yetkisi saklıdır.
- P16 vektör uygulaması Çevre Koruma ve Kontrol Dairesinde kalır; klinik ve veteriner sağlık hizmetleri Veteriner İşleri Dairesi kapsamındadır.


## 14. İdari ve mali işler alt süreçlerinin adım bazlı diyagramları

Aşağıdaki ID-03–ID-07 diyagramları, ID-01 ve ID-02 ile aynı gösterim standardını kullanır. Form/kayıt kutusu doğrudan ilgili süreç kartındaki adım kaydını gösterir.

### ID-03 — Bütçe, performans programı ve faaliyet raporu
**Süreç sahibi:** İdari ve Mali İşler Şefliği – Bütçe ve Performans.
**Not:** Harcama, teknik kabul, imza ve ödeme yetkileri mevzuata göre yetkili makam ve komisyonlarda kalır.
```mermaid
flowchart TB
    N1["ID-03.1: Bütçe ve raporlama takvimini duyurma<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: EBYS takvim ve şablon sürümü"]
    N2["ID-03.2: Hedef, faaliyet, bütçe ve KPI verisini hazırlama<br/>Sorumlu birim: Her teknik şube/birim<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.015; veri kaynağı/referans"]
    N1 --> N2
    N3["ID-03.3: Verinin tamlık/tutarlılık ve teknik sahip teyidini alma<br/>Sorumlu birim: İMİŞ ve SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Eksik veri listesi; teknik birim teyidi"]
    N2 --> N3
    N4["ID-03.4: Şube taslaklarını konsolide etme ve geçmiş dönemle karşılaştırma<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Konsolide taslak ve varsayımlar"]
    N3 --> N4
    N5["ID-03.5: Kaynak, öncelik ve bütçe uyumunu değerlendirme<br/>Sorumlu birim: Daire Başkanı; Mali Hizmetler/Strateji Geliştirme ile<br/>Pozisyon: Daire Başkanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Üst yönetime sunuş kaydı"]
    N4 --> N5
    N6["ID-03.6: Yetkili takvime göre dosyayı gönderme<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: EBYS ve bütçe sistemi kaydı"]
    N5 --> N6
    N7["ID-03.7: Dönemsel gerçekleşme, sapma ve düzeltici işi izleme<br/>Sorumlu birim: Veri sahibi teknik şube; konsolidasyon İMİŞ/SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Sorumlu, termin ve kapanış kanıtı"]
    N6 --> N7
    N8["ID-03.8: Faaliyet raporu girdisini konsolide etme<br/>Sorumlu birim: İMİŞ ve SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Yıl sonu rapor kayıtları"]
    N7 --> N8
```

### ID-04 — EBYS, evrak süresi ve arşiv
**Süreç sahibi:** İdari ve Mali İşler Şefliği – EBYS/Evrak ve Arşiv.
**Not:** Harcama, teknik kabul, imza ve ödeme yetkileri mevzuata göre yetkili makam ve komisyonlarda kalır.
```mermaid
flowchart TB
    N1["ID-04.1: Gelen/giden evrakı EBYS'de kaydetme ve sınıflandırma<br/>Sorumlu birim: Yazı İşleri/EBYS yetkili kullanıcı; dairede İMİŞ koordinasyonu<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: EBYS kayıt no; erişim ve dosya planı"]
    N2["ID-04.2: Konu, süre ve görev alanını belirleme<br/>Sorumlu birim: İMİŞ ile konu sahibi birim<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Süre, sorumlu ve eskalasyon tarihi"]
    N1 --> N2
    N3["ID-04.3: Teknik/hukuki görüş veya cevap taslağı isteme<br/>Sorumlu birim: İMİŞ havale kaydı; içerik sahibi ilgili birim<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: EBYS havale ve görüş terminleri"]
    N2 --> N3
    N4["ID-04.4: Görüşleri birleştirme ve taslağı kontrol etme<br/>Sorumlu birim: Konu sahibi teknik birim; gerektiğinde Hukuk<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Teknik dayanak ve görüş kaydı"]
    N3 --> N4
    N5["ID-04.5: Yetkili makam kontrolü ve e-imza<br/>Sorumlu birim: Yetkili imza makamı<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: EBYS onay/elektronik imza"]
    N4 --> N5
    N6["ID-04.6: Giden yazı, tebliğ ve ekleri kaydetme<br/>Sorumlu birim: İMİŞ/EBYS yetkili kullanıcı<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: EBYS giden evrak ve tebliğ kanıtı"]
    N5 --> N6
    N7["ID-04.7: Süreli açık işleri izleme ve gecikmede bildirim<br/>Sorumlu birim: İMİŞ; cevap sahibi birim<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.026 yardımcı takip çizelgesi"]
    N6 --> N7
    N8["ID-04.8: Dosya planına göre arşiv ve kapanış<br/>Sorumlu birim: İMİŞ/Yazı İşleri<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Saklama ve arşiv referansı"]
    N7 --> N8
```

### ID-05 — Taşınır, ambar, zimmet ve sayım
**Süreç sahibi:** İdari ve Mali İşler Şefliği – Taşınır Kayıt ve Zimmet.
**Not:** Harcama, teknik kabul, imza ve ödeme yetkileri mevzuata göre yetkili makam ve komisyonlarda kalır.
```mermaid
flowchart TB
    N1["ID-05.1: Mal teslimi ve teknik muayene-kabulün tamamlandığını doğrulama<br/>Sorumlu birim: Yetkili kabul görevlisi/komisyon; teknik birim<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Kabul tutanağı ve teslim belgesi"]
    N2["ID-05.2: TİF ve taşınır sistemi kaydını yapma<br/>Sorumlu birim: Taşınır kayıt yetkilisi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Resmî TİF/taşınır kodu"]
    N1 --> N2
    N3["ID-05.3: Etiket, seri numarası, ambar ve yer bilgisini kaydetme<br/>Sorumlu birim: Taşınır kayıt/ambar görevlisi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Envanter ana kaydı"]
    N2 --> N3
    N4["ID-05.4: Kullanıcıya zimmet veya ambar stokuna alma<br/>Sorumlu birim: Taşınır kayıt yetkilisi ve teslim alan<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: İmzalı zimmet/devir; CKK.FR.027"]
    N3 --> N4
    N5["ID-05.5: Devir, iade, arıza, kayıp veya hurda bildirimini işleme<br/>Sorumlu birim: Kullanıcı birim bildirir; kayıt görevlisi işler<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Olay/devir belgesi; yetkili karar"]
    N4 --> N5
    N6["ID-05.6: Planlı sayımı ve kayıt eşleştirmesini yapma<br/>Sorumlu birim: Sayım görevlileri/taşınır yetkilisi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Sayım listesi ve fark tutanağı"]
    N5 --> N6
    N7["ID-05.7: Farkı inceleme ve yetkiliye bildirme<br/>Sorumlu birim: Taşınır kayıt yetkilisi ve birim yöneticisi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Düzeltme/inceleme kararı"]
    N6 --> N7
    N8["ID-05.8: Dönem sonu kayıtlarını yetkili sisteme iletme<br/>Sorumlu birim: Yetkili kayıt görevlisi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Mutabakat ve cetvel"]
    N7 --> N8
```

### ID-06 — Kontrollü doküman revizyonu ve dağıtım
**Süreç sahibi:** İdari ve Mali İşler Şefliği – Doküman Kontrol ve Dağıtım.
**Not:** Harcama, teknik kabul, imza ve ödeme yetkileri mevzuata göre yetkili makam ve komisyonlarda kalır.
```mermaid
flowchart TB
    N1["ID-06.1: Mevzuat, görev veya süreç değişikliğini kaydetme<br/>Sorumlu birim: SMÇVB veya doküman sahibi; İMİŞ kayda alır<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.017"]
    N2["ID-06.2: Etkilenen süreç, form, görev ve sistemleri belirleme<br/>Sorumlu birim: Süreç sahibi birim<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Etki analizi ve doküman listesi"]
    N1 --> N2
    N3["ID-06.3: Teknik içerik ve yetki sınırını doğrulama<br/>Sorumlu birim: Teknik sahibi; SMÇVB; gerektiğinde Hukuk<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Görüş ve mevzuat/yetki referansı"]
    N2 --> N3
    N4["ID-06.4: Değişiklik taslağını oluşturma<br/>Sorumlu birim: Süreç sahibi birim<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Revizyon taslağı ve değişiklik izi"]
    N3 --> N4
    N5["ID-06.5: Yetkili kontrol/onay<br/>Sorumlu birim: Yetkili yönetici/kurul<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Onay izi ve yürürlük tarihi"]
    N4 --> N5
    N6["ID-06.6: Kontrollü yayımlama ve etkilenenlere duyuru/eğitim<br/>Sorumlu birim: İMİŞ ve İnsan Kaynakları; içerik sahibi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Dağıtım/katılım kaydı"]
    N5 --> N6
    N7["ID-06.7: Eski kopyayı kullanımdan çekme ve arşivleme<br/>Sorumlu birim: İMİŞ/QDMS sahibi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Arşiv sürümü ve erişim kontrolü"]
    N6 --> N7
```

### ID-07 — Daire hizmet aracı talebi ve görev kapanışı
**Süreç sahibi:** İdari ve Mali İşler Şefliği – Daire Aracı Görev Koordinasyonu.
**Not:** Harcama, teknik kabul, imza ve ödeme yetkileri mevzuata göre yetkili makam ve komisyonlarda kalır.
```mermaid
flowchart TB
    N1["ID-07.1: Görev talebini amaç, tarih, güzergâh ve yolcu/yük ihtiyacıyla açma<br/>Sorumlu birim: Talep sahibi teknik şube<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.028/EBYS"]
    N2["ID-07.2: Kurumsal görev ve öncelik uygunluğunu doğrulama<br/>Sorumlu birim: Şube yöneticisi ve yetkili amir<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Onay/ret gerekçesi"]
    N1 --> N2
    N3["ID-07.3: Araç ve sürücü uygunluğu/tahsisini araç havuzundan teyit etme<br/>Sorumlu birim: Araç havuzu sahibi birim; İMİŞ koordinasyonu<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Tahsis ve sürücü kaydı"]
    N2 --> N3
    N4["ID-07.4: Yetkili taşıt görev emrini oluşturma/onaylatma<br/>Sorumlu birim: Yetkili araç/amir birimi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Resmî görev emri"]
    N3 --> N4
    N5["ID-07.5: Teslim, başlangıç km/yakıt ve görev güvenliği kaydı<br/>Sorumlu birim: Sürücü ve teslim eden<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Başlangıç kontrolü"]
    N4 --> N5
    N6["ID-07.6: Olay/arıza/güzergâh değişikliğini bildirme<br/>Sorumlu birim: Sürücü ve görev sahibi birim<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: EBYS/olay kaydı; gerekli bildirim"]
    N5 --> N6
    N7["ID-07.7: Bitiş km/yakıt, araç teslimi ve görev sonucunu kaydetme<br/>Sorumlu birim: Sürücü; İMİŞ ve araç havuzu<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.028 kapanış"]
    N6 --> N7
    N8["ID-07.8: Kayıt eksiklerini tamamlatıp dönem raporunu kapatma<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: Kapanmış görev emri ve rapor"]
    N7 --> N8
```

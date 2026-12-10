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

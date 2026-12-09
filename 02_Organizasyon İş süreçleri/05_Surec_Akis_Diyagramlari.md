# Süreç Akış Diyagramları
## Organizasyon İş Süreçleri — görsel görünüm

Bu haritalar [süreç kataloğundaki](02_Surec_Katalogu.md) P01–P21 kayıtlarını görsel olarak tamamlar. Her akışta süreç sahibi ilgili süreç kartındaki şubedir. İç veya dış kurum katkısı karar yetkisini kendiliğinden devretmez.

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

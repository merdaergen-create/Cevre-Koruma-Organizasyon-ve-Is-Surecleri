# Süreç Akış Diyagramları
## Organizasyon İş Süreçleri — görsel görünüm

Bu haritalar [süreç kataloğundaki](02_Surec_Katalogu.md) P01–P23 kayıtlarını görsel olarak tamamlar. Akış kutularında süreç sahibi, adımda görev alan pozisyon ve kullanılan form/kayıt bilgisi doğrudan gösterilir. P01–P23 ana süreçlerinde ve ID-01–ID-07 idari-mali süreçlerinde aynı gösterim uygulanmıştır. İç veya dış kurum katkısı karar yetkisini kendiliğinden devretmez.

## 1. Ortak başvuru, yetki kontrolü ve kapanış
**Kapsam:** P03, P06, P07. **Süreç sahibi:** Başvurunun konusundaki teknik şube; başvuru kaydı ve süre takibi koordinasyon biriminde.

```mermaid
flowchart TB
    A["Başvuru / yazı / olay<br/>Süreç sahibi: Süreç sahibi (P03/P06/P07): SMÇVB / ÇED ve Kurum Görüşleri / Çevre İzleme Birimleri<br/>Pozisyon: Koordinasyon Birim Sorumlusu; EBYS/Evrak Görevlisi<br/>Form/kayıt: CKK.FR.001 / EBYS"] --> B["EBYS veya Bridge360 kaydı<br/>Süreç sahibi: P03/P06/P07 sahibi: ilgili süreç birimi<br/>Pozisyon: EBYS/Evrak Görevlisi; Koordinasyon Birim Sorumlusu<br/>Form/kayıt: CKK.FR.001 / CKK.FR.026"]
    B --> C{"Görev ve yetki kontrolü<br/>Süreç sahibi: P03/P06/P07 sahibi: konuya göre teknik birim<br/>Pozisyon: Koordinasyon Birim Sorumlusu; ilgili Şube Müdürü<br/>Form/kayıt: CKK.FR.001"}
    C -->|"Daire görevi"| D["İlgili süreç sahibine iş emri<br/>Süreç sahibi: İlgili teknik şube / SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu; Şube Müdürü<br/>Form/kayıt: EBYS havale / CKK.FR.026"]
    C -->|"Başka idare yetkisi"| E["Yetkili daire veya İl Müdürlüğüne sevk<br/>Süreç sahibi: SMÇVB (sevk ve takip)<br/>Pozisyon: EBYS/Evrak Görevlisi; ilgili kurum temsilcisi<br/>Form/kayıt: EBYS sevk / CKK.FR.026"]
    D --> F["Teknik inceleme ve ortak görüşler<br/>Süreç sahibi: Konu sahibi teknik şube<br/>Pozisyon: Birim Sorumlusu; teknik uzman / saha görevlisi<br/>Form/kayıt: CKK.FR.004 / CKK.FR.018"]
    E --> G["Sevk ve yanıt süresi takibi<br/>Süreç sahibi: SMÇVB<br/>Pozisyon: EBYS/Evrak Görevlisi; Süreç Takip Sorumlusu<br/>Form/kayıt: CKK.FR.026 / EBYS"]
    F --> H["Onaylı yanıt / uygulama<br/>Süreç sahibi: Konu sahibi teknik şube<br/>Pozisyon: Şube Müdürü; teknik kontrol görevlisi<br/>Form/kayıt: CKK.FR.004 / CKK.FR.018"]
    G --> H
    H --> I["Başvuru sahibine bildirim ve kayıt kapatma<br/>Süreç sahibi: SMÇVB<br/>Pozisyon: EBYS/Evrak Görevlisi; Süreç Takip Sorumlusu<br/>Form/kayıt: CKK.FR.026 / EBYS"]
```

## 2. Yıllık planlama, satın alma ve hizmete alma
**Kapsam:** P01, P04, P09, P11. **Süreç sahibi:** Yatırımı/hizmeti talep eden şube.

```mermaid
flowchart TB
    A["İhtiyaç, kapasite veya mevzuat yükümlülüğü<br/>Süreç sahibi: P01 DB; P04 talep sahibi şube; P09 AİL; P11 BTİ<br/>Pozisyon: Şube Müdürü; Birim Sorumlusu; teknik uzman<br/>Form/kayıt: CKK.FR.015 / CKK.FR.016 / CKK.FR.020"] --> B["İş programı ve bütçe talebi<br/>Süreç sahibi: P01 SMÇVB; P04 talep sahibi şube; P09/P11 teknik birim<br/>Pozisyon: Koordinasyon Birim Sorumlusu; İMİŞ Bütçe-Performans Sorumlusu<br/>Form/kayıt: CKK.FR.015"]
    B --> C["Teknik kapsam, saha ve performans şartı<br/>Süreç sahibi: Talep sahibi teknik şube<br/>Pozisyon: Teknik Birim Sorumlusu; teknik uzman<br/>Form/kayıt: CKK.FR.016 / CKK.FR.020"]
    C --> D["İmar, Fen, Ulaşım, Etüt-Proje ve altyapı görüşleri<br/>Süreç sahibi: Talep sahibi teknik şube<br/>Pozisyon: Şube Müdürü; ilgili daire/kurum teknik temsilcileri<br/>Form/kayıt: CKK.FR.020 / kurum görüşü EBYS kaydı"]
    D --> E["ÇED, izin ve yetkili kurum süreçleri<br/>Süreç sahibi: ÇYİ / ÇED Birimi; proje sahibi teknik şube<br/>Pozisyon: Çevre Uyum Uzmanı; ÇED Teknik Uzmanı<br/>Form/kayıt: CKK.FR.011 / CKK.FR.018 / CKK.FR.020"]
    E --> F["İhale / sözleşme / yapım veya hizmet alımı<br/>Süreç sahibi: Talep sahibi şube + İMİŞ; usul yetkili satın alma biriminde<br/>Pozisyon: Satın Alma Dosyası Koordinatörü; yetkili satın alma/ihale görevlisi<br/>Form/kayıt: CKK.FR.016 / CKK.FR.024 / CKK.FR.025"]
    F --> G["Kontrol, test, muayene-kabul<br/>Süreç sahibi: Teknik kontrol / kabul yetkilileri<br/>Pozisyon: Teknik Kontrol Görevlisi; Muayene-Kabul Komisyonu<br/>Form/kayıt: CKK.FR.010 / CKK.FR.020 / CKK.FR.021"]
    G --> H["İşletme birimine devir ve takip göstergeleri<br/>Süreç sahibi: İşletme birimi / talep sahibi şube<br/>Pozisyon: Birim Sorumlusu; Operasyon Teknik Görevlisi<br/>Form/kayıt: CKK.FR.020 / CKK.FR.021 / CKK.FR.015"]
```

## 3. Belediye katı atık hizmet zinciri
**Kapsam:** P08–P14. İlçe belediyelerinin kaynağında toplama sorumluluğu ile Büyükşehir tesis/aktarma hizmeti protokol ve mevzuat sınırlarında ayrılır.

```mermaid
flowchart TB
    A["Atık planı, miktar ve karakterizasyon<br/>Süreç sahibi: Atık Yönetimi – APK<br/>Pozisyon: Atık Planlama ve Karakterizasyon Birim Sorumlusu; Teknik Uzman<br/>Form/kayıt: CKK.FR.019"] --> B["İlçe belediyesinde kaynağında toplama<br/>Süreç sahibi: İlçe Belediyesi (kaynağında toplama); P08 koordinasyonu APK<br/>Pozisyon: İlçe saha/atık hizmeti sorumlusu; APK veri uzmanı<br/>Form/kayıt: İlçe toplama kaydı / CKK.FR.019"]
    B --> C["Aktarma istasyonunda tartım ve kabul<br/>Süreç sahibi: Atık Yönetimi – AİL<br/>Pozisyon: AİL Birim Sorumlusu; Kantar ve Lojistik Görevlisi<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021"]
    C --> D{"Atık türü ve kabul uygunluğu<br/>Süreç sahibi: Atık Yönetimi – BTİ<br/>Pozisyon: BTİ Birim Sorumlusu; Kabul/Operasyon Teknik Görevlisi<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021"}
    D -->|"Uygun, bertaraf"| E["Düzenli depolama / bertaraf<br/>Süreç sahibi: Atık Yönetimi – BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu; Operasyon Görevlisi<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021"]
    D -->|"Uygun, organik"| F["Kompost / biyogaz geri kazanımı<br/>Süreç sahibi: Atık Yönetimi – GKB<br/>Pozisyon: Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu; Proses Teknik Uzmanı<br/>Form/kayıt: CKK.FR.005 / CKK.FR.022"]
    D -->|"Uygun değil"| G["Ret, güvenli ayırma ve bildirim<br/>Süreç sahibi: BTİ; yükü getiren üretici/taşıyıcı bilgilendirilir<br/>Pozisyon: BTİ Kabul Görevlisi; saha operatörü<br/>Form/kayıt: CKK.FR.005 / ret kaydı"]
    E --> H["Tesis izleme, çevre kaydı ve raporlama<br/>Süreç sahibi: BTİ / ÇYİ<br/>Pozisyon: BTİ Operasyon Görevlisi; Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.021 / CKK.FR.011"]
    F --> H
    G --> H
```

## 4. Aktarma istasyonu ve düzenli depolama tesisi yaşam döngüsü
**Kapsam:** P09–P11. **Süreç sahibi:** Atık Yönetimi Şube Müdürlüğü.

```mermaid
flowchart TB
    A["İlçe ve kapasite ihtiyacını doğrula<br/>Süreç sahibi: P09 AİL; P11 BTİ<br/>Pozisyon: AİL/BTİ Birim Sorumlusu; Atık Planlama Teknik Uzmanı<br/>Form/kayıt: CKK.FR.020"] --> B["Alternatif saha, mülkiyet ve imar incele<br/>Süreç sahibi: AİL (P09) / BTİ (P11)<br/>Pozisyon: İlgili Birim Sorumlusu; saha ve proje teknik görevlisi<br/>Form/kayıt: CKK.FR.020 / mülkiyet-imar kaydı"]
    B --> C["Fen, Etüt-Proje, Ulaşım, altyapı görüşleri<br/>Süreç sahibi: Atık Yönetimi Şubesi; ilgili teknik birim<br/>Pozisyon: Şube Müdürü; Fen/Etüt-Proje/Ulaşım teknik temsilcileri<br/>Form/kayıt: CKK.FR.020 / kurum görüşü kaydı"]
    C --> D["ÇED / çevre izni / yetkili idare kararları<br/>Süreç sahibi: ÇYİ/ÇED (izin-görüş); teknik şube (proje sahibi)<br/>Pozisyon: Çevre İzinleri/ÇED Birim Sorumlusu; teknik uzman<br/>Form/kayıt: CKK.FR.011 / CKK.FR.018 / CKK.FR.020"]
    D --> E["Bütçe, ihale ve yapım<br/>Süreç sahibi: Talep sahibi teknik şube + İMİŞ<br/>Pozisyon: Şube Müdürü; İMİŞ Satın Alma Koordinatörü; yetkili ihale personeli<br/>Form/kayıt: CKK.FR.016 / CKK.FR.024 / CKK.FR.025"]
    E --> F["Kontrol, test ve kabul<br/>Süreç sahibi: Teknik iş sahibi şube<br/>Pozisyon: Teknik Kontrol Görevlisi; Muayene-Kabul Komisyonu<br/>Form/kayıt: CKK.FR.010 / CKK.FR.020"]
    F --> G["İşletme talimatı, personel ve sistemleri hazırla<br/>Süreç sahibi: AİL/BTİ işletme birimi<br/>Pozisyon: İşletme Birim Sorumlusu; Operasyon Teknik Görevlisi<br/>Form/kayıt: CKK.FR.020 / CKK.FR.021"]
    G --> H["Tartım, kabul, çevre izleme ve kapasite takibi<br/>Süreç sahibi: BTİ / ÇYİ<br/>Pozisyon: BTİ Operasyon Görevlisi; Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.021 / CKK.FR.011"]
    H --> I["Kapanış, ıslah ve kapanış sonrası izleme<br/>Süreç sahibi: BTİ / ÇYİ<br/>Pozisyon: Şube Müdürü; Tesis Birim Sorumlusu; Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.021 / CKK.FR.011"]
```

## 5. Tıbbi atık hizmet zinciri
**Kapsam:** P15. **Süreç sahibi:** Atık Yönetimi – Tıbbi Atık Hizmetleri Birimi.

```mermaid
flowchart TB
    A["Sağlık kuruluşu / klinik atığı üretir<br/>Süreç sahibi: Atık Yönetimi – Tıbbi Atık Hizmetleri Birimi<br/>Pozisyon: Tıbbi Atık Birim Sorumlusu; Hizmet Zinciri Teknik Görevlisi<br/>Form/kayıt: CKK.FR.006"] --> B["Kaynağında ayırma ve uygun ambalaj<br/>Süreç sahibi: Üretici kuruluş (kaynağında ayırma); TAH hizmet kontrolü<br/>Pozisyon: Üretici atık sorumlusu; TAH Teknik Görevlisi<br/>Form/kayıt: CKK.FR.006 / üretici teslim kaydı"]
    B --> C["Belediye hizmet planı ve lisanslı taşıma<br/>Süreç sahibi: TAH; lisanslı taşıyıcı<br/>Pozisyon: TAH Birim Sorumlusu; sözleşme/rota koordinatörü; lisanslı araç ekibi<br/>Form/kayıt: CKK.FR.006"]
    C --> D["Teslim, tartım ve taşıma zinciri kaydı<br/>Süreç sahibi: Lisanslı taşıyıcı; TAH izleme<br/>Pozisyon: Taşıma ekip sorumlusu; TAH Hizmet Zinciri Görevlisi<br/>Form/kayıt: CKK.FR.006 / taşıma-tartım kaydı"]
    D --> E["Yetkili işleme / sterilizasyon tesisi kabulü<br/>Süreç sahibi: Lisanslı işleme/sterilizasyon tesisi; TAH izleme<br/>Pozisyon: Tesis Operasyon Sorumlusu; TAH Birim Sorumlusu<br/>Form/kayıt: CKK.FR.006 / tesis kabul kaydı"]
    E --> F["İşleme sonucu ve nihai bertaraf kaydı<br/>Süreç sahibi: TAH + BTİ<br/>Pozisyon: TAH Hizmet Zinciri Görevlisi; BTİ Kabul Görevlisi<br/>Form/kayıt: CKK.FR.006 / CKK.FR.005"]
    F --> G["Dönemsel mutabakat, ücret ve uygunsuzluk kapanışı<br/>Süreç sahibi: TAH; İMİŞ/Mali Hizmetler katkısı<br/>Pozisyon: TAH Birim Sorumlusu; İMİŞ Sözleşme ve Ödeme Takip Sorumlusu<br/>Form/kayıt: CKK.FR.006 / mutabakat kaydı"]
```

**Sınır:** Belediyenin atık toplama/taşıma/işleme hizmeti, sağlık veya veteriner klinik hizmetinden ayrıdır. Üretici kuruluşun kaynağında doğru ayırma yükümlülüğü süreçte ayrıca kontrol edilir.

## 6. ÇED dosyası ve belediye kurum görüşü
**Kapsam:** P06. **Süreç sahibi:** Çevre Yönetimi ve Uyum Şube Müdürlüğü.

```mermaid
flowchart TB
    A["Bakanlık / İl Müdürlüğü talebi<br/>Süreç sahibi: Çevre Yönetimi ve Uyum – ÇED ve Kurum Görüşleri Birimi<br/>Pozisyon: ÇED Birim Sorumlusu; EBYS/Evrak Görevlisi<br/>Form/kayıt: CKK.FR.018 / EBYS"] --> B["EBYS kaydı, dosya tamlığı ve son tarih<br/>Süreç sahibi: ÇED Birimi<br/>Pozisyon: ÇED Birim Sorumlusu; Çevre Teknik Uzmanı<br/>Form/kayıt: CKK.FR.018 / tamlık listesi"]
    B --> C["Atık, hafriyat, imar, ulaşım ve ilgili şubelere görev<br/>Süreç sahibi: ÇED Birimi<br/>Pozisyon: ÇED Birim Sorumlusu; kurum içi görüş koordinatörü<br/>Form/kayıt: CKK.FR.018 / görüş dağıtım kaydı"]
    C --> D["Teknik veri, saha incelemesi ve gerekçeli görüş<br/>Süreç sahibi: Görevlendirilen konu sahibi teknik birim<br/>Pozisyon: Teknik Birim Sorumlusu; saha/ölçüm uzmanı<br/>Form/kayıt: CKK.FR.018 / CKK.FR.004"]
    D --> E["Hukuk / yetki kontrolü ve imza<br/>Süreç sahibi: ÇED Birimi + Hukuk kontrolü<br/>Pozisyon: ÇED Birim Sorumlusu; Hukuk temsilcisi; yetkili imza makamı<br/>Form/kayıt: CKK.FR.018 / hukuk-yetki kontrol kaydı"]
    E --> F["Valilik / Bakanlığa resmî gönderim<br/>Süreç sahibi: ÇYUB yetkili imza düzeninde<br/>Pozisyon: Şube Müdürü / yetkili imza makamı; EBYS Görevlisi<br/>Form/kayıt: CKK.FR.018 / EBYS gönderi"]
    F --> G["Ek bilgi, komisyon ve karar takibi<br/>Süreç sahibi: ÇED Birimi<br/>Pozisyon: ÇED Birim Sorumlusu; Süreç Takip Görevlisi<br/>Form/kayıt: CKK.FR.018 / E-ÇED"]
    G --> H["Karar ve belediyeye düşen yükümlülükleri şubeye aktar<br/>Süreç sahibi: ÇED Birimi + yükümlülük sahibi şube<br/>Pozisyon: ÇED Birim Sorumlusu; ilgili Teknik Birim Sorumlusu<br/>Form/kayıt: CKK.FR.018 / CKK.FR.026"]
```

## 7. Vektörle mücadele ve biyosidal uygulama
**Kapsam:** P16. **Süreç sahibi:** Çevre Koruma ve Kontrol Dairesi içindeki Vektörle Mücadele Birimi.

```mermaid
flowchart TB
    A["Mevsimsel risk, saha verisi ve bildirimler<br/>Süreç sahibi: Atık Yönetimi – Vektör Birimi<br/>Pozisyon: Vektör Birim Sorumlusu; Vektör Saha Uygulama Teknik Görevlisi<br/>Form/kayıt: CKK.FR.007"] --> B["Üreme alanı keşfi ve risk sınıflaması<br/>Süreç sahibi: Vektör Birimi<br/>Pozisyon: Vektör Birim Sorumlusu; saha keşif görevlisi<br/>Form/kayıt: CKK.FR.007 / talep kaydı"]
    B --> C["Uygun entegre yöntem ve ürün seçimi<br/>Süreç sahibi: Vektör Birimi<br/>Pozisyon: Vektör Birim Sorumlusu; teknik uygulama uzmanı<br/>Form/kayıt: CKK.FR.007 / ürün-yöntem kaydı"]
    C --> D["Ürün, uygulayıcı, eğitim ve koruyucu donanım kontrolü<br/>Süreç sahibi: Vektör Birimi; İSG ve ilgili teknik destek<br/>Pozisyon: Vektör Birim Sorumlusu; uygulayıcı ekip; İSG görevlisi<br/>Form/kayıt: CKK.FR.007 / uygulama öncesi kontrol"]
    D --> E["İl Sağlık / tesis sahibi / ilçe ile gerekli koordinasyon<br/>Süreç sahibi: Vektör Birimi; tesis sahibi ve ilgili kurum<br/>Pozisyon: Vektör Saha Görevlisi; tesis sorumlusu; kurum temsilcisi<br/>Form/kayıt: CKK.FR.007 / saha erişim kaydı"]
    E --> F["Onaylı saha programı ve uygulama<br/>Süreç sahibi: Vektör Birimi<br/>Pozisyon: Vektör Saha Uygulama Teknik Görevlisi; ekip sorumlusu<br/>Form/kayıt: CKK.FR.007 / uygulama kaydı"]
    F --> G["Konum, tarih, ürün, ekip ve doz kaydı<br/>Süreç sahibi: Vektör Birimi<br/>Pozisyon: Uygulayıcı; Vektör Birim Sorumlusu<br/>Form/kayıt: CKK.FR.007"]
    G --> H["Etkinlik/yan etki incelemesi ve yeni plan<br/>Süreç sahibi: Vektör Birimi<br/>Pozisyon: Vektör Birim Sorumlusu; Süreç/Veri Uzmanı; ilgili kurum temsilcisi<br/>Form/kayıt: CKK.FR.007 / etkinlik değerlendirme"]
    H --> A
```

## 8. Hafriyat ve inşaat/yıkıntı atığının izlenebilir yönetimi
**Kapsam:** P17. **Süreç sahibi:** Hafriyat Yönetimi Şube Müdürlüğü.

```mermaid
flowchart TB
    A["İş/proje ve atık miktarı kaydı<br/>Süreç sahibi: Hafriyat Yönetimi – HİBS<br/>Pozisyon: HİBS Birim Sorumlusu; İzin Teknik Görevlisi<br/>Form/kayıt: CKK.FR.008 / HYBS"] --> B["İzin, taşıyıcı ve araç doğrulama<br/>Süreç sahibi: HİBS; GDS; yetkili saha birimleri<br/>Pozisyon: HİBS Teknik Görevlisi; saha/tesis kapasite sorumlusu<br/>Form/kayıt: CKK.FR.008 / HYBS"]
    B --> C["HYBS taşıma/rota kaydı<br/>Süreç sahibi: HİBS<br/>Pozisyon: HİBS Birim Sorumlusu; HYBS Teknik Görevlisi<br/>Form/kayıt: CKK.FR.008 / HYBS"]
    C --> D["Saha denetimi ve sevk takibi<br/>Süreç sahibi: Saha Denetimi ve Kaçak Dökümle Mücadele Birimi<br/>Pozisyon: Saha Denetim Sorumlusu; Saha Denetçisi<br/>Form/kayıt: CKK.FR.004 / CKK.FR.008"]
    D --> E["Yetkili tesiste tartım ve kabul<br/>Süreç sahibi: Geri Kazanım ve Depolama Sahaları Birimi<br/>Pozisyon: GDS Birim Sorumlusu; kantar/tesis görevlisi<br/>Form/kayıt: CKK.FR.005 / CKK.FR.008"]
    E --> F{"Taşıma ve teslim kayıtları eşleşiyor mu?<br/>Süreç sahibi: HİBS; Saha Denetimi; GDS<br/>Pozisyon: HİBS Teknik Görevlisi; saha denetçisi; tesis görevlisi<br/>Form/kayıt: HYBS mutabakat / CKK.FR.008"}
    F -->|"Evet"| G["Raporla ve işi kapat<br/>Süreç sahibi: Saha Denetimi; yetkili idare işlem yetkisi saklı<br/>Pozisyon: Saha Denetim Sorumlusu; Zabıta/Hukuk temsilcisi<br/>Form/kayıt: CKK.FR.013 / EBYS sevk"]
    F -->|"Hayır"| H["Kaçak döküm/uygunsuzluk incelemesi<br/>Süreç sahibi: HİBS / GDS; SMÇVB veri takibi<br/>Pozisyon: Birim Sorumluları; Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.008 / CKK.FR.015"]
    H --> I["Zabıta, İlçe, İl Müdürlüğü ile yetkili işlem<br/>Süreç sahibi: İlgili süreç sahibi birim<br/>Pozisyon: İlgili Birim Sorumlusu / teknik görevli<br/>Form/kayıt: İlgili EBYS/işletme kaydı"]
    I --> G
```

## 9. Cadde ve bulvar temizliği
**Kapsam:** P18. **Süreç sahibi:** Cadde ve Bulvar Temizlik Şube Müdürlüğü.

```mermaid
flowchart TB
    A["Güzergâh, sıklık ve hizmet standardı<br/>Süreç sahibi: SMÇVB (talep ve süre); CBTŞ (hizmet sahibi)<br/>Pozisyon: EBYS/İş Takip Görevlisi; Saha Programlama Birim Sorumlusu<br/>Form/kayıt: CKK.FR.001 / CKK.FR.009"] --> B["Vardiya, ekip ve araç planı<br/>Süreç sahibi: Saha Programlama ve Temizlik Uygulamaları Birimi<br/>Pozisyon: SPT Birim Sorumlusu; rota/yetki kontrol görevlisi<br/>Form/kayıt: CKK.FR.009 / CKK.FR.002"]
    B --> C["Ulaşım / Zabıta / yol çalışması koordinasyonu<br/>Süreç sahibi: Araç-Makine ve Saha Kontrol Birimi<br/>Pozisyon: AMSK Birim Sorumlusu; saha kontrol görevlisi<br/>Form/kayıt: CKK.FR.004 / CKK.FR.009"]
    C --> D["Saha temizliği ve günlük iş emri kaydı<br/>Süreç sahibi: Saha Programlama ve Temizlik Uygulamaları Birimi<br/>Pozisyon: SPT Birim Sorumlusu; Rota Planlama Uzmanı<br/>Form/kayıt: CKK.FR.009"]
    D --> E["Saha kontrolü ve güzergâh tamamlama doğrulaması<br/>Süreç sahibi: SPT; PERAŞ/yüklenici uygulayıcı<br/>Pozisyon: SPT Operasyon Sorumlusu; saha ekibi/araç operatörü<br/>Form/kayıt: CKK.FR.009 / günlük ekip çizelgesi"]
    E --> F{"Eksik veya şikâyet var mı?<br/>Süreç sahibi: AMSK<br/>Pozisyon: Saha Kontrol Görevlisi; SPT Birim Sorumlusu<br/>Form/kayıt: CKK.FR.009 / CKK.FR.013"}
    F -->|"Evet"| G["Tekrar iş emri ve düzeltici müdahale<br/>Süreç sahibi: SPT; AMSK teknik gerçekleşme kanıtı<br/>Pozisyon: SPT Birim Sorumlusu; Teknik Gerçekleşme Kontrol Görevlisi<br/>Form/kayıt: CKK.FR.010 / CKK.FR.009"]
    F -->|"Hayır"| H["Aylık kalite ve performans raporu<br/>Süreç sahibi: Yetkili hakediş kontrol/komisyonu<br/>Pozisyon: Kontrol Teşkilatı; Hakediş/Muayene-Kabul Komisyonu; CBTŞ Müdürü<br/>Form/kayıt: CKK.FR.010"]
    G --> E
```

## 10. Çevresel olay ve hizmet sürekliliği
**Kapsam:** P20. **Süreç sahibi:** Olayın kaynağına göre ilgili teknik şube; Daire Başkanı genel koordinatör.

```mermaid
flowchart TB
    A["İhbar, alarm veya tesis arızası<br/>Süreç sahibi: Olayı yaşayan tesis/saha teknik birimi<br/>Pozisyon: Saha/Tesis Birim Sorumlusu; olay kayıt görevlisi<br/>Form/kayıt: CKK.FR.003 (trafik olayı) / CKK.FR.013 / EBYS"] --> B["İnsan/çevre riski ve aciliyet sınıflaması<br/>Süreç sahibi: Olay sahibi teknik birim<br/>Pozisyon: Olay Sorumlusu; saha güvenlik/teknik müdahale görevlisi<br/>Form/kayıt: CKK.FR.003 (trafik olayı) / CKK.FR.004"]
    B --> C["İtfaiye, AFAD, İl Müdürlüğü ve ilgili birimlere bildirim<br/>Süreç sahibi: Olay sahibi uzman teknik birim<br/>Pozisyon: Teknik Birim Sorumlusu; uzman saha ekibi; numune görevlisi<br/>Form/kayıt: CKK.FR.004 / CKK.FR.013"]
    C --> D["Alan güvenliği ve ilk teknik müdahale<br/>Süreç sahibi: ÇYİ/ÇİYD koordinasyonu; Daire Başkanı genel koordinasyon<br/>Pozisyon: Çevre Uyum/İzleme Birim Sorumlusu; Daire Başkanı<br/>Form/kayıt: EBYS bildirim / CKK.FR.013"]
    D --> E["Etki tespiti, numune/kayıt ve geçici çözüm<br/>Süreç sahibi: Olay sahibi şube<br/>Pozisyon: Şube Müdürü; İMİŞ sözleşme/evrak desteği; SMÇVB süreç uzmanı<br/>Form/kayıt: CKK.FR.013"]
    E --> F["Kalıcı düzeltme ve hizmete dönüş kontrolü<br/>Süreç sahibi: Olay sahibi şube müdürü; Daire Başkanı gözetimi<br/>Pozisyon: Şube Müdürü; işletme/teknik sorumlusu<br/>Form/kayıt: CKK.FR.013 / kapanış kaydı"]
    F --> G["Olay raporu, kök neden ve iyileştirme<br/>Süreç sahibi: Olay sahibi teknik şube<br/>Pozisyon: Şube Müdürü; Teknik Uzman; Süreç Takip Görevlisi<br/>Form/kayıt: CKK.FR.013 / CKK.FR.015"]
```

## 11. Eğitim, performans ve sürekli iyileştirme
**Kapsam:** P05, P19, P21. **Süreç sahipleri:** İç eğitimde İdari/İnsan Kaynakları; çevresel içerikte ilgili teknik şube; performansta Daire Başkanı.

```mermaid
flowchart TB
    A["İhtiyaç, gecikme ve performans verisi<br/>Süreç sahibi: P05 İMİŞ/İK; P19 konu sahibi teknik birim; P21 SMÇVB<br/>Pozisyon: Eğitim Koordinatörü; Süreç/Veri Kalitesi Uzmanı; teknik uzman<br/>Form/kayıt: CKK.FR.014 / CKK.FR.015"] --> B["Eğitim veya süreç iyileştirme ihtiyacını tanımla<br/>Süreç sahibi: İMİŞ/İnsan Kaynakları; P21 SMÇVB<br/>Pozisyon: Eğitim Koordinatörü; Süreç/Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.014 / CKK.FR.015"]
    B --> C["Teknik içeriği ve hedef grubu doğrula<br/>Süreç sahibi: İçerik sahibi teknik birim<br/>Pozisyon: Teknik Birim Sorumlusu; Çevre Teknik Uzmanı<br/>Form/kayıt: CKK.FR.014"]
    C --> D["Materyal / eylem / sorumlu ve tarih belirle<br/>Süreç sahibi: İMİŞ; içerik sahibi birim<br/>Pozisyon: Eğitim/Materyal Koordinatörü; Satın Alma Dosyası Koordinatörü<br/>Form/kayıt: CKK.FR.014 / CKK.FR.016"]
    D --> E["Uygula ve kayıt altına al<br/>Süreç sahibi: İMİŞ ve içerik sahibi teknik birim<br/>Pozisyon: Eğitim Koordinatörü; Teknik Kabul Görevlisi<br/>Form/kayıt: CKK.FR.014 / CKK.FR.024"]
    E --> F["Sonuç, yetkinlik ve göstergeyi ölç<br/>Süreç sahibi: İnsan Kaynakları; ilgili teknik uzman<br/>Pozisyon: Eğitim Koordinatörü; Teknik Eğitmen; saha uygulayıcıları<br/>Form/kayıt: CKK.FR.014 / katılım-yetkinlik kaydı"]
    F --> G{"Hedefe ulaşıldı mı?<br/>Süreç sahibi: SMÇVB; konu sahibi teknik şube<br/>Pozisyon: Süreç/Veri Kalitesi Uzmanı; içerik sahibi teknik uzman<br/>Form/kayıt: CKK.FR.015 / CKK.FR.014"}
    G -->|"Evet"| H["Süreci yayımla ve düzenli izle<br/>Süreç sahibi: Daire Başkanı / ilgili süreç sahibi<br/>Pozisyon: Daire Başkanı; Şube Müdürü<br/>Form/kayıt: CKK.FR.015"]
    G -->|"Hayır"| I["Düzeltici iş aç, sorumlu ve tarih ata<br/>Süreç sahibi: İlgili süreç sahibi şube; SMÇVB koordinasyonu<br/>Pozisyon: Şube Müdürü; Süreç/Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.013 / CKK.FR.015"]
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
    A["Talep ve analiz: Bertaraf Tesisleri İşletme<br/>Süreç sahibi: Atık Yönetimi – BTİ<br/>Pozisyon: BTİ Birim Sorumlusu; Kabul Teknik Görevlisi<br/>Form/kayıt: CKK.FR.005 / analiz kaydı"] --> B{"Analiz/kabul uygun mu? BTİ<br/>Süreç sahibi: BTİ<br/>Pozisyon: Kabul Teknik Görevlisi; Birim Sorumlusu<br/>Form/kayıt: CKK.FR.005 / ret kaydı"}
    B -->|"Hayır"| C["Ret gerekçesi ve bildirim: BTİ<br/>Süreç sahibi: BTİ; İMİŞ idari koordinasyon<br/>Pozisyon: BTİ Birim Sorumlusu; İMİŞ Sözleşme Takip Sorumlusu<br/>Form/kayıt: CKK.FR.005 / CKK.FR.025"]
    B -->|"Evet"| D["Sözleşme/kabul koşulu: BTİ + İdari-Mali<br/>Süreç sahibi: Atık Yönetimi – AİL<br/>Pozisyon: AİL Birim Sorumlusu; transfer/kantar görevlisi<br/>Form/kayıt: CKK.FR.005"]
    D --> E{"Aktarma gerekiyor mu? AİL<br/>Süreç sahibi: BTİ<br/>Pozisyon: BTİ Kabul Görevlisi; kantar operatörü<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021"}
    E -->|"Evet"| F["En yakın istasyonda kontrol ve transfer: AİL<br/>Süreç sahibi: BTİ; organik akışta GKB<br/>Pozisyon: BTİ Kabul Teknik Görevlisi; GKB Proses Görevlisi<br/>Form/kayıt: CKK.FR.005"]
    E -->|"Hayır"| G["Araç tesise giriş kontrolü: BTİ<br/>Süreç sahibi: BTİ; tahsilat koordinasyonu İMİŞ/Mali Hizmetler<br/>Pozisyon: BTİ Kantar Görevlisi; İMİŞ ilgili personel<br/>Form/kayıt: CKK.FR.005 / makbuz"]
    F --> G
    G --> H{"Atık türü ve kriter uygun mu? BTİ<br/>Süreç sahibi: GKB / BTİ<br/>Pozisyon: GKB Birim Sorumlusu; BTİ kabul görevlisi<br/>Form/kayıt: CKK.FR.005 / CKK.FR.022"}
    H -->|"Hayır"| C
    H -->|"Sanayi"| I["Makbuz/ücret ve tartım: BTİ + İdari-Mali<br/>Süreç sahibi: İlgili süreç sahibi birim<br/>Pozisyon: İlgili Birim Sorumlusu / teknik görevli<br/>Form/kayıt: İlgili EBYS/işletme kaydı"]
    H -->|"Evsel"| J["Boşaltım ve brüt-dara-net tartım: BTİ<br/>Süreç sahibi: İlgili süreç sahibi birim<br/>Pozisyon: İlgili Birim Sorumlusu / teknik görevli<br/>Form/kayıt: İlgili EBYS/işletme kaydı"]
    H -->|"Organik"| K["Kompost kabulüne yönlendir: GKB<br/>Süreç sahibi: İlgili süreç sahibi birim<br/>Pozisyon: İlgili Birim Sorumlusu / teknik görevli<br/>Form/kayıt: İlgili EBYS/işletme kaydı"]
```

### P14 — Kompost ve biyogaz

```mermaid
flowchart TB
    A["Girdi kabulü ve ayıklama: GKB<br/>Süreç sahibi: Atık Yönetimi – GKB<br/>Pozisyon: GKB Birim Sorumlusu; Proses Teknik Uzmanı<br/>Form/kayıt: CKK.FR.022 / CKK.FR.005"] --> B["Parçalama, yığın oluşturma ve homojenleştirme: GKB<br/>Süreç sahibi: GKB<br/>Pozisyon: Proses Teknik Uzmanı; tesis operatörü<br/>Form/kayıt: CKK.FR.022"]
    B --> C["Günlük sıcaklık ve yığın yönetimi: GKB<br/>Süreç sahibi: GKB<br/>Pozisyon: Proses Teknik Uzmanı; tesis operatörü<br/>Form/kayıt: CKK.FR.022"]
    C --> D["Eleme ve 30 mm kontrolü: GKB<br/>Süreç sahibi: GKB<br/>Pozisyon: Proses Teknik Uzmanı; kalite kontrol görevlisi<br/>Form/kayıt: CKK.FR.022"]
    D --> E{"30 mm üstü mü?<br/>Süreç sahibi: GKB<br/>Pozisyon: Proses Teknik Uzmanı; tesis operatörü<br/>Form/kayıt: CKK.FR.022"}
    E -->|"Evet"| B
    E -->|"Hayır"| F["İkinci aşama yığın, sıcaklık ve haftalık aktarma: GKB<br/>Süreç sahibi: GKB; gerekiyorsa BTİ bertaraf<br/>Pozisyon: GKB Birim Sorumlusu; kalite/ürün kayıt görevlisi<br/>Form/kayıt: CKK.FR.022 / CKK.FR.005"]
    F --> G{"20 mm üstü mü?<br/>Süreç sahibi: BTİ; yüklenici biyogaz işletimi<br/>Pozisyon: BTİ Tesis Birim Sorumlusu; yüklenici tesis operatörü<br/>Form/kayıt: CKK.FR.021 / ölçüm kaydı"}
    G -->|"Evet"| F
    G -->|"Hayır"| H["Kompost ürün kaydı ve kalite kontrolü: GKB<br/>Süreç sahibi: Yüklenici; şebeke işletmecisi<br/>Pozisyon: Yüklenici Operasyon Sorumlusu; sayaç/ölçüm görevlisi<br/>Form/kayıt: CKK.FR.023 / üretim raporu"]
    I["Depo gazı toplama: BTİ + yüklenici<br/>Süreç sahibi: BTİ/İMİŞ; Mali Hizmetler<br/>Pozisyon: Sözleşme Yöneticisi; İMİŞ tahakkuk takip sorumlusu<br/>Form/kayıt: CKK.FR.023 / tahakkuk"] --> J["Elektrik üretimi/şebeke: yüklenici<br/>Süreç sahibi: İlgili süreç sahibi birim<br/>Pozisyon: İlgili Birim Sorumlusu / teknik görevli<br/>Form/kayıt: İlgili EBYS/işletme kaydı"]
    J --> K["Aylık ölçüm ve üretim raporu: yüklenici<br/>Süreç sahibi: İlgili süreç sahibi birim<br/>Pozisyon: İlgili Birim Sorumlusu / teknik görevli<br/>Form/kayıt: İlgili EBYS/işletme kaydı"]
    K --> L["Tahakkuk ve Mali Hizmetlere bildirim: BTİ<br/>Süreç sahibi: İlgili süreç sahibi birim<br/>Pozisyon: İlgili Birim Sorumlusu / teknik görevli<br/>Form/kayıt: İlgili EBYS/işletme kaydı"]
```

### P15 — Tıbbi atık

```mermaid
flowchart TB
    A["Talep ve sözleşme: Tıbbi Atık Hizmetleri<br/>Süreç sahibi: Atık Yönetimi – Tıbbi Atık Hizmetleri<br/>Pozisyon: TAH Birim Sorumlusu; Hizmet Zinciri Teknik Görevlisi<br/>Form/kayıt: CKK.FR.006"] --> B["Toplama planına ekle: Tıbbi Atık Hizmetleri<br/>Süreç sahibi: TAH; İMİŞ/Hukuk/Mali Hizmetler<br/>Pozisyon: TAH Birim Sorumlusu; İMİŞ Sözleşme Takip Sorumlusu<br/>Form/kayıt: CKK.FR.006 / CKK.FR.025"]
    B --> C["Atığı üreticiden al: lisanslı yüklenici<br/>Süreç sahibi: TAH<br/>Pozisyon: TAH Planlama Görevlisi; lisanslı taşıyıcı koordinatörü<br/>Form/kayıt: CKK.FR.006"]
    C --> D{"Ambalaj ve taşıma koşulu uygun mu? TAH kontrolü<br/>Süreç sahibi: Lisanslı taşıyıcı (operasyon); TAH hizmet kontrolü<br/>Pozisyon: Yüklenici Ekip Sorumlusu; TAH Teknik Görevlisi<br/>Form/kayıt: CKK.FR.006 / teslim fişi"}
    D -->|"Hayır"| E["Ret ve üreticiye düzeltme: TAH<br/>Süreç sahibi: TAH; üretici düzeltmesi<br/>Pozisyon: TAH Birim Sorumlusu; üretici atık sorumlusu<br/>Form/kayıt: CKK.FR.006 / uygunsuzluk kaydı"]
    E --> C
    D -->|"Evet"| F["Lisanslı araçla sterilizasyona taşı: yüklenici<br/>Süreç sahibi: Lisanslı taşıyıcı; TAH izler<br/>Pozisyon: Lisanslı Araç Ekibi; TAH Hizmet Zinciri Görevlisi<br/>Form/kayıt: CKK.FR.006 / taşıma-tartım zinciri"]
    F --> G["Sterilize et ve doğrula: lisanslı tesis<br/>Süreç sahibi: Lisanslı tesis; TAH doğrular<br/>Pozisyon: Tesis Operasyon Sorumlusu; TAH Teknik Görevlisi<br/>Form/kayıt: CKK.FR.006 / sterilizasyon doğrulama"]
    G --> H{"Sterilizasyon uygun mu? TAH doğrular<br/>Süreç sahibi: TAH + BTİ<br/>Pozisyon: TAH Hizmet Zinciri Görevlisi; BTİ Kabul Görevlisi<br/>Form/kayıt: CKK.FR.006 / CKK.FR.005"}
    H -->|"Hayır"| G
    H -->|"Evet"| I["Kalıntıyı P12 bertaraf akışına aktar: TAH + BTİ<br/>Süreç sahibi: TAH; İMİŞ/Mali Hizmetler katkısı<br/>Pozisyon: TAH Birim Sorumlusu; İMİŞ ödeme dosyası sorumlusu<br/>Form/kayıt: CKK.FR.006 / mutabakat"]
```

### P16 — Aylık vektör ve dezenfeksiyon programı

```mermaid
flowchart TB
    A["Tesis listesi ve daire talepleri: VM<br/>Süreç sahibi: Atık Yönetimi – Vektör Birimi<br/>Pozisyon: Vektör Birim Sorumlusu; kayıt/planlama görevlisi<br/>Form/kayıt: CKK.FR.007 / tesis listesi"] --> B["Aylık program: VM<br/>Süreç sahibi: Vektör Birimi<br/>Pozisyon: Vektör Birim Sorumlusu; saha uygulama görevlisi<br/>Form/kayıt: CKK.FR.007 / aylık program"]
    B --> C["Ürün, ekip ve güvenlik kontrolü: VM<br/>Süreç sahibi: Vektör Birimi<br/>Pozisyon: Vektör Birim Sorumlusu; uygulama teknik görevlisi<br/>Form/kayıt: CKK.FR.007 / ürün-ekip kontrolü"]
    C --> D["Saha erişimi ve uygulama emri: VM + tesis sahibi<br/>Süreç sahibi: Vektör Birimi; tesis sahibi<br/>Pozisyon: Vektör Saha Uygulama Teknik Görevlisi; tesis sorumlusu<br/>Form/kayıt: CKK.FR.007 / günlük iş emri"]
    D --> E["İlaçlama/dezenfeksiyon: VM ekibi<br/>Süreç sahibi: Vektör Birimi<br/>Pozisyon: Vektör Saha Uygulama Ekibi<br/>Form/kayıt: CKK.FR.007 / uygulama kaydı"]
    E --> F["İşlem formu ve değişiklik kaydı: VM<br/>Süreç sahibi: Vektör Birimi<br/>Pozisyon: Vektör Saha Uygulama Görevlisi; kayıt sorumlusu<br/>Form/kayıt: CKK.FR.007"]
    F --> G["Etkinlik değerlendirmesi: VM + ilgili kurum<br/>Süreç sahibi: Vektör Birimi; ilgili kurum katkısı<br/>Pozisyon: Vektör Birim Sorumlusu; Süreç/Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.007 / sonuç kaydı"]
```

### P18 — Cadde temizliği, saha yeterliliği ve hakediş

```mermaid
flowchart TB
    A["Talep/rutin/etkinlik kaydı: SMÇVB<br/>Süreç sahibi: SMÇVB; Cadde-Bulvar Temizlik Şubesi hizmet sahibi<br/>Pozisyon: EBYS/Evrak Görevlisi; Saha Programlama Birim Sorumlusu<br/>Form/kayıt: CKK.FR.001 / CKK.FR.009"] --> B["Yol ve görev alanı kontrolü: SPT<br/>Süreç sahibi: Cadde-Bulvar Temizlik – SPT<br/>Pozisyon: SPT Birim Sorumlusu; görev alanı kontrol görevlisi<br/>Form/kayıt: CKK.FR.009 / CKK.FR.002"]
    B --> C["Saha inceleme ve güzergâh: AMSK<br/>Süreç sahibi: AMSK<br/>Pozisyon: AMSK Birim Sorumlusu; saha kontrol görevlisi<br/>Form/kayıt: CKK.FR.004 / CKK.FR.009"]
    C --> D["Temizlik programı ve uygunluk kontrolü: SPT<br/>Süreç sahibi: SPT<br/>Pozisyon: SPT Birim Sorumlusu; Rota Planlama Uzmanı<br/>Form/kayıt: CKK.FR.009"]
    D --> E["Plana göre temizlik: PERAŞ/yüklenici<br/>Süreç sahibi: SPT; PERAŞ/yüklenici<br/>Pozisyon: Operasyon Sorumlusu; saha ekibi/araç operatörü<br/>Form/kayıt: CKK.FR.009 / D37.FR.101 (onaylı günlük çalışma)"]
    E --> F{"Saha işi yeterli mi? AMSK<br/>Süreç sahibi: AMSK; SPT tekrar iş emri<br/>Pozisyon: Saha Kontrol Görevlisi; SPT Birim Sorumlusu<br/>Form/kayıt: CKK.FR.009 / CKK.FR.013"}
    F -->|"Hayır"| G["Tekrar iş emri: SPT<br/>Süreç sahibi: SPT; AMSK gerçekleşme kanıtı<br/>Pozisyon: SPT Birim Sorumlusu; Teknik Gerçekleşme Kontrol Görevlisi<br/>Form/kayıt: CKK.FR.010"]
    G --> E
    F -->|"Evet"| H["Hakediş ve gerçekleşme eki: SPT + AMSK<br/>Süreç sahibi: Yetkili hakediş kontrol/komisyonu; CBTŞ Müdürü<br/>Pozisyon: Kontrol Teşkilatı; Hakediş Komisyonu<br/>Form/kayıt: CKK.FR.010"]
    H --> I["Hakediş inceleme/imza: yetkili kontrol ve CBTŞ Müdürü<br/>Süreç sahibi: İMİŞ; Mali Hizmetler ödeme<br/>Pozisyon: İMİŞ Ödeme Dosyası Sorumlusu; yetkili mali personel<br/>Form/kayıt: CKK.FR.010 / CKK.FR.025 / EBYS"]
    I --> J["Ödeme dosyası: İdari-Mali → Mali Hizmetler<br/>Süreç sahibi: İlgili süreç sahibi birim<br/>Pozisyon: İlgili Birim Sorumlusu / teknik görevli<br/>Form/kayıt: İlgili EBYS/işletme kaydı"]
```

### P22 — Belediye tesisleri çevre izin/uyum takibi

```mermaid
flowchart TB
    A["Tesis envanteri ve izin takvimi: ÇYİ<br/>Süreç sahibi: ÇYİ Birimi; tesis sahibi şubeler<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu; tesis birim sorumluları<br/>Form/kayıt: CKK.FR.011"] --> B["Teknik dosya: tesis sahibi birim + ÇYİ<br/>Süreç sahibi: ÇYİ; ilgili tesis birimleri<br/>Pozisyon: Çevre Uyum Uzmanı; tesis teknik sorumlusu<br/>Form/kayıt: CKK.FR.011"]
    B --> C["Başvuru ve ek bilgi takibi: ÇYİ<br/>Süreç sahibi: İzin sahibi teknik birim; ÇYİ koordinasyonu<br/>Pozisyon: Tesis Birim Sorumlusu; Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.011 / başvuru ekleri"]
    C --> D["İzin/lisans kararı: yetkili İl Müdürlüğü/Bakanlık<br/>Süreç sahibi: ÇYİ; yetkili İl Müdürlüğü/Bakanlık karar makamı<br/>Pozisyon: Çevre Uyum Uzmanı; EBYS/izin sistemi görevlisi<br/>Form/kayıt: CKK.FR.011 / izin sistemi"]
    D --> E["Koşulları işletmeye aktar: tesis sahibi birim<br/>Süreç sahibi: Tesis sahibi şube<br/>Pozisyon: Tesis Birim Sorumlusu; işletme/yüklenici sorumlusu<br/>Form/kayıt: CKK.FR.011"]
    E --> F["Ölçüm, beyan ve kayıt kontrolü: tesis sahibi + ÇYİ<br/>Süreç sahibi: Tesis sahibi şube; ÇYİ koordinasyonu<br/>Pozisyon: Tesis teknik sorumlusu; laboratuvar uzmanı<br/>Form/kayıt: CKK.FR.011 / ölçüm-beyan kaydı"]
    F --> G{"Uygunsuzluk var mı?<br/>Süreç sahibi: ÇYİ; tesis sahibi şube<br/>Pozisyon: Çevre Uyum Uzmanı; Şube Müdürü<br/>Form/kayıt: CKK.FR.011 / CKK.FR.013"}
    G -->|"Evet"| H["Düzeltici iş ve kapanış kanıtı: tesis sahibi + ÇYİ<br/>Süreç sahibi: Tesis sahibi şube; ÇYİ<br/>Pozisyon: Tesis Birim Sorumlusu; Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.011 / CKK.FR.013"]
    H --> F
    G -->|"Hayır"| I["Uyum kaydını kapat: ÇYİ<br/>Süreç sahibi: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu<br/>Form/kayıt: CKK.FR.011 / kapanış kaydı"]
```

### P23 — Mahalli Çevre Kurulu kararı

```mermaid
flowchart TB
    A["Gündem ihtiyacı ve teknik dayanak: konu sahibi birim<br/>Süreç sahibi: Konu sahibi teknik birim; koordinasyon ÇYİ<br/>Pozisyon: Teknik Birim Sorumlusu; Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.012"] --> B["Yetki/hukuk incelemesi: ÇYİ + Hukuk<br/>Süreç sahibi: ÇYİ; Hukuk ve paydaş daireler<br/>Pozisyon: Çevre Uyum Uzmanı; Hukuk temsilcisi<br/>Form/kayıt: CKK.FR.012 / yetki-etki notu"]
    B --> C["Belediye görüşü ve resmi iletim: ÇYİ<br/>Süreç sahibi: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu; teknik uzman<br/>Form/kayıt: CKK.FR.012 / kurul dosyası"]
    C --> D["Kurul/sekretarya kararı: yetkili Valilik/İl Müdürlüğü<br/>Süreç sahibi: ÇYİ/DB görevlendirmeli temsilci; karar Valilik/İl Müdürlüğünde<br/>Pozisyon: Çevre Uyum Uzmanı; resmî kurul temsilcisi<br/>Form/kayıt: CKK.FR.012 / EBYS / kurul tutanağı"]
    D --> E["Belediye yükümlülüğü ve sorumlu/termin: ÇYİ + SMÇVB<br/>Süreç sahibi: ÇYİ<br/>Pozisyon: Çevre Uyum Uzmanı; Hukuk / ilgili teknik temsilci<br/>Form/kayıt: CKK.FR.012 / yükümlülük çizelgesi"]
    E --> F["Uygulama kanıtı: atanmış teknik birim<br/>Süreç sahibi: SMÇVB; karar sahibi teknik şube<br/>Pozisyon: Koordinasyon Birim Sorumlusu; teknik birim sorumlusu<br/>Form/kayıt: CKK.FR.012 / iş emri-kanıt"]
    F --> G["Sonuç bildirimi ve arşiv: ÇYİ<br/>Süreç sahibi: ÇYİ<br/>Pozisyon: Çevre Uyum Uzmanı; EBYS/Evrak Görevlisi<br/>Form/kayıt: CKK.FR.012 / arşiv"]
```

### Süreç sorumluluğu kontrol notları
- P01–P23 kodlarının tüm adım sahipleri matriste tanımlıdır; yukarıdaki Mermaid akışları görsel özettir.
- Dış idare kutuları, belediyenin karar yetkisini temsil etmez. İzin/karar/kurul sekretaryası yetkisi ilgili kurumda kalır.
- İsim bazlı görevlendirme yerine birim rolü yazılmıştır; resmi görev tanımı ve imza yönergesi yürürlüğe girince personel atamaları ayrıca yapılır.


## 13. Adım, pozisyon ve form bilgisi eklenmiş süreç diyagramları

Her kutuda sorumluluk matrisindeki **süreç adımı, sorumlu birim, görevli pozisyon, o adımda kullanılan form/kayıt ve adım çıktısı** gösterilmiştir. Süreç sahibi her akışın başındadır. Form kodu yoksa mevcut resmî sistem/işletme kaydı kullanılır; yeni kod varsayılmamıştır.

### P01 — Yıllık iş programı, hedef ve kaynak planlama
**Süreç sahibi:** Daire Başkanı.
```mermaid
flowchart TB
    N1["P01.1: Süreç sahibi: Daire Başkanı<br/> Önceki yıl hedef, gecikme, olay ve kapasite verisini toplama<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.015<br/>Adım çıktısı: Doğrulanmış baz veri ve açık veri listesi"]
    N2["P01.2: Süreç sahibi: Daire Başkanı<br/> İlçe, tesis, saha ve mevzuat kaynaklı ihtiyaçları belirleme<br/>Sorumlu birim: İlgili teknik birim<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.015<br/>Adım çıktısı: İhtiyaç ve risk kaydı"]
    N1 --> N2
    N3["P01.3: Süreç sahibi: Daire Başkanı<br/> Şubelerin hedef, işgücü, araç, yatırım ve satın alma taslaklarını birleştirme<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.015<br/>Adım çıktısı: Şube bazlı hedef/kaynak tablosu"]
    N2 --> N3
    N4["P01.4: Süreç sahibi: Daire Başkanı<br/> Bütçe ve performans programıyla eşleştirme<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.015<br/>Adım çıktısı: Bütçe teklifi ve performans göstergeleri"]
    N3 --> N4
    N5["P01.5: Süreç sahibi: Daire Başkanı<br/> Daire planını inceleme ve sunma<br/>Sorumlu birim: DB<br/>Pozisyon: Daire Başkanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.015<br/>Adım çıktısı: Daire Başkanlığı onay/üst makama sunuş"]
    N4 --> N5
    N6["P01.6: Süreç sahibi: Daire Başkanı<br/> Aylık/üç aylık gerçekleşmeyi izleme, sapma işi açma<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.015 / CKK.FR.013<br/>Adım çıktısı: İzleme tablosu, sorumlu ve terminli düzeltici iş"]
    N5 --> N6
```

### P02 — Mevzuat, yetki devri ve kontrollü doküman
**Süreç sahibi:** Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi.
```mermaid
flowchart TB
    N1["P02.1: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> Resmî Gazete, Bakanlık, İl Müdürlüğü, meclis ve protokol değişikliğini izleme<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.017<br/>Adım çıktısı: Mevzuat takip kaydı ve tarih"]
    N2["P02.2: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> Etkilenen görev, süreç, yetki, süre ve yaptırımı belirleme<br/>Sorumlu birim: Konu sahibi teknik birim<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.017<br/>Adım çıktısı: Etki analizi; belirsiz yetki işaretlenir"]
    N1 --> N2
    N3["P02.3: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> Yetki devri/lisans/protokolün güncelliğini yazılı doğrulama<br/>Sorumlu birim: ÇİYD veya ilgili teknik birim<br/>Pozisyon: Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.017<br/>Adım çıktısı: Yetki dayanak dosyası"]
    N2 --> N3
    N4["P02.4: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> Süreç, form, görev tanımı ve bilgi sistemi değişiklik taslağını hazırlama<br/>Sorumlu birim: Süreç sahibi şube<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.017<br/>Adım çıktısı: Revizyon talebi ve değişiklik izi"]
    N3 --> N4
    N5["P02.5: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> Hukuk/amir kontrolü ve onay<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: Daire Başkanı<br/>Form/kayıt: CKK.FR.017<br/>Adım çıktısı: Onaylı kontrollü sürüm"]
    N4 --> N5
    N6["P02.6: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> Duyuru, eğitim, eski sürümü kaldırma ve arşivleme<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.017 / eğitim kaydı<br/>Adım çıktısı: Dağıtım/katılım kaydı ve arşiv"]
    N5 --> N6
```

### P03 — Başvuru, ihbar ve kurum yazısının kabulü, yönlendirilmesi, kapanışı
**Süreç sahibi:** Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi.
```mermaid
flowchart TB
    N1["P03.1: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> EBYS/çağrı merkezi/başvuru kanalından gelen işi kayıt ve süreye bağlama<br/>Sorumlu birim: SMÇVB (süreç koordinasyonu)<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.001 / EBYS / CKK.FR.026<br/>Adım çıktısı: Başvuru no, geliş tarihi, yasal süre"]
    N2["P03.2: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> Konu, adres, aciliyet, veri ihtiyacı ve yetki alanını sınıflandırma<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.001<br/>Adım çıktısı: Yetki-süre sınıflama kaydı"]
    N1 --> N2
    N3["P03.3: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> İş emrini doğru teknik birime atama; görev dışıysa gerekçeli sevk<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.001 / CKK.FR.026<br/>Adım çıktısı: Atama/sevk ve teslim izi"]
    N2 --> N3
    N4["P03.4: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> Saha incelemesi, belge ve teknik yanıtı hazırlama<br/>Sorumlu birim: Konu sahibi birim<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.004<br/>Adım çıktısı: Tutanak, fotoğraf, veri ve taslak yanıt"]
    N3 --> N4
    N5["P03.5: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> Yanıtı teknik/yetki açısından kontrol edip imzaya sunma<br/>Sorumlu birim: İlgili şube müdürü<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: EBYS / CKK.FR.026<br/>Adım çıktısı: Kontrol edilmiş cevap ve imza rotası"]
    N4 --> N5
    N6["P03.6: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> Yanıtı gönderme, sonucu ve kapanış kanıtını kaydetme<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: EBYS / CKK.FR.026<br/>Adım çıktısı: Gönderim belgesi, çözüm/kapanış kodu"]
    N5 --> N6
```

### P04 — Satın alma, yapım, hizmet alımı ve sözleşme
**Süreç sahibi:** Talep sahibi teknik şube.
```mermaid
flowchart TB
    N1["P04.1: Süreç sahibi: Talep sahibi teknik şube<br/> İhtiyaç, miktar, gerekçe ve bütçe ihtiyacını tanımlama<br/>Sorumlu birim: Talep sahibi teknik birim<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.016<br/>Adım çıktısı: İhtiyaç talep dosyası"]
    N2["P04.2: Süreç sahibi: Talep sahibi teknik şube<br/> Teknik şartname, ölçülebilir kabul kriteri ve iş programı hazırlama<br/>Sorumlu birim: Talep sahibi teknik birim<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.016<br/>Adım çıktısı: Şartname teknik kontrolü"]
    N1 --> N2
    N3["P04.3: Süreç sahibi: Talep sahibi teknik şube<br/> İhale/temin yöntemi, ödenek ve dosya tamlığını kontrol etme<br/>Sorumlu birim: İMİŞ ve yetkili satın alma birimi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.024<br/>Adım çıktısı: Usul ve ödenek kontrol listesi"]
    N2 --> N3
    N4["P04.4: Süreç sahibi: Talep sahibi teknik şube<br/> İhale, sözleşme, yer teslimi ve başlangıç toplantısını yürütme<br/>Sorumlu birim: Yetkili satın alma/ihale birimi<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: EKAP / CKK.FR.025<br/>Adım çıktısı: İhale ve sözleşme dosyası"]
    N3 --> N4
    N5["P04.5: Süreç sahibi: Talep sahibi teknik şube<br/> İşin saha/teslim kontrolü ve uygunsuzluğu yönetme<br/>Sorumlu birim: Teknik kontrol görevlisi, talep sahibi şube<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.010 / CKK.FR.013<br/>Adım çıktısı: Günlük kontrol, uygunsuzluk ve düzeltme"]
    N4 --> N5
    N6["P04.6: Süreç sahibi: Talep sahibi teknik şube<br/> Hakediş, muayene-kabul, ödeme eki ve garanti takibi<br/>Sorumlu birim: Teknik kabul komisyonu/şube<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.010 / CKK.FR.025<br/>Adım çıktısı: Onaylı hakediş/kabul ve ödeme dayanağı"]
    N5 --> N6
```

### P05 — Personel yetkinliği ve daire içi eğitim materyali
**Süreç sahibi:** İdari ve Mali İşler Şefliği; eğitim planlamasında İnsan Kaynakları.
```mermaid
flowchart TB
    N1["P05.1: Süreç sahibi: İdari ve Mali İşler Şefliği; eğitim planlamasında İnsan Kaynakları<br/> Yetkinlik/mevzuat açığını belirleme<br/>Sorumlu birim: Şube müdürlükleri<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.014 / ihtiyaç kaydı<br/>Adım çıktısı: Eğitim ihtiyaç analizi"]
    N2["P05.2: Süreç sahibi: İdari ve Mali İşler Şefliği; eğitim planlamasında İnsan Kaynakları<br/> Hedef grup, materyal ve teknik şartnameyi tanımlama<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.014<br/>Adım çıktısı: Eğitim materyali talebi"]
    N1 --> N2
    N3["P05.3: Süreç sahibi: İdari ve Mali İşler Şefliği; eğitim planlamasında İnsan Kaynakları<br/> Tasarım gerekiyorsa birim talebini iletişim/tasarım sürecine aktarma<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.014<br/>Adım çıktısı: Tasarım talebi ve onaylı prova"]
    N2 --> N3
    N4["P05.4: Süreç sahibi: İdari ve Mali İşler Şefliği; eğitim planlamasında İnsan Kaynakları<br/> Satın alma gerekiyorsa satın alma alt sürecini başlatma<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.014 / satın alma dosyası<br/>Adım çıktısı: Onaylı temin dosyası"]
    N3 --> N4
    N5["P05.5: Süreç sahibi: İdari ve Mali İşler Şefliği; eğitim planlamasında İnsan Kaynakları<br/> Materyal teslimi, teknik kabul ve dağıtım<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.014 / teslim-kabul kaydı<br/>Adım çıktısı: Teslim/kabul ve sürüm kaydı"]
    N4 --> N5
    N6["P05.6: Süreç sahibi: İdari ve Mali İşler Şefliği; eğitim planlamasında İnsan Kaynakları<br/> Eğitim, katılım ve yeterlilik değerlendirmesi<br/>Sorumlu birim: İnsan Kaynakları ile İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.014 / İK katılım-yetkinlik kaydı<br/>Adım çıktısı: Katılım ve yetkinlik kaydı"]
    N5 --> N6
```

### P06 — PTD/ÇBD/ÇED kurum görüşü ve belediye projesinin ÇED dosyası takibi
**Süreç sahibi:** Çevre Yönetimi ve Uyum Şube Müdürlüğü – ÇED ve Kurum Görüşleri Birimi.
```mermaid
flowchart TB
    N1["P06.1: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü – ÇED ve Kurum Görüşleri Birimi<br/> Görüş talebini veya belediye projesi dosya talebini kaydetme, son tarihi açma<br/>Sorumlu birim: ÇED Birimi<br/>Pozisyon: ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: EBYS / CKK.FR.018<br/>Adım çıktısı: EBYS kaydı ve takvim"]
    N2["P06.2: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü – ÇED ve Kurum Görüşleri Birimi<br/> Dosya özeti, ekler, proje sahibi ve konumu inceleme<br/>Sorumlu birim: ÇED Birimi<br/>Pozisyon: ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.018 / eksik belge listesi<br/>Adım çıktısı: Tamlık/eksik belge listesi"]
    N1 --> N2
    N3["P06.3: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü – ÇED ve Kurum Görüşleri Birimi<br/> İlgili belediye dairelerine konu bazlı görüş işi açma<br/>Sorumlu birim: ÇED Birimi<br/>Pozisyon: ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.018 / görüş dağıtım çizelgesi<br/>Adım çıktısı: Görüş dağıtım çizelgesi ve termin"]
    N2 --> N3
    N4["P06.4: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü – ÇED ve Kurum Görüşleri Birimi<br/> Saha/veri incelemesi ve gerekçeli teknik görüş üretme<br/>Sorumlu birim: Görevlendirilen teknik birim<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.018 / CKK.FR.004<br/>Adım çıktısı: Dayanaklı birim görüşü, çekince/koşul"]
    N3 --> N4
    N5["P06.5: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü – ÇED ve Kurum Görüşleri Birimi<br/> Görüşleri birleştirme, gerekiyorsa toplantı/İDK/İDK benzeri oturuma katılımı koordine etme<br/>Sorumlu birim: ÇED Birimi<br/>Pozisyon: ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.018 / toplantı tutanağı<br/>Adım çıktısı: Konsolide görüş ve toplantı tutanağı"]
    N4 --> N5
    N6["P06.6: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü – ÇED ve Kurum Görüşleri Birimi<br/> Yetki/hukuk ve imza kontrolü sonrası görüşü gönderme<br/>Sorumlu birim: Şube Müdürü/DB yetki-imza düzenine göre<br/>Pozisyon: Daire Başkanı<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: EBYS / CKK.FR.018<br/>Adım çıktısı: İmzalı resmî kurum görüşü"]
    N5 --> N6
    N7["P06.7: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü – ÇED ve Kurum Görüşleri Birimi<br/> Ek bilgi, olumsuz görüşe yanıt, nihai karar ve belediye koşullarını izleme<br/>Sorumlu birim: ÇED Birimi<br/>Pozisyon: ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: E-ÇED / EBYS / CKK.FR.018<br/>Adım çıktısı: E-ÇED/EBYS takip kaydı ve görev devri"]
    N6 --> N7
```

### P07 — Çevresel denetim ve yetki devriyle yürütülen izleme
**Süreç sahibi:** Çevre Yönetimi ve Uyum Şube Müdürlüğü – Çevre İzleme ve Yetki Devri Denetimi Birimi.
```mermaid
flowchart TB
    N1["P07.1: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü – Çevre İzleme ve Yetki Devri Denetimi Birimi<br/> Şikâyet/programı kaydetme, saha ve konu sınıflama<br/>Sorumlu birim: ÇİYD<br/>Pozisyon: Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: EBYS / CKK.FR.001<br/>Adım çıktısı: Denetim/ihbar dosyası"]
    N2["P07.2: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü – Çevre İzleme ve Yetki Devri Denetimi Birimi<br/> Konu için belediye görevi, yetki devri, protokol ve coğrafi sınırı doğrulama<br/>Sorumlu birim: ÇİYD<br/>Pozisyon: Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: yetki kontrol / CKK.FR.017<br/>Adım çıktısı: Yetki kontrol listesi"]
    N1 --> N2
    N3["P07.3: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü – Çevre İzleme ve Yetki Devri Denetimi Birimi<br/> Yetki yoksa yetkili idareye sevk ve takibi<br/>Sorumlu birim: ÇİYD<br/>Pozisyon: Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: EBYS sevk kaydı<br/>Adım çıktısı: Sevk yazısı ve takip tarihi"]
    N2 --> N3
    N4["P07.4: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü – Çevre İzleme ve Yetki Devri Denetimi Birimi<br/> Yetki varsa ekip, yöntem, ölçüm ve güvenlik planı hazırlama<br/>Sorumlu birim: ÇİYD<br/>Pozisyon: Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.004<br/>Adım çıktısı: Denetim görevlendirme ve ölçüm planı"]
    N3 --> N4
    N5["P07.5: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü – Çevre İzleme ve Yetki Devri Denetimi Birimi<br/> Saha denetimi, fotoğraf/tutanak/numune zinciri<br/>Sorumlu birim: ÇİYD<br/>Pozisyon: Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.004<br/>Adım çıktısı: Tutanak ve delil zinciri"]
    N4 --> N5
    N6["P07.6: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü – Çevre İzleme ve Yetki Devri Denetimi Birimi<br/> Bulguyu değerlendirme, düzeltici süre/yaptırım teklifini dayanaklandırma<br/>Sorumlu birim: ÇİYD<br/>Pozisyon: Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.013<br/>Adım çıktısı: Teknik değerlendirme ve yetkili makama sevk"]
    N5 --> N6
    N7["P07.7: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü – Çevre İzleme ve Yetki Devri Denetimi Birimi<br/> Yetkili kararı/uygunluğu doğrulama, ihbar sahibine bildirme, kapatma<br/>Sorumlu birim: ÇİYD<br/>Pozisyon: Çevre İzleme Birim Sorumlusu / Saha İzleme-Uzmanı<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: EBYS / CKK.FR.013 / CKK.FR.026<br/>Adım çıktısı: Sonuç ve kapanış kanıtı"]
    N6 --> N7
```

### P22 — Belediye tesisleri için çevre yönetimi, izin ve uygunluk takibi (önceki süreç envanterinde açık süreç olarak eksikti)
**Süreç sahibi:** Çevre Yönetimi ve Uyum – Çevre Yönetimi ve İzinler Birimi.
```mermaid
flowchart TB
    N1["P22.1: Süreç sahibi: Çevre Yönetimi ve Uyum – Çevre Yönetimi ve İzinler Birimi<br/> Belediyeye ait/işletilen tesis, faaliyet ve izin yükümlülüklerini envantere alma<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.011<br/>Adım çıktısı: Tesis-faaliyet-izin envanteri"]
    N2["P22.2: Süreç sahibi: Çevre Yönetimi ve Uyum – Çevre Yönetimi ve İzinler Birimi<br/> Her tesis için çevre izin/lisans, beyan, ölçüm ve yenileme takvimini belirleme<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Form/kayıt: CKK.FR.011<br/>Adım çıktısı: Tesis bazlı uyum takvimi"]
    N1 --> N2
    N3["P22.3: Süreç sahibi: Çevre Yönetimi ve Uyum – Çevre Yönetimi ve İzinler Birimi<br/> İzin/lisans başvuru dosyasını ve teknik ekleri hazırlama<br/>Sorumlu birim: İzin sahibi teknik birim<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.011<br/>Adım çıktısı: Başvuru kontrol listesi"]
    N2 --> N3
    N4["P22.4: Süreç sahibi: Çevre Yönetimi ve Uyum – Çevre Yönetimi ve İzinler Birimi<br/> Başvuruyu yetkili Çevre İl Müdürlüğü/Bakanlık sistemine iletme ve eksikleri yanıtlama<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.011<br/>Adım çıktısı: Başvuru/ek bilgi yazışması"]
    N3 --> N4
    N5["P22.5: Süreç sahibi: Çevre Yönetimi ve Uyum – Çevre Yönetimi ve İzinler Birimi<br/> İzin koşullarını işletme talimatı, izleme ve sözleşme kontrolüne aktarma<br/>Sorumlu birim: Tesis sahibi şube<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.011<br/>Adım çıktısı: Koşul-işletme eşleme çizelgesi"]
    N4 --> N5
    N6["P22.6: Süreç sahibi: Çevre Yönetimi ve Uyum – Çevre Yönetimi ve İzinler Birimi<br/> Ölçüm, beyan, atık kayıtları ve süreleri doğrulama<br/>Sorumlu birim: Tesis sahibi şube; mevzuat koordinasyonu ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.011<br/>Adım çıktısı: Ölçüm/beyan ve uyum kanıtı"]
    N5 --> N6
    N7["P22.7: Süreç sahibi: Çevre Yönetimi ve Uyum – Çevre Yönetimi ve İzinler Birimi<br/> Sapma, ihlal veya süresi dolan izin için düzeltici iş ve üst yönetim bildirimi<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: Daire Başkanı<br/>Form/kayıt: CKK.FR.011<br/>Adım çıktısı: Düzeltici faaliyet, yenileme ve kapanış kaydı"]
    N6 --> N7
```

### P23 — Mahalli Çevre Kurulu gündem, karar ve uygulama takibi (önceki envanterde açık süreç olarak eksikti)
**Süreç sahibi:** Çevre Yönetimi ve Uyum Şube Müdürlüğü.
```mermaid
flowchart TB
    N1["P23.1: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü<br/> Daireyi ilgilendiren gündem/karar teklifini ve dayanakları belirleme<br/>Sorumlu birim: Konu sahibi teknik birim<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.012<br/>Adım çıktısı: Gündem önerisi ve teknik gerekçe"]
    N2["P23.2: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü<br/> Mevzuat, görev yetkisi ve paydaş etkisini inceleme<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.012<br/>Adım çıktısı: Yetki ve etki notu"]
    N1 --> N2
    N3["P23.3: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü<br/> Büyükşehir görüşünü ve sunum eklerini hazırlama<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.012<br/>Adım çıktısı: Kurul dosyası ve görüş metni"]
    N2 --> N3
    N4["P23.4: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü<br/> Kurul sekretaryasına resmi iletim, toplantı/katılım ve tutanak takibi<br/>Sorumlu birim: ÇYİ/DB tarafından görevlendirilen temsilci<br/>Pozisyon: Daire Başkanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.012<br/>Adım çıktısı: Resmî yazı, katılım ve tutanak"]
    N3 --> N4
    N5["P23.5: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü<br/> Kurul kararındaki sorumlu, süre, şart ve belediye görevini ayrıştırma<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.012<br/>Adım çıktısı: Karar yükümlülüğü çizelgesi"]
    N4 --> N5
    N6["P23.6: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü<br/> Kararı ilgili birimlere iş emri olarak dağıtma ve uygulama kanıtı isteme<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.012<br/>Adım çıktısı: Atama, termin ve kanıt"]
    N5 --> N6
    N7["P23.7: Süreç sahibi: Çevre Yönetimi ve Uyum Şube Müdürlüğü<br/> Tamamlanma/uyumsuzluğu kurula veya yetkili kuruma bildirme, arşivleme<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: Daire Başkanı<br/>Form/kayıt: CKK.FR.012<br/>Adım çıktısı: Takip yazısı ve kapalı karar kaydı"]
    N6 --> N7
```

### P08 — Atık planı, karakterizasyon ve kapasite yönetimi
**Süreç sahibi:** Atık Yönetimi – Atık Planlama ve Karakterizasyon Birimi.
```mermaid
flowchart TB
    N1["P08.1: Süreç sahibi: Atık Yönetimi – Atık Planlama ve Karakterizasyon Birimi<br/> Veri sözlüğü, dönem ve kaynak listesi açma<br/>Sorumlu birim: APK<br/>Pozisyon: Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.019<br/>Adım çıktısı: Veri talep/şema"]
    N2["P08.2: Süreç sahibi: Atık Yönetimi – Atık Planlama ve Karakterizasyon Birimi<br/> İlçe, kantar, transfer ve tesis verisini toplama, aykırılık sorgulama<br/>Sorumlu birim: APK<br/>Pozisyon: Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Katkı pozisyonu: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Form/kayıt: CKK.FR.019 / kantar verisi<br/>Adım çıktısı: Veri doğrulama ve fark listesi"]
    N1 --> N2
    N3["P08.3: Süreç sahibi: Atık Yönetimi – Atık Planlama ve Karakterizasyon Birimi<br/> Numune/karakterizasyon planlama ve sonuçları değerlendirme<br/>Sorumlu birim: APK<br/>Pozisyon: Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.019 / numune zinciri<br/>Adım çıktısı: Numune zinciri ve karakterizasyon raporu"]
    N2 --> N3
    N4["P08.4: Süreç sahibi: Atık Yönetimi – Atık Planlama ve Karakterizasyon Birimi<br/> Miktar, mevsimsellik, kapasite, risk ve yatırım ihtiyacını hesaplama<br/>Sorumlu birim: APK<br/>Pozisyon: Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Katkı pozisyonu: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Form/kayıt: CKK.FR.019<br/>Adım çıktısı: Kapasite tahmini"]
    N3 --> N4
    N5["P08.5: Süreç sahibi: Atık Yönetimi – Atık Planlama ve Karakterizasyon Birimi<br/> Yetki/görev paylaşımını ilçe ve İklim-Sıfır Atık Dairesiyle doğrulama<br/>Sorumlu birim: APK<br/>Pozisyon: Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.019 / görev-veri protokolü<br/>Adım çıktısı: Görev ve veri protokolü"]
    N4 --> N5
    N6["P08.6: Süreç sahibi: Atık Yönetimi – Atık Planlama ve Karakterizasyon Birimi<br/> Plan/hedefi onaya sunma, gerçekleşmeyi izleme<br/>Sorumlu birim: AYŞ Müdürü; veri takibi APK<br/>Pozisyon: İlgili Şube Müdürü<br/>Katkı pozisyonu: Daire Başkanı<br/>Form/kayıt: CKK.FR.015<br/>Adım çıktısı: Onaylı plan ve dönemsel revizyon"]
    N5 --> N6
```

### P09 — Aktarma istasyonu planlama, proje, yapım ve devreye alma
**Süreç sahibi:** Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi.
```mermaid
flowchart TB
    N1["P09.1: Süreç sahibi: Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi<br/> İlçe ihtiyacı ve yatırım kararını doğrulama<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.020<br/>Adım çıktısı: İhtiyaç/kapasite gerekçesi"]
    N2["P09.2: Süreç sahibi: Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi<br/> İlçe ve alternatif uygun alanı belirleme<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.020<br/>Adım çıktısı: Yer ve mülkiyet incelemesi"]
    N1 --> N2
    N3["P09.3: Süreç sahibi: Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi<br/> Alan tahsis yazısını isteme, gelen tahsisi kontrol etme<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.020 / tahsis yazısı<br/>Adım çıktısı: Tahsis yazısı"]
    N2 --> N3
    N4["P09.4: Süreç sahibi: Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi<br/> Proje istemini Etüt ve Projeler/Fen İşlerine iletme ve tasarımı inceleme<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.020 / proje kaydı<br/>Adım çıktısı: Onaylı teknik proje"]
    N3 --> N4
    N5["P09.5: Süreç sahibi: Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi<br/> ÇED/izin ihtiyacını ve kurum onayını tamamlama<br/>Sorumlu birim: ÇYİ/ÇED (izin ve görüş); AİL (proje sahibi)<br/>Pozisyon: ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.020 / izin dosyası<br/>Adım çıktısı: İzin/karar dosyası"]
    N4 --> N5
    N6["P09.6: Süreç sahibi: Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi<br/> Dosya onayı, yatırım bütçesi, ihale ve yapım kontrolü<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.016 / CKK.FR.024<br/>Adım çıktısı: Onay, ihale ve saha kontrol kaydı"]
    N5 --> N6
    N7["P09.7: Süreç sahibi: Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi<br/> Geçici/kesin kabul, işletme hazırlığı ve tesis devri<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Form/kayıt: CKK.FR.020 / CKK.FR.010<br/>Adım çıktısı: Kabul tutanağı ve işletmeye alma izni"]
    N6 --> N7
```

### P10 — Aktarma istasyonu günlük işletme ve sevk
**Süreç sahibi:** Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi.
```mermaid
flowchart TB
    N1["P10.1: Süreç sahibi: Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi<br/> İlçe kabul takvimi ve araç yetkisini doğrulama<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.005 / kabul planı<br/>Adım çıktısı: Günlük kabul planı"]
    N2["P10.2: Süreç sahibi: Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi<br/> Araç girişi, yük kaynağı/tür ve ilk görsel kontrol<br/>Sorumlu birim: AİL saha operatörü<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021<br/>Adım çıktısı: Giriş ve uygunsuzluk kaydı"]
    N1 --> N2
    N3["P10.3: Süreç sahibi: Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi<br/> Kantar tartımı, boşaltım alanı yönlendirme ve güvenlik<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.005 / CKK.FR.021 / kantar fişi<br/>Adım çıktısı: Kantar fişi ve saha kontrolü"]
    N2 --> N3
    N4["P10.4: Süreç sahibi: Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi<br/> Yükü çıkış aracına aktarma, çıkış tartımı/mühür ve hedefe sevk<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.005 / sevk irsaliyesi<br/>Adım çıktısı: Sevk irsaliyesi ve araç bilgisi"]
    N3 --> N4
    N5["P10.5: Süreç sahibi: Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi<br/> Giriş-çıkış, hedef tesis kabulü ve tonaj mutabakatı<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Form/kayıt: CKK.FR.005 / mutabakat kaydı<br/>Adım çıktısı: Eşleşme raporu"]
    N4 --> N5
    N6["P10.6: Süreç sahibi: Atık Yönetimi – Aktarma İstasyonları ve Lojistik Birimi<br/> Fark, ret, arıza ve duruşu soruşturup düzeltici iş açma<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.021 / CKK.FR.013<br/>Adım çıktısı: Olay/bakım kaydı"]
    N5 --> N6
```

### P11 — Düzenli depolama sahası yatırım ve işletme yaşam döngüsü
**Süreç sahibi:** Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi.
```mermaid
flowchart TB
    N1["P11.1: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Gelecek dönem kapasite ve yeni saha ihtiyacını belirleme<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Form/kayıt: CKK.FR.020 / kapasite planı<br/>Adım çıktısı: Kapasite/yatırım kararı"]
    N2["P11.2: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Uygunluk, mülkiyet, plan ve yer seçimini yürütme<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.020 / yer seçimi<br/>Adım çıktısı: Yer seçimi ve kurum görüşü"]
    N1 --> N2
    N3["P11.3: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Proje ve çevresel izin dosyasını hazırlama/takip etme<br/>Sorumlu birim: BTİ (proje sahibi); ÇYİ/ÇED (izin koordinasyonu)<br/>Pozisyon: ÇED ve Kurum Görüşleri Birim Sorumlusu / Çevre Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.020 / CKK.FR.011<br/>Adım çıktısı: Onaylı proje ve izin dosyası"]
    N2 --> N3
    N4["P11.4: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Yapım ihalesi, saha kontrollüğü ve geçici/kesin kabul<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.020 / CKK.FR.010<br/>Adım çıktısı: Kontrol, deney ve kabul kayıtları"]
    N3 --> N4
    N5["P11.5: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Hücre, kantar, kabul, sızıntı suyu, gaz ve güvenlik operasyonu<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.021<br/>Adım çıktısı: Günlük işletme ve çevre kayıtları"]
    N4 --> N5
    N6["P11.6: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> İzin koşulları ve çevresel izleme sonuçlarını takip etme<br/>Sorumlu birim: ÇYİ/ÇİYD<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Form/kayıt: CKK.FR.011 / çevre ölçüm kaydı<br/>Adım çıktısı: İzleme sonuçları ve uygunsuzluk"]
    N5 --> N6
    N7["P11.7: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Kapasite sonu kapanış ve kapanış sonrası izlemeyi yürütme<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.011 / kapanış-izleme dosyası<br/>Adım çıktısı: Onaylı kapanış/izleme dosyası"]
    N6 --> N7
```

### P12 — Tehlikeli olmayan katı atık kabulü ve bertarafı (30.1.2.1)
**Süreç sahibi:** Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi.
```mermaid
flowchart TB
    N1["P12.1: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Bertaraf talebi ve gerekiyorsa arıtma çamuru analiz raporunu alma<br/>Sorumlu birim: BTİ kabul birimi<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.005 / talep-analiz<br/>Adım çıktısı: Talep ve analiz uygunluk kontrolü"]
    N2["P12.2: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Analiz uygun değilse yükü kabul etmeme ve gerekçeyi bildirme<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.005 / ret kaydı<br/>Adım çıktısı: Ret kaydı ve bildirim"]
    N1 --> N2
    N3["P12.3: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Uygunsa sözleşme/kabul şartlarını düzenleme<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.005 / CKK.FR.025<br/>Adım çıktısı: Sözleşme/kabul koşulu"]
    N2 --> N3
    N4["P12.4: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Bölgesel aktarma varsa en yakın uygun istasyonu kontrol etme ve küçük araçla tesise nakil<br/>Sorumlu birim: AİL<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.005 / transfer<br/>Adım çıktısı: Transfer ve taşıma kaydı"]
    N3 --> N4
    N5["P12.5: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Araç giriş kontrolü, atık kabul kriteri ve türünü doğrulama<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.005 / kantar<br/>Adım çıktısı: Giriş/kantar ve kabul kararı"]
    N4 --> N5
    N6["P12.6: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Atık türüne göre tehlikesiz sanayi/evsel/organik akışı ayırma; uygunsuz yükü reddetme<br/>Sorumlu birim: BTİ; organikse GKB<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.005 / kabul-ret<br/>Adım çıktısı: Tür ve ret/ayırma kaydı"]
    N5 --> N6
    N7["P12.7: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Sanayi atığında makbuz/ücret işlemi; evsel atıkta boşaltma ve iki tartım ile miktar belirleme<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.005 / makbuz-kantar<br/>Adım çıktısı: Tahsilat/makbuz, brüt-dara-net kantar"]
    N6 --> N7
    N8["P12.8: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Organik atığı kompost tesisine yönlendirme, nihai miktar/bertaraf kaydını kapatma<br/>Sorumlu birim: GKB ve BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Form/kayıt: CKK.FR.005 / CKK.FR.022<br/>Adım çıktısı: Kompost kabulü ve bertaraf kaydı"]
    N7 --> N8
```

### P13 — Düzensiz döküm sahası tespit ve ıslahı (30.1.3.1)
**Süreç sahibi:** Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi.
```mermaid
flowchart TB
    N1["P13.1: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> İlçelerdeki vahşi depolama alanlarını envantere alma, tespit-kontrol programı kurma<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.021 / alan envanteri<br/>Adım çıktısı: Alan envanteri ve program"]
    N2["P13.2: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Saha incelemesi, alan sınırı, atık ve risk tespiti<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Saha Denetimi Birim Sorumlusu / Saha Denetçisi<br/>Form/kayıt: CKK.FR.004<br/>Adım çıktısı: Fotoğraflı saha tutanağı"]
    N1 --> N2
    N3["P13.3: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Alanı kapatma kararı mı, geçici düzenleme mi gerektiğini belirleme<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.013 / yetki kaydı<br/>Adım çıktısı: Teknik karar ve yetki dayanağı"]
    N2 --> N3
    N4["P13.4: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Kapatma halinde erişimi kesme; açık alanda geçici düzenleme ve makine/araç temini<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.013<br/>Adım çıktısı: Kapatma/geçici çalışma kaydı"]
    N3 --> N4
    N5["P13.5: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Düzenleme, atık kaldırma ve gerekiyorsa uygun örtü toprağını belirleme/serme<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.004 / CKK.FR.021<br/>Adım çıktısı: Metraj ve saha kontrol"]
    N4 --> N5
    N6["P13.6: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Gaz bacası ihtiyacını teknik olarak belirleme; gerekiyorsa satın alma ve montaj<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.016 / CKK.FR.010<br/>Adım çıktısı: Karar, montaj ve kabul kaydı"]
    N5 --> N6
    N7["P13.7: Süreç sahibi: Atık Yönetimi – Bertaraf Tesisleri İşletme Birimi<br/> Uyarı levhası/erişim kontrolü, bitiş ve takip planı<br/>Sorumlu birim: BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.004 / CKK.FR.013<br/>Adım çıktısı: Islah kapanış ve izleme kaydı"]
    N6 --> N7
```

### P14 — Kompost tesisi işletimi ve biyogazın değerlendirilmesi
**Süreç sahibi:** Atık Yönetimi – Geri Kazanım, Kompost ve Biyogaz Birimi.
```mermaid
flowchart TB
    N1["P14.1: Süreç sahibi: Atık Yönetimi – Geri Kazanım, Kompost ve Biyogaz Birimi<br/> Yeşil atık ve pazar atığını kaynağında/tesiste kabul, tür ve kirletici kontrolü<br/>Sorumlu birim: GKB<br/>Pozisyon: Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.005 / CKK.FR.022<br/>Adım çıktısı: Girdi ve ret kaydı"]
    N2["P14.2: Süreç sahibi: Atık Yönetimi – Geri Kazanım, Kompost ve Biyogaz Birimi<br/> Ayıklama, parçalama, yığın altı malzeme ve yığın oluşturma<br/>Sorumlu birim: GKB<br/>Pozisyon: Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.022<br/>Adım çıktısı: Günlük proses kartı"]
    N1 --> N2
    N3["P14.3: Süreç sahibi: Atık Yönetimi – Geri Kazanım, Kompost ve Biyogaz Birimi<br/> Homojenleştirme, günlük sıcaklık ölçümü, yığın yükseltme/haftalık aktarma<br/>Sorumlu birim: GKB<br/>Pozisyon: Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.022<br/>Adım çıktısı: Tarihli sıcaklık/işlem çizelgesi"]
    N2 --> N3
    N4["P14.4: Süreç sahibi: Atık Yönetimi – Geri Kazanım, Kompost ve Biyogaz Birimi<br/> Eleme ve tane boyutu kontrolü; 30 mm üstü malzeme uygun hatta geri döndürme<br/>Sorumlu birim: GKB<br/>Pozisyon: Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.022<br/>Adım çıktısı: Elek kontrolü ve yeniden işlem kaydı"]
    N3 --> N4
    N5["P14.5: Süreç sahibi: Atık Yönetimi – Geri Kazanım, Kompost ve Biyogaz Birimi<br/> İkinci aşama yığın, günlük sıcaklık ve haftalık aktarma; 20 mm üstü kontrol<br/>Sorumlu birim: GKB<br/>Pozisyon: Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.022<br/>Adım çıktısı: Olgunlaşma ve kalite kayıtları"]
    N4 --> N5
    N6["P14.6: Süreç sahibi: Atık Yönetimi – Geri Kazanım, Kompost ve Biyogaz Birimi<br/> Uygun ürünü kompost gübresi olarak kaydetme; kalıntı/uygunsuzluğu uygun bertarafa yönlendirme<br/>Sorumlu birim: GKB<br/>Pozisyon: Geri Kazanım-Kompost-Biyogaz Birim Sorumlusu / Proses Teknik Uzmanı<br/>Katkı pozisyonu: Atık Planlama ve Karakterizasyon Birim Sorumlusu / Teknik Uzman<br/>Form/kayıt: CKK.FR.022 / kalite kaydı<br/>Adım çıktısı: Ürün kalite/çıktı miktarı ve sevk"]
    N5 --> N6
    N7["P14.7: Süreç sahibi: Atık Yönetimi – Geri Kazanım, Kompost ve Biyogaz Birimi<br/> Depo biyogazını sözleşmeye uygun toplama ve tesise transfer<br/>Sorumlu birim: BTİ (saha gazı); yüklenici işletme<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.021 / gaz ölçüm<br/>Adım çıktısı: Ölçüm ve sözleşme kaydı"]
    N6 --> N7
    N8["P14.8: Süreç sahibi: Atık Yönetimi – Geri Kazanım, Kompost ve Biyogaz Birimi<br/> Elektrik üretimi ve ulusal şebekeye verme; aylık üretim miktarını ölçme<br/>Sorumlu birim: Yüklenici<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.023<br/>Adım çıktısı: Sayaç ve üretim raporu"]
    N7 --> N8
    N9["P14.9: Süreç sahibi: Atık Yönetimi – Geri Kazanım, Kompost ve Biyogaz Birimi<br/> Aylık miktar/tahakkuku hesaplayıp Mali Hizmetlere bildirme; firmaya bildirim ve mutabakat<br/>Sorumlu birim: BTİ/ilgili sözleşme yöneticisi<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.023 / tahakkuk-mutabakat<br/>Adım çıktısı: Tahakkuk, gelir ve mutabakat kaydı"]
    N8 --> N9
```

### P15 — Tıbbi atık talep, toplama, sterilizasyon ve bertaraf (30.1.2.2)
**Süreç sahibi:** Atık Yönetimi – Tıbbi Atık Hizmetleri Birimi.
```mermaid
flowchart TB
    N1["P15.1: Süreç sahibi: Atık Yönetimi – Tıbbi Atık Hizmetleri Birimi<br/> Sağlık kuruluşu/üreticiden hizmet talebini ve üretici bilgilerini alma<br/>Sorumlu birim: TAH<br/>Pozisyon: Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.006<br/>Adım çıktısı: Üretici ve talep kaydı"]
    N2["P15.2: Süreç sahibi: Atık Yönetimi – Tıbbi Atık Hizmetleri Birimi<br/> Kurum, yüklenici ve idare sözleşmesini kurma; ücret/hizmet koşulunu tanımlama<br/>Sorumlu birim: TAH<br/>Pozisyon: Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.006 / CKK.FR.025<br/>Adım çıktısı: İmzalı sözleşme"]
    N1 --> N2
    N3["P15.3: Süreç sahibi: Atık Yönetimi – Tıbbi Atık Hizmetleri Birimi<br/> Toplama talebini atık toplama planına alma ve lisanslı araç/rota planı yapma<br/>Sorumlu birim: TAH<br/>Pozisyon: Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.006<br/>Adım çıktısı: Takvim ve araç/lisans kontrolü"]
    N2 --> N3
    N4["P15.4: Süreç sahibi: Atık Yönetimi – Tıbbi Atık Hizmetleri Birimi<br/> Üreticiden atığı alma; uygun ambalaj, ayırma ve taşınabilirlik kriterini kontrol etme<br/>Sorumlu birim: Yüklenici (operasyon); TAH (hizmet kontrolü)<br/>Pozisyon: Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.006 / teslim fişi<br/>Adım çıktısı: Teslim/uygunluk fişi"]
    N3 --> N4
    N5["P15.5: Süreç sahibi: Atık Yönetimi – Tıbbi Atık Hizmetleri Birimi<br/> Uygun değilse kabul etmeme; üreticinin taşınabilir koşula getirmesini isteyip tekrar kontrol etme<br/>Sorumlu birim: TAH<br/>Pozisyon: Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.006 / ret-düzeltme<br/>Adım çıktısı: Ret/düzeltme kaydı"]
    N4 --> N5
    N6["P15.6: Süreç sahibi: Atık Yönetimi – Tıbbi Atık Hizmetleri Birimi<br/> Lisanslı araçla lisanslı sterilizasyon tesisine taşıma ve teslim<br/>Sorumlu birim: Yüklenici; TAH izler<br/>Pozisyon: Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.006 / taşıma zinciri<br/>Adım çıktısı: Taşıma ve tartım zinciri"]
    N5 --> N6
    N7["P15.7: Süreç sahibi: Atık Yönetimi – Tıbbi Atık Hizmetleri Birimi<br/> Sterilizasyon, etkinlik doğrulama ve uygun değilse tekrar işlem<br/>Sorumlu birim: Lisanslı tesis; TAH doğrular<br/>Pozisyon: Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.006 / sterilizasyon doğrulama<br/>Adım çıktısı: Sterilizasyon doğrulama"]
    N6 --> N7
    N8["P15.8: Süreç sahibi: Atık Yönetimi – Tıbbi Atık Hizmetleri Birimi<br/> Uygun işlem sonrası kalıntıyı P12 tehlikesiz katı atık bertaraf akışına bağlama<br/>Sorumlu birim: TAH ve BTİ<br/>Pozisyon: Bertaraf Tesisleri İşletme Birim Sorumlusu / Operasyon Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.006 / CKK.FR.005<br/>Adım çıktısı: Bertaraf kabul ve çevrim içi kayıt"]
    N7 --> N8
    N9["P15.9: Süreç sahibi: Atık Yönetimi – Tıbbi Atık Hizmetleri Birimi<br/> Dönemsel tonaj, fatura, hizmet ve uygunsuzluk mutabakatı<br/>Sorumlu birim: TAH<br/>Pozisyon: Tıbbi Atık Hizmetleri Birim Sorumlusu / Hizmet Zinciri Teknik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.006 / mutabakat<br/>Adım çıktısı: Mutabakat ve hizmet raporu"]
    N8 --> N9
```

### P16 — Vektörle mücadele ve biyosidal uygulama (30.1.5)
**Süreç sahibi:** Atık Yönetimi – Vektörle Mücadele ve Biyosidal Uygulama Birimi.
```mermaid
flowchart TB
    N1["P16.1: Süreç sahibi: Atık Yönetimi – Vektörle Mücadele ve Biyosidal Uygulama Birimi<br/> Belediye mülkiyetindeki bina, lojman ve sosyal tesis listesini güncel alma<br/>Sorumlu birim: VM<br/>Pozisyon: Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.007 / tesis envanteri<br/>Adım çıktısı: Tesis listesi"]
    N2["P16.2: Süreç sahibi: Atık Yönetimi – Vektörle Mücadele ve Biyosidal Uygulama Birimi<br/> Mevsimsel ihtiyaç ve dairelerden gelen talebi kayda alma<br/>Sorumlu birim: VM<br/>Pozisyon: Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.007 / talep kaydı<br/>Adım çıktısı: Talep/öncelik listesi"]
    N1 --> N2
    N3["P16.3: Süreç sahibi: Atık Yönetimi – Vektörle Mücadele ve Biyosidal Uygulama Birimi<br/> Aylık ilaçlama/dezenfeksiyon programını hazırlama ve uygunluk kontrolü<br/>Sorumlu birim: VM<br/>Pozisyon: Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.007 / aylık program<br/>Adım çıktısı: Onaylı aylık program"]
    N2 --> N3
    N4["P16.4: Süreç sahibi: Atık Yönetimi – Vektörle Mücadele ve Biyosidal Uygulama Birimi<br/> Ürün, ekip, uygulayıcı yeterliliği, doz/etiket, kişisel koruyucu donanım ve saha bildirimi kontrolü<br/>Sorumlu birim: VM<br/>Pozisyon: Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.007 / ön kontrol<br/>Adım çıktısı: Uygulama öncesi kontrol listesi"]
    N3 --> N4
    N5["P16.5: Süreç sahibi: Atık Yönetimi – Vektörle Mücadele ve Biyosidal Uygulama Birimi<br/> Program/talebi uygulama sırasına alma ve saha erişimini koordine etme<br/>Sorumlu birim: VM<br/>Pozisyon: Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.007 / günlük iş emri<br/>Adım çıktısı: Günlük iş emri"]
    N4 --> N5
    N6["P16.6: Süreç sahibi: Atık Yönetimi – Vektörle Mücadele ve Biyosidal Uygulama Birimi<br/> İlaçlama/dezenfeksiyon uygulamasını yürütme<br/>Sorumlu birim: VM<br/>Pozisyon: Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.007 / uygulama kaydı<br/>Adım çıktısı: Uygulama kaydı"]
    N5 --> N6
    N7["P16.7: Süreç sahibi: Atık Yönetimi – Vektörle Mücadele ve Biyosidal Uygulama Birimi<br/> İlgili formu doldurma; olağanüstü hallerde değişikliği belirtme<br/>Sorumlu birim: VM<br/>Pozisyon: Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.007 / uygulama formu<br/>Adım çıktısı: Form, lokasyon, tarih, ürün/miktar, ekip"]
    N6 --> N7
    N8["P16.8: Süreç sahibi: Atık Yönetimi – Vektörle Mücadele ve Biyosidal Uygulama Birimi<br/> Etkinlik, tekrar ihtiyacı, olay ve sezon verisini değerlendirme<br/>Sorumlu birim: VM<br/>Pozisyon: Vektör Birim Sorumlusu / Vektör Saha Uygulama Teknik Görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.007 / etkinlik değerlendirmesi<br/>Adım çıktısı: Sonuç ve yeni program"]
    N7 --> N8
```

### P17 — Hafriyat izni, taşıma, saha kontrolü ve geri kazanım
**Süreç sahibi:** Hafriyat Yönetimi Şube Müdürlüğü.
```mermaid
flowchart TB
    N1["P17.1: Süreç sahibi: Hafriyat Yönetimi Şube Müdürlüğü<br/> Başvuru/proje, tahmini hafriyat ve döküm/geri kazanım noktasını kaydetme<br/>Sorumlu birim: HİBS<br/>Pozisyon: Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.008 / başvuru<br/>Adım çıktısı: Başvuru dosyası"]
    N2["P17.2: Süreç sahibi: Hafriyat Yönetimi Şube Müdürlüğü<br/> Yetki, izin şartı, taşıyıcı/araç ve saha kapasitesini doğrulama<br/>Sorumlu birim: HİBS<br/>Pozisyon: Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Katkı pozisyonu: Geri Kazanım ve Depolama Sahaları Birim Sorumlusu / Teknik Görevli<br/>Form/kayıt: CKK.FR.008 / izin kontrol<br/>Adım çıktısı: İzin kontrol listesi"]
    N1 --> N2
    N3["P17.3: Süreç sahibi: Hafriyat Yönetimi Şube Müdürlüğü<br/> İzni ve HYBS/elektronik takip parametrelerini oluşturma<br/>Sorumlu birim: HİBS<br/>Pozisyon: Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: HYBS / CKK.FR.008<br/>Adım çıktısı: İzin ve sistem kaydı"]
    N2 --> N3
    N4["P17.4: Süreç sahibi: Hafriyat Yönetimi Şube Müdürlüğü<br/> Rota/taşıma sırasında saha ve kaçak döküm denetimi<br/>Sorumlu birim: Saha Denetimi ve Kaçak Dökümle Mücadele Birimi<br/>Pozisyon: Saha Denetimi Birim Sorumlusu / Saha Denetçisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: HYBS / CKK.FR.004<br/>Adım çıktısı: Denetim tutanağı/fotoğraf"]
    N3 --> N4
    N5["P17.5: Süreç sahibi: Hafriyat Yönetimi Şube Müdürlüğü<br/> Tesiste kabul, kantar ve uygun geri kazanım/depolama<br/>Sorumlu birim: GDS<br/>Pozisyon: Geri Kazanım ve Depolama Sahaları Birim Sorumlusu / Teknik Görevli<br/>Katkı pozisyonu: Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Form/kayıt: CKK.FR.008 / CKK.FR.005<br/>Adım çıktısı: Teslim/kantar ve kapasite kaydı"]
    N4 --> N5
    N6["P17.6: Süreç sahibi: Hafriyat Yönetimi Şube Müdürlüğü<br/> İzin-taşıma-teslim kayıtlarını eşleştirme; farkta inceleme açma<br/>Sorumlu birim: HİBS<br/>Pozisyon: Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Katkı pozisyonu: Saha Denetimi Birim Sorumlusu / Saha Denetçisi<br/>Form/kayıt: HYBS mutabakat / CKK.FR.008<br/>Adım çıktısı: HYBS mutabakat raporu"]
    N5 --> N6
    N7["P17.7: Süreç sahibi: Hafriyat Yönetimi Şube Müdürlüğü<br/> Kaçak döküm veya ihlalde yetkili idari işlem için dosya hazırlama/sevk<br/>Sorumlu birim: Saha Denetimi<br/>Pozisyon: Saha Denetimi Birim Sorumlusu / Saha Denetçisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.013 / sevk dosyası<br/>Adım çıktısı: Delil dosyası ve sevk/işlem takibi"]
    N6 --> N7
    N8["P17.8: Süreç sahibi: Hafriyat Yönetimi Şube Müdürlüğü<br/> Dönem raporu, sahaların kapasite ve rehabilitasyon ihtiyacını güncelleme<br/>Sorumlu birim: GDS ve HİBS<br/>Pozisyon: Hafriyat İzin ve Bilgi Sistemi Birim Sorumlusu / Teknik Görevli<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.008 / CKK.FR.015<br/>Adım çıktısı: Faaliyet/kapasite raporu"]
    N7 --> N8
```

### P18 — Cadde ve bulvar temizliği, kontrol ve hakediş (30.1.1)
**Süreç sahibi:** Cadde ve Bulvar Temizlik Şube Müdürlüğü.
```mermaid
flowchart TB
    N1["P18.1: Süreç sahibi: Cadde ve Bulvar Temizlik Şube Müdürlüğü<br/> Vatandaş talebi, etkinlik temizliği veya rutin program ihtiyacını kaydetme<br/>Sorumlu birim: SMÇVB (başvuru/süre takibi)<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.001 / etkinlik kaydı<br/>Adım çıktısı: Talep/etkinlik kaydı"]
    N2["P18.2: Süreç sahibi: Cadde ve Bulvar Temizlik Şube Müdürlüğü<br/> Yolun Büyükşehir sorumluluğunda ve kapsamda olup olmadığını doğrulama<br/>Sorumlu birim: SPT<br/>Pozisyon: Saha Programlama Birim Sorumlusu / Rota Planlama Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.009 / güzergâh-yetki<br/>Adım çıktısı: Güzergâh/yetki doğrulaması"]
    N1 --> N2
    N3["P18.3: Süreç sahibi: Cadde ve Bulvar Temizlik Şube Müdürlüğü<br/> Saha incelemesi ve güzergâh, iş türü, sıklık belirleme<br/>Sorumlu birim: AMSK<br/>Pozisyon: Araç-Makine ve Saha Kontrol Birim Sorumlusu / Saha Kontrol Görevlisi<br/>Katkı pozisyonu: Saha Programlama Birim Sorumlusu / Rota Planlama Uzmanı<br/>Form/kayıt: CKK.FR.004 / CKK.FR.009<br/>Adım çıktısı: Saha kontrol formu"]
    N2 --> N3
    N4["P18.4: Süreç sahibi: Cadde ve Bulvar Temizlik Şube Müdürlüğü<br/> İş programı ve rutin/etkinlik planı hazırlayıp uygunluk kontrolü<br/>Sorumlu birim: SPT<br/>Pozisyon: Saha Programlama Birim Sorumlusu / Rota Planlama Uzmanı<br/>Katkı pozisyonu: Araç-Makine ve Saha Kontrol Birim Sorumlusu / Saha Kontrol Görevlisi<br/>Form/kayıt: CKK.FR.009 / saha programı<br/>Adım çıktısı: Onaylı plan; uygunsuzsa revizyon"]
    N3 --> N4
    N5["P18.5: Süreç sahibi: Cadde ve Bulvar Temizlik Şube Müdürlüğü<br/> Temizlik hizmetini PERAŞ/yüklenici veya ekip aracılığıyla plana göre yürütme<br/>Sorumlu birim: SPT (operasyon sahibi)<br/>Pozisyon: Saha Programlama Birim Sorumlusu / Rota Planlama Uzmanı<br/>Katkı pozisyonu: Araç-Makine ve Saha Kontrol Birim Sorumlusu / Saha Kontrol Görevlisi<br/>Form/kayıt: CKK.FR.009 / ekip çizelgesi<br/>Adım çıktısı: Günlük ekip/araç/güzergâh çizelgesi"]
    N4 --> N5
    N6["P18.6: Süreç sahibi: Cadde ve Bulvar Temizlik Şube Müdürlüğü<br/> Yapılan işi sahada inceleme; yeterli değilse tekrar temizlik emri açma<br/>Sorumlu birim: AMSK<br/>Pozisyon: Araç-Makine ve Saha Kontrol Birim Sorumlusu / Saha Kontrol Görevlisi<br/>Katkı pozisyonu: Saha Programlama Birim Sorumlusu / Rota Planlama Uzmanı<br/>Form/kayıt: CKK.FR.009 / tekrar iş<br/>Adım çıktısı: Saha kabul/tekrar iş kaydı"]
    N5 --> N6
    N7["P18.7: Süreç sahibi: Cadde ve Bulvar Temizlik Şube Müdürlüğü<br/> Hakediş miktarını ve gerçekleşme kanıtını hazırlama<br/>Sorumlu birim: SPT<br/>Pozisyon: Saha Programlama Birim Sorumlusu / Rota Planlama Uzmanı<br/>Katkı pozisyonu: Araç-Makine ve Saha Kontrol Birim Sorumlusu / Saha Kontrol Görevlisi<br/>Form/kayıt: CKK.FR.010 / gerçekleşme eki<br/>Adım çıktısı: Hakediş eki, fotoğraf/çizelge"]
    N6 --> N7
    N8["P18.8: Süreç sahibi: Cadde ve Bulvar Temizlik Şube Müdürlüğü<br/> Hakediş inceleme süreci 33.2.2.1 kapsamında doğrulama ve imza<br/>Sorumlu birim: Yetkili hakediş kontrol/komisyonu; CBTŞ Müdürü<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Araç-Makine ve Saha Kontrol Birim Sorumlusu / Saha Kontrol Görevlisi<br/>Form/kayıt: CKK.FR.010 / onaylı hakediş<br/>Adım çıktısı: İnceleme ve imzalı hakediş"]
    N7 --> N8
    N9["P18.9: Süreç sahibi: Cadde ve Bulvar Temizlik Şube Müdürlüğü<br/> Ödeme dosyasını Mali Hizmetler Dairesine gönderme ve kayıt kapatma<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.010 / EBYS ödeme dosyası<br/>Adım çıktısı: EBYS gönderi ve ödeme dosyası"]
    N8 --> N9
```

### P19 — Çevresel eğitim ve bilgilendirme materyali
**Süreç sahibi:** İçerik sahibi teknik birim; koordinasyon İMİŞ/İnsan Kaynakları.
```mermaid
flowchart TB
    N1["P19.1: Süreç sahibi: İçerik sahibi teknik birim; koordinasyon İMİŞ/İnsan Kaynakları<br/> Eğitim/iletişim ihtiyacını ve hedef grubu tanımlama<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.014 / ihtiyaç önerisi<br/>Adım çıktısı: İhtiyaç/etkinlik önerisi"]
    N2["P19.2: Süreç sahibi: İçerik sahibi teknik birim; koordinasyon İMİŞ/İnsan Kaynakları<br/> İçeriği teknik doğruluk ve görev sınırları açısından hazırlama<br/>Sorumlu birim: Konu sahibi teknik birim<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.014 / içerik taslağı<br/>Adım çıktısı: İçerik taslağı"]
    N1 --> N2
    N3["P19.3: Süreç sahibi: İçerik sahibi teknik birim; koordinasyon İMİŞ/İnsan Kaynakları<br/> Materyal ihtiyacı, teknik şartname ve tasarım gereğini belirleme<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.014 / materyal planı<br/>Adım çıktısı: Materyal planı"]
    N2 --> N3
    N4["P19.4: Süreç sahibi: İçerik sahibi teknik birim; koordinasyon İMİŞ/İnsan Kaynakları<br/> Tasarım/temin akışını başlatma ve taslak onayı<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.014 / prova-temin<br/>Adım çıktısı: Prova ve temin kaydı"]
    N3 --> N4
    N5["P19.5: Süreç sahibi: İçerik sahibi teknik birim; koordinasyon İMİŞ/İnsan Kaynakları<br/> Materyal teslimi ve teknik kabul<br/>Sorumlu birim: ÇYİ<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İMİŞ ilgili süreç koordinatörü / yetkili kayıt görevlisi<br/>Form/kayıt: CKK.FR.014 / teslim-kabul<br/>Adım çıktısı: Teslim/kabul formu"]
    N4 --> N5
    N6["P19.6: Süreç sahibi: İçerik sahibi teknik birim; koordinasyon İMİŞ/İnsan Kaynakları<br/> Eğitim/etkinlik gerçekleştirme, katılım ve geri bildirim alma<br/>Sorumlu birim: ÇYİ veya ilgili teknik birim<br/>Pozisyon: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.014 / katılım-geribildirim<br/>Adım çıktısı: Etkinlik ve katılım kaydı"]
    N5 --> N6
    N7["P19.7: Süreç sahibi: İçerik sahibi teknik birim; koordinasyon İMİŞ/İnsan Kaynakları<br/> Etkiyi değerlendirme ve materyal revizyonu<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: Çevre Yönetimi ve İzinler Birim Sorumlusu / Çevre Uyum Uzmanı<br/>Form/kayıt: CKK.FR.014 / CKK.FR.015<br/>Adım çıktısı: Değerlendirme ve revizyon kaydı"]
    N6 --> N7
```

### P20 — Çevresel olay, tesis arızası ve hizmet sürekliliği
**Süreç sahibi:** Olayın konusu olan teknik şube; Daire Başkanı genel koordinatör.
```mermaid
flowchart TB
    N1["P20.1: Süreç sahibi: Olayın konusu olan teknik şube; Daire Başkanı genel koordinatör<br/> İhbar/alarmı kayda alma ve tehlike sınıflama<br/>Sorumlu birim: Olayın gerçekleştiği tesis/saha birimi<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.003 (trafik olayı) / CKK.FR.013 / olay kaydı<br/>Adım çıktısı: Olay numarası ve risk seviyesi"]
    N2["P20.2: Süreç sahibi: Olayın konusu olan teknik şube; Daire Başkanı genel koordinatör<br/> İnsan/çevre güvenliği için alanı izole etme ve acil kurum çağrısı<br/>Sorumlu birim: Olay yeri teknik birimi<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.003 / ilk müdahale kaydı<br/>Adım çıktısı: İlk müdahale ve çağrı kaydı"]
    N1 --> N2
    N3["P20.3: Süreç sahibi: Olayın konusu olan teknik şube; Daire Başkanı genel koordinatör<br/> Kaynağı durdurma, çevresel yayılımı sınırlama ve numune/kayıt alma<br/>Sorumlu birim: İlgili uzman birim (BTİ/GKB/AİL/TAH/VM/CBTŞ/HYŞ/ÇYUB)<br/>Pozisyon: Aktarma İstasyonları ve Lojistik Birim Sorumlusu / Kantar-Lojistik Görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.004 / numune zinciri<br/>Adım çıktısı: Teknik müdahale ve delil/numune zinciri"]
    N2 --> N3
    N4["P20.4: Süreç sahibi: Olayın konusu olan teknik şube; Daire Başkanı genel koordinatör<br/> Yetkili idare ve üst yönetime bildirim; hizmet alternatifini devreye alma<br/>Sorumlu birim: ÇYİ/ÇİYD koordinasyonu; DB<br/>Pozisyon: Daire Başkanı<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: EBYS bildirim / süreklilik planı<br/>Adım çıktısı: Bildirim ve süreklilik planı"]
    N3 --> N4
    N5["P20.5: Süreç sahibi: Olayın konusu olan teknik şube; Daire Başkanı genel koordinatör<br/> Kök neden, hasar, yükümlülük ve düzeltici faaliyeti belirleme<br/>Sorumlu birim: Olay sahibi şube<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.013 / olay raporu<br/>Adım çıktısı: Olay raporu ve aksiyon listesi"]
    N4 --> N5
    N6["P20.6: Süreç sahibi: Olayın konusu olan teknik şube; Daire Başkanı genel koordinatör<br/> Güvenli hizmete dönüşü kontrol etme ve olayı kapatma<br/>Sorumlu birim: Olay sahibi şube müdürü<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Daire Başkanı<br/>Form/kayıt: CKK.FR.013 / kapanış kanıtı<br/>Adım çıktısı: Yeniden başlatma onayı ve kapanış"]
    N5 --> N6
```

### P21 — Performans, veri kalitesi ve sürekli iyileştirme
**Süreç sahibi:** Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi.
```mermaid
flowchart TB
    N1["P21.1: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> Süreç göstergesi ve veri tanımını oluşturma<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili veri sahibi birim sorumlusu / teknik uzman<br/>Form/kayıt: CKK.FR.015 / KPI sözlüğü<br/>Adım çıktısı: KPI sözlüğü"]
    N2["P21.2: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> Aylık süreç verisi, kanıt ve dış kurum beklemesini toplama<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili veri sahibi birim sorumlusu / teknik uzman<br/>Form/kayıt: CKK.FR.015 / aylık veri seti<br/>Adım çıktısı: Aylık veri seti"]
    N1 --> N2
    N3["P21.3: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> Tutarlılık, eksik kayıt ve tekrar iş analizi<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili veri sahibi birim sorumlusu / teknik uzman<br/>Form/kayıt: CKK.FR.015 / veri kalite kontrolü<br/>Adım çıktısı: Veri kalite kontrolü"]
    N2 --> N3
    N4["P21.4: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> Süre, maliyet, hacim, kapasite ve şikâyet göstergelerini hesaplama<br/>Sorumlu birim: SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: İlgili veri sahibi birim sorumlusu / teknik uzman<br/>Form/kayıt: CKK.FR.015 / performans panosu<br/>Adım çıktısı: Performans panosu"]
    N3 --> N4
    N5["P21.5: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> Kök neden ve düzeltici iş sahibi/tarihini belirleme<br/>Sorumlu birim: Süreç sahibi şube müdürü<br/>Pozisyon: İlgili süreç sahibi Şube Müdürü<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.013 / iyileştirme kaydı<br/>Adım çıktısı: Terminli iyileştirme kaydı"]
    N4 --> N5
    N6["P21.6: Süreç sahibi: Strateji, Mevzuat ve Çevresel Veri Koordinasyon Birimi<br/> Kapanış kanıtı, hedef revizyonu ve raporlama<br/>Sorumlu birim: DB<br/>Pozisyon: Daire Başkanı<br/>Katkı pozisyonu: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Form/kayıt: CKK.FR.015 / kapanış kanıtı<br/>Adım çıktısı: Dönem raporu ve karar"]
    N5 --> N6
```
### ID-01 — Satın alma ihtiyacı ve dosya hazırlığı
**Süreç sahibi:** İdari ve Mali İşler Şefliği — İhale ve Satın Alma Koordinasyonu.
**Not:** Harcama, teknik kabul, imza ve ödeme yetkileri yetkili makam ve komisyonlarda kalır.
```mermaid
flowchart TB
    N1["ID-01.1: Süreç sahibi: İdari ve Mali İşler Şefliği – İhale ve Satın Alma Koordinasyonu<br/> Talep sahibi teknik birim<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: İhale ve Satın Alma Koordinatörü<br/>Katkı pozisyonu: İhale ve Satın Alma Koordinatörü<br/>Form/kayıt: CKK.FR.016/EBYS<br/>Adım çıktısı: CKK.FR.016/EBYS / iş adımı kanıtı"]
    N2["ID-01.2: Süreç sahibi: İdari ve Mali İşler Şefliği – İhale ve Satın Alma Koordinasyonu<br/> Talep sahibi teknik birim<br/>Sorumlu birim: İlgili saha/tesis birimi<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.016 teknik ihtiyaç eki<br/>Adım çıktısı: CKK.FR.016 teknik ihtiyaç eki / iş adımı kanıtı"]
    N1 --> N2
    N3["ID-01.3: Süreç sahibi: İdari ve Mali İşler Şefliği – İhale ve Satın Alma Koordinasyonu<br/> Bütçe, Performans ve Faaliyet Raporlama Sorumlusu<br/>Sorumlu birim: Mali Hizmetler; SMÇVB<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: Bütçe, Performans ve Faaliyet Raporlama Sorumlusu<br/>Form/kayıt: CKK.FR.015 bütçe/performans kaydı<br/>Adım çıktısı: CKK.FR.015 bütçe/performans kaydı / iş adımı kanıtı"]
    N2 --> N3
    N4["ID-01.4: Süreç sahibi: İdari ve Mali İşler Şefliği – İhale ve Satın Alma Koordinasyonu<br/> İMİŞ satın alma koordinatörü<br/>Sorumlu birim: Hukuk ve yetkili satın alma birimi<br/>Pozisyon: İhale ve Satın Alma Koordinatörü<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.024; EBYS/EKAP<br/>Adım çıktısı: CKK.FR.024; EBYS/EKAP / iş adımı kanıtı"]
    N3 --> N4
    N5["ID-01.5: Süreç sahibi: İdari ve Mali İşler Şefliği – İhale ve Satın Alma Koordinasyonu<br/> İMİŞ<br/>Sorumlu birim: Talep sahibi teknik birim<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.016 teknik şartname ve kabul kriteri<br/>Adım çıktısı: CKK.FR.016 teknik şartname ve kabul kriteri / iş adımı kanıtı"]
    N4 --> N5
    N6["ID-01.6: Süreç sahibi: İdari ve Mali İşler Şefliği – İhale ve Satın Alma Koordinasyonu<br/> İMİŞ<br/>Sorumlu birim: Yetkili satın alma birimi<br/>Pozisyon: İhale ve Satın Alma Koordinatörü<br/>Katkı pozisyonu: İhale ve Satın Alma Koordinatörü<br/>Form/kayıt: EKAP/EBYS ihale kaydı<br/>Adım çıktısı: EKAP/EBYS ihale kaydı / iş adımı kanıtı"]
    N5 --> N6
    N7["ID-01.7: Süreç sahibi: İdari ve Mali İşler Şefliği – İhale ve Satın Alma Koordinasyonu<br/> Yetkili satın alma birimi/komisyon<br/>Sorumlu birim: Talep sahibi teknik şube teknik açıklama sunar<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: EKAP/EBYS komisyon kaydı<br/>Adım çıktısı: EKAP/EBYS komisyon kaydı / iş adımı kanıtı"]
    N6 --> N7
    N8["ID-01.8: Süreç sahibi: İdari ve Mali İşler Şefliği – İhale ve Satın Alma Koordinasyonu<br/> Yetkili imza/satın alma makamı<br/>Sorumlu birim: İMİŞ; talep sahibi şube<br/>Pozisyon: İhale ve Satın Alma Koordinatörü<br/>Katkı pozisyonu: İhale ve Satın Alma Koordinatörü<br/>Form/kayıt: CKK.FR.024 ve onay kaydı<br/>Adım çıktısı: CKK.FR.024 ve onay kaydı / iş adımı kanıtı"]
    N7 --> N8
```

### ID-02 — Sözleşme, gerçekleşme, hakediş ve ödeme dosyası
**Süreç sahibi:** İdari ve Mali İşler Şefliği — Sözleşme, Teminat ve Hakediş Dosyası Koordinasyonu.
**Not:** Harcama, teknik kabul, imza ve ödeme yetkileri yetkili makam ve komisyonlarda kalır.
```mermaid
flowchart TB
    N1["ID-02.1: Süreç sahibi: İdari ve Mali İşler Şefliği – Sözleşme, Teminat ve Hakediş Dosyası Koordinasyonu<br/> İMİŞ sözleşme takip rolü<br/>Sorumlu birim: Yetkili satın alma birimi<br/>Pozisyon: Sözleşme ve Teminat Takip Sorumlusu<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.025 sözleşme/teminat kaydı<br/>Adım çıktısı: CKK.FR.025 sözleşme/teminat kaydı / iş adımı kanıtı"]
    N2["ID-02.2: Süreç sahibi: İdari ve Mali İşler Şefliği – Sözleşme, Teminat ve Hakediş Dosyası Koordinasyonu<br/> Sözleşme sahibi teknik şube<br/>Sorumlu birim: Yüklenici; İMİŞ<br/>Pozisyon: Sözleşme ve Teminat Takip Sorumlusu<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.025 sözleşme ve süre takibi<br/>Adım çıktısı: CKK.FR.025 sözleşme ve süre takibi / iş adımı kanıtı"]
    N1 --> N2
    N3["ID-02.3: Süreç sahibi: İdari ve Mali İşler Şefliği – Sözleşme, Teminat ve Hakediş Dosyası Koordinasyonu<br/> Görevlendirilmiş kontrol teşkilatı/teknik şube<br/>Sorumlu birim: İMİŞ sözleşme referansı<br/>Pozisyon: Sözleşme ve Teminat Takip Sorumlusu<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.010 gerçekleşme/hakediş eki<br/>Adım çıktısı: CKK.FR.010 gerçekleşme/hakediş eki / iş adımı kanıtı"]
    N2 --> N3
    N4["ID-02.4: Süreç sahibi: İdari ve Mali İşler Şefliği – Sözleşme, Teminat ve Hakediş Dosyası Koordinasyonu<br/> Teknik şube ve yetkili kontrol görevlisi<br/>Sorumlu birim: İMİŞ termin takibi<br/>Pozisyon: Sözleşme ve Teminat Takip Sorumlusu<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.025; CKK.FR.026 süre takibi<br/>Adım çıktısı: CKK.FR.025; CKK.FR.026 süre takibi / iş adımı kanıtı"]
    N3 --> N4
    N5["ID-02.5: Süreç sahibi: İdari ve Mali İşler Şefliği – Sözleşme, Teminat ve Hakediş Dosyası Koordinasyonu<br/> Yetkili kontrol/hakediş/muayene-kabul komisyonu<br/>Sorumlu birim: Teknik şube<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.010 ve resmî kabul tutanağı<br/>Adım çıktısı: CKK.FR.010 ve resmî kabul tutanağı / iş adımı kanıtı"]
    N4 --> N5
    N6["ID-02.6: Süreç sahibi: İdari ve Mali İşler Şefliği – Sözleşme, Teminat ve Hakediş Dosyası Koordinasyonu<br/> Hakediş Dosya Koordinatörü<br/>Sorumlu birim: Yetkili birimler<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.010; ödeme dosyası kontrol kaydı<br/>Adım çıktısı: CKK.FR.010; ödeme dosyası kontrol kaydı / iş adımı kanıtı"]
    N5 --> N6
    N7["ID-02.7: Süreç sahibi: İdari ve Mali İşler Şefliği – Sözleşme, Teminat ve Hakediş Dosyası Koordinasyonu<br/> İMİŞ<br/>Sorumlu birim: Harcama yetkilisi; Mali Hizmetler<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Sözleşme ve Teminat Takip Sorumlusu<br/>Form/kayıt: EBYS ödeme havalesi<br/>Adım çıktısı: EBYS ödeme havalesi / iş adımı kanıtı"]
    N6 --> N7
    N8["ID-02.8: Süreç sahibi: İdari ve Mali İşler Şefliği – Sözleşme, Teminat ve Hakediş Dosyası Koordinasyonu<br/> İMİŞ sözleşme rolü<br/>Sorumlu birim: Teknik şube, yetkili satın alma/Mali Hizmetler<br/>Pozisyon: Sözleşme ve Teminat Takip Sorumlusu<br/>Katkı pozisyonu: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Form/kayıt: CKK.FR.025 kapanış/garanti kaydı<br/>Adım çıktısı: CKK.FR.025 kapanış/garanti kaydı / iş adımı kanıtı"]
    N7 --> N8
```

### ID-03 — Bütçe, performans programı ve faaliyet raporu
**Süreç sahibi:** İdari ve Mali İşler Şefliği — Bütçe, Performans ve Faaliyet Raporlama.
**Not:** Harcama, teknik kabul, imza ve ödeme yetkileri yetkili makam ve komisyonlarda kalır.
```mermaid
flowchart TB
    N1["ID-03.1: Süreç sahibi: İdari ve Mali İşler Şefliği – Bütçe, Performans ve Faaliyet Raporlama<br/> Bütçe ve raporlama takvimini duyurma<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: Bütçe, Performans ve Faaliyet Raporlama Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: EBYS takvim ve şablon sürümü<br/>Adım çıktısı: EBYS takvim ve şablon sürümü"]
    N2["ID-03.2: Süreç sahibi: İdari ve Mali İşler Şefliği – Bütçe, Performans ve Faaliyet Raporlama<br/> Hedef, faaliyet, bütçe ve KPI verisini hazırlama<br/>Sorumlu birim: Her teknik şube/birim<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: CKK.FR.015; veri kaynağı/referans<br/>Adım çıktısı: CKK.FR.015; veri kaynağı/referans"]
    N1 --> N2
    N3["ID-03.3: Süreç sahibi: İdari ve Mali İşler Şefliği – Bütçe, Performans ve Faaliyet Raporlama<br/> Verinin tamlık/tutarlılık ve teknik sahip teyidini alma<br/>Sorumlu birim: İMİŞ ve SMÇVB<br/>Pozisyon: Bütçe, Performans ve Faaliyet Raporlama Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Eksik veri listesi; teknik birim teyidi<br/>Adım çıktısı: Eksik veri listesi; teknik birim teyidi"]
    N2 --> N3
    N4["ID-03.4: Süreç sahibi: İdari ve Mali İşler Şefliği – Bütçe, Performans ve Faaliyet Raporlama<br/> Şube taslaklarını konsolide etme ve geçmiş dönemle karşılaştırma<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: Bütçe, Performans ve Faaliyet Raporlama Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Konsolide taslak ve varsayımlar<br/>Adım çıktısı: Konsolide taslak ve varsayımlar"]
    N3 --> N4
    N5["ID-03.5: Süreç sahibi: İdari ve Mali İşler Şefliği – Bütçe, Performans ve Faaliyet Raporlama<br/> Kaynak, öncelik ve bütçe uyumunu değerlendirme<br/>Sorumlu birim: Daire Başkanı; Mali Hizmetler/Strateji Geliştirme ile<br/>Pozisyon: Daire Başkanı<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Üst yönetime sunuş kaydı<br/>Adım çıktısı: Üst yönetime sunuş kaydı"]
    N4 --> N5
    N6["ID-03.6: Süreç sahibi: İdari ve Mali İşler Şefliği – Bütçe, Performans ve Faaliyet Raporlama<br/> Yetkili takvime göre dosyayı gönderme<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: Bütçe, Performans ve Faaliyet Raporlama Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: EBYS ve bütçe sistemi kaydı<br/>Adım çıktısı: EBYS ve bütçe sistemi kaydı"]
    N5 --> N6
    N7["ID-03.7: Süreç sahibi: İdari ve Mali İşler Şefliği – Bütçe, Performans ve Faaliyet Raporlama<br/> Dönemsel gerçekleşme, sapma ve düzeltici işi izleme<br/>Sorumlu birim: Veri sahibi teknik şube; konsolidasyon İMİŞ/SMÇVB<br/>Pozisyon: Bütçe, Performans ve Faaliyet Raporlama Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Sorumlu, termin ve kapanış kanıtı<br/>Adım çıktısı: Sorumlu, termin ve kapanış kanıtı"]
    N6 --> N7
    N8["ID-03.8: Süreç sahibi: İdari ve Mali İşler Şefliği – Bütçe, Performans ve Faaliyet Raporlama<br/> Faaliyet raporu girdisini konsolide etme<br/>Sorumlu birim: İMİŞ ve SMÇVB<br/>Pozisyon: Bütçe, Performans ve Faaliyet Raporlama Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Yıl sonu rapor kayıtları<br/>Adım çıktısı: Yıl sonu rapor kayıtları"]
    N7 --> N8
```

### ID-04 — EBYS, evrak süresi ve arşiv
**Süreç sahibi:** İdari ve Mali İşler Şefliği — EBYS, Evrak ve Süre Takibi.
**Not:** Harcama, teknik kabul, imza ve ödeme yetkileri yetkili makam ve komisyonlarda kalır.
```mermaid
flowchart TB
    N1["ID-04.1: Süreç sahibi: İdari ve Mali İşler Şefliği – EBYS, Evrak ve Süre Takibi<br/> Gelen/giden evrakı EBYS'de kaydetme ve sınıflandırma<br/>Sorumlu birim: Yazı İşleri/EBYS yetkili kullanıcı; dairede İMİŞ koordinasyonu<br/>Pozisyon: EBYS, Evrak ve Süre Takip Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: EBYS kayıt numarası ve dosya planı<br/>Adım çıktısı: EBYS kayıt numarası ve dosya planı / iş adımı kanıtı"]
    N2["ID-04.2: Süreç sahibi: İdari ve Mali İşler Şefliği – EBYS, Evrak ve Süre Takibi<br/> Konu, süre ve görev alanını belirleme<br/>Sorumlu birim: İMİŞ ile konu sahibi birim<br/>Pozisyon: EBYS, Evrak ve Süre Takip Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: CKK.FR.026 süre takibi<br/>Adım çıktısı: CKK.FR.026 süre takibi / iş adımı kanıtı"]
    N1 --> N2
    N3["ID-04.3: Süreç sahibi: İdari ve Mali İşler Şefliği – EBYS, Evrak ve Süre Takibi<br/> Teknik/hukuki görüş veya cevap taslağı isteme<br/>Sorumlu birim: İMİŞ havale kaydı; içerik sahibi ilgili birim<br/>Pozisyon: EBYS, Evrak ve Süre Takip Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: EBYS havale ve termin kaydı<br/>Adım çıktısı: EBYS havale ve termin kaydı / iş adımı kanıtı"]
    N2 --> N3
    N4["ID-04.4: Süreç sahibi: İdari ve Mali İşler Şefliği – EBYS, Evrak ve Süre Takibi<br/> Görüşleri birleştirme ve taslağı kontrol etme<br/>Sorumlu birim: Konu sahibi teknik birim; gerektiğinde Hukuk<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Teknik görüş ve taslak cevap<br/>Adım çıktısı: Teknik görüş ve taslak cevap / iş adımı kanıtı"]
    N3 --> N4
    N5["ID-04.5: Süreç sahibi: İdari ve Mali İşler Şefliği – EBYS, Evrak ve Süre Takibi<br/> Yetkili makam kontrolü ve e-imza<br/>Sorumlu birim: Yetkili imza makamı<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: EBYS onay/e-imza<br/>Adım çıktısı: EBYS onay/e-imza / iş adımı kanıtı"]
    N4 --> N5
    N6["ID-04.6: Süreç sahibi: İdari ve Mali İşler Şefliği – EBYS, Evrak ve Süre Takibi<br/> Giden yazı, tebliğ ve ekleri kaydetme<br/>Sorumlu birim: İMİŞ/EBYS yetkili kullanıcı<br/>Pozisyon: EBYS, Evrak ve Süre Takip Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: EBYS giden evrak/tebliğ kanıtı<br/>Adım çıktısı: EBYS giden evrak/tebliğ kanıtı / iş adımı kanıtı"]
    N5 --> N6
    N7["ID-04.7: Süreç sahibi: İdari ve Mali İşler Şefliği – EBYS, Evrak ve Süre Takibi<br/> Süreli açık işleri izleme ve gecikmede bildirim<br/>Sorumlu birim: İMİŞ; cevap sahibi birim<br/>Pozisyon: EBYS, Evrak ve Süre Takip Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: CKK.FR.026 açık iş çizelgesi<br/>Adım çıktısı: CKK.FR.026 açık iş çizelgesi / iş adımı kanıtı"]
    N6 --> N7
    N8["ID-04.8: Süreç sahibi: İdari ve Mali İşler Şefliği – EBYS, Evrak ve Süre Takibi<br/> Dosya planına göre arşiv ve kapanış<br/>Sorumlu birim: İMİŞ/Yazı İşleri<br/>Pozisyon: EBYS, Evrak ve Süre Takip Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: EBYS saklama/arşiv referansı<br/>Adım çıktısı: EBYS saklama/arşiv referansı / iş adımı kanıtı"]
    N7 --> N8
```

### ID-05 — Taşınır, ambar, zimmet ve sayım
**Süreç sahibi:** İdari ve Mali İşler Şefliği — Taşınır Kayıt ve Ambar.
**Not:** Harcama, teknik kabul, imza ve ödeme yetkileri yetkili makam ve komisyonlarda kalır.
```mermaid
flowchart TB
    N1["ID-05.1: Süreç sahibi: İdari ve Mali İşler Şefliği – Taşınır Kayıt ve Ambar<br/> Mal teslimi ve teknik muayene-kabulün tamamlandığını doğrulama<br/>Sorumlu birim: Yetkili kabul görevlisi/komisyon; teknik birim<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Kabul tutanağı ve teslim belgesi<br/>Adım çıktısı: Kabul tutanağı ve teslim belgesi / iş adımı kanıtı"]
    N2["ID-05.2: Süreç sahibi: İdari ve Mali İşler Şefliği – Taşınır Kayıt ve Ambar<br/> TİF ve taşınır sistemi kaydını yapma<br/>Sorumlu birim: Taşınır kayıt yetkilisi<br/>Pozisyon: Taşınır Kayıt ve Ambar Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Resmî TİF/taşınır sistemi<br/>Adım çıktısı: Resmî TİF/taşınır sistemi / iş adımı kanıtı"]
    N1 --> N2
    N3["ID-05.3: Süreç sahibi: İdari ve Mali İşler Şefliği – Taşınır Kayıt ve Ambar<br/> Etiket, seri numarası, ambar ve yer bilgisini kaydetme<br/>Sorumlu birim: Taşınır kayıt/ambar görevlisi<br/>Pozisyon: Taşınır Kayıt ve Ambar Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Envanter ana kaydı<br/>Adım çıktısı: Envanter ana kaydı / iş adımı kanıtı"]
    N2 --> N3
    N4["ID-05.4: Süreç sahibi: İdari ve Mali İşler Şefliği – Taşınır Kayıt ve Ambar<br/> Kullanıcıya zimmet veya ambar stokuna alma<br/>Sorumlu birim: Taşınır kayıt yetkilisi ve teslim alan<br/>Pozisyon: Taşınır Kayıt ve Ambar Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: CKK.FR.027 zimmet/devir<br/>Adım çıktısı: CKK.FR.027 zimmet/devir / iş adımı kanıtı"]
    N3 --> N4
    N5["ID-05.5: Süreç sahibi: İdari ve Mali İşler Şefliği – Taşınır Kayıt ve Ambar<br/> Devir, iade, arıza, kayıp veya hurda bildirimini işleme<br/>Sorumlu birim: Kullanıcı birim bildirir; kayıt görevlisi işler<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Olay/devir belgesi ve yetkili karar<br/>Adım çıktısı: Olay/devir belgesi ve yetkili karar / iş adımı kanıtı"]
    N4 --> N5
    N6["ID-05.6: Süreç sahibi: İdari ve Mali İşler Şefliği – Taşınır Kayıt ve Ambar<br/> Planlı sayımı ve kayıt eşleştirmesini yapma<br/>Sorumlu birim: Sayım görevlileri/taşınır yetkilisi<br/>Pozisyon: Taşınır Kayıt ve Ambar Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Sayım listesi/fark tutanağı<br/>Adım çıktısı: Sayım listesi/fark tutanağı / iş adımı kanıtı"]
    N5 --> N6
    N7["ID-05.7: Süreç sahibi: İdari ve Mali İşler Şefliği – Taşınır Kayıt ve Ambar<br/> Farkı inceleme ve yetkiliye bildirme<br/>Sorumlu birim: Taşınır kayıt yetkilisi ve birim yöneticisi<br/>Pozisyon: Taşınır Kayıt ve Ambar Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Düzeltme/inceleme kararı<br/>Adım çıktısı: Düzeltme/inceleme kararı / iş adımı kanıtı"]
    N6 --> N7
    N8["ID-05.8: Süreç sahibi: İdari ve Mali İşler Şefliği – Taşınır Kayıt ve Ambar<br/> Dönem sonu kayıtlarını yetkili sisteme iletme<br/>Sorumlu birim: Yetkili kayıt görevlisi<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Mutabakat ve dönem cetveli<br/>Adım çıktısı: Mutabakat ve dönem cetveli / iş adımı kanıtı"]
    N7 --> N8
```

### ID-06 — Kontrollü doküman revizyonu ve dağıtım
**Süreç sahibi:** İdari ve Mali İşler Şefliği — Kontrollü Doküman ve Dağıtım.
**Not:** Harcama, teknik kabul, imza ve ödeme yetkileri yetkili makam ve komisyonlarda kalır.
```mermaid
flowchart TB
    N1["ID-06.1: Süreç sahibi: İdari ve Mali İşler Şefliği – Kontrollü Doküman ve Dağıtım<br/> Mevzuat, görev veya süreç değişikliğini kaydetme<br/>Sorumlu birim: SMÇVB veya doküman sahibi; İMİŞ kayda alır<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: CKK.FR.017 değişiklik kaydı<br/>Adım çıktısı: CKK.FR.017 değişiklik kaydı / iş adımı kanıtı"]
    N2["ID-06.2: Süreç sahibi: İdari ve Mali İşler Şefliği – Kontrollü Doküman ve Dağıtım<br/> Etkilenen süreç, form, görev ve sistemleri belirleme<br/>Sorumlu birim: Süreç sahibi birim<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Etki analizi ve kontrollü doküman listesi<br/>Adım çıktısı: Etki analizi ve kontrollü doküman listesi / iş adımı kanıtı"]
    N1 --> N2
    N3["ID-06.3: Süreç sahibi: İdari ve Mali İşler Şefliği – Kontrollü Doküman ve Dağıtım<br/> Teknik içerik ve yetki sınırını doğrulama<br/>Sorumlu birim: Teknik sahibi; SMÇVB; gerektiğinde Hukuk<br/>Pozisyon: Koordinasyon Birim Sorumlusu / Süreç-Veri Kalitesi Uzmanı<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Mevzuat/yetki görüşü<br/>Adım çıktısı: Mevzuat/yetki görüşü / iş adımı kanıtı"]
    N2 --> N3
    N4["ID-06.4: Süreç sahibi: İdari ve Mali İşler Şefliği – Kontrollü Doküman ve Dağıtım<br/> Değişiklik taslağını oluşturma<br/>Sorumlu birim: Süreç sahibi birim<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Revizyon taslağı ve değişiklik izi<br/>Adım çıktısı: Revizyon taslağı ve değişiklik izi / iş adımı kanıtı"]
    N3 --> N4
    N5["ID-06.5: Süreç sahibi: İdari ve Mali İşler Şefliği – Kontrollü Doküman ve Dağıtım<br/> Yetkili kontrol/onay<br/>Sorumlu birim: Yetkili yönetici/kurul<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Onay/yürürlük kaydı<br/>Adım çıktısı: Onay/yürürlük kaydı / iş adımı kanıtı"]
    N4 --> N5
    N6["ID-06.6: Süreç sahibi: İdari ve Mali İşler Şefliği – Kontrollü Doküman ve Dağıtım<br/> Kontrollü yayımlama ve etkilenenlere duyuru/eğitim<br/>Sorumlu birim: İMİŞ ve İnsan Kaynakları; içerik sahibi<br/>Pozisyon: Kontrollü Doküman ve Dağıtım Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Dağıtım/katılım kaydı<br/>Adım çıktısı: Dağıtım/katılım kaydı / iş adımı kanıtı"]
    N5 --> N6
    N7["ID-06.7: Süreç sahibi: İdari ve Mali İşler Şefliği – Kontrollü Doküman ve Dağıtım<br/> Eski kopyayı kullanımdan çekme ve arşivleme<br/>Sorumlu birim: İMİŞ/QDMS sahibi<br/>Pozisyon: Kontrollü Doküman ve Dağıtım Sorumlusu<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Arşiv sürümü ve erişim kontrolü<br/>Adım çıktısı: Arşiv sürümü ve erişim kontrolü / iş adımı kanıtı"]
    N6 --> N7
```

### ID-07 — Daire hizmet aracı talebi ve görev kapanışı
**Süreç sahibi:** İdari ve Mali İşler Şefliği — Daire Aracı Görev ve İdari Destek Koordinasyonu.
**Not:** Harcama, teknik kabul, imza ve ödeme yetkileri yetkili makam ve komisyonlarda kalır.
```mermaid
flowchart TB
    N1["ID-07.1: Süreç sahibi: İdari ve Mali İşler Şefliği – Daire Aracı Görev ve İdari Destek Koordinasyonu<br/> Görev talebini amaç, tarih, güzergâh ve yolcu/yük ihtiyacıyla açma<br/>Sorumlu birim: Talep sahibi teknik şube<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: CKK.FR.028 görev talebi/EBYS<br/>Adım çıktısı: CKK.FR.028 görev talebi/EBYS / iş adımı kanıtı"]
    N2["ID-07.2: Süreç sahibi: İdari ve Mali İşler Şefliği – Daire Aracı Görev ve İdari Destek Koordinasyonu<br/> Kurumsal görev ve öncelik uygunluğunu doğrulama<br/>Sorumlu birim: Şube yöneticisi ve yetkili amir<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Onay/ret gerekçesi<br/>Adım çıktısı: Onay/ret gerekçesi / iş adımı kanıtı"]
    N1 --> N2
    N3["ID-07.3: Süreç sahibi: İdari ve Mali İşler Şefliği – Daire Aracı Görev ve İdari Destek Koordinasyonu<br/> Araç ve sürücü uygunluğu/tahsisini araç havuzundan teyit etme<br/>Sorumlu birim: Araç havuzu sahibi birim; İMİŞ koordinasyonu<br/>Pozisyon: Daire Aracı Görev ve İdari Destek Koordinatörü<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Araç tahsis ve sürücü kaydı<br/>Adım çıktısı: Araç tahsis ve sürücü kaydı / iş adımı kanıtı"]
    N2 --> N3
    N4["ID-07.4: Süreç sahibi: İdari ve Mali İşler Şefliği – Daire Aracı Görev ve İdari Destek Koordinasyonu<br/> Yetkili taşıt görev emrini oluşturma/onaylatma<br/>Sorumlu birim: Yetkili araç/amir birimi<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Resmî taşıt görev emri<br/>Adım çıktısı: Resmî taşıt görev emri / iş adımı kanıtı"]
    N3 --> N4
    N5["ID-07.5: Süreç sahibi: İdari ve Mali İşler Şefliği – Daire Aracı Görev ve İdari Destek Koordinasyonu<br/> Teslim, başlangıç km/yakıt ve görev güvenliği kaydı<br/>Sorumlu birim: Sürücü ve teslim eden<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Başlangıç km/yakıt kontrolü<br/>Adım çıktısı: Başlangıç km/yakıt kontrolü / iş adımı kanıtı"]
    N4 --> N5
    N6["ID-07.6: Süreç sahibi: İdari ve Mali İşler Şefliği – Daire Aracı Görev ve İdari Destek Koordinasyonu<br/> Olay/arıza/güzergâh değişikliğini bildirme<br/>Sorumlu birim: Sürücü ve görev sahibi birim<br/>Pozisyon: İlgili birim sorumlusu / teknik uzman / saha veya işletme görevlisi<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: EBYS/olay kaydı<br/>Adım çıktısı: EBYS/olay kaydı / iş adımı kanıtı"]
    N5 --> N6
    N7["ID-07.7: Süreç sahibi: İdari ve Mali İşler Şefliği – Daire Aracı Görev ve İdari Destek Koordinasyonu<br/> Bitiş km/yakıt, araç teslimi ve görev sonucunu kaydetme<br/>Sorumlu birim: Sürücü; İMİŞ ve araç havuzu<br/>Pozisyon: Daire Aracı Görev ve İdari Destek Koordinatörü<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: CKK.FR.028 kapanış<br/>Adım çıktısı: CKK.FR.028 kapanış / iş adımı kanıtı"]
    N6 --> N7
    N8["ID-07.8: Süreç sahibi: İdari ve Mali İşler Şefliği – Daire Aracı Görev ve İdari Destek Koordinasyonu<br/> Kayıt eksiklerini tamamlatıp dönem raporunu kapatma<br/>Sorumlu birim: İMİŞ<br/>Pozisyon: Daire Aracı Görev ve İdari Destek Koordinatörü<br/>Katkı pozisyonu: Katkı rolü, ilgili kurum/dairede görevlendirilen temsilci<br/>Form/kayıt: Kapanmış görev emri ve dönem raporu<br/>Adım çıktısı: Kapanmış görev emri ve dönem raporu / iş adımı kanıtı"]
    N7 --> N8
```

### Okuma ve yetki notları

- Form kodları 04 Formlar klasöründeki taslak referans kodlarıdır; resmi yayımdan önce D30.FR/QDMS mükerrerlik kontrolü yapılmalıdır.
- Pozisyonlar 05 Organizasyon Görev Tanımları profillerindeki işlevsel görevleri gösterir; kişi, kadro sayısı veya imza yetkisi ataması değildir.
- Dış kurum katkısı, kendi görev alanındaki veri/görüş/saha desteği/karar rolüdür. İzin ve karar yetkisi yetkili idarede kalır.
- Vektörle mücadele Çevre Koruma ve Kontrol Dairesindedir; klinik ve veteriner sağlık hizmetleri Veteriner İşleri Dairesinde kalır.
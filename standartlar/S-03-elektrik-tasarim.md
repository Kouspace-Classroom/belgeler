# S-03: Elektrik / Elektronik Tasarım

**Kapsam:** Elektronik dalı (aviyonik, telemetri, yer destek ekipmanı) ve elektrikle uğraşan herkes  
**Sorumlu:** <mentör adı>  
**Durum:** Taslak  
**Son güncelleme:** 2026-12-05

Kaynak: Waterloo Rocketry Electrical Standard, takımımıza uyarlandı ([çeviri](../_arsiv/Waterloo_Rocketry_Elektrik_Standardi_TR.md)). Uyarlama notları en altta.

## Amaç

Elektrik sistemleri yarışma günü sorunsuz çalışmalı ve sahada tamir gerektirmemeli. Bu standart, tasarımdan montaja kadar hataları atölyede yakalamak için var.

## Yol gösterici ilkeler

Bir kural ile bir ilke çelişirse ilke kazanır. Kararların bu dördünü ihlal etmediğini gösterebiliyorsan büyük ihtimalle doğru yoldasın.

1. Elektrik sistemi yarışmada **%100** çalışmalı. Tek fırlatma hakkını elektrik sorunuyla kaçırmak kabul edilemez.
2. Atölyeden çıkınca elektrik işi **bitmiş** olmalı. Sahada 40 derecede, jeneratörle yapılan doğaçlama çözüm atölyedeki düzgün çözümden her zaman kötüdür.
3. Takımın geri kalanı bizden bir düzeltme **beklememeli**. Arıza modlarını önceden bilir, onlara hazırlanırız.
4. Sahada başka takımdan malzeme **istemeyiz**. Bozulabilecek her şeyin yedeği, ihtiyaç duyulacak her aletin yanımızda olur.

## Kurallar

### 1. Bağlantılar

1. **ÖNERİLİR:** Lehim yerine krimp (sıkıştırma) bağlantı kullan. Kötü krimp, kötü lehimden kolay fark edilir ve sahada güçsüz aletle düzeltilir.
2. **ZORUNLU:** Krimp için uygun krimp pensesi kullan (konnektör tipine göre). Normal pense kabul edilmez.
3. **ZORUNLU:** Vidalı klemense giren çok telli kabloya yüksük (ferrule) tak.
4. **ZORUNLU:** Krimp yalnızca çok telli (stranded) kabloya yapılır. Tek damarlı kablo sadece delikli plakette (protoboard) kullanılır.
5. **ZORUNLU:** Kablo yalnızca lehim kapları olan gibi bunun için üretilmiş konnektörlere lehimlenir.
6. **ZORUNLU:** Her lehim noktasında gerilim giderme (strain relief) olur: kablo bağı veya P kelepçe.
7. **ZORUNLU:** Beceremediğin lehimi tekrar yap. SMD lehimini büyüteçle kontrol et. Lehimden sonra **flux kalıntısını temizle**.
8. **ZORUNLU:** Her bağlantı çekmeye dayanıklı olmalı ("tug test": hafifçe çek, oynamamalı).
9. **ZORUNLU:** Açıkta kalan kablo en aza iner, yalıtım konnektöre mümkün olduğunca yaklaşır. Açıkta kalan her yer **şeffaf** makaronla (heatshrink) kaplanır.
10. **ZORUNLU:** Yönlü (anahtarlı/kilitli) konnektör mümkünse yönlü olur, ters takılamaz.
11. **ÖNERİLİR:** Kilitli konnektör kullan. Vidalı kilit > plastik klips > kilitsiz.

### 2. Kablolama ve montaj

1. **ZORUNLU:** Güç verilmişken yaklaşması tehlikeli olabilecek sistemde **manuel kill switch** bulunur. Kill switch: tüm enerjik / tehlikeli bileşenleri devre dışı bırakır, roketi rampadan indirmeden kullanılabilir (örn. manyetik anahtar), hiçbir yazılıma bağlı değildir. Enerjik malzemeyle ilgili işler ayrıca [S-06](README.md) kapsamındadır.
2. **ZORUNLU:** Kabloları **her zaman etiketle**. Renk: artı kırmızı, toprak siyah, diğerleri kırmızı veya siyah **olmaz**. Malzeme varsa her sinyale ayrı renk.
3. **ZORUNLU:** Her kablo üzerinden geçecek akıma göre seçilir.
4. **ZORUNLU:** Elle tutulan, hareket eden veya burulan kablonun **iki ucunda** da gerilim giderme olur. Roketin içine girecek kablolar şiddetli titreşime dayanacak şekilde sabitlenir. İki nokta arasında gergin kablo bırakma.
5. **ZORUNLU:** LiPo pil sigortalanır (kısa devrede 50 A'e kadar akım verebilir).
6. **ZORUNLU:** Pil konnektörü **dişi** uçla sonlanır (kısa devreyi önler, kolay değişim sağlar).
7. **ÖNERİLİR:** Kutu veya devre yerleşimi tasarlarken kabloların yer kapladığını hesaba kat; boşluğu tasarımda bırak, montajda bulma.
8. **ÖNERİLİR:** Pil ve modüler kart gibi sıcak değiştirilebilir parçalar kolay erişilen yere konur.
9. **ÖNERİLİR:** Kartı alttaki yüzeyden ara parçalarla (standoff) yalıt; özellikle metal plakaya monte ediyorsan.
10. **ZORUNLU:** Blendajlı kabloda blendaj doğru sonlandırılır ve topraklanır.

### 3. Şematik tasarım

Şematik önce bir **iletişim aracıdır**: sıkıştırma, bir bakışta anlaşılsın.

1. **ZORUNLU:** Şematik PDF'i güncel tutulur. Sahada eski şemayla kritik düzeltme yapılmaz.
2. **ÖNERİLİR:** Yerel / hiyerarşik net etiketleri tercih et. Güç hatları global kalır.
3. **ZORUNLU:** Bütün parçalar etiketli ve numaralı (R1, C3...). Genel olmayan parçanın parça numarası yazılı. Bariz olmayan değerler metinle açıklanır ("veri sayfasından", hesapla).
4. **ZORUNLU:** Güç için uygun güç sembolleri (GND, +5V) kullanılır.
5. **ZORUNLU:** Veri sayfasında NC (bağlı değil) olan pin NC bırakılır; toprağa veya başka yere bağlanmaz (üretici bunu test için kullanıyor olabilir, bağlarsan entegre yanabilir).
6. **ÖNERİLİR:** Düzen: giriş konnektörleri solda, çıkışlar sağda; benzer parçalar hizalı; köşe ve kesişimlerde biraz tel payı.
7. **ZORUNLU:** Sipariş vermeden önce tüm parçaların veri sayfası **tek tek** okunur, gereksinimi karşıladığı doğrulanır. Dağıtıcı sitenin tablosuna güvenme, yanlış yazılmış olabiliyor. İncelemeyi yapan da aynısını yapar.

**Şematik kontrol listesi**

- **Güç:** Her çip doğru gerilimle beslenip topraklı mı? Her bileşenin akım çekişi biliniyor mu? Pille çalışıyorsa pil ömrü hesaplandı mı? Lineer regülatörde: istenen akımı o gerilim farkında verebiliyor mu (veri sayfası eğrileri), besleme dropout geriliminin üstünde mi, anahtarlamalı regülatör daha mı uygun? Her regülatörde veri sayfasının önerdiği ayrıştırma (decoupling) kondansatörü var mı? Güç karta gerçekten bir konnektörle geliyor mu?
- **Mantık ve haberleşme:** Haberleşen cihazların mantık seviyeleri uyumlu mu (değilse seviye dönüştürücü)? Gerilim bölücü dirençleri istenen gerilimi veriyor mu? I2C hatlarında pull-up var mı? Reset pinleri bağlanmalı mı?

### 4. PCB tasarımı (genel)

1. **ZORUNLU:** Tasarım kuralı denetimini (DRC) erken ve sık çalıştır. İnceleyen ilk bunu bakar.
2. **ZORUNLU:** Minimum değerler (Altium'da tasarım kurallarına gir):
   - İz aralığı (clearance): **8 mil (0.2032 mm)**
   - Minimum iz genişliği: **8 mil (0.2032 mm)**
   - Minimum via: **30 mil (0.762 mm)** pad / **15 mil (0.381 mm)** delik
   - Bakır kalınlığı: **1 oz**
   Üretici **JLCPCB**. Bu değerler JLCPCB'nin standart kapasitesinin içindedir. Daha küçük değer gerekiyorsa önce ekibe danış.
   Gerber ayarları: JLCPCB'nin "Altium Gerber üretim" yönergesi izlenir (jlcpcb.com, Yardım bölümü).
3. **ZORUNLU:** Kart bir yere vidalanacaksa montaj delikleri koy; mümkünse **M3** vida. Mekanik entegrasyondan sorumlu kişiyle tasarım sırasında konuş.
4. **ZORUNLU:** Delikten geçmeli (through-hole) bileşenlerde **kaplamalı delik** (plated) kullan.
5. **ZORUNLU:** Lehim maskesi açıklığı: pad'ler arasında maske **olmalı**, pad'lerin üstünde **olmamalı** (ince aralıklı parçalara dikkat).
6. **ZORUNLU:** Üretime göndermeden önce Gerber dosyalarını kontrol et: bakır katmanlarında istenmeyen bağlantı yok, bağlı olması gereken döküm (pour) bağlı, lehim maskesi beklediğin gibi.
7. **ÖNERİLİR:** İzleri, bir bileşendeki lehim noktası koparsa alttaki bileşenleri etkilemeyecek şekilde çiz. Güç hattını bileşen bacaklarından zincirleme (daisy-chain) geçirme.
8. **ÖNERİLİR:** Mikrodenetleyicili kartlara debug LED'i koy.
9. **ZORUNLU (uçuş kartı):** Akım bütçesi hazırla (güç dağıtımı, akım algılama, bileşen ve iz/via boyutlandırması için). İz ve via boyutunu hesaplayıcıyla bul, sıcaklık artışı (ΔT) en fazla **15 °C**.
10. **Elle lehimlenecek kartlar için:**
    - Gereğinden uzun SMD pad'ler (el lehimi footprint'leri) kullan.
    - **BGA** kullanma. QFN'den de mümkünse kaçın. Reflow yapacaksan PCB ile birlikte şablon (stencil) sipariş et.
    - Kartlar gelince **hepsini birden monte etme**. Bir tane yap, bozulana kadar test et, sonra revizyon veya toplu montaj kararı ver.

### 5. Özel tasarımlar

**RF kartları**

- **ÖNERİLİR:** 2 katmanlı RF kartında bileşen ve izler üstte, alt katman tam toprak düzlemi. Karmaşık RF kartında 4 katman: Üst (RF iz, bileşen, anten, decoupling) / 2. katman toprak / 3. katman güç / alt (RF olmayan).
- **ÖNERİLİR:** RF izinin iki yanı toprak dökümüyle doldurulur, alt toprak düzlemine via'larla bağlanır (topraklı CPW). RF izinin altındaki toprak düzlemi bölünmez.
- **ZORUNLU:** RF iz genişliği **50 Ω** karakteristik empedans verecek şekilde hesaplanır, boşluk sabit tutulur.
- **ÖNERİLİR:** RF izi kısa ve mümkünse düz; köşe gerekiyorsa kavisli veya kırpılmış (mitered). Diğer izleri RF izine yakın ve paralel çekme; RF izine test noktası ekleme, dallandırma.
- **ÖNERİLİR:** Via çiti (RF izinin iki yanı): via aralığı en fazla **λ/20**. Ekstra yalıtım için via dikişi (stitching): aralık en fazla **λ/8**. λ, izden geçen en yüksek anlamlı frekansın (PCB dielektriğiyle) dalga boyudur.
- Referans tasarımı **aynen** izle; küçük değişiklik bile empedans uyumunu bozabilir.

**Harici osilatör (kristal)**

- RF kurallarının çoğu geçerli. Osilatör hatlarını gürültüden uzak tut, hepsini yalıtılmış toprak dökümü / düzlemi üstünde ve aynı yüzde tut. Mikrodenetleyicinin veri sayfasındaki osilatör yerleşimi önerisine uy.

**Anahtarlamalı dönüştürücüler (switching)**

- **ZORUNLU:** Entegrenin altında ısıyı dağıtacak yeterli bakır alan ve via olur; ısıl pad varsa etrafı via'larla dolu olur. Isı yolunu montaj deliğine mümkün olduğunca kısa tut.
- **ZORUNLU:** Veri sayfasının önerdiği yerleşimi izle. İzler kısa ve geniş (parazitik endüktansı azaltmak için).
- **ÖNERİLİR:** Yer kazanmak için riskli sıkıştırma yapma. Patlayan kart, büyük karttan her zaman kötüdür.

### 6. Çeşitli

1. **ZORUNLU:** Tüm anahtar ve konnektörler net ve **kalıcı** (bant değil) etiketli.
2. **ZORUNLU:** Görev açısından kritik her bileşenin **elle değiştirilebilir yedeği** var ve yedeğin yeri yazılı.
3. **ZORUNLU:** Ters takılabilecek parçada, takma noktasına 5 cm'den yakın, yanlış anlaşılmaz bir yön işareti bulunur.
4. **ÖNERİLİR:** Aşırı pahalı değilse tüm bileşenlerin yedeğini al.
5. **ZORUNLU:** Bilgisayar programı gerektiren sistem kritik sayılır: en az **iki bilgisayarda** çalışır, en az **iki kişi** kullanmayı bilir. Yazılım Git'te tutulur, ayrıntı S-05'te.

### 7. Dokümantasyon

Proje dokümantasyonu Git'te, organizasyonun ilgili reposunda tutulur. Şunlar bulunur:

1. **Tasarım dokümanı:** sistemin amacı, kısıtlar, blok diyagram, işlevsellik, tasarım kararları ve ödünleşimleri, yapılan analiz/test.
2. **Kullanım kılavuzu / kontrol listesi:** adım adım; sistemi kullanırken **sen orada olmayacaksın** varsay.
3. **Veri sayfaları:** kullanılan her bileşen için, şematikteki parçanın "Datasheet" alanına bağlı.
4. **Hesaplama tablosu:** bileşen seçiminde yapılan her hesap (akım bütçesi dahil).
5. **Şematik ve kart yerleşimi:** hem PDF hem orijinal Altium dosyaları.

### 8. Tasarım incelemesi (design review)

Tek başına çalışsan bile incelemeden geçmeden kart sipariş edilmez.

1. **ZORUNLU:** İnceleme GitHub Pull Request üzerinden yapılır. Akış: çalışma branch'i aç → şematik bitince gayri resmi inceleme iste → PCB'nin büyük kısmı bitince bir inceleme daha → tüm yorumlar giderilip Gerber'ler üretilip incelendikten sonra onay (Approve) ve birleştirme.
2. **ZORUNLU:** Gerber / sipariş dosyaları **yalnızca `main` branch'inden** alınır. Böylece sipariş edilen kart `main`'deki ile birebir aynıdır.
3. **ZORUNLU:** `main`'e birleştirmek için en az bir mentör onayı gerekir (bkz. [README](../README.md#katkı)).
4. **ZORUNLU:** Şematik PDF'i, PCB tasarımına geçtiğinde ve Gerber üretildiğinde güncellenir. `main`'deki PDF sipariş edilen kartla **eşleşmek zorunda**.
5. **ZORUNLU:** Yeni revizyon sunarken son incelemeden beri neyin değiştiği yazılır (commit mesajı yeterli). İncelemede konuşulanlar ve kararlar PR'da kayıtlı kalır.
6. **ZORUNLU:** İncelenen kişi hangi kontrolleri yaptığını yazar: bileşenler çalışma sınırları içinde mi, pinler veri sayfasıyla eşleşiyor mu.

## Gerekçe

Waterloo Rocketry'nin elektrik ekibi bu kuralları, yarışma gününde ve çölde tamir imkânı olmadığı için yazmış. Bizim koşullarımız da aynı: tek fırlatma hakkı var, sahada atölye yok. Kuralların çoğu "hata en ucuz yerde yakalansın" mantığına dayanıyor: şematikte yakalanan hata bedava, siparişten sonra yakalanan para, sahada yakalanan fırlatma.

## Uyarlama notları (Waterloo'dan farklar)

Kalan açık madde: Sorumlu mentör alanı boş. Standart yürürlüğe girmeden önce doldurulmalı.

- **Araç:** Waterloo KiCad kullanıyor, biz Altium. KiCad'e özgü adımlar (footprint adı, Gerber ayarları, tasarım kuralı dosyası) çıkarıldı, değerler korundu.
- **Üretici:** Waterloo gibi JLCPCB kullanıyoruz (karar verildi).
- **Onay sayısı:** Waterloo `master`'a birleştirmek için 3 onay istiyor. Biz README'deki "en az bir mentör onayı" kuralını kullanıyoruz (karar verildi).
- **Çıkarılanlar:** Waterloo'ya özel Drive/GitHub bağlantıları, DigiKey %10 indirimi, finans tablosu, LC raporu, PIC18 veri sayfası sayfa numarası.
- **Güvenlik:** Enerjik malzeme (ateşleyici, motor) konuları bu standartta değil, S-06'da ele alınacak. Kill switch kuralı oraya da taşınmalı.
- **Kod:** Yazılım en iyi uygulamaları ayrı standartta (S-05) tutulacak.
- **Öğrenci görevleri:** Bu standart öğrencinin ödevlerine hemen uygulanmaz. Altium PCB modülü açılırken ilgili kısımlar görev yönergesine alınır, kalanı kıdemli üyelerin gerçek tasarımları için bağlayıcıdır.

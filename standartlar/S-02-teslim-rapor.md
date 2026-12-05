# S-02: Teslim ve Rapor Standardı

**Kapsam:** Görev teslim eden herkes  
**Durum:** Taslak

## Kurallar

1. **ZORUNLU:** Rapor **PDF** olarak teslim edilir, `.docx` değil. Dosya adı `gorev-<no>-<ad>-<soyad>.pdf` olur, örn. `gorev-1.1-ayse-yilmaz.pdf` (Türkçe karakter ve boşluk yok, bkz. [S-01](S-01-dosya-isimlendirme.md)). PDF'siz teslim tamamlanmış olmaz. Sistem teslimi bu dosya adından tanır ve sıradaki görevi açar; adı yanlış yazılan rapor teslim sayılmaz.
2. **ZORUNLU:** Kaynak dosyalar (`.ork`, `.SLDPRT`, Altium projesi, kod) rapora ek olarak yüklenir.
3. **ZORUNLU:** Rapordaki her sayı / grafik nereden geldiğini söyler (simülasyon, ölçüm, hesap).
4. **ZORUNLU:** Tek dosya 100 MB'ı geçemez. Geçiyorsa mentöre sor.
5. **ZORUNLU:** Rapor bu formatta olur (hangi programla yazdığın serbest: Word, Google Docs, LaTeX...). Şablonlar (Word): [Görev 1.1](../moduller/1-openrocket/1.1-takim-roketini-ciz/rapor-sablonu-1.1.docx), [Görev 1.2](../sablonlar/rapor-word/rapor-sablonu-1.2.docx), [Görev 1.3](../sablonlar/rapor-word/rapor-sablonu-1.3.docx)
   - İlk sayfa: başlık bloğu (görev, konu, hazırlayan, tarih), **Özet** (3-4 cümle, sayılarla), İçindekiler, Şekiller ve Tablolar listeleri.
   - **Giriş:** problem 2-3 cümle + kabuller madde madde.
   - **Bölüm 1 — ...** şeklinde bölümler (görevin maddeleri), alt başlıklar satır içi kalın: **2.1 Burun şekli.** ...
   - Her sonucun ardından bir **Yorum.** paragrafı.
   - Ardından **Sonuç**; isteğe bağlı **Ek Çalışma**; **Kaynakça**; gerekiyorsa **Ekler**.
6. **ZORUNLU:** Tablo ve şekiller numaralı ve açıklamalıdır (Tablo 1., Şekil 1.) ve metinde atıf yapılır. Yeni tablo veya şekil eklerken başlığını elle yazma: **Başvurular → Resim Yazısı Ekle** (Etiket: Şekil / Tablo) kullan, yoksa numara kaymaz ve listelere girmez.
7. **ZORUNLU:** Kaynakça IEEE formatındadır: metinde [1] diye atıf, numaralar ilk geçiş sırasına göre. Örnek:
   `[1] S. Niskanen, "Development of an open source model rocket simulation software," Yüksek lisans tezi, Helsinki Univ. of Technology, 2009.`
8. **ZORUNLU:** Birimler SI'dır; sayı ile birim arasında boşluk bırakılır (2438 m, 1.8 cal). Başka birim (ft, lb) kullanılırsa yanına SI karşılığı yazılır: 8000 ft (2438 m).
9. **ÖNERİLİR:** En fazla 4 sayfa (ilk sayfa, Ek Çalışma, Kaynakça ve Ekler hariç). Ekran görüntülerinde ilgili yer işaretlenir.

## Şablonu kullanma

- Gri italik yazılar ipucudur: tıkla ve yaz, ipucu kendiliğinden kaybolur. Şekil kutusundaki ipucuna tıklayıp resmi yapıştır.
- Başlıklar, tablo başlık satırları, satır adları ve şekil/tablo başlıkları kilitlidir; değiştirilemez. Değer hücrelerine ve gövdeye istediğin kadar yazabilir, madde ekleyebilirsin.
- Ek Çalışma ve Ekler kilitli değildir; kullanmazsan silebilirsin.

## PDF olarak kaydetme

1. Listeleri güncelle: **Ctrl+A**, sonra **F9** (Word sorarsa "Tüm tabloyu güncelleştir"). İçindekiler'deki sayfa numaraları ve şekil/tablo numaraları ancak böyle doğru çıkar.
2. **Dosya → Farklı Kaydet → Dosya türü: PDF.** "Seçenekler"de **"Yer işaretleri oluştur: Word başlıkları"** işaretli olsun, PDF'te İçindekiler linkleri çalışsın.
3. PDF'i aç ve kontrol et: boş sayfa, kayan resim, gri ipucu yazısı kalmış mı?

Google Docs kullanıyorsan: **Dosya → İndir → PDF**.

## Ek Çalışma

İsteğe bağlıdır. Görevin dışında merak ettiğin bir şeyi dene ve yaz. Yüz yüze kontrolde mentör bu bölümü de sorar.

## Yapay zekâ kullanımı

Yasak değil. Ama "neden" sorularına kendi cümlenle cevap vermelisin ve yüz yüze kontrolde anlatabilmelisin. Anlamadığın şeyi teslim etme.

# S-01: Dosya ve Klasör İsimlendirme

**Kapsam:** Herkes  
**Durum:** Taslak

## Amaç

Dosyaların aranınca bulunması, Git'te ve farklı işletim sistemlerinde sorun çıkarmaması.

## Kurallar

1. **ZORUNLU:** Türkçe karakter (ç ğ ı ö ş ü) ve boşluk kullanma. Boşluk yerine `-` veya `_`.
2. **ZORUNLU:** Küçük harf kullan (CAD parça numaraları hariç).
3. **ZORUNLU:** Sürümü dosya adına "son", "son2", "final" diye yazma. Sürümü Git tutar.
4. **ÖNERİLİR:** Tarih gerekiyorsa `YYYY-AA-GG` biçimi: `2026-12-04-test-raporu.pdf`.
5. **ÖNERİLİR:** CAD parçaları: `<alt-sistem>-<parça>-<no>`, örn. `govde-kanatcik-01.SLDPRT`.

## Örnekler

Doğru: `stabilite-analizi.ork`, `ucus-bilgisayari-v2/`  
Yanlış: `Yeni Klasör (2)/`, `rapor SON son.pdf`, `kanatçık.SLDPRT`

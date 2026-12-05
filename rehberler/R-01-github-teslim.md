# R-01: Görev Teslimi (GitHub Web Arayüzü)

**Seviye:** Başlangıç  
**Süre:** ~10 dk  
**Gerekenler:** GitHub hesabı. Reponu sen açmazsın: kullanıcı adını mentöre verdiğinde `odev-<kullanici>` reposu sana otomatik açılır ve davet gelir.

Git bilmene gerek yok, her şey tarayıcıdan.

## Adımlar

1. **İlk sefer:** GitHub'dan gelen davet e-postasını (ya da `github.com/notifications`) aç ve **Accept invitation**'a bas. Sonra repona git: `github.com/Kouspace-Classroom/odev-<kullanici>`
2. Görevin teslim klasörüne gir: `gorev-<no>/` (örn. `gorev-1.1/`). Klasör senin için hazır açılmıştır; içindeki README dosyanın tam adını söyler.
3. **Add file → Upload files**. Dosyalarını sürükle bırak (`gorev-<no>-<ad>-<soyad>.pdf` + kaynak dosyalar, bkz. [S-02](../standartlar/S-02-teslim-rapor.md)).
4. Altta **"Create a new branch for this commit and start a pull request"** seçeneğini işaretle.
5. Commit mesajına kısa açıklama yaz: `Görev 1 teslimi`.
6. **Propose changes → Create pull request**.

Bitti. Sistem teslimini **PDF'in adından** tanır: adı tam olarak `gorev-<no>-<ad>-<soyad>.pdf` olmalı (örn. `gorev-1.1-ayse-yilmaz.pdf`). Doğru adla teslim ettikten sonra birkaç saat içinde sıradaki görev reponda kendiliğinden açılır. Geri bildirim PR'ın altına yorum olarak gelir.

## Sık karşılaşılan sorunlar

| Sorun | Çözüm |
|---|---|
| "File is too big" | 100 MB sınırı. Mentöre yaz. |
| Yanlış dosya yükledim | Aynı PR'a yeniden yükle, mentör sonuncuya bakar. |

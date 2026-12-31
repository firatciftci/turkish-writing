# Turkish Writing

[English](README.md)

Yapay zekâ araçlarının yazdığı, çevirdiği ya da düzelttiği Türkçe metinler çeviri kokmasın diye geliştirilmiş bir beceri (agent skill). Claude Code, Codex, Cursor ve [Agent Skills](https://agentskills.io) desteği olan öteki araçlarda çalışır.

## Kurulum

```sh
pnpm dlx skills add firatciftci/turkish-writing
```

Claude Code eklentisi olarak kurmak için:

```
/plugin marketplace add firatciftci/turkish-writing
/plugin install turkish-writing@turkish-writing
```

Araç, Türkçe metinle ilgili işlerde bu beceriyi kendiliğinden kullanır. Dilerseniz adını yazarak da çağırabilirsiniz.

## Ne yapar?

- **Anlamı çevirir.** Önce metindeki bilgileri not alır, sonra bu notlara dayanarak Türkçe cümleler kurar.
- **Zamanı ve kipi tutarlı kullanır.** Ansiklopedi maddelerinde ve akademik metinlerde olayları _-mıştır_ ekiyle anlatır. Bugün geçerli olan bilgiler içinse geniş zamanı ya da _-maktadır_ ve _-dır_ eklerinden birini kullanır. Haberlerde, arayüzlerde ve mesajlarda _-yor_ ve _-dı_ eklerini olduğu gibi bırakır.
- **Ekleri doğru yazar.** Türk Dil Kurumunun kesme işareti, kısaltmalar ve sayılarla ilgili kurallarına uyar; `{name}` gibi değişkenlere ek getirmez.
- **Bilgiyi korur.** Sayılar, adlar ve kesinlik dereceleri değişmez.
- **İyi Türkçeye dokunmaz.** Metin zaten doğalsa bunu söyler.

## Örnek

Bir yazma kataloğundaki ilk hâli:

> Müstensih kopyayı 1266’da **tamamladı**. İlk yapraklardaki sözcükler kırmızı mürekkeple **yazılmıştır**. Yaprakların sırası bozulmuş **görünüyor**. Kitap büyük olasılıkla onar yapraklık formalardan **oluşuyordu**. Ben son satırdaki tarihi **okuyamıyorum**.

Düzeltilmiş hâli:

> Müstensih kopyayı 1266’da **tamamlamıştır**. İlk yapraklardaki sözcükler kırmızı mürekkeple **yazılmıştır**. Yaprakların sırası bozulmuş **görünmektedir**. Kitap büyük olasılıkla onar yapraklık formalardan **oluşmaktaydı**. Son satırdaki tarih **okunamamaktadır**.

Claude Sonnet 5.6, ikinci metni bu beceriyle yazdı. Aynı model, bu beceri olmadan metinde düzeltilecek bir şey bulmadı.

## Dosyalar

- [`SKILL.md`](skills/turkish-writing/SKILL.md): yönergeler
- [`zaman-ve-kip.md`](skills/turkish-writing/references/zaman-ve-kip.md): akademik metinde zaman ve kip
- [`ekler-ve-yazim.md`](skills/turkish-writing/references/ekler-ve-yazim.md): ekler, sayılar, değişkenler ve kodda büyük ve küçük harf kullanımı
- [`evals.json`](evals/evals.json): beş deneme metni ve iyi bir yanıtın özellikleri

Sorun bildirmek için bir kayıt (issue) açın. Özgün cümleyi, aracın yazdığı cümleyi ve kendi önerinizi ekleyin.

## Kaynaklar

Yazım kuralları [TDK’nin yazım kılavuzuna](https://tdk.gov.tr/kategori/icerik/yazim-kurallari/) dayanır. Zaman ve kiple ilgili öneriler için [Sonkaya’nın akademik makaleler üzerine 2020 tarihli çalışmasından](https://dergipark.org.tr/tr/pub/tullis/article/832105) ve [TDV İslâm Ansiklopedisi](https://islamansiklopedisi.org.tr/) maddelerinin dilinden yararlanıldı. Öteki bölümlerde [Ümit Özaydın’ın çeviri örneklerinden](https://www.dragoman.ist/tr/sevgili-turkcemiz/) ve [Microsoft’un Türkçe yazım kılavuzundan](https://download.microsoft.com/download/c/7/e/c7e1f405-1a5a-418d-a56d-3a8c183cabd9/tur-tur-StyleGuide.pdf) yararlanıldı.

## Lisans

[MIT](LICENSE)

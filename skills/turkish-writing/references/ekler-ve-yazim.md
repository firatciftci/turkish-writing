# Ekler, sayılar ve harf çevirme

Yazım kuralları TDK’nin [kesme işareti](https://tdk.gov.tr/icerik/yazim-kurallari/noktalama-isaretleri-aciklamalar/), [kısaltmalar](https://tdk.gov.tr/icerik/yazim-kurallari/kisaltmalar/) ve [sayılar](https://tdk.gov.tr/icerik/yazim-kurallari/sayilarin-yazilisi/) sayfalarına dayanır. Projenin yerleşik imlası farklıysa onu koru ve metin boyunca aynı biçimi kullan.

## Kesme işareti

| Durum | Yazım |
| --- | --- |
| Özel ad | Atatürk’ün, Türkiye’de, Avrupa Birliği’ne |
| Kurum, kuruluş, kurul, iş yeri | Türk Dil Kurumundan, Türkiye Büyük Millet Meclisine |
| Yapım ve çokluk eki, sonrasındaki ekler | Türkçenin, Ankaralılar, Türklerin |
| Unvan | Ayşe Hanım’dan, Enver Paşa’ya |
| Harf harf okunan kısaltma (son harfin okunuşu) | TDK’nin, THY’de, TL’nin |
| Sözcük gibi okunan kısaltma | NATO’dan, UNESCO’ya |
| Küçük harfli kısaltma (sözcüğün okunuşu) | cm’yi, kg’dan |
| Noktayla biten kısaltma | vb.leri, Alm.dan |
| Yay ayraçlı açıklama | Yunus Emre’nin (1240?-1320) |

## Sayılar

- Ek, sayının okunuşuna uyar: 1985’te, 10’un, 6’sı, 40’ı.
- Sıra sayısında ya nokta ya ek kullanılır: 8. ya da 8’inci; “8.’inci” olmaz.
- Üleştirme yazıyla yapılır: ikişer, onar.
- Binlik nokta, ondalık virgüldür: 49.750,5. Yüzde işareti öndedir: %25.
- Tarih “30 Aralık 2026” biçimindedir; ay ve gün adı yalnız belirli bir tarihte büyük harfle başlar.

## Değişkenli metin

Değişkene doğrudan ek getirme; ünlü uyumu ve kesme her değerde değişir.

| Kırılgan | Sağlam |
| --- | --- |
| {name}’in dosyaları | {name} adlı kullanıcının dosyaları |
| {city}’da ara | Aranacak yer: {city} |
| {count} sonuçlar | {count} sonuç |
| {date}’de güncellendi | Son güncelleme: {date} |

## Kodda büyük-küçük harf

Türkçede *i*–*İ* ve *ı*–*I* ayrı harflerdir. Yerel ayarı açıkça ver.

- JavaScript: `"istanbul".toLocaleUpperCase("tr")` → `İSTANBUL`
- CSS: `text-transform` için ögeye ya da sayfaya `lang="tr"` ver.
- Sıralama: `new Intl.Collator("tr")`
- Dosya adı, anahtar ve protokol gibi Türkçe olmayan dizeleri yerel ayarsız çevir.

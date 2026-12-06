# Sirk Quiz

AI-LA kurum araçları için quiz oyunu motoru. Oyunun kodu, görselleri, videoları ve sesleri bu repoda durur. AI yalnızca soruları JSON olarak üretir.

## Kullanım
```html
<!doctype html><html lang="tr"><meta charset="utf-8">
<script type="application/json" id="oyun">
{"baslik":"Kesirler Sirki","sorular":[{"s":"1/2 kesrine denk olan hangisidir?","c":["2/4","1/3","3/4","2/3"],"d":0,"a":"Pay ve payda 2 ile genişletilir."}]}
</script>
<script src="https://talent14-edu.github.io/sirk-quiz/boot.js"></script></html>
```
- `s` soru, `c` şıklar, `d` doğru şıkkın sırası (0'dan başlar), `a` kısa açıklama.
- Şıklar oyunda karıştırılır.
- `"dil":"en"` verilirse oyunun bütün yazıları İngilizce olur. Varsayılan Türkçedir.
- Veri yoksa ya da 3'ten az geçerli soru varsa oyun örnek sorularla açılır.

Kaynak oyun: erhan3861/sirk-quiz-oyunu.

# Nereden Başlanır — Dört Haftalık Yol

Yapay zeka işine girmek isteyen biri için sırayla ne yapılacağı. Her haftanın
**bitti sayılma şartı** var, o şart sağlanmadan sonrakine geçilmiyor.

[@benoguzhansenturk](https://instagram.com/benoguzhansenturk)

---

## Önce üç yanlış başlangıcı eleyelim

Bunlar zaman ve para yiyor, karşılığı çıkmıyor:

**1. Sertifika toplamak.** "Yapay zeka uzmanı" sertifikası veren yerlerin çoğunun
karşılığı iş görüşmesinde sorulmuyor. Sorulan şey, çalışan bir şey gösterebilmen.

**2. "Önce Python öğren" tavsiyesi.** Yapay zeka araçlarını kullanmak için programlama
bilmek şart değil. Bilmek iyidir ama ön koşul değil, ve ön koşul sanmak çoğu insanı
daha başlamadan durduruyor.

**3. Prompt kursları.** Prompt yazmak bir meslek değil, bir araç kullanma becerisi.
Aracı kullanmayı öğrenirsen prompt kendiliğinden geliyor; tersi olmuyor.

Bunların yerine tek bir şey: **bir araç seç ve onu gerçekten bitir.**

---

## Maliyet — önden söyleyelim

Bu yol Claude Code üzerinden gidiyor. Ücretsiz planda **yok**: Anthropic'in fiyat
sayfasındaki karşılaştırma tablosunda Claude Code satırı Free için `No` diyor.

| Plan | Fiyat | Claude Code |
|---|---|---|
| Free | $0 | **yok** |
| **Pro** | **$20/ay** (yıllık ödemede $17/ay, $200 peşin) | var |
| Max | $100/ay | var, 5 kat kullanım |
| Ultra | $200/ay | var, 5 saatlik limit yok |

**Pro yeterli.** Bu yoldaki hiçbir adım daha üstünü gerektirmiyor. Aylık 20 dolar
veremiyorsan bu yol şimdilik sana uygun değil — bunu baştan bilmen, bir ay sonra
anlamandan iyi.

---

## Hafta 1 — Kur ve ilk gerçek işi yaptır

Kurulum tek komut:

```bash
npm install -g @anthropic-ai/claude-code
```

Sonra bir klasöre gir ve `claude` yaz.

**Burada çoğu insan oyuncak işler yaptırıp bırakıyor.** Onun yerine gerçekten işine
yarayan bir şey seç. Örnekler:

- Her ay elle yaptığın bir hesabı yapan küçük bir araç
- Bir klasördeki dosyaları belli bir kurala göre adlandıran bir betik
- Elle doldurduğun bir tabloyu kendisi dolduran bir sayfa

**Bitti sayılır:** yaptığı şeyi bilgisayarında çalıştırabiliyorsun ve en az bir kez
gerçekten kullandın.

---

## Hafta 2 — Güvenilir hale getir

İlk hafta şunu göreceksin: Claude bir süre sonra kuralları unutuyor, aynı hatayı
tekrar yapıyor. Sebebi bellek değil, kayıt. Kuralların bir dosyada yazılı olmadığı
için her oturumda sıfırdan tahmin ediyor.

O dosyanın adı `CLAUDE.md` ve nasıl yazılacağı ayrı bir rehberde — proje kısmını
elle yazmıyorsun, Claude'a plan modunda yazdırıyorsun:

**https://github.com/osenturk26/claude-md-guide**

**Bitti sayılır:** projenin kökünde bir `CLAUDE.md` var, içinde senin yazdığın en az
üç kural var, ve `/context` komutu o dosyanın yüklendiğini gösteriyor.

---

## Hafta 3 — Kendi kendine bitirtmeyi öğren

Bu hafta tek bir beceriye bakıyorsun: Claude'un işi sana sormadan bitirmesi. Komut
`/goal`. Bitmiş sayılma şartını yazıyorsun, her tur sonunda ayrı bir model şarta
bakıyor, olmadıysa Claude sormadan devam ediyor.

Şartı doğru yazmanın kuralı ve altı hazır şablon:

**https://github.com/osenturk26/goal-sablonlari**

**Bitti sayılır:** bir `/goal` şartı yazdın, Claude en az üç tur döndü, ve işi senin
araya girmene gerek kalmadan bitirdi.

---

## Hafta 4 — Gösterilebilir hale getir

Üç haftada yaptığın şey artık gösterilebilir olmalı. Yapacağın:

1. Projeyi GitHub'a koy — tek bir büyük yükleme değil, **gerçek commit geçmişi** olsun
2. README'ye üç şey yaz: bu ne işe yarıyor, nasıl çalıştırılıyor, neyi otomatikleştirdi
3. Neyi elle yapmayı bıraktığını bir cümleyle yaz — iş görüşmesinde sorulan şey bu

**Bitti sayılır:** linkini birine gönderebiliyorsun ve o kişi ne yaptığını README'den
anlıyor.

---

## Dört hafta sonunda elinde ne var

Sertifika yok. Bunun yerine:

- Çalışan bir şey ve onu çalıştırabildiğin
- Bir aracı kurallarıyla, sınırlarıyla kullanabildiğin
- Bir şeyi bitirene kadar götürdüğün

İşveren "hangi okulu bitirdin" diye sorduğunda cevap diplomadır. "Ne yaptın" diye
sorduğunda cevap bu linktir. İkincisi gittikçe daha çok soruluyor.

---

## Buradan sonrası

Bu dört hafta temel. Sıradaki konular — izinler, plan modu, kendi komutlarını yazmak,
skills, hooks, MCP — hesapta sırayla anlatılıyor. Her videonun altında o konunun
dosyası var.

**[@benoguzhansenturk](https://instagram.com/benoguzhansenturk)**

---

## Doğrulama

Fiyatlar ve plan kapsamı **2026-12-11**'de `claude.com/pricing` sayfasından okundu;
Claude Code'un ücretsiz planda bulunmadığı o sayfanın karşılaştırma tablosundan
(`Claude Code: No / Yes / Yes / Yes`) teyit edildi. Kurulum komutu
`@anthropic-ai/claude-code` paketinin npm kaydından, o tarihteki sürüm 2.1.341.
Fiyatlar değişebilir, güncelini yukarıdaki sayfadan kontrol et.

Bu sayfada gelir rakamı ya da kazanç vaadi yok — bilerek. Doğrulayamadığım bir sayıyı
yazmıyorum.

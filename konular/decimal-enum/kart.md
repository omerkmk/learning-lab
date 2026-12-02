# Para ve seçenekler: `Decimal` ve `enum`

Deney: yok (kodsuz lab; sohbette kavram + tahmin soruları) · Lab tarihi: 1 Aralık 2026

## Ne?

**`Double`** ondalıklı sayıları ikilik (binary) sistemde saklar. 0,1 gibi bazı sayılar ikilikte tam
yazılamaz (onlukta 1/3 = 0,333… gibi), bu yüzden ona çok yakın bir sayı saklanır:
`0.1 + 0.2` → `0.30000000000000004`, `0.1 + 0.2 == 0.3` → `false`.

**`Decimal`** sayıyı onluk sistemde saklar; 0,1 gerçekten 0,1'dir. Para hesabında hata birikmez.

Tuzak: sayının `Decimal`'e nasıl girdiği önemli.
- `let x: Decimal = 0.1` → `0.1000000000000000512`. `0.1` yazısı önce `Double` olarak okunur,
  bozuk sayı `Decimal`'e aynen geçer.
- `Decimal(string: "0.1")` → `0.1`. Metin doğrudan onlukta okunur, araya `Double` girmez.
- Tam sayılar güvenli: `Decimal(149)`.

**`enum`** bir değerin alabileceği seçenekleri sabit bir liste yapar (`Currency`: ₺ / $ / €).
- `switch` bütün `case`'leri kapsamak zorunda; eksik `case` derlenmez.
- **`rawValue`**: her `case`'e sabit bir değer (`case usd = "USD"`). `enum` ile dış dünya (API, disk)
  arasındaki çeviri tablosu. `Currency(rawValue: "USD")` failable init'tir (`init?`): tipi
  `Currency?`, bilinmeyen metinde (`"GBP"`) `nil` döner, çökmez.
- `enum`'un içine property yazılabilir (`var title: String`); içinde `switch self` ile o anki
  değere bakılır (`Period.yearly.title` → `self` = `.yearly`).

## Neden var, hangi sorunu çözüyor?

**`Decimal`:** Kullanıcı aboneliklerini aylarca topladığında `Double`'ın küçük hataları birikir;
ekranda `₺1.799,8799999` görünür ya da eşit iki tutar `==` ile `false` çıkar. Para uygulaması güven
kaybeder.

**`enum`:** Para birimini `String` (`"USD"`) ile tutsaydık `"usd"`, `"US"` gibi yanlış değerler
derlenirdi, hata ancak çalışırken çıkardı. `String` üzerindeki `switch` mecburen `default:` ister;
unutulan `"EUR"` sessizce `default`'a düşer. `enum`'da yeni bir `case` (`.gbp`) eklenince Xcode
onu ele almayan her `switch`'i gösterir.

## Alternatif ve zayıf yan

**Para için alternatif 1: `Double` + yuvarlama.** Hızlı ve basit. Zayıf yanı: hata her işlemde
oluşur, yuvarlama sadece görüntüyü düzeltir; karşılaştırma (`==`) yine güvenilmez.

**Para için alternatif 2: `Int` ile en küçük birim (kuruş, cent).** `14999` = ₺149,99; tam sayı
olduğu için hata yok. Zayıf yanı: her para biriminin ondalık basamak sayısı aynı değil; kur
çarpımı gibi işlemlerde yine ondalık gerekir ve yuvarlamayı elle yönetmek gerekir.

**`Decimal`'in zayıf yanı:** `Double`'dan yavaş (para uygulamasında önemsiz). Bölmede yine
yuvarlama var (1/3 sonsuz). Literal tuzağı derleyici uyarısı vermez. Kullanıcının yazdığı "149,99"
Türkçe virgüllü; metni okurken locale'e dikkat etmek gerekir.

**`enum`'un zayıf yanı:** Liste derleme anında sabittir; yeni bir para birimi uygulama
güncellemesi ister. API'nin gönderdiği bilinmeyen değer `nil` olur, kodun bunu ele alması gerekir.

## Projede nerede

SubTrack Sprint 2, Görev 1 (PR #4, `616739e`):

- `SubTrack/Models/Subscription.swift:13` `var amount: Decimal`: tutar `Decimal`, `Double` değil
- `SubTrack/Models/Currency.swift:10-13` `enum Currency: String` + `case usd = "USD"`: `rawValue` = ISO
  kodu, Frankfurter API'nin metinleriyle aynı
- `SubTrack/Models/Currency.swift:15` `var symbol`: insan için ₺ / $ / € (makine için `rawValue`)
- `SubTrack/Models/Period.swift:14` `var title` + `switch self`: davranış `enum`'un içinde
- `SubTrackTests/SubscriptionTests.swift:18` `Decimal(string: "9.99")!`: tutar metinden oluşturuluyor
- `SubTrackTests/CurrencyTests.swift:29` `Currency(rawValue: "XYZ") == nil`: bilinmeyen kod çökmez, `nil`

Görevde öğrenilen: `rawValue` büyük/küçük harfe duyarlı tam eşleşme (`"Eur"` → `nil`); case adı
(`.lira`) ile property adı (`symbol`) farklı şeyler.

## Mülakat sorusu ve benim cevabım

**S: Para için neden `Double` değil `Decimal`? `let fiyat: Decimal = 149.99` yazmak neden riskli?**

**Ne?** `Double` sayıyı ikilik sistemde saklar; 0,1 gibi sayılar tam saklanamaz,
`0.1 + 0.2` = `0.30000000000000004` olur. `Decimal` onluk sistemde saklar, para hesabında hata
birikmez.

**Neden riskli?** `149.99` önce `Double` olarak okunuyor; bozuk sayı `Decimal`'e aynen geçiyor. Bu
yüzden ondalıklı tutarı `Decimal(string:)` ile metinden oluşturuyorum.

**S: API bilmediğin bir para birimi gönderirse (`"GBP"`) ne olur, ne yaparsın?**

`Currency(rawValue: "GBP")` çökmez, `nil` döner (failable init). `guard let` ile ele alırım.
Kullanıcıya hata göstermem; o para birimini sessizce atlar, geliştirici için log yazarım. Her `nil`
hata değildir: bazen sadece "bu benim işim değil" demektir. Kullanıcıya hata, ancak onun işini
bozan bir durumda gösterilir (ör. hiç kur gelmediyse "son bilinen kur kullanılıyor").

**Bağlantı:** SubTrack Türkiye odaklı; $ ve € abonelikleri TL'ye çeviriyor. Tutarlar `Decimal`,
para birimi ve periyot `enum`; kur API'sinin (Frankfurter) `"USD"`, `"TRY"` metinleri `rawValue`
ile `enum`'a çevriliyor.

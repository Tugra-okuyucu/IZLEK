# İzlek 5.7 · Telefon ve bilgisayarda aynı araştırma

[İzlek’i aç](https://izlek-arastirma-26.okuyucuhuseyintugra.chatgpt.site) · [Doğrudan telefon analizi](https://izlek-arastirma-26.okuyucuhuseyintugra.chatgpt.site/#telefon)

## İlk bağlantı

1. İzlek’i kendi hesabınla aç. Mevcut araştırmada **Ayarlar** düğmesini seç veya **Yeni dosya** oluştur.
2. **Web’e kaydet** kutusunu işaretle. Şifresiz dosya için en az 10 karakterlik bir kasa parolası belirle ve tekrarla. Zaten şifreliyse mevcut parolanı koruyabilirsin. İlk kayıt için internet bağlantısı gerekir.
3. Kaydettikten sonra **Web güncel** durumunu bekle. Bu düğmeye dokunduğunda kasanın altı karakterli kodunu, son web kaydını ve sürümlerini görürsün.
4. Diğer cihazdan aynı adrese aynı hesapla gir. **Web dosyaları** bölümünden koduyla kasayı seç ve kasa parolasını yaz. Bu işlem o tarayıcıdaki ilk bağlantı için gereklidir. Daha sonra kasayı Dosyalarım üzerinden açabilirsin.

Kasa parolası cihazda kullanılır ve kurtarılamaz. Kasa yedeği için **Rapor** bölümünü kullan. Bağlı bir kasanın parolası doğrudan değiştirilemez. Gönderim sınırı şifreli dosya başına 16 MiB'dir.

## Eşitleme nasıl işler?

Kaydedilen dosya ve bulgular otomatik gönderilir. Sayfa görünürken yaklaşık 15 saniyede bir, odağa dönünce ve bağlantı geri geldiğinde web sürümü kontrol edilir. Açık formun veya Atölye çalışmasının üzerine yazılmaz. Bekleyen sürümü almak için Bulgular sekmesine dön. Sayfa kapalıyken sürekli çalışan bir süreç yoktur. İnternet kesildiğinde değişiklik cihazdaki şifreli kopyada kalır. Siteyi yeniden açtığında gönderim tekrar denenir. Bekleyen kayıt varken tarayıcı verilerini silme.

Aynı dosyanın iki cihazda farklı değişmesi durumunda **Sürüm çakışması**, **Farkları incele** ve **İki kopyayı koru** seçeneklerini kullan. Yerel değişiklikler ayrı bir şifreli dosyaya alınır. Bağlı dosyada web sürümü açılır. Yerel kopya kendiliğinden web’e gönderilmez.

**Saklama ve sürümler** içinde cihaz ve web için en çok onar eski sürüm bulunur. Bir sürümü seç ve onayla. Geri yükleme yeni kayıt oluşturur. Yerel şifreleme veya parola değişiminde eski yerel geçmiş temizlenir. **Eşitlemeyi durdur** yalnız o cihazı duraklatır. Yerel dosya silindiğinde web kopyası ve diğer cihazdaki dosya korunur. Bu sürümde web kopyası için silme arayüzü bulunmaz.

Bu ayar araştırma dosyası bazındadır. Defter, arama geçmişi, favoriler, cihaz tercihleri ve henüz kaydetmediğin girişler eşitlenmez. Dosyaya eklenen dosya özetleri eşitlenir. Cihazdan seçilmiş özgün medya ayrıca aktarılmaz. Sunucu hesapla ilişkilendirilmiş bir alan, rastgele dosya ve değişiklik kimlikleri, sürüm, zaman, boyut ve şifreli kaydı tutar. Başlık ve bulgular kasanın içindedir.

## Telefon ve rapor

**Telefon analizi** düğmesi ana ekranda, Araçlar bölümünde ve açık dosyanın üstündedir. Dosya olmadan analiz yapabilir, seçili maskeli bulgularla yeni dosya oluşturabilirsin. Çoklu listelerde geçerli hatlar, ülke kodu eksik olanlar, türü belirsiz hatlar, hatalar, tekrarlar ve e-postalar ayrı süzülebilir. Seçim sadece görünür kayıtları kapsar. Numara planının ilk kaydı 5.6’daki veri setidir. 5.7 aynı tabloları kullanır. **Numara planı · Sürüm geçmişi** altında veri kaynakları ve ön ek sayıları yer alır. Operatör ilk tahsisi ifade eder.

Rapor önizlemesi, PDF, Word, Excel ve JSON’da tanınan hassas metin varsayılan olarak maskelenir. Özgün dosya ve şifreli kasa yedeği korunur. Örüntüye dayalı tarama her kişisel veriyi yakalayamaz. Paylaşmadan önce önizlemeyi gözden geçir. Özgün veriyi geri yüklemek için maskelenmiş JSON yerine kasa yedeğini tercih et.

## Doğrulama ve bakım

| İşlev | Kontrol |
|---|---|
| Telefon planı | Veri özeti, bağımlılık sürümü ve yedi kurumsal numaranın sınıfları kayıtlı sürümle karşılaştırıldı. |
| Filtreler | Mobil görünümde altı filtre, yeni dosyaya iki maskeli kayıt aktarımı ve seçilmemiş dosya için sıfır gönderim doğrulandı. |
| Maskeleme | Önizleme, PDF metni, Word ve Excel içeriği, JSON ve özgün dosya karşılaştırıldı. |
| Otomatik eşitleme | Ayrı Chromium depoları ve yerel Cloudflare R2 test ortamında çift yön, yanlış parola, farklı hesap, eski sürüm, bağlantı kesintisi, yeniden yükleme, duraklatma ve iki kopyayı koruma sınandı. |
| Sürüm geçmişi | Yerel ve web kopyalarından geri yükleme, yerel on sürüm sınırı ve parola koyarken şifresiz geçmişin kaldırılması sınandı. |

Testler fiziksel telefon veya gerçek kullanıcı verileri kullanmaz. Web kayıt servisi özel sitenin oturumunu ve BUCKET bağlamasını gerektirir. Düz statik önizlemede web kaydı çalışmaz.

Geliştirme için normal doğrulama komutu `npm run verify`. Ayrı eşitleme testi `npm run test:sync` için Playwright, Chromium ve Miniflare 4 gerekir. Test edilen Miniflare sürümü 4.20260730.0. İsteğe bağlı PW ve MF ortam değişkenleri modül yollarını, CHROME tarayıcı yolunu, IZLEK_PREVIOUS önceki sürümün dağıtım klasörünü belirtir. IZLEK_SHOTS varsa ekran görüntüleri ve test PDF’leri buraya yazılır.

Numara planı değiştiğinde `node scripts/phone-plan.mjs` farkları listeler ve doğrulanmamış değişikliğin pakete girmesini durdurur. Yeni tabloyu ve kaynağı kontrol edip `node --test tests/phone56.test.mjs` denemelerini yaptıktan sonra `node scripts/phone-plan.mjs --record SÜRÜM` ile geçmişe ekle. Güncelleme kullanıcı numaralarını kullanmaz.

[5.6 telefon denemeleri ve kaynakları](YENILIKLER-5.6.md) · [Cloudflare R2 koşullu kayıt arayüzü](https://developers.cloudflare.com/r2/api/workers/workers-api-reference/)

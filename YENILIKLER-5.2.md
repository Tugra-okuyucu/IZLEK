# İzlek 5.2 · Atölye

Dosyalarım ekranında **Örneği incele** seçeneğini kullanın veya kendi dosyanızı açın. **Atölye** içinde araç adını ya da kodunu arayın. Açık bir dosyadayken Ctrl+K veya ⌘K ile de doğrudan bir işleme geçebilirsiniz. Birbiriyle ilişkili işlemler aynı formu paylaşır. Sık kullandıklarınızı A06 ile bir araya getirin.

## Üç kısa deneme

- **R03** ile [profil örneğini](examples/profil-ornegi.csv) açın. Bir olumlu, bir olumsuz ve bir atlanan satır görünür. Tek adayı seçip kaydedin. R05’te aktarılan satırı seçerek geri alma önizlemesine bakın. Sonradan değiştirdiğiniz kayıtlar korunur.
- **N03** ile [ağ günlüğünü](examples/ag-ornegi.csv) açın. Sağlayıcıyı kontrol edin. N06’da aynı dosyayı kullanarak adresleri gizlenmiş özeti inceleyin. Ülke ve bölge alanları örnek değerlerdir.
- **C05** ile [işlem tablosunu](examples/mutabakat.csv) açın. Hesaba A, birime TRY, açılışa 100 yazın. 40 gelir, 25 gider ve 1 masrafla kapanış 114 TRY olur. C06’da aynı tablo ve ayarlarla akışı inceleyin.

## Veri ve erişim sınırları

- Dosya başına 200 bulgu sınırı var. Ortak rapor okuyucusu 1–5.000 satır kabul eder. Bir adayın bulunması kimliği doğrulamaz. R03 ve K03 daha önce alınmış raporları işler. K03 sadece kalite sayılarını verir.
- K02 paylaşım kopyası oluşturur. İndirmeden önce önizlemeyi inceleyin. Serbest metin ve görsellerde kimliği belli eden ipuçları kalabilir. JSON indirmeleri şifresizdir. K06 kalıcı dosyayı silmez.
- A04 tanımı ve desteklenen yerel örnekleri kontrol eder. Her harici sitenin erişilebilirliğini ölçmez. A05 yeni katalog bilgilerini incelemeye açar. Dosyadan kod yüklemez. Z04 salt okunur katalog dışa aktarımıdır.
- P04 kayıtlı kartlara dayanır. N02 kendi bağlantınızın adresini görmek için isteğiniz üzerine ipify’a bağlanır. N03, N04 ve N06 yüklenen kayıtları kullanır. Yaklaşık ağ konumu bir kişinin konumunu kanıtlamaz.
- M01 için tarayıcının video biçimini oynatabilmesi gerekir. G02 yaklaşık hesap verir. G03 ve G04 kendi görsellerinizi, D02 seçtiğiniz iki kayıtlı sürümü karşılaştırır. Z01 tarayıcıda desteklenen yerel model bulunmadığında kaynak alıntılarına dayanır.
- Y03’te harici akışlar tarayıcının erişim kurallarına bağlıdır. Y06 yalnızca Crossref içindir. Takip kendi bilgisayarınızda çalışır. Siteyi açmak, tarayıcıyı kapatmak veya ayarı indirmek takip başlatmaz.

## Y06 ile isteğe bağlı yayın takibi

Konu ve aralığı seçin. **JSON indir** ile aldığınız `izlek-Y06.json` dosyasını kaynak paketinde `package.json` yanına koyun. Node.js 24 ile bu klasörde ilk kurulum için `npm ci --ignore-scripts` çalıştırın. Konu Crossref’e gönderilir. Önce tek deneme yapabilirsiniz.

```sh
npm run watch -- izlek-Y06.json --once
```

Düzenli kontrol için aynı komuttan `--once` bölümünü çıkarın. Bilgisayar ve süreç açık kalmalıdır. Ctrl+C ile durdurun. Sonuçlar aynı klasörde konuya özel, şifresiz bir JSON dosyasında tutulur. En fazla 30 gün ve 400 kayıt saklanır. İzlek dosyanıza kendiliğinden eklenmez.

## Doğrulama kapsamı

Önce **A01, Z06, A03, A04, K01, R01, R02, R03, B01, B02, K02, P01 ve B04** ele alındı. Aşağıdaki liste kod sırasındadır. Bağımlılıklar ilgili işlevleri gösterir.

- 52 otomatik test geçti. Üretim derlemesinde 72 farklı işlem için Chromium örnekleri geçti. P01 iki tarihle tekrarlandı. Her sonuç ekranında 360 piksel genişlikte sayfa taşması kontrol edildi.
- Önceki 31 aracın tarayıcı kontrolleri ve 5.1 örnek dosyası ile şifreli dosya geçiş denemesi geçti. Mobil kontroller tarayıcı benzetiminde yapıldı.
- N02 ve Y03 için denetimli örnek yanıtlar kullanıldı. Y06 için ayrıca canlı Crossref denendi. Tarayıcının isteğe bağlı yerel dil modeli gerçek cihazda doğrulanmadı.
- Her satır sınanan davranışı belirtir. Tüm seçeneklerin, harici servislerin ve cihazların eksiksiz doğrulandığı anlamına gelmez. Tekrar çalıştırma adımları [geliştirme rehberinde](GELISTIRME.md), senaryolar [tarayıcı testinde](tests/lab.cjs) bulunur.

### Aktarım

| Kod | İşlem | Bağımlılık | Geçen kontrol |
|---|---|---|---|
| R01 | Dosya türünü içeriğinden tanı | – | CSV ve JSON örneklerinden User Scanner biçimi önerildi. |
| R02 | Her satırın sonucunu açıkla | – | 10 satırdan 3 olumlu, 2 olumsuz, 1 hata, 2 sınırlı, 1 bilinmeyen ve 1 geçersiz sonuç çıktı. |
| R03 | User Scanner raporlarını aç | R01 R02 K01 | Örnek rapordaki olumlu URL aday olarak gösterildi ve dosyaya kaydedildi. |
| R04 | Sütun eşleme ve kayıtlı şablon | R01 K01 | title ve url sütunlarından Belge başlığı okundu. Yinelenen sütunlar reddedildi. |
| R05 | İçe alma makbuzu ve geri alma | R02 B01 | Geri alma önizlemesi çıktı. Düzenlenen satırın korunması ayrıca sınandı. |
| R06 | Toplu işlemde sınır ve iptal | R02 | Önizleme açıldı. 5.000 satırı aşan veri reddedildi. |

### Gizlilik

| Kod | İşlem | Bağımlılık | Geçen kontrol |
|---|---|---|---|
| K01 | İçe almadan önce hassas alanları ayıkla | – | Örnekteki özel ek alan çıktıya taşınmadı. |
| K02 | Paylaşım önizlemesi | K01 | Paylaşım görünümünden PDF, JSON, XLSX, DOCX ve grafik için dolu dosyalar indirildi. |
| K03 | Holehe raporu için kalite özeti | K01 R02 | Örnek satır, yalnızca toplu kalite değerlendirmesinde sayıldı. |
| K04 | Sonucun neden belirsiz olduğunu göster | R02 | Belirsiz sonuç için işlemi durdurma önerisi görüntülendi. |
| K05 | E-posta ve telefon alanlarının yerel denetimi | K01 | Örnek e-posta biçimi geçerli bulundu. Hesap sorgulanmadı. |
| K06 | Dosya kapanınca geçici veriyi temizle | K01 | Kalıcı bulgu sayısı ve geçici formu temizleme açıklaması gösterildi. |

### İlişkiler

| Kod | İşlem | Bağımlılık | Geçen kontrol |
|---|---|---|---|
| B01 | Aynı isimli varlıkları ayır | – | Aynı başlıklı kayıtlar grafikte ayrı düğümler olarak korundu. |
| B02 | Kaynağa geri dönen bulgu kartı | B01 | PNG adı gösterildi. Bir bayt değişince dosyanın SHA-256 özeti değişti. |
| B03 | Birleştirmeyi karşılaştır ve geri al | B01 B02 | İki bulgunun karşılaştırması ve birleştirmeyi geri alma işlevi sınandı. |
| B04 | Kanıt gücünün gerekçesi | B02 | Aynı yayıncıdan üç kopya, bir yayıncı sayıldı. |
| B05 | Grafikte ilişkinin yolunu açıkla | B01 B02 | Yol görünümü ile yönlü grafikte yol bulma işlevi sınandı. |
| B06 | Grafiği zamana göre incele | B01 | Tarih süzgeci ve tarihsiz kayıtların gösterimi kontrol edildi. |

### Profiller

| Kod | İşlem | Bağımlılık | Geçen kontrol |
|---|---|---|---|
| P01 | Tarihli profil kartı | K01 B01 | Aynı örnek kurumun iki tarihli kartı ayrı ayrı kaydedildi. |
| P02 | İki tarih arasındaki değişiklikler | P01 | İki kartın değişen alanları işaretlendi. |
| P03 | Sayaçların zaman çizgisi | P01 | 100’den 125’e çıkan sayacın artışı %25 hesaplandı. |
| P04 | Kullanıcı adı ve takma ad geçmişi | P01 B02 | Kayıtlı kartlardan ad geçmişinde Müze görüntülendi. |
| P05 | Platform adreslerini tek biçime getir | R01 | Örnek Twitter adresi x.com biçimine dönüştürüldü. |
| P06 | Görseli tarihli karta bağla | P01 B02 | İki yerel görsel için dHash karşılaştırması görüntülendi. |

### Araçlar

| Kod | İşlem | Bağımlılık | Geçen kontrol |
|---|---|---|---|
| A01 | Tek katalog, birden çok erişim yolu | – | Sherlock araması ortak profil okuyucusuna ulaştı ve tekil kayıt kontrol edildi. |
| A02 | İşleve göre bul ve süz | A01 | Maigret araması profil sonuçlarını getirdi. |
| A03 | Araç ne yapar, verim nereye gider | A01 | TinEye kartı bulundu ve katalog kayıtlarının erişim türleri denetlendi. |
| A04 | Hangi özellik gerçekten çalışıyor | A01 | R01 tanımı kontrol edildi. Harici erişim durumu ayrı tutuldu. |
| A05 | Katalog güncellemelerini incele | A01 A03 | Aynı kimliği kullanan iki katalog satırı çakışma olarak gösterildi. |
| A06 | Çalışma alanı için araç setleri | A01 | Araç seti seçiminde video aracı görüntülendi. |

### Ağ kayıtları

| Kod | İşlem | Bağımlılık | Geçen kontrol |
|---|---|---|---|
| N01 | IP biçimini yerelde denetle | – | 2001:db8::1 belgeleme aralığı olarak tanındı. |
| N02 | Kendi bağlantı bilgilerimi gör | A03 N01 | Benzetilmiş ipify yanıtında 192.0.2.1 gösterildi. |
| N03 | ASN ve ağ sağlayıcısı bağlamı | N01 K01 | Örnek günlükte ASN 123 okundu. |
| N04 | Yaklaşık konumu belirsizliğiyle göster | N03 | Günlükteki TR ülke bilgisi gösterildi. |
| N05 | Saat dilimi ve tarih dönüşümü | – | 15.00 yerel saat 12.00 UTC oldu. Yaz saati geçişleri ayrıca sınandı. |
| N06 | Günlükleri adresleri gizleyerek özetle | N01 K01 | Örnekteki adresin sınıfı özetlendi ve özel adreslerin gizlenmesi sınandı. |

### Medya

| Kod | İşlem | Bağımlılık | Geçen kontrol |
|---|---|---|---|
| M01 | Videodan zaman kodlu kare dizisi | – | Yerel videonun ilk 0,1 saniyesinden iki kare için PNG seçeneği çıktı. |
| M02 | Kare, altyazı ve OCR eşleştirmesi | M01 | Videonun başlangıç karesinde SRT içindeki “Kare bir” metni görüntülendi. |
| M03 | Tersine görsel arama defteri | B02 | Örnek URL için TinEye bağlantısı hazırlandı. Harici arama yapılmadı. |
| M04 | Bölgesel görsel karşılaştırma | – | Yerel görüntülerde histogram ve piksel bölgesi hesabı kontrol edildi. |
| M05 | Üst veri tutarlılık raporu | N05 | PNG dosyası için üst veri incelemesi açıldı. |
| M06 | Görsel doğrulama kontrol listesi | B02 | Yeni kontrol maddesi “İncelenmedi” olarak gösterildi. |

### Konum

| Kod | İşlem | Bağımlılık | Geçen kontrol |
|---|---|---|---|
| G01 | Harita verilerini tek görünümde karşılaştır | K01 | Sıfır enlem ve boylamdaki nokta katmanda gösterildi. |
| G02 | Güneş ve gölgeyle saat karşılaştırması | N05 | Ekinoks örneğinde güneş yüksekliği hesaplandı. |
| G03 | Sokak görünümü karşılaştırma notları | B02 | İki yerel görsel kamusal görünüm karşılaştırmasında açıldı. |
| G04 | Uydu görüntüsü karşılaştırma kaydı | G01 N05 | İki yerel görsel uydu karşılaştırma görünümünde açıldı. |
| G05 | Çevresel olayları çapraz kontrol et | G01 N05 | FIRMS biçimindeki CSV’den örnek uydu adı okundu. |
| G06 | Ulaşım ve kamusal altyapı kanıtı | B02 | Rota başlığı inceleme kaydında gösterildi. |

### Belgeler

| Kod | İşlem | Bağımlılık | Geçen kontrol |
|---|---|---|---|
| D01 | Alıntıdan doğru sayfaya dön | B02 | Oluşturulan tek sayfalık PDF ile sayfa görünümü sınandı. |
| D02 | Web sayfasının tarihçesi | B02 | Dosyadaki iki kayıt karşılaştırıldı ve metin farkı hesaplandı. |
| D03 | Bağlantının parçalarını incele | K01 | utm_x parametresi izleme öğesi olarak işaretlendi. |
| D04 | Tekrarlanabilir metin dönüşümleri | – | Tekrarlı satırlar için tekilleştirme adımı çalıştı. |
| D05 | Kanıt paketinin bütünlüğünü doğrula | B02 K02 | Yerel dosya dizini oluşturuldu ve içerik değişikliği ayrıca sınandı. |
| D06 | Birleşik olay zaman çizgisi | B02 N05 | Örnek dosyadan olay listesi üretildi. |

### Kurum ve finans

| Kod | İşlem | Bağımlılık | Geçen kontrol |
|---|---|---|---|
| C01 | Kurum ve sicil kartı | B01 B02 | 0012 sicil numarasının ilk iki sıfırı korundu. |
| C02 | Bildirim ve şirket raporu arşivi | C01 D01 | 2026 dönemi belge kartında gösterildi. |
| C03 | Ortaklık ve görevlerin tarihçesi | C01 B03 | İki kayıt arasında ortaklık önizlemesi çıktı. |
| C04 | Liste benzerliklerinde yanlış eşleşmeyi önle | C01 B04 | Liste değerlendirmesi “İncele” durumunda açıldı. |
| C05 | İşlem tablosunu mutabakata hazırla | R04 | 100 + 40 − 25 − 1 ile 114 TRY hesaplandı. Yinelenen kalemler ayrıca sınandı. |
| C06 | Dönemsel hareket ve akış grafiği | C05 | Aynı dönem verisinin akış sonucunda 114 TRY görüldü. |

### Yayınlar

| Kod | İşlem | Bağımlılık | Geçen kontrol |
|---|---|---|---|
| Y01 | Konu grupları ve kayıtlı aramalar | – | “müze” filtresi “Müze” kaydını buldu. |
| Y02 | Yeni, değişen ve tekrar yayımlanan içerik | Y01 | İlk kayıt yeni olarak işaretlendi ve güncellenen kayıt ayrıca sınandı. |
| Y03 | Takip boşluklarını raporla | R02 | Benzetilmiş RSS kaynağıyla yayın kontrolü çalıştı. |
| Y04 | Bir sorguyu farklı dizinlerde kullan | A03 | Müze sorgusu için Brave bağlantısı üretildi. |
| Y05 | Ülkeye göre resmi kaynak rehberi | A01 | Türkiye araması TR Dizin kaynağını getirdi. |
| Y06 | Arka planda açık yayın takibi | Y01 Y03 A03 | Ayar önizlemesi ve Crossref ile iki gerçek tek seferlik çalışma sınandı. 12 yayından ikincisinde 0 yeni kayıt çıktı. |

### Analiz

| Kod | İşlem | Bağımlılık | Geçen kontrol |
|---|---|---|---|
| Z01 | Kaynaklı soru ve cevap | B02 K02 | Eşleşmeyen soruda “Kanıt yetersiz” yanıtı alındı. |
| Z02 | İddia ve karşı kanıt tablosu | B04 | Örnek dosyada iddia tablosu açıldı. |
| Z03 | Standart ilişki dosyasını iyileştir | B01 B02 | STIX örneğindeki related-to ilişkisi okundu. İşaretlemeler için ayrıca test yapıldı. |
| Z04 | Salt okunur araç kataloğu aktarımı | A01 A03 | Salt okunur katalog çıktısında Sherlock kaydı bulundu. |
| Z05 | İnceleme görevleri ve kontrol noktaları | B02 | Kontrol başlıklı görev önizlemesi ve şifreli dosyada görev saklama sınandı. |
| Z06 | Her eklenti için tekrarlanabilir test | A01 | Yerel eklenti örneklerinin tümü “Geçti” sonucunu verdi. |

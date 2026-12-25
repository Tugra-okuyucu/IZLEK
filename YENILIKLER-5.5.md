# İzlek 5.5 · Araç ve uyumluluk rehberi

23 Aralık 2026 · [Özel web sitesi](https://izlek-arastirma-26.okuyucuhuseyintugra.chatgpt.site)

Bir dosya açıp **Atölye** aramasına işlem kodunu yazın. Genel menüdeki grup sayısı değişmedi. 72 işlem korunup altı işlem eklendi. Aşağıdaki uyarlamalar İzlek için yeniden yazıldı. Üçüncü taraf depoların kurulum betikleri çalıştırılmadı.

## Yeni işlemler

| Kod | Kullanım | Sınırlar |
|---|---|---|
| A07 | GitHub açık projelerinde konu arayın. Dil, arşiv durumu ve lisans filtrelerinden sonra güncelleme veya yıldız sayısına göre sıralayın. JSON yükleyerek çevrimdışı da kullanabilirsiniz. | İlk 30 arama sonucunu değerlendirir. Lisans etiketini depodan doğrulayın. |
| B07 | OpenOSINT tarafından kullanılan FtM biçiminde JSON dizisi veya satır başına bir kayıt yükleyin. [Örnek ilişki](examples/kurum.ftm) dosyasını açın. İstediğiniz satırları kaydedip Grafik sekmesine geçin. İkinci seçenekle .ftm indirin. | Kurum, belge ve genel varlıklarla Ownership, Membership, Directorship ve UnknownLink bağlarının bir alt kümesi okunur. Eksik ve çoklu uçlar sayılır. Çıktı Thing ve UnknownLink kullanır. Kaynak şemanın tüm özellikleri geri yazılmaz. Kısıtlı satırlar çıkarılır. İndirilen dosya şifresizdir. |
| B08 | Aynı adı taşıyan farklı kayıtların kaynaklarını, komşularını ve kararlarını inceleyin. B03 ile bulguları seçip ayrı tutun, birleştirin veya kararı geri alın. | Her aktarıma ayrı kimlik alanı verilir. Aynı dosyayı ikinci kez eklemek de ayrı kayıtlar yaratabilir. |
| N07 | Size ait alan adının RDAP belgesini yükleyip referans tarihini seçin. Kayıt, son değişiklik, devir ve bitiş tarihlerini gün farkıyla görün. | Yerel işlem. Belgedeki tarihler güncel sahiplik veya aktif kullanım kanıtı değildir. |
| G07 | GDELT haberleri, son 24 saatlik USGS depremleri veya yerel GeoJSON ve CSV noktalarını seçin. Küreyi döndürün, kayıt seçin ve bağlantıyı inceleyin. | GDELT son erişilebilen tek 15 dakikalık bülteni kullanır. Hazır olmayan bültenler için en fazla sekiz önceki zaman dilimini dener. Yer eşleşmesi olayın konumunu kanıtlamaz. Haritada en fazla 5.000, kayıt seçiminde ilk 200 nokta görünür. |
| Z07 | Önce dosya içinde arayın. İsterseniz GitHub ve Crossref'i de seçin. Yeni sonuçları tekilleştirin, kaydedin ve Z01'de kaynaklı bir soru sorun. | Yalnız yazılan konu seçilen dizinlere iletilir. Atlanan, erişilemeyen ve boş sonuç döndüren dizinler ayrı görünür. |

## Çakışan işlevlerde verilen kararlar

| Kaynak | İzlek’teki karşılığı ve tercih nedeni |
|---|---|
| [Holehe](https://github.com/megadose/holehe#module-output) | K03 önceki ve güncel anonim çıktıdaki kısıtlı, geçersiz ve kullanılabilir satırları karşılaştırır. [Örnek CSV](examples/anonim-kalite.csv) 10 satır içerir. K01, K04 ve K05 korunur. Kurtarma bilgileri ve hesap varlığı listeleri çıkarılmaz. |
| [Mr.Holmes rapor biçimi](https://github.com/Lucksi/Mr.Holmes/blob/HEAD/Core/Support/Encoding.py) | D04 UTF-8 metin ve .mh arasında dönüşüm, indirme, URL çözme ve geri alma sunar. Base64 gizlilik sağlamaz. Mevcut şifreli araştırma dosyası saklama seçeneği korunur. |
| [Mr.Holmes harita, arama ve hipotezleri](https://github.com/Lucksi/Mr.Holmes) | G01 katmanlı düzlemi korur ve küre ekler. Y04 tarih aralığı, tam ifade, hariç tutma ve Internet Archive üzerinden ses, görsel, video ve metin araması sunar. Z02 destek ve karşı kanıt numaralarını ayrı gösterir. Kişisel ilgi alanı tahmini üretmez. |
| [OpenOSINT grafik dışa aktarımı](https://github.com/OpenOSINT/OpenOSINT/blob/HEAD/openosint/graph/export.py) ve [inceleme kuyruğu](https://github.com/OpenOSINT/OpenOSINT/blob/HEAD/openosint/graph/review.py) | B07 ve B08 var olan Grafik ekranı, B01–B06 ve STIX araçlarıyla aynı dosyada çalışır. Yerel Qwen ve Z01 kullanılır. |
| [OpenOSINT kaynak sonuçları](https://github.com/OpenOSINT/OpenOSINT/blob/HEAD/openosint/checks_report.py) ve [GKG okuyucu](https://github.com/OpenOSINT/OpenOSINT/blob/HEAD/openosint/tools/gdelt_gkg.py) | Z07 her kaynağın sonucunu ayrı verir. G07 GDELT bültenini tarayıcı işçisinde çözer. Arama terimi bu harita kaynağına gönderilmez. G07 ve Z07 elle çalışır. Y06'nın mevcut saatlik kapsamı değişmedi. |
| [Awesome OSINT Arsenal](https://github.com/rawfilejson/awesome-osint-arsenal) | A01–A04 içine 28 aday başvuru bağlantısından oluşan bir seçki eklendi. Eşleşen yerleşik araçlar önceliklidir. A05 Markdown, CSV ve JSON tanımlarını karşılaştırır, kod bloklarını atlar ve yalnız seçilen yeni bağlantıları yerelde saklar. Kişisel bağlantılar kaldırılabilir. A06 kısayol setlerini korur. |

**Kapsam sınırı** · Bütün üçüncü taraf yazılımlarının, ücretli servislerin, komut satırı araçlarının ve kurulum betiklerinin kopyası değildir. Hesap üyeliği sorguları, sızıntı veya parola araması, kimlik avı, gizli izleme, saldırı amaçlı ağ keşfi ve istismar özellikleri eklenmedi. Yeni hesap, API anahtarı veya sürekli görev oluşturulmadı.

## Kaynak ve test notları

Harita, [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/) kara poligonlarından üretilmiştir. [USGS](https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson) ve [GDELT](https://data.gdeltproject.org/gdeltv2/lastupdate.txt) veri sağlar. [FtM ilişki alanları](https://followthemoney.tech/explorer/schemata/UnknownLink/) ve [GitHub proje araması](https://docs.github.com/en/rest/search/search#search-repositories) için ilgili şema ve hizmet belgeleri esas alındı.

Doğrulama için 82 otomatik test, 78 Atölye işlemi, 31 eski araç ve 5.4 sürümünden şifreli ve açık dosya geçişi çalıştırıldı. Son Chromium denemesinde GitHub'dan 30 proje, Crossref'ten 10 yayın, USGS'den 252 nokta ve GDELT'in 23 Aralık 2026 saat 16.30 UTC bülteninden 2.609 yer ve haber eşleşmesi okundu. Bunlar ayrı haber sayıları değildir. Harita 360 pikselde de kontrol edildi. Yerel HTTP önizlemesindeki bağlantı kesintisinin ardından son testte derlenmiş istemci dosyaları temiz tarayıcıya doğrudan sunuldu. Dört dış servis canlıydı. RDAP tarihleri ayrılmış example.com alanının resmî JSON belgesiyle kontrol edildi. K03 anonim, FtM ve .mh uyumluluğu kontrollü örneklerle sınandı. B07 dosyasındaki ilişki kaydedildi, B08’de kaynakları görüntülendi ve FtM olarak tekrar indirildi. Harici katalog sitelerinin tamamında oturum açılmadı. [Önceki kılavuz](README.md) ve [geliştirme bilgileri](GELISTIRME.md).

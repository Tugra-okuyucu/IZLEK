# İzlek 5.6 geliştirme rehberi

[Telefon incelemesi](YENILIKLER-5.6.md) K05 açıldığında yüklenir. `src/lab/phone.js` analiz ve maskeleme, `src/lab/phone-ui.js` geçici gösterim içindir. Tam numaralar yalnız sonuç açıkken erişilen işlevde tutulur. `scripts/phone-data.py` sürümü sabitlenmiş phonenumbers 9.0.46 paketinden yerel tabloyu yeniden üretir. Örnek komut dosyanın başında verilmiştir. `src/lab/phone-data.js` otomatik üretildiği için biçimlendirmeye dahil etmeyin. `npm run verify` telefon testlerini de çalıştırır. `tests/phone56.cjs` Playwright ile tarayıcı kayıtlarını geçici bir profilde sınar.

Yeni kaynaklar için [uyarlama kapsamına](YENILIKLER-5.5.md) bakın. Çevrimdışı kontroller `tests/integration55.test.mjs` ve `tests/lab.cjs` içindedir. Canlı kontroller için `node tests/live55.cjs` çalıştırın. Varsayılan olarak derlenen istemci dosyaları doğrudan tarayıcıya sunulur. Yerel HTTP sunucusuyla çalıştırmak için IZLEK_URL ile adresini belirtin. Bu son test GitHub, Crossref, USGS ve GDELT hizmetlerine bağlanır. Tarayıcı profili geçicidir. Harita verisi Natural Earth 110m kara poligonlarından türetilmiştir. Kaynak adını ve veri tarihini arayüzde koruyun. GDELT bülteni web worker içinde açılır, URL kaynağı sabittir ve konu tarayıcıda süzülür.

`npm ci` sonrası `npm run verify` derlemeyi, birim testlerini, tarayıcı ve geçiş kontrollerini çalıştırır. Tarayıcı için PW ve CHROME, önceki statik kök için IZLEK_PREVIOUS değişkenlerini ayarlayın. Gerçek model denemeleri ayrı olarak `tests/local54.cjs` üzerinden yürütülür. Yerel köprü `scripts/yerel.mjs`, istemci `src/local-ai.js` ve dosya doğrulama işçisi `src/c2pa-worker.js` içindedir.

Y06'nın son servis kaydı yalnız yetkili servis çalışmasında yazılır. Zamanlayıcıyı doğrularken servis saatini görevin çalışma saatiyle karşılaştırın. Deneme kaydı gerçek aboneliklerden ayrıdır.

Web izleyicisi `worker/index.js` ve `src/lab/watch.js` içinde. Yerel pakette statik dosyalar dist içinde, barındırılan kopyada dist/client içinde bulunur. Barındırılan derleme Worker girişini dist/server içine de kopyalar. BUCKET bağlaması ve yalnız sahibin eriştiği özel site gerektirir. Erişim genişletilmeden önce kullanıcıya göre veri ayrımı ve yeni servis yetkilendirmesi gerekir. [Deneme ve kullanım](YENILIKLER-5.3.md).

## Atölye eklentileri

1. `src/lab/catalog.js` içindeki `jobs` dizisine benzersiz kod, ad ve bağımlılıkları ekleyin. `topics` grup adlarını tutar. Var olan kodu başka bir amaç için kullanmayın.
2. İlgili modülde `add(kod, alanlar, yardım, çalıştır)` ile işlemi kaydedin. `src/lab/ui.js` formu ve sonucu oluşturur. Yeni bir modül açtıysanız onu da burada kaydedin. Aynı veriyi kullanan kodlar tek form paylaşabilir. Aynı kodun iki kez kaydedilmesi veya kaydın unutulması açılışta hata üretir.
3. Metin ve tablo için `text` ve `data` döndürün. Dosyaya yazma işlemini önizlemeden ayırın. Ortak okuma ve gizleme işlevleri için `import.js` ve `privacy.js` dosyalarını kullanın. Harici erişim gerekiyorsa kullanıcıya hangi verinin iletileceğini anlatın.
4. Temel senaryoyu ve hata durumlarını `tests/*.test.mjs` içinde sınayın. `tests/lab.cjs` içindeki form örneklerini ve beklenen işlem sayısını güncelleyin. `npm run build` ve `npm test` sonrasında isteğe bağlı olarak `node tests/lab.cjs` ve `node tests/browser.cjs` çalıştırın. Tarayıcı kontrolleri için ayrıca Playwright ve Chromium gerekir. `PW` ve `CHROME` ile yerel yolları belirtebilirsiniz.

Yayın izleyicisinin giriş noktası `scripts/watch.mjs` dosyasıdır. Yerel kullanım ve test kapsamı [5.2 kılavuzunda](YENILIKLER-5.2.md) açıklanmıştır.

## Yerel çalışma

Node.js 24 ile `web` dizininde çalışın. Web kaynak paketini tek başına açtıysanız `package.json` dosyasının olduğu dizini kullanın.

```sh
npm ci --ignore-scripts
npm run build
npm test
python -m http.server 8080 --bind 127.0.0.1 --directory dist
```

Tarayıcıda [yerel uygulamayı](http://127.0.0.1:8080/) açın. Kaynak değişikliklerinden sonra tekrar derleyin. Web ve Android aynı `dist` dizinini kullanır. Android paketi ana projedeki `build.py` ile ayrıca derlenir. Bir web güncellemesi yüklü APK'yı değiştirmez.

İsteğe bağlı tarayıcı testi için Playwright ve Chromium bulunan ortamda derleme sonrası `node tests/browser.cjs` çalıştırın. Gerekirse `PW` değişkeninde Playwright modülünün, `CHROME` değişkeninde Chromium çalıştırılabilir dosyasının yolunu belirtin. Test, ağ yanıtlarını örnek verilerle canlandırır. [Örnek dosyalar ve kullanım](YENILIKLER-5.1.md) elle kontrol için de kullanılabilir.

## Kodun yerleşimi

| Değişiklik | Düzenlenecek dosya |
|---|---|
| Sayfa iskeleti ve menü grupları | `src/ui/index.html`, `src/ui/navigation.js` |
| Renk, tipografi ve yerleşim | `src/styles/shell.css`, `src/styles/home.css`, paletler için `src/ui/desk.js` |
| Dosya listesi ve araması | `src/cases/home.js` |
| Kayıt, sürüm çakışması ve silme | `src/cases/repository.js` |
| Ortak form bileşenleri | `src/cases/controls.js` |
| Dosya yaşam döngüsü ve sekmeler | `src/studio.js` |
| İlişki alanları, STIX ve grafik modeli | `src/relations.js`, `src/knowledge.js` |
| Grafik, filtreler ve etkileşim | `src/graph.js`, `src/charts.js` |
| Kaynak takibi ve işlemler | `src/extensions/feeds.js`, `src/extensions/ledger.js` |
| Kaynaklı bülten ve rapor | `src/insights.js`, `src/report.js` |
| Harici hesap bağlantıları | `src/connections.js` |
| Yerel araçlar ve dosya okuyucuları | `src/extensions/tools.js` ve `src/extensions/plugins.js` |
| Önizleme ve içe aktarma | `src/hub.js` ve `src/exchange.js` |
| Analiz, grafik, medya ve rapor | `src/core.js`, `src/charts.js`, `src/media.js`, `src/report.js` |

`src/build.mjs` eski arayüz betiklerini sıralı olarak birleştirir. Bu betikler ortak kapsamı paylaşır. Yeni bağımsız araç ve okuyucuları ES modülü olarak yazın. Derlemenin ürettiği `dist/app.js`, `dist/android.js`, `dist/index.html`, `dist/style.css` ve `dist/mod/` üzerine elle değişiklik yapmayın. Görseller, fontlar, kitaplıklar, PDF rehberi ve Excel şablonu doğrudan `dist` içinde saklanır.

## Araç ekleme

1. `src/extensions/counter.js` örneğindeki gibi bir modül yazın. Benzersiz ve kalıcı bir `id`, görünür `name`, kısa `desc`, kategori numarası `cat`, simge adı `icon`, `local: true` ve `open` işlevi tanımlayın. Kategoriler `src/ui/toolbox.js` içindeki `cats` dizisinde, simgeler `dist/img/i.svg` içindedir.
2. Nesneyi `src/extensions/tools.js` içinde içe aktarın ve `localExtensions` dizisine ekleyin. Araç kataloğu, favoriler ve Ctrl+K araması aynı kaydı kullanır.
3. `open({pop, mark, $, h, toast})` içinde pencereyi oluşturun. Kullanıcı verisini `textContent` ile gösterin veya HTML içine yerleştirmeden önce `h` ile kaçış uygulayın. Geçici olayları pencere içindeki öğelere bağlayın.

## Dosya okuyucusu ekleme

`src/extensions/subtitles.js` örneğindeki gibi bir nesne dışa aktarın. `plugins.js` içinde içe aktarıp `plugins` dizisine ekleyin. Adı benzersiz tutun. Okuyucu ağ isteği veya otomatik kayıt yapmadan önizlenecek satırları döndürür.

```js
import { FileText } from 'lucide'

export const plainText = {
  name: 'Düz metin',
  title: 'Tek belge',
  glyph: FileText,
  label: 'Yerel okuyucu',
  desc: 'Metni bulguya eklemeden önce incele.',
  accept: '.txt,.md',
  async read(file, { signal }) {
    const body = await file.text()
    signal?.throwIfAborted()
    return body.trim() ? [{ title: file.name, kind: 'Belge', body }] : []
  },
}
```

Boyut ve satır sınırları ile alan temizliği `hub.js` içinde uygulanır. Uzun işlemlerde iptal sinyalini denetleyin. Sadece güvenilir ve incelenmiş modülleri derlemeye ekleyin. Bu sistem, kullanıcıdan çalıştırılabilir kod yüklemez.

## Sürüm kontrolü

- Yeni okuyucuyu geçerli, bozuk ve sınırı aşan girdilerle sınayın. `tests/extensions.test.mjs` örnekleri içerir.
- `npm run build` ve `npm test` çalıştırın. Ctrl+K, favoriler, arama ve dosyaya ekleme akışını kontrol edin.
- Depolama biçimini değiştirirken önceki sürümde oluşturulmuş normal ve parolalı test dosyalarını aynı tarayıcı kökeninde açın. `izlek-dosyalar` veritabanı ve `izlek-` ön ekli tercihler 4.x ile ortaktır.
- WebView kontrolü için ana projede Playwright ve Chromium ile `node android/mobile-test.cjs` çalıştırın. Bu test tarayıcıdaki mobil görünümü kontrol eder. Fiziksel Android testi ayrıca yapılır.

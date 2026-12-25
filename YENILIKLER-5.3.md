# İzlek 5.3 · Web takibi ve doğrulama

## Bir yayın takibi açma

1. Bir dosya açın. Atölye’de Y06’yı arayın. Ctrl+K veya ⌘K de çalışır.
2. Crossref için yayın konusunu yazın. NASA, NASA duyuruları ve USGS depremleri için başlık filtresi isteğe bağlıdır. *İncele* önizleme verir. *Takibi başlat* özel siteye bir kaynak, konu ve aralık kaydeder. İlk okuma hemen yapılır.
3. *Sonuçları aç* ile yayınları inceleyin. İlgilendiklerinizi seçip açık dosyaya kaydedin. Site yüz yayınla sınırlı bir pencere tutar. Okundu işareti yalnız seçili takibi etkiler.
4. *Durdur* yeni kontrolleri keser. *Yeniden başlat* hemen dener. *Sil* ve *Silmeyi onayla* sunucudaki o takibi ve sonuçlarını siler. Daha önce elle kaydettiğiniz bulgular dosyanızda kalır.

Takip listesi bu özel siteye aittir ve çalışma dosyalarından bağımsızdır. Kasa parolası, dosyalar veya yerel filtreler otomatik aktarılmaz. Konuya gizli bilgi yazmayın. Crossref sorguyu alır. Diğer üç akışta başlık süzme özel sunucuda yapılır.

Aynı anda dört takip açılabilir. Her biri için 1, 6 veya 24 saat aralık seçilir. Web servisinin saatlik tetiklemesinde süresi gelenler işlenir. İşlem tam dakikasında gerçekleşmeyebilir. Kaynak başına son 100 sonuç en fazla 30 gün gösterilir. Crossref her okumada en fazla 12 yayın döndürür. Sunucu yalnızca URL ve başlık değişikliklerini ayırt eder. Kaynakların aradaki tüm yayınları sunacağı garanti edilemez. Kesintiler son başarılı okumadan ayrı gösterilir. Harici bildirim gönderilmez.

## Açık panel ve diğer akışlar

Y03 ve Eklentiler → Kaynak takibi bölümünde elle kontrol yapılabilir. İzinli kaynakta tarayıcı erişimi başarısız olursa özel sunucu aynı kaynağa istek gönderir. Diğer adreslere sunucu bağlantısı kurulmaz. Gerekirse XML'i yerel okuyucuda açın. Eski Node komutu yalnızca çevrimdışı kurulumun isteğe bağlı Crossref istemcisidir.

## Gerçek veri kaynakları

- [NASA yayınları](https://www.nasa.gov/feed/), [NASA duyuruları](https://www.nasa.gov/news-release/feed/), [USGS Atom](https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.atom), [USGS GeoJSON](https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson), [Crossref](https://api.crossref.org/works?rows=12&sort=published&order=desc&query.bibliographic=museum) ve [ipify](https://www.ipify.org/).
- [IANA IPv4](https://www.iana.org/assignments/iana-ipv4-special-registry/iana-ipv4-special-registry-1.csv) ve [IPv6](https://www.iana.org/assignments/iana-ipv6-special-registry/iana-ipv6-special-registry-1.csv) tabloları, 18.12.2026 tarihli kontrol. N01 uzaktaki bir makineye bağlanmaz.
- [NASA kurumsal profili](https://api.github.com/orgs/nasa), [SEC bildirimleri](https://data.sec.gov/submissions/CIK0000320193.json), [GLEIF](https://api.gleif.org/api/v1/lei-records/HWUPKR0MPOU8FGXBT394), [SEC nakit akışları](https://data.sec.gov/api/xbrl/companyfacts/CIK0000320193.json). Dönemsel nakit akışları üç kaleme dönüştürülerek ayrıca toplandı. Bu bir hesap ekstresi değildir.
- [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/data/active_fire/modis-c6.1/csv/MODIS_C6_1_Europe_24h.csv), [GIBS](https://gibs.earthdata.nasa.gov/), [Apollo fotoğrafı](https://images-assets.nasa.gov/image/as11-40-5903/as11-40-5903~medium.jpg), [MDN videosu](https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4), [RFC 9110 belgesi](https://www.ietf.org/rfc/rfc9110.pdf).

## Testler

Yerel kopyada Node.js 24 ile `npm ci --ignore-scripts`, `npm run build` ve `npm test` çalıştırın. `tests/lab.cjs` ile `tests/browser.cjs` tarayıcı gerektirir. `node --use-system-ca tests/server53.mjs` geçici bellekli yerel önizleme sunar. Sunucu kapanınca test takipleri silinir. Gerçek site ayrı depolama kullanır.

`node tests/public53.mjs KLASÖR` ile aynı kaynakların yerel anlık görüntüleri işlenebilir. Sırasıyla works.json, nasa.xml, public.json, company.json, company2.json, cash.json, events.csv ve earth.xml dosyalarını Crossref, NASA, NASA kurumsal profili, SEC bildirim, GLEIF, SEC finans, FIRMS ve USGS Atom için kullanın. Kaynakların günlük içerikleri farklı olabilir. Test dosyaları ve özel çalışma verileri yayına gönderilmez.

[5.2 kontrol listesi](YENILIKLER-5.2.md) geçmiş sürümün denemelerini anlatır. Yeni web işlemi eski Y06 ayar talimatının yerini alır.

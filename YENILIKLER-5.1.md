# İzlek 5.1 · Araştırma araçları

Bu sürümde on projenin belgeleri ve iş akışları incelendi. İzlek kendi tarayıcı modüllerini çalıştırır. Aşağıdaki harici platformların sunucuları, tarama motorları ve hesapları projeye kurulmadı. Bir eklentinin GitHub düğmesi ilgili kaynağı gösterir.

## Hızlı deneme

1. **Dosyalarım → Örneği incele** ile kurgusal bir dosya açın. Dosya açıkken **Eklentiler → İşlem akışı** bölümüne gidin. Paketteki [örnek CSV](examples/islemler.csv) dosyasını seçin. Önizlemede para birimi başına net hareketi kontrol edin. **Eşleşenleri ekle** ile seçiminizi onaylayın.
2. **Bağlantılar → Varlık ilişkileri** görünümünde okları izleyin. Bir düğümü seçip komşularını vurgulayın. **Bağlantıları listele** ile aynı verileri metin olarak okuyun. Düğüm konumları geçicidir. Grafik JSON çıktısı şifresizdir.
3. **Eklentiler → STIX ilişkileri** içinde [ilişki örneğini](examples/iliskiler.json) açın. Kaynağı ve hedefi aynı pakette bulunan ilişkiler listelenir. İlk kaydı dosyaya ekleyip grafikte bulun.
4. **Araştır → Akışları aç** ile kaynak takibini açın. **Yerel RSS veya Atom dosyası aç** altında [örnek akışı](examples/haberler.xml) seçebilirsiniz. Çevrimiçi deneme için Crossref konusuna bir yayın konusu yazıp **Toplamayı başlat** düğmesini kullanın.
5. **Analiz → Yerel bülten hazırla** ile bir taslak oluşturun. Kaynak numaralarını gözden geçirin, notu düzenleyin ve kaydedin. **Rapor** bölümünde onaylı notu PDF ve Word çıktılarında görebilirsiniz. Bulgular değiştiğinde not yeniden onay bekler.

## Proje bazında kapsam

| İncelenen kaynak | İzlek'teki uygulama | Sınır |
|---|---|---|
| [Flowsint](https://github.com/flowsint/flowsint) | Modüler grafik modeli, üç yerleşim, komşu vurgulama, arama, durum filtresi, JSON ve metin görünümü | Bağlantılar dosyadaki kayıtlardan gelir. Otomatik hedef keşfi yapılmaz. |
| [SpiderFoot](https://github.com/smicallef/spiderfoot) | Kaynak başına ayrı toplama, paralel istekler, URL tekilleştirme, hata yalıtımı ve iptal | RSS, Atom ve Crossref yayınlarıyla sınırlı bir uyarlama. |
| [Taranis AI](https://github.com/taranis-ai/taranis-ai) | Konu kümeleri, kaynak numaralı bülten, kullanıcı onaylı rapor notu | Uyumlu Türkçe model cihazda hazırsa tarayıcı onu kullanır. Aksi halde TextRank alıntıları seçer. Kaynak numarası kontrolü içerik doğrulaması sağlamaz. |
| [OpenCTI](https://github.com/OpenCTI-Platform/opencti) | Yönlü varlıklar, kullanıcı tarafından girilen güven düzeyi ve STIX ilişki okuyucusu | JSON paketindeki relationship nesnelerinin temel alanlarını alır. Özgün tür gözlemde, genel ilişki grafikte korunur. Canlı TAXII veya GraphQL bağlantısı kurulmaz. |
| [Bellingcat araçları](https://github.com/bellingcat/toolkit/blob/main/gitbook/tools/auto-archiver/README.md) | **Medya ve belge** altında SHA-256 eşitliği, 64 bit dHash ve piksel farkı | Yerel dHash, Bellingcat'in PDQ modülünden farklıdır. Sonuç özgünlük kanıtı değildir. |
| [ArchiveBox](https://github.com/ArchiveBox/ArchiveBox) | **Auto Archiver** panelinde ArchiveBox TXT aktarımı ve JSON dizinlerini okuma. **Araştır** altında tarihli metin kaydı ve kayıtlar arası SHA-256 karşılaştırması | Tam sayfa, PDF veya WARC yakalamak için ayrı arşivleme hizmeti gerekir. İzlek, sayfanın sınırlı metin ve bağlantı özetini saklar. |
| [Good Old Search](https://github.com/mrtdlgc/goodoldsearch-oss) | **Araçlar → Google Arama** içinde tam ifade, başlık, alan adı, tür, hariç tutma, tarih aralığı ve kopyalanabilir sorgu | Sorgu önizlemesi yereldir. Arama Google'da açılır. |
| [ShunyaNet Sentinel](https://github.com/EverythingsComputer/ShunyaNet-Sentinel) | Zamanlanmış yenileme, isteğe bağlı otomatik yerel özet ve kaynak ayarlarını saklama | Panelden çıkınca durur. Sistem uyku modunda veya sekme askıdayken zamanlama gecikebilir. |
| [Refloow Geo Forensics](https://github.com/Refloow/Refloow-Geo-Forensics) | **ExifTool** ile toplu okuma, çekim günü sıralaması, onayla sayısal GPS alanları ve koordinat grafiği | Altlık haritası yüklenmez. Konum varsayılan olarak kapalıdır. Üst veriler değiştirilebilir. |
| [HopLine](https://github.com/forensicworks/hopline) | CSV'den işlemler, yönlü grafik, birim başına net hareket, 18 basamağa kadar kesirli tutarlar | Harici cüzdan veya blokzincir sorgusu yapılmaz. Sonuç sadece içe alınan satırları kapsar. |

## Veriler ve sınırlar

- RSS ve Atom için sekiz HTTPS adresi ve bir Crossref konusu kullanılabilir. Tarayıcının kendi erişim kuralları geçerlidir. Yanıt boyutu 3 MB, her akış ilk 100 kayıt ve oturum 400 benzersiz URL ile sınırlıdır. Özet, filtreye uyan ilk 30 kaydı kullanır. Elle kaydedilen takip adresleri ve konu bu tarayıcıda şifresiz tutulur. Özel URL veya anahtar girmeyin.
- CSV sütunları `from,to,amount,currency,date,txid` olmalıdır. Son iki alan isteğe bağlıdır. Ondalık ayırıcı noktadır. Kimlik giriliyorsa her satır için benzersiz olmalıdır. Bir işlem birden fazla transfer içeriyorsa her transferin kimliğini ayrı yazın.
- STIX okuyucusu en çok 5.000 nesne kabul eder. İsimleri aynı olan varlıklar aynı düğümde görünür. Gerekirse kaynak kimliklerini kullanarak etiketleri ayırın. İlişki uçlarından yalnızca biri varsa o satır atlanır.
- Önizleme bir dosyayı kendiliğinden değiştirmez. Toplu ekleme açık araştırma dosyası gerektirir. Dosya başına 200 bulgu sınırı sürer. Tam yedek için JSON, parolalı dosya için kasa yedeği kullanın.
- Sherlock ve Maigret çıktıları tek **Profil raporları** panelinde açılır. OSM Search, Overpass Turbo, WACZ, Auto Archiver, OpenSanctions, OpenAleph, envanter özeti ve SRT okuyucuları korunmuştur.

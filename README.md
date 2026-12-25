# İzlek 5.7

[Web kaydı, telefon kısayolu ve sürüm geçmişi](YENILIKLER-5.7.md)

[Telefon analizi ve test sonuçları](YENILIKLER-5.6.md)

[Yeni araçlar ve 4 projenin karşılaştırması](YENILIKLER-5.5.md)

## Yerel model ve takip

Windows'ta Node.js ve Ollama kuruluysa, indirilen Qwen modeliyle çalışmak için `scripts/Izlek-Yerel-YZ.cmd` dosyasını açın. Model bilgisayarınızda çalışır. Site sorarsa İzlek için yerel ağ erişimine izin verin. Araştırma asistanında veya Z01'de yerel modeli seçip sonucu ve kaynak numaralarını kontrol edin. Model yanıt vermezse uygulama yerel metin seçimini ayrıca belirtir. Bilgisayar yeniden başladığında başlatıcıyı yeniden açın.

Y06'da son sunucu çalışmasını ve kaynak durumunu ayrı izleyin. Sayfa açıkken yapılan gecikmiş kontroller zamanlayıcının çalıştığını göstermez. Site içindeki web takibi yerel modelden bağımsızdır.

M06 imza, dosya eşleşmesi ve sertifika güvenini ayrı değerlendirir. Çevrimiçi sertifika iptali sorgusu yapmaz. K03 için anonim kontrol dosyası `examples/anonim-kalite.csv` içinde bulunur.

[Web takibi, kaynaklar ve kontroller](YENILIKLER-5.3.md)

[Atölye kullanım kılavuzu ve 72 kontrol](YENILIKLER-5.2.md)

[İzlek 5.1 araçlarını örnek verilerle deneyin](YENILIKLER-5.1.md). Kılavuz, incelenen on projeyi ve her uyarlamanın sınırlarını gösterir.

Kişisel açık kaynak araştırma dosyaları, kanıt inceleme ve raporlama uygulaması. Statik site kökü dist dizinidir. HTTPS veya localhost üzerinde çalıştırın. Dosyaları çift tıklayarak açmak ES modüllerini ve tarayıcı güvenlik işlevlerini engelleyebilir.

## Kurulum

Node.js 24 ile aşağıdaki adımları izleyin. Derlenmiş sürüm dist içinde de yer alır.

```sh
npm ci --ignore-scripts
npm run build
npm test
python3 -m http.server 8080 --directory dist
```

Arayüz, stiller, dosya yönetimi ve eklentiler `src/` altında geliştirilir. Yeni araç veya okuyucu için [geliştirici rehberine](GELISTIRME.md) bakın. `dist/` hem üretilen çıktıları hem sabit varlıkları içerir. Bu klasörün tamamını silmeyin.

## Temel kullanım

İlk açılışta Terminal görünümü seçilidir. Önceki renk ve mod tercihleri korunur. Ctrl+K veya ⌘K ile araç, sayfa ve not bulun. / tuşu araştırma alanını açar. Dosyalarım araması sadece görünen başlıklarda çalışır. Açık dosyada silme işlemi Ayarlar menüsündedir. OSINT rehberi ve Excel şablonu Yardım ve gizlilik penceresindedir. Metin sayacı Araçlar içindeki Dosya ve metin kategorisindedir.

## İlk araştırma

1. Örneği incele ile tamamen kurgusal bir çalışma açabilirsiniz. Her tıklama ayrı bir yerel örnek oluşturur. Yeni dosya ile kendi sorunuz için bir dosya açın.
2. Bir kaynağı Araştır sekmesinde seçin. Açık profilleri tek tek, resmî bağlantılar ve yayınlarla karşılaştırın. Arama sonucu olmaması bir hesabın bulunmadığını kanıtlamaz. Başka bir sayfaya giderken şifreli çalışma alanı kapanır.
3. Ortak bir iddia için aynı ifadeyi kullanın. Bildirilen değer, olay tarihi ve ilk yayıncıyı ayrı girin. Açık bir bağlantı veya ad benzerliği kimlik kanıtı sayılmaz.
4. PDF, düz metin veya görsel sürükleyin. Metin ve SHA-256 özeti alınır, asıl dosyayı ayrıca saklayın. Tek dosya sınırı 24 MB, video 100 MB, çalışma başına en çok 200 bulgu. PDF metin çıkarımı ilk 70 sayfa ve 60.000 karakter ile sınırlıdır. Taranmış belgeler için sayfa görseline OCR uygulayın.
5. Analiz bölümünde kaynak eşleşmelerini ve tarih farklarını inceleyin. Fingerprint benzer başlıkları gruplar. Farklı yazımları birleştirirken yanlış eşleşmeler mümkündür. Ortak kaynak kontrolü yayıncı, adres ve ilk 3500 karakterdeki kelime örtüşmesini kullanır. TextRank seçili cümleleri alıntılar. Türler anahtar kelimelerle önerilir. Yerel üretken değerlendirme yalnızca Türkçe Prompt API desteği olan tarayıcılarda kullanılabilir.
6. Rapor altında PDF, Word, Excel veya JSON indirin. Şifreli saklamak için Kasa yedeği seçin. JSON dosyalarını ana ekrandan kopya olarak geri yükleyin.

## Saklama ve erişim

Yeni çalışma dosyaları Dexie ve IndexedDB ile tarayıcıda saklanır. Parola seçilmişse PBKDF2 SHA-256, 600.000 tur, rastgele 16 bayt tuz ve her kayıtta yeni 12 bayt IV ile AES-256-GCM kullanılır. Dosya kimliği ve son değişiklik zamanı açıktır. Parola kurtarılamaz. Eski defter ve önceki dışa aktarımlar şifrelenmez. Kilitle ve çık açık dosyayı kapatır. Tarayıcı verilerini silmeden önce yedek alın. İndirilmiş normal raporlar ve CSV / JSON çıktıları şifresizdir.

Bağlantılar bölümünde YouTube Data API v3 için kısıtlı bir API anahtarı veya Google OAuth web istemcisi kullanılabilir. Google Cloud'da gösterilen tam yönlendirme adresini ve izin verilen kökeni kaydedin. İzin ekranında youtube.readonly kapsamı gerekebilir. Google hesap bağlantısına istemci sırrı veya hesap şifresi girilmez. Anahtar ve erişim belirteci yalnızca bellekte tutulur. Anahtarı yalnızca site kökenine ve YouTube API'ye kısıtlayın. Diğer sosyal hizmetlerde oturum doğrudan o platformda açılır. Dış arama ve API isteklerinde sorgu seçilen hizmete iletilir. Web sayfalarının okunması CORS iznine bağlıdır. HTML yapıştırma cihazda çalışır.

## Açık kaynaklar

Cytoscape.js bağlantıları, D3 zaman grafiğini, Apache ECharts durum grafiğini, Motion geçişleri, Lucide simgeleri ve Dexie yerel depolamayı sağlar. Tesseract.js Türkçe ve İngilizce, PDF.js metin çıkarma, exifr üst veri, FFmpeg.wasm kare çıkarma içindir. EXIF ve C2PA işaret taraması kriptografik doğrulama yapmaz. İmza için Content Credentials bağlantısı vardır.

OpenRefine FingerprintKeyer kaynak dosyası 40ebddc06712faff027b038cc23c932c3445e068 sürümünden alınmıştır. Derleme bu kaynaktan karakter dönüşümlerini çıkarır. Algoritmanın tarayıcı uyarlaması src/core.js içinde bulunur. Tam masaüstü uygulaması ayrı çalışır. Analiz bölümünden CSV ve işlem JSON'unu indirip OpenRefine projesine alın. Undo / Redo bölümünden Apply ile işlem JSON'unu uygulayın. Düzenlenen CSV'yi İzlek'e ekleyebilirsiniz.

Bağımlılık sürümleri package-lock.json içinde sabitlenmiştir. Lisanslar dist/mod/licenses.txt ve dist/lib içindedir. FFmpeg çekirdeği @ffmpeg/core 0.12.10 paketinin tek iş parçacıklı dağıtımıdır. Çekirdek kaynağı ve derleme betikleri https://github.com/ffmpegwasm/ffmpeg.wasm ile https://github.com/FFmpeg/FFmpeg adreslerinde bulunur. FFmpeg dosyaları ilk kare isteğinde tarayıcıda birleştirilir.


## Eklentiler

Sol menüden, ana ekrandan veya açık dosyanın Eklentiler sekmesinden ulaşılır. Doğrudan bağlantı için adresin sonuna #integrations ekleyin. Okuma bir önizleme oluşturur. Bir satır seçip kaydedene kadar araştırma dosyanız değişmez. Özgün dosyalar dış hizmetlere gönderilmez. Kullanıcının açtığı harici web siteleri ve indirilen açık metin dosyaları kendi gizlilik koşullarına tabidir.

| Proje | İzlek'teki işlem |
| --- | --- |
| Kaynak takibi | RSS, Atom ve Crossref kayıtlarını toplar, bağlantıları tekilleştirir ve panel açıkken özetler. |
| İşlem akışı | CSV'deki yönlü işlemleri ve para birimi başına net hareketleri gösterir. |
| STIX ilişkileri | Aynı JSON paketindeki varlıkları ve aralarındaki yönlü ilişkileri bulguya dönüştürür. |
| ArchiveBox | Auto Archiver üzerinden JSON dizinini okur ve arşivlenecek adresleri TXT olarak dışa aktarır. |
| SRT altyazı | Yerel altyazı dosyasındaki metinleri zaman koduyla birlikte önizler. |
| [ExifTool](https://github.com/exiftool/exiftool) | Cihazda salt okunur üst veri çıkarımı ve ExifTool JSON. GPS varsayılan olarak kapalıdır. |
| [Bellingcat OSM Search](https://github.com/bellingcat/osm-search) | Barındırılan harita aracına erişim ve name, lat, lng sütunlarını içeren CSV dosyasının incelenmesi. |
| [Overpass Turbo](https://github.com/tyrasd/overpass-turbo) | Kamuya açık yer türüne göre harita sorgusunu hazırlar. Haritayı ve alanı kullanıcı seçer. GeoJSON ve Overpass JSON sonuçlarını okur. Harita verisi © OpenStreetMap katkıcıları, [ODbL](https://www.openstreetmap.org/copyright). |
| [ArchiveWeb.page](https://github.com/webrecorder/archiveweb.page) | WACZ içindeki pages/pages.jsonl ve pages/extraPages.jsonl sayfa dizinlerini okur. Kayıt ve yeniden oynatma için harici uygulamalar kullanılır. |
| [Auto Archiver](https://github.com/bellingcat/auto-archiver) | Seçilen adresleri webpages sütunuyla CSV'ye aktarır. Sonuç CSV veya JSON kayıtlarından kaynak, tarih ve durum alanlarını okur. Arşivleme ayrıca çalıştırılır. |
| [OpenSanctions](https://github.com/opensanctions/opensanctions) | Resmî sitede arama ve FollowTheMoney JSON, NDJSON veya CSV sonuçlarını inceleme. Veritabanı dağıtılmaz. [Veri lisansı ve kaynak kısıtları](https://www.opensanctions.org/licensing/) ayrıca geçerlidir. |
| [OpenAleph](https://github.com/openaleph/openaleph) | ZIP içindeki XLSX dizini, XLSX, JSON, CSV ve yerel DOCX, PDF veya metin araması. Sunucu kurulmaz, arama seçilen dizin ve belgelerle sınırlıdır. |
| [Sherlock](https://github.com/sherlock-project/sherlock) ve [Maigret](https://github.com/soxoj/maigret) | Profil raporları panelinde mevcut CSV, TXT, JSON veya NDJSON çıktılarındaki adayları gösterir. Kimlik eşleştirmesi yapılmaz. |
| Subfinder | Yetkili kurumun önceden hazırlanmış TXT veya JSONL envanterinin yerel kalite özeti. Adresler saklanmaz. |

ExifTool 13.69, @colorhythm/exiftool-wasm 1.0.14 üzerinden WebAssembly ile yüklenir. Sürüm ve kaynak bilgileri dist/mod/exif-build.json dosyasındadır. Phil Harvey'nin ExifTool kodu için dist/lib/ExifTool-Artistic.txt, WebAssembly bağlayıcısı için dist/mod/licenses.txt dosyasına bakın. Diğer projeler için İzlek'in kendi modülleri, açık veri biçimleri veya harici web arayüzleri kullanılır.

ZIP ve WACZ başına 120 MB, diğer dosyalar başına 24 MB sınırı vardır. OpenAleph için aynı anda en fazla 25 dosya ve toplam 120 MB seçilebilir. Önizleme başına en fazla 5.000 kayıt okunur. Arşivden okunan dizinler toplam 18 MB, tek dizin 12 MB ve en fazla 30 bileşenle sınırlıdır. Formül, makro, WARC veya arşivdeki web kodu çalıştırılmaz.


## Temalar ve araştırma defteri

Görünüm sayfasında dokuz renk paletinden birini seçin. Açık, koyu ve sistem modu, metin boyutu, hareket ve saydamlık tercihleri tarayıcıda saklanır. Temalara ve deftere doğrudan ulaşmak için site adresinin sonuna #themes veya #notes ekleyin.

Araştırma defterinde kart ve liste görünümü, projeler, etiketler, not renkleri, filtreleme ve sabitleme kullanabilirsiniz. Not penceresinde dört şablon vardır. Yazı araçları Markdown başlık, kalın, italik, liste, alıntı ve görev işaretleri ekler. İzlek ayrıca çift eşittir işaretleri arasındaki metni vurgular. Araç çubuğunda önizleme ve odak modu bulunur. Ctrl veya ⌘ ile B kalın, I italik, S kaydet kısayoludur. Esc ile odak modundan çıkabilirsiniz.

Düzenlemeler durakladığınızda ayrı taslak olarak saklanır. Bir taslağı silmek son kaydedilen notu korur. Notun kendisini silmek ona ait taslağı da kaldırır. Taslaklar dışa aktarılmaz. Yedeklemeden önce açık taslakları kaydedin ve filtreleri temizleyin. JSON yedeği proje, sabitleme, renk, etiket ve değerlendirmeleri korur. Markdown, CSV, RIS ve yazdırma çıktıları da geçerli filtreleri izler.

Defter ve taslakları şifresiz yerel tarayıcı verileridir. Hassas bulgular için parola korumalı araştırma dosyalarını tercih edin. Araştırma dosyasında aynı araçlarla biçimlendirilen gözlemler genel defterde taslak oluşturmaz. Bu gözlemleri dosyayı kapatmadan önce kaydedin.

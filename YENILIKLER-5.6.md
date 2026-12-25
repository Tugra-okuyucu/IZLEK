# İzlek 5.6 · Telefon analizi ve doğrulama notları

23 Aralık 2026 · [İzlek’i aç](https://izlek-arastirma-26.okuyucuhuseyintugra.chatgpt.site)

## K05 nasıl kullanılır?

1. Araştırma dosyasını açın. **Atölye** içinde **telefon** veya **K05** arayın.
2. Numarayı uluslararası biçimde yazın. Başında + veya 00 yoksa ülkeyi seçin. Ülke otomatik varsayılmaz. Satır başına tek numara veya e-posta kullanın. TXT, TSV ve CSV de açabilirsiniz. Çok sütunlu tabloda bir sütunun başlığı telefon, phone, gsm, mobile, tel, numara veya number olmalıdır.
3. **Yerelde incele** ile plan uyumunu, ülkeyi, bölgeyi, hat türünü ve saat dilimini görün. Tam arama biçimleri kapalı başlık altında görünür. E.164 kopyalama düğmesi tam numarayı sistem panosuna yazar.
4. **Grafik ve rapora ekle** ile istediğiniz maskeli bulguları seçin ve kaydedin. Bağlantılar görünümünde hatları ülke ve tür ile ilişkilendiren düğümler oluşur. Rapor bölümünde PDF, Word, Excel veya JSON alabilirsiniz. İlk 35 paragraf sonrasında **Devamını göster** kullanılabilir.

Ham liste ve tam numaralar K05 bulgusuna yazılmaz. Maskeli kayıtta ülke kodu ve son iki hane ile plan bilgileri görünür. Aynı son iki haneye sahip numaralar otomatik birleşmez. Satır sayısı sınırı 1.000, dosyaya kaydedilebilecek toplam bulgu sınırı 200’dür. Yüklenen metin en çok 500.000 karakter ve 1,5 MB olabilir. Ülke bekleyen satırlarda form düzeltmeye açık kalır. İşlem bitince **Temizle** ile kaldırabilirsiniz. Özel web sitesinden kod ve plan tablosu yüklenir. Numara analizi için harici bir sorgu yapılmaz.

## Sekiz özelliğin deneme sonuçları

Testlerde yedi kurumsal numara ve bir kısa hizmet kodu kullanıldı. Numaralar aranmadı, mesaj iletilmedi ve hat sahibinin kimliği araştırılmadı. Bu testler yayınlanmış numaraların telefon planına göre işlendiğini gösterir.

| İşlev | Girdi ve gözlenen sonuç |
|---|---|
| 1 · Ülke ve bölge | [Kartal Belediyesi](https://www.kartal-bld.gov.tr/) santralinde +90 216, İstanbul Anadolu olarak döndü. [Ankara Büyükşehir Belediyesi](https://s.ankara.bel.tr/s3/abb/2026/06/08/196abcc6-d6fa-4b11-b50f-de0ce4f9225d.pdf#page=21) santralinde +90 312, Ankara olarak döndü. Mobil numaradan il çıkarılmadı. |
| 2 · Operatör | [Turkcell](https://www.turkcell.com.tr/en-en/about-us/contact-us/contact-us/detail) müşteri hizmetleri ve Kartal Belediyesi iletişim hattının 532 ön ekinde ilk tahsis Turkcell çıktı. Taşınan hatlarda güncel operatör farklı olabilir. Sabit santralde operatör bilinmiyor olarak gösterildi. |
| 3 · Tür | Yerel santral sabit, 532 mobil, [Japonya Göç Hizmetleri yardım masası](https://www.moj.go.jp/isa/content/001452959.pdf#page=6) +81 50 VoIP olarak sınıflandı. [Onikişubat Belediyesi](https://www.sp.gov.tr/wp-content/uploads/2026/11/Onikisubat_18_FR.pdf#page=117) 850 hattı için [BTK'nın tanımı](https://btk.gov.tr/konumdan-bagimsiz-numaralar) dikkate alınarak konumdan bağımsız hat etiketi verildi. Teknoloji sınıfı kullanım anındaki bağlantı türünü doğrulamaz. |
| 4 · Arama biçimleri | Turkcell’in yayımladığı numara 0, 0090 ve +90 ile girildi. Üçünden de aynı E.164, ulusal ve uluslararası arama biçimleri üretildi. |
| 5 · Geçerlilik | Yedi numara planla uyumlu bulundu. 532 kısa kodu tek başına tam abone numarası sayılmadı. Kısa veya bozuk ek test girdileri de ayıklandı. |
| 6 · Saat dilimi | Türkiye için Europe/Istanbul, Japonya için Asia/Tokyo, [The Met](https://www.metmuseum.org/about-the-met/contact-us) 212 hattı için America/New_York bulundu. New York numarasının türü için sabit veya mobil belirsizliği korundu. |
| 7 · Toplu işlem | Türkçe CSV başlığı, tekrarlanan numaralar, kısa kod, ikinci ülke ve özel ek sütunlar sınandı. Yük testinde bir gerçek numara 1.000 satırda tekrarlandı. Tek hat ve 999 tekrar bulundu. 1.001 satır reddedildi. |
| 8 · Grafik ve rapor | Kaydetme ve yeniden açma sonrasında grafik ilişki verisi, rapor önizlemesi, JSON, Word, Excel ve PDF kontrol edildi. Denemedeki iki tam numara ve özel ek sütun çıktılarda bulunmadı. |

**Teknik kapsam** · [libphonenumber-js](https://github.com/catamphetamine/libphonenumber-js) 1.13.19 tam doğrulama verisi ve [phonenumbers](https://pypi.org/project/phonenumbers/9.0.46/) 9.0.46 ön ek tabloları kullanıldı. [Google'ın operatör eşleme açıklaması](https://github.com/google/libphonenumber#mapping-phone-numbers-to-original-carriers) yalnız ilk tahsis bilgisinin sağlanabildiğini belirtir. Coğrafi bölge, kesin konum veya ikamet bilgisi vermez. Hattın aktifliğini ölçen bir işlem yapılmaz. Planlar zaman içinde değişebilir.

## Sonraki geliştirmeler için öneriler

- **Plan güncellemeleri** için her değişiklikte önceki ve yeni sınıflandırmaların karşılaştırıldığı, onaylı denemelerden sonra yayınlanan bir sürüm kaydı.
- **Kayıt kalitesi** için dosyaya eklemeden önce eksik ülke kodlarını, belirsiz hat türlerini ve bozuk satırları ayrı süzme.
- **Paylaşım denetimi** için elle girilen açık notlarda da telefon biçimlerini işaretleyen ve kullanıcı onayıyla maskeleyen bir rapor önizlemesi.

Cihazlar arası şifreli kayıt ayrı bir tasarım önerisidir. Bu sürümde araştırma dosyalarının saklandığı konum değişmedi.

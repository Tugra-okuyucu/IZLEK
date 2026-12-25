# IZLEK
arayıcı tabanlı araştırma, telefon analizi ve şifreli eşitleme aracı (Geliştirme aşamasında) | Browser-based research, phone analysis &amp; encrypted sync tool (In active development).
# İzlek 5.7

[https://img.shields.io/badge/status-in%20development-orange]

[Türkçe](#türkçe) · [English](#english)

> **⚠️ Geliştirme Aşamasında:** Bu proje aktif olarak geliştirilmektedir. Özellikler, arayüz ve veri yapıları önceden haber verilmeksizin değişebilir.
>
> **⚠️ In Development:** This project is under active development. Features, UI, and data structures may change without prior notice.

---

## Türkçe

Tarayıcıda çalışan, araştırma dosyalarını cihazda şifreleyerek telefon ve bilgisayar arasında eşitleyebileceğin araştırma ve analiz aracı.

- **[İzlek’i aç](https://izlek-arastirma-26.okuyucuhuseyintugra.chatgpt.site)**
- **[Doğrudan telefon analizi](https://izlek-arastirma-26.okuyucuhuseyintugra.chatgpt.site/#telefon)**
- **[5.7 yenilikler ve bakım notları](YENILIKLER-5.7.md)**

### Öne Çıkan Özellikler

- **Uçtan uca şifreli eşitleme:** Araştırma dosyaları cihazda belirlenen en az 10 karakterlik kasa parolasıyla şifrelenir (dosya başına 16 MiB sınır). Sunucu yalnızca rastgele kimlikler, sürüm/zaman/boyut bilgisi ve şifreli kaydı tutar.
- **Çapraz cihaz çalışma:** Sayfa görünürken yaklaşık 15 saniyede bir, odağa dönüldüğünde ve bağlantı geri geldiğinde web sürümü kontrol edilir. Çakışma durumunda **Farkları incele** ve **İki kopyayı koru** seçenekleriyle veri kaybı önlenir.
- **Sürüm geçmişi:** Cihaz ve web için en fazla 10’ar eski sürüm saklanır ve tek tıkla geri yüklenebilir.
- **Telefon analizi:** Dosya oluşturmadan numara analizi yapılabilir; geçerli hatlar, ülke kodu eksik olanlar, türü belirsiz hatlar, hatalar, tekrarlar ve e-postalar ayrı süzülebilir.
- **Varsayılan maskeleme:** Rapor önizlemesi, PDF, Word, Excel ve JSON çıktılarında tanınan hassas metinler varsayılan olarak maskelenir; özgün dosya ve şifreli kasa yedeği korunur.
- **Dahili analiz araçları:** ExifTool (WASM), C2PA doğrulama, Tesseract OCR (Türkçe/İngilizce), FFmpeg, `libphonenumber-js`, PDF/DOCX/XLSX dışa aktarım ve grafik/ağ görselleştirme (`echarts`, `cytoscape`, `d3`).

### İlk Kurulum (Eşitleme)

1. İzlek’i kendi hesabınla aç; mevcut araştırmada **Ayarlar**’ı seç veya **Yeni dosya** oluştur.
2. **Web’e kaydet** seçeneğini işaretle ve en az 10 karakterlik bir kasa parolası belirle (parola yalnızca cihazda kullanılır ve kurtarılamaz).
3. **Web güncel** durumunu gördükten sonra diğer cihazda aynı hesapla giriş yapıp **Web dosyaları** bölümünden 6 karakterli kasa kodu ve parolanla bağlan.

> Defter, arama geçmişi, favoriler, cihaz tercihleri ve henüz kaydedilmemiş girişler eşitlenmez. Cihazdan seçilmiş özgün medya ayrıca aktarılmaz.

### Geliştirme ve Doğrulama

```bash
npm install
npm run build      # Numara planını kontrol eder ve projeyi derler
npm run verify     # Derleme, birim ve tarayıcı testlerini çalıştırır
npm test           # Node testlerini (tests/*.test.mjs) çalıştırır

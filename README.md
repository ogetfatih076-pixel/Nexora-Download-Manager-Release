# ⚡ Nexora Download Manager

**Nexora Download Manager**, Windows için **WPF (.NET 9)** altyapısıyla geliştirilmiş modern, hızlı ve çoklu segmentli (multi-segment) indirme yöneticisidir. IDM benzeri temiz masaüstü arayüzü, gelişmiş medya/video akış çözümleme motoru, Gmail/kimlik doğrulamalı indirme desteği, tarayıcı eklentileri, 8 dil seçeneği ve tam Gündüz/Gece tema desteğiyle indirme süreçlerini tek merkezde yönetir.

---

## 🚀 İndirme ve Kurulum (Son Kullanıcılar)

Resmi kurulum paketini ve tarayıcı eklentilerini GitHub Releases sayfasından indirebilirsiniz:

- 🔗 **En Son Sürüm (`v1.4.1`):** [Nexora Download Manager Releases](https://github.com/ogetfatih076-pixel/Nexora-Download-Manager-Release/releases/latest)
- 💿 **Windows Kurulum Paketi (`.exe`):** [`NexoraDownloadManager_Setup.exe`](https://github.com/ogetfatih076-pixel/Nexora-Download-Manager-Release/releases/latest/download/NexoraDownloadManager_Setup.exe)
- 🌐 **Chrome / Edge / Opera Eklentisi (`.zip`):** [`NexoraDownloadManager_Chrome_Edge_Opera_Extension.zip`](https://github.com/ogetfatih076-pixel/Nexora-Download-Manager-Release/releases/latest/download/NexoraDownloadManager_Chrome_Edge_Opera_Extension.zip)
- 🦊 **Mozilla Firefox Eklentisi (`.xpi`):** [`NexoraDownloadManager_Firefox.xpi`](https://github.com/ogetfatih076-pixel/Nexora-Download-Manager-Release/releases/latest/download/NexoraDownloadManager_Firefox.xpi)

---

## ✨ Temel Özellikler & v1.4.1 Yenilikleri

- **v1.4.1 Arayüz & Kurulum İyileştirmeleri:**
  - İndirme başlatma, arama ve lisans formlarındaki `TextBox` çift dolgu (`Padding`) kaynaklı dikey metin kırpılması tamamen giderildi
  - Kurulum paketinde mükerrer `Extension/` klasörü temizlendi ve `setup_firefox_extension.bat` güncel `NexoraDownloadManager_Firefox.xpi` ile uyumlu hale getirildi
  - Tarayıcı eklentisi sihirbazında Chromium `Geliştirici Modu` ve Firefox kalıcılık uyarıları netleştirildi

- **Modern IDM Benzeri Arayüz & Tam Gündüz/Gece Teması:**
  - `DynamicResource` tabanlı `DarkTheme` / `LightTheme` motoru ve Windows DWM başlık çubuğu uyumu
  - Üst şerit araç çubuğu (ikon + metin), arama filtresi, canlı sayaçlı sol kategori menüsü
  - Renkli durum etiketleri (İndiriliyor / Tamamlandı / Duraklatıldı / Hata), canlı toplam hız ve dinleyici durumu (`127.0.0.1:18181`) çubuğu
  - İndirme penceresinde okunaklı yatay çoklu parça (segment) ilerleme çubukları ve boyut önizlemesi
- **Otomatik GitHub Sürüm Güncelleme Denetimi (`v1.4.0`+):**
  - Uygulama açılışında 4 saniye sonra arka planda sessizce GitHub Releases (`/releases/latest`) üzerinden yeni sürüm kontrolü yapılır; yeni sürüm varsa sürüm notlarıyla birlikte kurulum onayı sunulur
  - Üst araç çubuğundaki **🔄 Güncelle** düğmesiyle istendiğinde manuel sürüm kontrolü yapılabilir; onaylandığında `NexoraDownloadManager_Setup.exe` durum çubuğunda canlı ilerleme yüzdesiyle indirilir ve kurulum sihirbazı otomatik başlatılır
- **Akıllı Dosya Adı & Gmail / Kimlik Doğrulamalı İndirmeler:**
  - **RFC 5987** (`filename*=UTF-8''...`), **RFC 2047** (`=?UTF-8?B|Q?...?=`, Gmail ekleri), tırnaklı boşluklu adlar, `attname=` / S3 `response-content-disposition=` ve MIME uzantısı çözümleme
  - `HttpOnly` ve bölümlemeli (CHIPS) çerezlerin doğru aktarımı; yönlendirmelerde çerez/Referer koruması
  - UTF-8 Türkçe karakterli JSON gövdelerinde yerel HTTP dinleyici (`127.0.0.1:18181`) ve JSON tabanlı IPC iletişimi
- **Gelişmiş Video & Medya Çözümleme:**
  - **YouTube:** `googlevideo.com` parçaları yerine doğrudan `watch?v=` / `shorts` çözümleme, adaptif HD (1080p/720p/480p/360p) + ses birleştirme (FFmpeg)
  - **HLS (`.m3u8`) & Embed:** 3xx yönlendirme takibi, `#EXT-X-MEDIA-SEQUENCE` AES-128 IV ve `#EXT-X-MAP` (fMP4) desteği, FFmpeg kilitlenme koruması
  - **Google Drive:** Büyük dosya onay çözümleme (Gmail bağlantılarıyla çakışma olmadan)
- **Tarayıcı Eklentileri (Chrome / Edge / Opera / Firefox):**
  - Chromium (Chrome, Edge, Opera) için sabit eklenti kimliği (`hjbfblggmiogccbloiljboongaaencpp`) ve uyumlu Native Messaging `allowed_origins`
  - Mozilla Firefox için **Manifest V2** dönüşümü (otomatik `<all_urls>` / `webRequest` / `cookies` izni ve `extraHeaders` çökme giderimi)
  - Sayfa içi video yakalama paneli, CSP uyumlu `MAIN` world enjeksiyonu ve masaüstü uygulaması kapalıyken güvenli tarayıcı indirme düşüşü
  - *Not:* Chrome/Edge/Opera tüketici sürümlerinde eklentiyi Geliştirici Modu dışında kurabilmek için eklentinin Chrome Web Store / Edge Add-ons üzerinden, Firefox'un ise Mozilla AMO (Unlisted) üzerinden imzalanması gerekir; aksi durumda yerel `.zip` paketi Geliştirici Modu ile yüklenir.
- **8 Dil Desteği:** Türkçe, İngilizce, Almanca, Fransızca, İspanyolca, Rusça, Arapça ve Çince (`NetIDM.UI/Languages/*.json`).

---

## 📁 Proje Yapısı

```text
Nexora-Download-Manager/
├── NetIDM.sln                  # Ana .NET 9 çözüm dosyası
├── NetIDM.Core/                # Çoklu segment indirme motoru, FilenameHelper, HLS/YouTube/Drive/Embed çözümleyiciler, IPC ve yerel HTTP dinleyici
├── NetIDM.UI/                  # Modern WPF masaüstü arayüzü, Themes (Dark/Light), dil yöneticisi, lisans ve eklenti sihirbazları
│   ├── Themes/                 # DarkTheme.xaml ve LightTheme.xaml DynamicResource sözlükleri
│   └── Languages/              # 8 dil için JSON yerelleştirme dosyaları (tr, en, de, fr, es, ru, ar, zh)
├── NetIDM.NativeHost/          # Tarayıcı Native Messaging köprüsü (stdio <-> JSON IPC)
├── NetIDM.Tests/               # xUnit birim ve entegrasyon testleri (dosya adı, çözümleyiciler, UTF-8 HTTP/IPC, çoklu segment indirme)
├── NetIDM.Extension/           # Chrome, Edge ve Opera (Manifest V3, sabit kimlik) tarayıcı eklentisi
├── NetIDM.Extension_Firefox/   # Mozilla Firefox (Manifest V2) tarayıcı eklentisi
└── NetIDM_Setup.iss            # Inno Setup kurulum paketi betiği (v1.4.1)
```

---

## 🛠️ Geliştiriciler İçin Derleme ve Test Talimatları

### Gereksinimler
- Windows 10 / 11 (x64)
- [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [Inno Setup 7](https://jrsoftware.org/isinfo.php) (kurulum `.exe` paketi üretmek için)

### 1. Derleme ve Otomatik Testler

```powershell
dotnet build NetIDM.sln -c Release
dotnet test NetIDM.Tests\NetIDM.Tests.csproj -c Release
```

### 2. Tarayıcı Eklentilerini ve Kurulum Paketini Üretme

```powershell
# Firefox XPI paketleme
powershell -ExecutionPolicy Bypass -File .\create_xpi.ps1

# Inno Setup ile kurulum paketi oluşturma
& "C:\Program Files\Inno Setup 7\ISCC.exe" "NetIDM_Setup.iss"
```

Kurulum dosyası `Releases\NexoraDownloadManager_Setup.exe` konumunda oluşturulacaktır.

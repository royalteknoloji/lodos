<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://lodos.royalteknoloji.com/img/lodos-wordmark.svg">
    <img src="https://lodos.royalteknoloji.com/img/lodos-wordmark-light.svg" alt="LODOS" height="84">
  </picture>
</p>

<h3 align="center">Native AI işletim sistemi · Native AI operating system</h3>

<p align="center"><b>Bilgisayarınıza söyleyin, o yapsın.</b> Yapay zekâ için baştan tasarlanmış, sesle yönetilen, ücretsiz masaüstü işletim sistemi.</p>

<p align="center">
  <a href="https://lodos.royalteknoloji.com"><b>lodos.royalteknoloji.com</b></a> ·
  <a href="https://lodos.royalteknoloji.com/#indir">İndir / Download</a> ·
  <a href="https://lodos.royalteknoloji.com/en/">English</a> ·
  <a href="mailto:info@royalteknoloji.com">info@royalteknoloji.com</a>
</p>

<p align="center"><img src="https://lodos.royalteknoloji.com/img/asistan.png" alt="LODOS masaüstü ve asistan" width="900"></p>

---

## LODOS nedir?

LODOS, yapay zekânın sonradan eklenmiş bir uygulama değil, **sistemin kendisi** olduğu bir masaüstü işletim sistemidir. Windows ve macOS'ta asistan ekranı okumaya ve izin istemeye çalışan bir uygulamadır; LODOS'ta yapay zekâ uygulamalara, dosyalara, pencerelere, ayarlara ve sürücülere **doğrudan** erişir.

- **Sesle tam kontrol.** Bütün sistemi söyleyerek yönetirsiniz; fare gerekmez. `Super + K` ile konuşun, bitince yeniden basın.
- **Hiçbir bilgi gerekmez.** "Yazıcımı kur", "bu PDF'i özetle ve Word'e çevir", "yapay zekâ çipleri hakkında kaynaklı rapor ve sunum hazırla" — en gelişmiş işler tek cümleyle. Yeni başlayanlara yapay zekâyı adım adım öğretir.
- **En az kaynakla en yüksek yerel yapay zekâ.** Masaüstü hafiftir; *Yalnızca yapay zekâ kipi* arka plan işlerini susturur, belleği ve ekran kartını modele bırakır. LODOS donanımı ölçer ve o makinede en hızlı çalışacak en akıllı yerel modeli kendisi seçip kurar. İnternetsiz çalışır; veri cihazdan çıkmaz.
- **USB'yi tak, yapay zekâ hazır.** USB bellekten açılır; klavye, fare, Wi-Fi, ekran kartı, yazıcı ve diskler kendiliğinden tanınır, içindeki yerel model ilk açılışta çalışır. Windows'unuza dokunmaz.
- **Telefon entegrasyonu.** Android telefonun bildirimleri, SMS'leri ve WhatsApp/Telegram mesajları bilgisayara gelir, oradan yanıtlanır. **LODOS Android uygulaması** ile evde ya da dışarıda, bilgisayara yazarak veya konuşarak iş yaptırılır: bilgisayarda Ayarlar › Telefon uygulaması › Telefon ekle, çıkan karekod uygulamayla okutulur. Bağlantı uçtan uca şifrelidir; aradaki sunucu içeriği göremez. Uygulama: [lodos.royalteknoloji.com/indir/lodos-android.apk](https://lodos.royalteknoloji.com/indir/lodos-android.apk) (Android 8+). iPhone'da aynı iş tarayıcıdan yapılır.
- **İstediğiniz yapay zekâ.** Yerel model ücretsiz; isterseniz ChatGPT, Claude, Gemini ya da DeepSeek bağlanır.
- **Her iş kayıtlı ve geri alınır**, **koruma kipi** ile güvenmediğiniz komut yalıtılmış ortamda çalışır, **kendiliğinden iş** ile olaylara tepki verir (USB takılınca yedek, her sabah özet…).
- **Yardım merkezi** (12 dil, sistem taraması), **AppMarket** (70'i aşkın uygulama), **12 dil**, **macOS / Windows benzeri ya da sade masaüstü**.

## Donanım

| | Desteklenen |
|---|---|
| **NVIDIA** | RTX 20 / 30 / 40 / 50, GTX 16, RTX PRO, RTX A serisi, veri merkezi kartları — resmî sürücü (620) ve CUDA |
| **AMD / Intel** | Radeon, Radeon PRO, Intel Arc ve işlemciye gömülü ekran kartları — Vulkan |
| **Birden çok kart** | Model kartlara bölünür; öneri toplam belleğe göre yapılır |
| **Birleşik bellek** | NVIDIA DGX Spark ve GB10'lu cihazlar (128 GB) |
| **İş istasyonu** | ECC bellek (hata taraması), sunucu ağ kartları |

## İndirme

**En kolayı: [lodos.royalteknoloji.com](https://lodos.royalteknoloji.com/#indir)** — sayfa bilgisayarınıza uygun sürümü önerir; Windows'ta tek tıklık indirici parçaları indirir, birleştirir ve doğrular.

| İşlemci | Sürüm | Dosya | Boyut |
|---|---|---|---|
| Intel / AMD (x86-64) | **LODOS Standart** — AMD, Intel, eski NVIDIA (GTX 10/900) ya da ekran kartı yok | `lodos-0.4.1-amd64.iso` (4 parça) | 6,6 GB |
| Intel / AMD (x86-64) | **LODOS NVIDIA** — NVIDIA RTX 20 ve sonrası, RTX PRO | `lodos-0.4.1-nvidia-amd64.iso` (5 parça) | 9,0 GB |
| NVIDIA Grace (ARM64) | **LODOS Spark** — DGX Spark ve GB10'lu cihazlar, DGX OS üzerine | `lodos-0.4.1-spark-arm64.tar.gz` | 48 MB |
| RTX Spark dizüstüler (N1X) | Henüz yok — NVIDIA'nın resmî Linux desteği bekleniyor | — | — |

GitHub tek dosyada en fazla 2 GB kabul ettiği için imajlar **[Releases](https://github.com/royalteknoloji/lodos/releases/latest)** bölümünde `.001`, `.002`… parçaları hâlindedir.

**Windows:** sitedeki "tek tıkla indir" dosyasını çalıştırın, ya da tüm parçaları aynı klasöre indirip 7-Zip ile `.001` dosyasını açın → *Dosyaları birleştir*.

**Linux / macOS:**
```sh
curl -fsSL https://lodos.royalteknoloji.com/indir/lodos-indir.sh | sh -s standart   # ya da: nvidia
```
Elle birleştirme: `cat lodos-0.4.1-amd64.iso.00? > lodos-0.4.1-amd64.iso` — ardından `SHA256SUMS` ile doğrulayın.

**USB'ye yazma:** [Rufus](https://rufus.ie) ile en az 16 GB USB belleğe yazın, açılışta USB'yi seçin (F12; ASUS'ta F8/Esc, HP'de F9). Güvenli Önyükleme açık kalabilir.

**Gereksinimler:** 64 bit Intel/AMD işlemci, UEFI, en az 4 GB bellek (yerel yapay zekâ için 8 GB ve üzeri önerilir), en az 16 GB USB 3 bellek.

## Ekran görüntüleri

<p>
  <img src="https://lodos.royalteknoloji.com/img/sohbet.png" alt="Sohbet" width="440">
  <img src="https://lodos.royalteknoloji.com/img/yardim.png" alt="Yardım merkezi" width="440">
  <img src="https://lodos.royalteknoloji.com/img/magaza.png" alt="AppMarket" width="440">
  <img src="https://lodos.royalteknoloji.com/img/windows-duzeni.png" alt="Windows benzeri düzen" width="440">
</p>

## English

LODOS is a **native AI operating system**: a free desktop OS designed from the ground up for AI and run by voice. The AI is the system itself — it reaches apps, files, windows, settings and drivers directly instead of reading the screen. Press `Super + K` and talk; no mouse and no technical knowledge needed. It measures your hardware and picks the smartest local model that runs fast on it (NVIDIA RTX / RTX PRO with CUDA, AMD and Intel with Vulkan, multiple GPUs, DGX Spark unified memory, ECC memory), works offline, and keeps your data on the device. Android phone notifications and messages arrive on the computer, and the [LODOS Android app](https://lodos.royalteknoloji.com/indir/lodos-android.apk) lets you type or talk to your computer from anywhere over an end-to-end encrypted link. **Download:** [lodos.royalteknoloji.com/en](https://lodos.royalteknoloji.com/en/#indir).

## Lisans / License

LODOS **ücretsiz** kullanılır; **kaynak kodu kapalıdır**, bu depo yalnızca tanıtım ve indirme içindir. Debian GNU/Linux tabanı ve içindeki özgür bileşenler kendi lisanslarıyla gelir; lisansları imajın içinde korunur. Debian, Software in the Public Interest, Inc.'in tescilli markasıdır.

LODOS is **free to use** and **closed source**; this repository hosts information and downloads only.

---

© 2026 **Royal Teknoloji** · [royalteknoloji.com](https://royalteknoloji.com) · [info@royalteknoloji.com](mailto:info@royalteknoloji.com)

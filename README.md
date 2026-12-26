# Tweet Görsel İndirici (XpicsDown)

X (Twitter) gönderilerinin altındaki tüm görselleri **orijinal çözünürlükte**, **sıralı** (`{konu}_001.jpg`, `{konu}_002.jpg`, ...) ve **tek tıkla** indirmenizi sağlayan Manifest V3 Chrome eklentisi.

## Özellikler

- **Akıllı Aksiyon Butonu:** Yalnızca en az 1 görsel içeren tweet'lerin aksiyon çubuğunda görünür; video, GIF, yalnızca metin veya yalnızca alıntılanan tweet görsellerinde görünmez.
- **Orijinal Çözünürlük:** Tüm görseller `?name=orig` (gerekirse otomatik `?name=large` yedeğiyle) en yüksek çözünürlükte ve tweet'teki görüntülenme sırasıyla indirilir.
- **Esnek Konu Belirleme:**
  - **Manuel konu:** İndirme öncesi açılan pencereden konu girilebilir (boşluklar `_` olur, Türkçe karakterler korunur, dosya sistemine aykırı karakterler temizlenir, maks. 50 karakter).
  - **Otomatik konu:** Konu girilmezse sırasıyla tweet metninin ilk *N* karakteri (varsayılan 20) → `@kullaniciadi` → `tweet` atanır ve ekranda bildirim gösterilir.
  - **Sabit konu:** Ayarlardan tanımlanan sabit konu tüm indirmelere uygulanabilir.
- **Anlık Geri Bildirim ve Hata Yalıtımı:** Buton ve bildirim (toast) üzerinde indirme ilerlemesi (`2/4 indirildi`), tamamlanma onayı (yeşil tik) ve olası hata uyarıları gösterilir; tek bir görseldeki hata diğerlerinin indirilmesini engellemez.
- **Ayarlar & Son İndirmeler:** Eklenti simgesinden varsayılan konu modu, indirme alt klasörü, otomatik konu uzunluğu (5–50 karakter) ve son 20 indirme kaydı yönetilebilir.
- **%100 İstemci Taraflı:** Hiçbir veri harici bir sunucuya gönderilmez; yalnızca `x.com` ve `twitter.com` üzerinde çalışır.

## Kurulum (Google Chrome 114+)

1. Chrome adres çubuğuna `chrome://extensions` yazın ve Enter'a basın.
2. Sağ üst köşeden **Geliştirici modu (Developer mode)** anahtarını açın.
3. **Paketlenmemiş öğe yükle (Load unpacked)** butonuna tıklayın.
4. Bu projedeki [`extension/`](extension/) klasörünü seçin.
   - Dağıtım için paketlenmiş arşiv: `dist/tweet-gorsel-indirici-v1.0.0.zip`

## Kullanım

1. `https://x.com` veya `https://twitter.com` üzerinde görsel içeren bir tweet'e gidin.
2. Tweet'in altındaki aksiyon çubuğunda bulunan **Görselleri İndir** (indirme oku) butonuna tıklayın.
3. Varsayılan "Her seferinde sor" modunda açılan pencerede bir konu yazın veya **Otomatik konu kullan** seçeneğini işaretleyip **İndir** butonuna basın.
4. Görseller Chrome İndirilenler klasörünüze (veya ayarladığınız alt klasöre) `{konu}_001.{uzantı}` formatıyla kaydedilir.

### Dosya Adlandırma Örnekleri

| Girilen / Üretilen Konu | İndirilen Dosyalar |
|---|---|
| `kedi` (4 JPG görsel) | `kedi_001.jpg`, `kedi_002.jpg`, `kedi_003.jpg`, `kedi_004.jpg` |
| `kedi videoları` | `kedi_videoları_001.jpg`, `kedi_videoları_002.jpg` |
| Metinsiz tweet (`@dogafoto`, PNG) | `dogafoto_001.png` |
| Metin ve kullanıcı adı yok (WEBP) | `tweet_001.webp` |

## Proje Yapısı

```text
XpicsDown/
├── extension/
│   ├── manifest.json               # Manifest V3 yapılandırması
│   ├── shared/
│   │   └── utils.js                # Konu temizleme, otomatik konu, URL ve dosya adı yardımcıları
│   ├── content/
│   │   ├── content.js              # Tweet DOM izleyicisi, buton enjeksiyonu, Shadow DOM arayüzü
│   │   └── content.css             # Aksiyon çubuğu buton stilleri
│   ├── background/
│   │   └── service-worker.js       # chrome.downloads orkestrasyonu, yeniden deneme ve geçmiş
│   ├── popup/
│   │   ├── popup.html              # Ayarlar ve Son İndirmeler arayüzü
│   │   ├── popup.css               # Popup stilleri (açık/koyu tema uyumlu)
│   │   └── popup.js                # Ayar ve geçmiş yönetimi
│   └── assets/
│       ├── icon-16.png
│       ├── icon-48.png
│       └── icon-128.png
├── tests/                          # Otomatik birim ve entegrasyon testleri (Node.js)
├── dist/                           # Paketlenmiş .zip dağıtım arşivi
├── REQ.md                          # İster dokümanı
├── TEST_REPORT.md                  # Kabul kriterleri test raporu
└── README.md
```

## Testleri Çalıştırma

Harici paket kurulumu gerekmeden Node.js yerleşik test koşucusu ile çalıştırılabilir:

```bash
node --test tests/*.test.js
```

# Faiz Hesaplama (iOS PWA & GitHub Pages)

Bu paket, mevcut Faiz Hesaplama projenizin iPhone'da ücretsiz olarak (GitHub Pages + Safari "Ana Ekrana Ekle") uygulama gibi çalışması için düzenlenmiş halidir.

## İçindekiler
- `index.html` — iOS PWA etiketleri, çevrimdışı destek ve tab geçiş düzeltmesi eklenmiş ana uygulama dosyası.
- `manifest.json` — Ana ekrana eklendiğinde uygulama adı, rengi ve simge tanımı.
- `sw.js` — Çevrimdışı çalışma (Service Worker) önbelleği.
- `www/index.html` — İleride Capacitor kullanmak isterseniz güncel kopya.
- `package.json` & `capacitor.config.json` — iOS uyumlu güncel Capacitor ayarları.

## GitHub Pages ile Ücretsiz Yayınlama
1. Bu ZIP içindeki dosyaları GitHub deponuzun kök dizinine yükleyin.
2. Elinizdeki `icon-only.png` dosyasının adını **`icon.png`** yaparak deponun kök dizinine yükleyin.
3. GitHub'da **Settings → Pages** bölümüne girin.
4. **Source** kısmından `Deploy from a branch`, dal olarak `main`, klasör olarak `/ (root)` seçip **Save** deyin.
5. 1-2 dakika sonra oluşan `https://<kullanici-adi>.github.io/<depo-adi>/` linkini iPhone'da **Safari** ile açıp **Paylaş → Ana Ekrana Ekle** diyerek kullanabilirsiniz.

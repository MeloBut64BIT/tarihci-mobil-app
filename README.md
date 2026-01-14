# Tarihte Bugün - Mobil Uygulama

İslami temalı, modern ve responsive bir "Tarihte Bugün" React uygulaması. Web ve Android mobil uygulama olarak kullanılabilir.

## Özellikler

- 📅 Son 30 günün tarihi olaylarını görüntüleme
- 🕌 İslami tema (kum beji - koyu yeşil renk paleti)
- 📱 Tam responsive mobil uyumlu tasarım
- 🤖 Android mobil uygulama desteği (Capacitor)
- 🗓️ Hicri ve Rumi takvim bilgileri
- 🎬 YouTube entegrasyonu
- 🎨 Smooth animasyonlar ve geçişler

## 📱 APK İndirme

### GitHub'dan Otomatik Build

1. Projeyi GitHub'a push edin
2. **Actions** sekmesinden en son workflow çalışmasını kontrol edin
3. Build tamamlandığında **Artifacts** bölümünden `app-debug.apk` dosyasını indirin
4. Ya da **Releases** sekmesinden APK'yı indirebilirsiniz

Detaylı talimatlar için [APK_BUILD.md](./APK_BUILD.md) dosyasına bakın.

## Kurulum

```bash
# Bağımlılıkları yükle
npm install

# Geliştirme sunucusunu başlat
npm run dev

# Production build (web)
npm run build

# Capacitor sync (mobil uygulama için)
npm run cap:sync

# Android APK build (yerel)
npm run android:build
```

## Teknolojiler

- React 18
- Vite
- Tailwind CSS
- Lucide React (İkonlar)
- Capacitor (Mobil uygulama framework)
- Android (Native platform)

## Kullanım

1. Sol üstteki hamburger menüye tıklayarak son 30 günü görüntüleyin
2. İstediğiniz tarihe tıklayarak o günün tarihi olayını görüntüleyin
3. "YouTube'da İzle" butonuna tıklayarak ilgili videoları izleyin

## Tasarım

Uygulama, İslami temaya uygun renk paleti kullanır:
- Koyu yeşil (#1a3a2a, #2d5f3f)
- Kum beji tonları (#8b7355, #d4c4a8, #f5f0e8)

## Lisans

MIT


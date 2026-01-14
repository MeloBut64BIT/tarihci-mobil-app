# APK İndirme ve Build Talimatları

## GitHub'dan APK İndirme

1. Projeyi GitHub'a push edin:
   ```bash
   git add .
   git commit -m "Mobil uygulama desteği eklendi"
   git push
   ```

2. GitHub'da projenize gidin

3. **Actions** sekmesine tıklayın

4. En son çalışan workflow'u bulun (yeşil tik işareti olan)

5. Workflow çalışmasını açın ve **Artifacts** bölümünden `app-debug.apk` dosyasını indirin

Alternatif olarak, eğer release oluşturulduysa:
- **Releases** sekmesine gidin
- En son release'i açın
- `app-debug.apk` dosyasını indirin

## Yerel Olarak APK Build Etme

### Gereksinimler:
- Node.js (v18 veya üzeri)
- Java JDK 17
- Android SDK
- Gradle

### Adımlar:

1. Bağımlılıkları yükleyin:
   ```bash
   npm install
   ```

2. Web uygulamasını build edin:
   ```bash
   npm run build
   ```

3. Capacitor'ı sync edin:
   ```bash
   npm run cap:sync
   ```

4. Android APK build edin:
   ```bash
   # Windows için
   cd android
   gradlew.bat assembleDebug
   
   # macOS/Linux için
   cd android
   ./gradlew assembleDebug
   ```

5. APK dosyası şu konumda olacak:
   ```
   android/app/build/outputs/apk/debug/app-debug.apk
   ```

## Android Studio ile Build Etme

1. Android Studio'yu açın
2. **File > Open** ile `android` klasörünü açın
3. Gradle sync işlemini bekleyin
4. **Build > Build Bundle(s) / APK(s) > Build APK(s)** seçeneğini kullanın
5. Build tamamlandığında, Android Studio size APK konumunu gösterecek

## Notlar

- İlk build işlemi uzun sürebilir (Gradle ve bağımlılıklar indirilir)
- APK'yı telefonunuza yüklemek için **Bilinmeyen Kaynaklardan Yükleme** ayarını açmanız gerekebilir
- Debug APK imzalıdır ve doğrudan yüklenebilir


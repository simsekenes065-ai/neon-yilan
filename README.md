# Neon Yılan – Android 11

Bu proje Android Studio/Gradle ile derlenebilen bir Android uygulamasıdır. Oyun internet gerektirmez.

## APK üretme
1. Projeyi Android Studio yüklü bir bilgisayarda açın.
2. Gradle senkronizasyonunu tamamlayın.
3. Build > Build Bundle(s) / APK(s) > Build APK(s) seçin.
4. `app/build/outputs/apk/debug/app-debug.apk` dosyasını telefona kopyalayıp yükleyin.

## Bilgisayar olmadan derleme
Projeyi GitHub'a yükleyip Actions sekmesinden **Build Android APK** iş akışını çalıştırabilirsiniz. İşlem bitince `Neon-Yilan-APK` adlı artifact içinden `app-debug.apk` dosyasını indirin. Bu debug APK test/kişisel kurulum içindir.

Minimum Android: 6.0 (API 23). Android 11 uyumludur.

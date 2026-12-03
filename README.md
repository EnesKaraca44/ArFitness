# ArFitness

**Telefon kameranla antrenmanını takip et.** ArFitness, egzersiz sırasında vücut pozunu cihaz üzerinde analiz eder; tekrarlarını sayar, hareketine özel ipuçları verir ve antrenman gelişimini kaydeder.

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.enes.arfitness&hl=tr"><img src="https://img.shields.io/badge/Google_Play'de_incele-34A853?logo=googleplay&logoColor=white" alt="Google Play'de ArFitness"></a>
  <a href="privacy_policy.md"><img src="https://img.shields.io/badge/Gizlilik-Politikas%C4%B1-536DFE" alt="Gizlilik Politikası"></a>
</p>

<p align="center">
  <img src="play_store_banner_1024x500.png" alt="ArFitness — kamerayla egzersiz takibi" width="720">
</p>

ArFitness, Google Play'de yayımlanan bir Android fitness uygulamasıdır. Egzersiz takibini, form geri bildirimini ve antrenman geçmişini tek bir uygulamada bir araya getirir.

## Uygulamadan görüntüler

<p align="center">
  <img src="docs/screenshots/home.png" alt="Egzersiz kategorileri ve ana sayfa" width="240">
  <img src="docs/screenshots/live-workout.png" alt="Kamera üzerinden canlı egzersiz takibi" width="240">
  <img src="docs/screenshots/exercise-guide.png" alt="Animasyonlu egzersiz rehberi" width="240">
</p>
<p align="center">
  <img src="docs/screenshots/progress.png" alt="Gelişim analizi ve öneriler" width="240">
  <img src="docs/screenshots/history.png" alt="Takvim ve antrenman geçmişi" width="240">
</p>

## Özellikler

- **15 kamera destekli egzersiz:** Squat, Push-Up, Bicep Curl, Shoulder Press, Lunge, Dumbbell Fly, Bench Press, Plank, Pull-Up, Lat Pulldown, Hammer Curl, Cable Pushdown, Lateral Raise, Front Raise ve Deadlift.
- **Canlı hareket takibi:** Kamera görüntüsü üzerinde vücut pozunu ve eklem noktalarını görüntüle; egzersize göre tekrarları veya plank süresini takip et.
- **Harekete özel form ipuçları:** Egzersiz analizörleri hareket evrelerini ve ilgili duruş sinyallerini değerlendirerek ekranda geri bildirim verir. Sesli ipucu ve titreşim seçenekleri bulunur.
- **Set takibi ve egzersiz programları:** Set/hedef takibiyle çalış; hazır programlardan birini başlat ve program ilerlemeni izle.
- **Animasyonlu egzersiz rehberi:** Hedef kasları, dikkat edilecek noktaları ve telefonun kamera yerleşimini egzersize göre incele.
- **Gelişim ve antrenman geçmişi:** Takvim, antrenman filtreleri, haftalık hedefler, form eğilimleri, kişisel rekorlar ve gelişim önerileriyle çalışmalarını takip et.
- **Yerel kayıt:** Antrenman geçmişi ve profil bilgileri uygulamanın yerel veritabanında saklanır.

## Gizlilik

Egzersiz kamerası kareleri Google ML Kit ile cihaz üzerinde işlenir; görüntüler kaydedilmez veya poz analizi için sunucuya gönderilmez. Antrenman ve profil bilgileri cihazda saklanır. Reklam ölçümü için işlenen uygulama olayları ve ilgili veriler hakkında ayrıntılar [Gizlilik Politikası](privacy_policy.md) sayfasındadır.

## Teknoloji

- Kotlin ve Android SDK (minimum Android 7.0 / API 24)
- AndroidX, XML layouts ve ViewBinding
- CameraX ve Google ML Kit Pose Detection
- Egzersize özel pose analizörleri, tekrar sayımı ve form geri bildirimi
- Room, Kotlin Coroutines/Flow ve Hilt
- Android Navigation Component ve Safe Args

## Geliştirme

Projeyi Android Studio ile açıp `app` yapılandırmasını çalıştırabilirsin. Debug APK oluşturmak için proje kökünde:

```powershell
.\gradlew.bat assembleDebug
```

## Bağlantılar

- [Google Play'de ArFitness](https://play.google.com/store/apps/details?id=com.enes.arfitness&hl=tr)
- [Gizlilik Politikası](privacy_policy.md)
- [Hata bildir veya öneri paylaş](https://github.com/EnesKaraca44/ArFitness/issues)

---

### English

ArFitness is an Android fitness app available on Google Play. It uses on-device pose detection to track 15 exercises, count reps and plank time, provide exercise-specific form cues, follow workout sets and programs, and review training progress and history. Camera frames are processed on-device and are not saved. See the [privacy policy](privacy_policy.md) for details about app events used for ad measurement.

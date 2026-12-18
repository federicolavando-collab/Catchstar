ПОЙМАЙ ЗВЕЗДУ — проект Android

Это готовый проект Android Studio, который упаковывает игру в Android-приложение через WebView.
Пакет: com.game.catchstar
Минимальная версия: Android 6.0 (API 23)

КАК СОБРАТЬ APK:
1. Установите Android Studio.
2. Откройте в Android Studio папку CatchStar (File -> Open).
3. Дождитесь окончания Gradle Sync и установки Android SDK Platform 35, если Android Studio предложит.
4. Выберите Build -> Build Bundle(s) / APK(s) -> Build APK(s).
5. APK появится в app/build/outputs/apk/debug/app-debug.apk.

Для установки на телефон перенесите app-debug.apk на устройство и откройте его. Android может попросить разрешить установку приложений из этого источника.

АВТОМАТИЧЕСКАЯ СБОРКА APK ЧЕРЕЗ GITHUB (БЕЗ ANDROID STUDIO):
1. Создайте бесплатный репозиторий на https://github.com/new.
2. Распакуйте архив и загрузите ВСЁ содержимое папки CatchStarBuild в корень репозитория
   (включая скрытую папку .github).
3. Откройте вкладку Actions в репозитории.
4. Выберите workflow "Build Android APK" и нажмите Run workflow.
   Также сборка запускается автоматически при push в main/master.
5. Когда сборка завершится успешно, откройте запуск workflow и скачайте
   артефакт CatchStar-debug-apk. Внутри будет app-debug.apk.
6. Перенесите APK на Android-телефон и откройте его для установки.

Примечание: это debug APK для личной установки и тестирования, не подписанный
релизный APK для публикации в Google Play.

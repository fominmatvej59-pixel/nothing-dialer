Nothing Dialer — Android-проект (WebView-обёртка)

СБОРКА APK
1. Установите Android Studio (https://developer.android.com/studio).
2. File > Open > выберите папку NothingDialerApk.
3. Дождитесь окончания Gradle Sync (при первом открытии скачиваются SDK и зависимости).
   Если Studio предложит обновить Gradle или AGP — соглашайтесь.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Готовый файл: app/build/outputs/apk/debug/app-debug.apk
   Его можно перенести на телефон и установить (разрешите установку из неизвестных источников).

Или из терминала (нужен Android SDK и JDK 17):  ./gradlew assembleDebug
(gradlew появится после открытия проекта в Android Studio.)

ЧТО ВНУТРИ
- app/src/main/assets/index.html — само приложение (копия nothing-dialer-full.html).
- MainActivity.java — WebView, выбор файлов для импорта, сохранение файлов в
  Android/data/com.nothing.dialer/files/Download, кнопка «Назад».

ОГРАНИЧЕНИЯ
- Приложение НЕ совершает настоящих звонков и не отправляет SMS. Звонки, SMS, USSD,
  запись разговора и база спама симулированы. Для настоящей звонилки нужна нативная
  разработка (Telecom API) и роль приложения-звонилки по умолчанию, это отдельный проект.
- Экспорт файлов сохраняет их в папку приложения (видна в файловом менеджере
  в Android/data/...). Для сохранения в общую папку Download нужен отдельный код MediaStore.
- Иконка приложения по умолчанию (стандартная Android).
- Перед публикацией в Google Play нужен release-ключ подписи (Build > Generate Signed Bundle).

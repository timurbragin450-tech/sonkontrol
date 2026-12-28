СОНКОНТРОЛЬ — заготовка проекта для сборки Android APK

Требуется:
- Windows 10/11
- Node.js 24 или новее
- Android Studio и Android SDK

Сборка:
1. Распакуйте архив в папку без кириллицы в пути, например C:\Projects\sonkontrol.
2. Откройте PowerShell в этой папке.
3. Выполните:
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android

4. В Android Studio дождитесь окончания Gradle Sync.
5. Для тестового APK: Build > Build Bundle(s) / APK(s) > Build APK(s).
6. APK появится в android\app\build\outputs\apk\debug\app-debug.apk

Для подписанного релизного APK используйте:
Build > Generate Signed Bundle / APK > APK.
Сохраните файл ключа (keystore) и пароли в безопасном месте.

Примечание:
- HTML приложения уже находится в www/index.html.
- Данные сна сохраняются в локальном хранилище приложения на этом устройстве.
- Это стартовый проект, а не уже собранный APK.

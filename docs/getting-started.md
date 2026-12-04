# Bookshelf setup and usage

## Getting Started

Install Git, JDK 17, Android SDK Platform 34, Build-Tools 34.0.0, and Android SDK Platform-Tools. Set `JAVA_HOME` to the JDK directory and `ANDROID_HOME` to the SDK directory. Start an emulator or connect a device with USB debugging enabled. The app requires Android 9 (API 28) or later. The build and walkthrough were checked on Windows with an Android 14 (API 34) emulator.

Run these commands in PowerShell with one Android device or emulator connected.

```powershell
git clone https://github.com/Pikatoise/Bookshelf.git
cd Bookshelf
.\gradlew.bat --no-daemon assembleDebug testDebugUnitTest
$adb = Join-Path $env:ANDROID_HOME 'platform-tools\adb.exe'
& $adb install .\app\build\outputs\apk\debug\app-debug.apk
& $adb shell am start -n com.example.bookshelf/.SplashActivity
```

The wrapper uses Gradle 8.2 and downloads build dependencies on the first run. After the splash screen, Bookshelf opens **Главная** (Home).

## Usage

1. Open **Книги** (Books) in the bottom navigation and tap **Добавить книгу** (Add book).
2. Enter a title and an author, such as `A Map of Quiet Rivers` by `Mira Vale`. Select **Читаю** (Reading) and tap **Добавить** (Add).
3. Check that the book appears under **Читаю** (Reading). To move a book to another list, add it with the new status and then remove the old entry.
4. Tap a book and choose **Удалить** (Delete) to remove it, or **Отмена** (Cancel) to keep it.

The app can close unexpectedly when you save a title or author name containing an apostrophe (`'`).

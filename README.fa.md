<div dir="rtl" align="right">

[English](README.md) | [فارسی](README.fa.md)

# زیلوفون (Xylophone)

یک اپلیکیشن سبک و ساده زیلوفون ساخته‌شده با فلاتر که هفت کلید رنگی تمام‌عرض همراه با فایل‌های صوتی `.wav` داخلی دارد. با لمس هر کلید، نت مربوط به آن بلافاصله و بدون نیاز به اینترنت روی اندروید، iOS و وب پخش می‌شود.

[![Flutter](https://img.shields.io/badge/Flutter-3.50.0-02569B?style=flat&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-%3E%3D3.4.4-0175C2?style=flat&logo=dart&logoColor=white)](https://dart.dev)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20%7C%20Web-2EA44F?style=flat)](#شروع-و-اجرای-پروژه)
[![Version](https://img.shields.io/badge/Version-1.0.1-informational?style=flat)](pubspec.yaml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat)](LICENSE)
[![Cafe Bazaar](https://img.shields.io/badge/Cafe%20Bazaar-Download-4CAF50?style=flat&logo=android&logoColor=white)](https://cafebazaar.ir/app/com.mehrshadkhv.xylophone)

## دانلود و نصب

نسخه اندروید این برنامه در کافه‌بازار منتشر شده است و می‌توانید آن را مستقیم روی گوشی خود نصب کنید:

[![دانلود از کافه‌بازار](https://img.shields.io/badge/Get%20it%20on-Cafe%20Bazaar-4CAF50?style=for-the-badge&logo=android&logoColor=white)](https://cafebazaar.ir/app/com.mehrshadkhv.xylophone)

لینک مستقیم صفحه برنامه در کافه‌بازار: [https://cafebazaar.ir/app/com.mehrshadkhv.xylophone](https://cafebazaar.ir/app/com.mehrshadkhv.xylophone)

## تصاویر برنامه

| آیکون برنامه | صفحه شروع (Splash) | صفحه اصلی |
| :---: | :---: | :---: |
| <img src="screenshots/logo.png" width="200" alt="آیکون برنامه" /> | <img src="screenshots/splash_screen.png" width="200" alt="صفحه شروع" /> | <img src="screenshots/main_screen.png" width="200" alt="صفحه اصلی" /> |

## ویژگی‌های اصلی

- **هفت کلید رنگی تمام‌عرض:** چیدمان عمودی هفت دکمه با رنگ‌های متمایز (از قرمز تا بنفش) داخل `SafeArea` و روی پس‌زمینه مشکی.
- **پخش هم‌زمان نت‌ها:** با هر لمس یک نمونه مجزا از `AudioPlayer` صدا را پخش می‌کند؛ بنابراین در ضربه‌های پشت‌سرهم، صدای نت قبلی قطع نمی‌شود.
- **کاملاً آفلاین:** هر هفت فایل صوتی (`note1.wav` تا `note7.wav`) در پوشه `assets/` کنار برنامه بسته‌بندی شده‌اند و نیازی به اتصال اینترنت نیست.
- **رابط کاربری ساده و بدون شلوغی:** مناسب برای کودکان، هنرجویان مبتدی و نواختن سریع بدون منوهای اضافی.
- **چندسکویی (Cross-platform):** آماده اجرا و بیلد روی Android، iOS و Web.

## فناوری‌ها و معماری پروژه

از آنجا که برنامه یک ساز تک‌صفحه‌ای بدون وضعیت ماندگار (Stateless) است، ساختار کد عمداً ساده و مینیمال نگه داشته شده و نیازی به کتابخانه‌های جداگانه State Management وجود ندارد. کل رابط کاربری در فایل `lib/main.dart` و داخل یک `StatelessWidget` به نام `XylophoneApp` پیاده‌سازی شده است؛ متد کمکی `soundId` هر کلید را به شکل یک `Expanded` می‌سازد و متد `playSound` فایل صوتی متناظر را پخش می‌کند.

### ساختار پوشه‌ها

<div dir="ltr" align="left">

```text
Xylophone/
├── assets/
│   ├── note1.wav
│   ├── note2.wav
│   ├── note3.wav
│   ├── note4.wav
│   ├── note5.wav
│   ├── note6.wav
│   └── note7.wav
├── lib/
│   └── main.dart
├── screenshots/
│   ├── logo.png
│   ├── splash_screen.png
│   └── main_screen.png
├── android/
├── ios/
├── web/
├── analysis_options.yaml
├── pubspec.yaml
└── LICENSE
```

</div>

### پکیج‌ها و ابزارها

- **Flutter و Dart:** تست‌شده با Flutter نسخه `3.50.0` (محدوده Dart SDK: `>=3.4.4 <4.0.0`)
- **[`audioplayers`](https://pub.dev/packages/audioplayers) (`^6.8.1`):** پخش فایل‌های `.wav` محلی از طریق `AssetSource`
- **[`material_ui`](https://pub.dev/packages/material_ui):** ویجت‌ها و اجزای رابط کاربری Material
- **[`cupertino_icons`](https://pub.dev/packages/cupertino_icons) (`^1.0.6`):** مجموعه آیکون‌های سبک iOS
- **[`flutter_lints`](https://pub.dev/packages/flutter_lints) (`^3.0.0`، dev):** قوانین استاندارد Lint برای کدهای Dart و Flutter
- **زنجیره بیلد اندروید:** Gradle نسخه `9.5.0`، Android Gradle Plugin نسخه `9.3.1`، Kotlin Gradle Plugin نسخه `2.4.20` و هدف کامپایل Java 17

## شروع و اجرای پروژه

### پیش‌نیازها

- نصب [Flutter SDK](https://docs.flutter.dev/get-started/install) (نسخه `3.50.0` یا سازگار با Dart `>=3.4.4 <4.0.0`)
- Android Studio همراه با Android SDK و JDK 17 یا بالاتر (یا Xcode برای اجرای iOS)

### نصب و اجرا

۱. ابتدا مخزن را کلون کنید و وارد پوشه پروژه شوید:

<div dir="ltr" align="left">

```bash
git clone https://github.com/mehrshadkhv/Xylophone.git
cd Xylophone
```

</div>

۲. وابستگی‌های پروژه را دریافت کنید:

<div dir="ltr" align="left">

```bash
flutter pub get
```

</div>

۳. برنامه را روی شبیه‌ساز یا دستگاه متصل اجرا کنید:

<div dir="ltr" align="left">

```bash
flutter run
```

</div>

۴. *(اختیاری)* برای گرفتن خروجی APK اندروید:

<div dir="ltr" align="left">

```bash
flutter build apk --release
```

</div>

## مجوز (License)

این پروژه تحت مجوز MIT منتشر شده است. برای جزئیات بیشتر فایل [LICENSE](LICENSE) را ببینید.

</div>

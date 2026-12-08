# the-chess-school # ♟️ مدرسة الشطرنج (Chess School)

> تطبيق جوال عربي مفتوح المصدر للتدريب على الشطرنج وتحليل المباريات — مجاني بالكامل، بدون إعلانات، ويعمل دون اتصال.

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter)
![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart)
![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-lightgrey)
![License](https://img.shields.io/badge/License-MIT-green)
![Language](https://img.shields.io/badge/UI-العربية-success)

---

## ✨ الميزات

- 🔍 **تحليل المباريات** — تقييم كل نقلة بمحرك Stockfish محليًا مع تصنيف الجودة (مذهلة → خطأ فادح) وإظهار البديل الأفضل.
- 📖 **مستكشف الافتتاحيات** — شجرة تفاعلية من قاعدة Lichess مع اسم الافتتاحية ورمز ECO وإحصاءات النتائج.
- 🎯 **تدريب الافتتاحيات** — تدرّب من الذاكرة مع تصحيح فوري وتتبع نسبة الإتقان.
- 🧩 **ألغاز تكتيكية** — آلاف الألغاز مصنّفة حسب الصعوبة والموضوع.
- 🏁 **تدريب النهايات** — مواقف نهاية أساسية مع شرح القواعد.
- 🤖 **مدرّب ذكاء اصطناعي** — شرح عربي مبسط لأخطائك ومحادثة حول أي موقف.
- 📚 **بناء الريبيرتوار** — جهّز خططك للافتتاحيات وتدرّب عليها.
- 🔁 **تكرار متباعد** — نظام مراجعة ذكي يضمن عدم نسيان أخطائك.
- 📊 **إحصاءات متقدمة** — تتبع تطورك بدقة عبر الزمن.
- 🌙 **واجهة عربية كاملة** — تصميم RTL، وضع داكن/فاتح، وتخصيص الرقعة.
- 📴 **يعمل دون اتصال** — كل الميزات الأساسية متاحة بدون إنترنت.

---

## 🛠️ التقنيات

| المكون | التقنية |
|---|---|
| الإطار | Flutter 3.x + Dart 3.x |
| إدارة الحالة | Riverpod |
| محرك الشطرنج | Stockfish (عبر Isolate) |
| الرقعة | flutter_chess_board + chess.dart |
| التخزين | Hive + flutter_secure_storage |
| الرسوم البيانية | fl_chart |
| مصادر البيانات | Lichess API · Chess.com API |

---

## 🚀 التشغيل

```bash
# 1) استنسخ المستودع
git clone https://github.com/USERNAME/chess-school-ar.git
cd chess-school-ar

# 2) ثبّت التبعيات
flutter pub get

# 3) شغّل التطبيق
flutter run

# 4) ابنِ APK للإصدار
flutter build apk --release
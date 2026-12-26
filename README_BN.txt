IRADA Android Project — প্রাথমিক Native Android Project

এটি একটি Android Studio/Kotlin + Jetpack Compose প্রজেক্টের প্রাথমিক কাঠামো।
এটি এখনো সম্পূর্ণ অ্যাপ নয় এবং এই ZIP-এ APK তৈরি করা নেই।

বর্তমানে:
- Premium dark green Android app shell
- Dashboard ও feature navigation scaffold
- Prayer checklist-এর প্রাথমিক UI
- ভবিষ্যৎ local storage/notification/usage access-এর dependencies ও manifest permission declarations

এখনো বাস্তবায়ন বাকি:
- বাংলাদেশের জেলা/উপজেলা অনুযায়ী নির্ভুল prayer-time calculation
- scheduled prayer notifications ও reboot rescheduling
- Room database দিয়ে habits, money, notes, routines, reports, backup/restore
- Android Usage Access flow ও screen-time reporting
- PIN lock, language switching, Quran/Amal tracker
- প্রতিটি feature-এর সম্পূর্ণ কার্যকর screen ও tests

APK build:
1) GitHub-এ এই project upload করুন।
2) GitHub Actions workflow যোগ করলে cloud build করা যাবে; এই starter-এ workflow file placeholder নয়, build workflow অন্তর্ভুক্ত।
3) Actions tab থেকে build run করে app-debug.apk artifact ডাউনলোড করুন।

সতর্কতা:
- Screen Time-এর জন্য ব্যবহারকারীকে Android Settings-এ Usage Access নিজে অনুমোদন করতে হবে।
- Android 13+ এ notification permission প্রয়োজন।
- Exact alarm/background delivery Android version ও battery settings অনুযায়ী সীমিত হতে পারে।
- Google Play-তে প্রকাশের ফি আলাদা; ব্যক্তিগতভাবে APK ইনস্টল করতে Play Store লাগবে না।

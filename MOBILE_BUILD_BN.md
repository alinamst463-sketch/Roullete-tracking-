# মোবাইল দিয়ে APK Build — GitHub Actions

এই ZIP-এ `.github/workflows/build-apk.yml` যোগ করা হয়েছে। GitHub-এর cloud runner-এ APK build হবে; ফোনে Android Studio লাগবে না।

## ধাপ
1. GitHub-এ account খুলুন/লগইন করুন: https://github.com
2. **New repository** তৈরি করুন (Public বা Private)।
3. এই ZIP extract করে এর ভেতরের সব ফাইল GitHub repository-তে upload করুন। `.github` folder-টিও upload করতে হবে।
4. Repository-এর **Actions** tab খুলুন।
5. **Build Android APK** workflow নির্বাচন করে **Run workflow** চাপুন। (প্রথমবার push করলেও workflow চলবে।)
6. Build সফল হলে workflow run-এর নিচে **Artifacts** থেকে `EuropeanRouletteOCR-debug-apk` ডাউনলোড করুন।
7. ZIP extract করে `app-debug.apk` ফোনে ইনস্টল করুন। Android চাইলে “Install unknown apps” অনুমতি দিতে হবে।

## সতর্কতা
- APK build সফল হবে—এটি আগে এই পরিবেশে পরীক্ষা করা হয়নি।
- এই project-এ Screen Capture permission prompt আছে, কিন্তু অন্য অ্যাপের লাইভ ভিডিও frame পড়া ও OCR pipeline এখনো implement করা হয়নি। Manual number entry, local Room history, edit/delete এবং historical frequency ranking আছে।
- APKটি debug build; Play Store release-এর জন্য signed release build আলাদা।

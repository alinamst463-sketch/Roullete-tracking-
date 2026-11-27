# European Roulette OCR Pro — Android Studio Project

এই ZIP-টি উন্নত Android Studio সোর্স প্রজেক্ট। এটি সরাসরি ইনস্টলযোগ্য APK নয়।

## এখন যা কাজ করে
- European Roulette-এর ০–৩৬ Manual Number Entry এবং Quick Number Pad
- Room Database-এ স্থায়ী Spin History
- Spin Edit / Delete / Clear
- Last 50 / 100 / 500 স্পিনের frequency analysis
- Top 15 historical frequency ranking
- Hot / Cold number list
- Android Screen Capture permission prompt

## গুরুত্বপূর্ণ সীমাবদ্ধতা
**Live Screen OCR এখনো সম্পূর্ণ সংযুক্ত নয়।** এই সংস্করণে Android-এর screen-capture permission নেওয়ার UI আছে, কিন্তু MediaProjection frame reader এবং ML Kit OCR pipeline এখনো implement করা হয়নি। তাই অন্য অ্যাপ/ব্রাউজারের লাইভ ভিডিও থেকে স্বয়ংক্রিয় নম্বর যোগ করবে না। Camera OCR-ও এই প্রো সংস্করণে যুক্ত নয়। OCR কাজ করছে বলে দাবি করা হচ্ছে না।

Top 15 হলো অতীতের frequency ranking, পরের ১৫টি spin-এর নির্ভরযোগ্য prediction নয়। Roulette spin স্বাধীন random event।

## APK বানানোর নিয়ম
1. কম্পিউটারে Android Studio ইনস্টল করুন।
2. ZIP extract করে `EuropeanRouletteOCR_Pro` ফোল্ডার Open করুন।
3. Gradle Sync শেষ হতে দিন (ইন্টারনেট লাগবে)।
4. Android SDK 35 ইনস্টল করুন।
5. Run দিয়ে ফোনে পরীক্ষা করুন।
6. APK: Build → Build Bundle(s) / APK(s) → Build APK(s)।

প্রজেক্টটি এই পরিবেশে Android SDK/Gradle দিয়ে compile বা device-test করা হয়নি।

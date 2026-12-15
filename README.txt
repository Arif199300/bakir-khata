বাকির খাতা — এক ফোনে একজন ব্যবহারকারী

এই প্যাকেজে:
- www/index.html: বাংলা অফলাইন-সক্ষম অ্যাপের প্রাথমিক সংস্করণ
- www/sw.js ও manifest: PWA/offline cache
- capacitor.config.json ও package.json: Android wrapper
- .github/workflows/build-apk.yml: GitHub Actions-এ APK build workflow

নীতিমালা:
- কোনো অ্যাকাউন্ট/লগইন/অ্যাডমিন নেই।
- একটি ইনস্টলেশন/ফোনে একটি হিসাবের খাতা।
- PIN ঐচ্ছিক।
- কোনো ডেভেলপারের Gmail/Drive যুক্ত নেই।
- JSON backup/restore স্থানীয়ভাবে আছে।
- Google Drive বোতামটি এখন নির্দেশনামূলক; বাস্তব OAuth সংযোগ এখনো যোগ করা হয়নি।
- কোনো বিজ্ঞাপন/ট্র্যাকার নেই।

APK বানাতে:
1. ZIP Extract করুন।
2. GitHub-এ নতুন repository তৈরি করুন।
3. এই ফোল্ডারের সব ফাইল আপলোড করুন; .github ফোল্ডারটিও রাখতে হবে।
4. GitHub repository > Actions > Build Bakir Khata APK workflow > Run workflow.
5. সফল হলে workflow run-এর Artifacts থেকে bakir-khata-debug-apk.zip নামিয়ে APK extract করুন।

সীমাবদ্ধতা ও পরবর্তী কাজ:
- এটি প্রাথমিক কার্যকরী সংস্করণ; বাস্তব ব্যবসায়িক ব্যবহারের আগে Android ফোনে পূর্ণ পরীক্ষা প্রয়োজন।
- বর্তমান PIN কেবল অ্যাপ UI-তে প্রবেশ আটকায়; ডেটাবেজ ফাইলকে এনক্রিপ্ট করে না। তাই PIN-কে পূর্ণ ডেটা-এনক্রিপশন ধরে নেবেন না। পরবর্তী রিলিজে Android Keystore-ভিত্তিক এনক্রিপশন যোগ করতে হবে।
- Recovery Code সম্পূর্ণ বাদ দেওয়া হয়েছে।
- Google Drive সংযোগ, স্বয়ংক্রিয় ব্যাকআপ ও একই Google অ্যাকাউন্ট দিয়ে PIN পুনরুদ্ধার এখনো সক্রিয় নয়। এগুলোর জন্য অ্যাপের Google Cloud OAuth client configuration, Drive API, Android package/signing fingerprint, native Google Sign-In এবং এনক্রিপ্টেড ব্যাকআপ/কী-রিকভারি ব্যবস্থা তৈরি ও পরীক্ষা করতে হবে।
- বর্তমান PIN শুধু অ্যাপের পর্দা লক করে; তথ্য এখনো এনক্রিপ্ট করে না। Drive-ভিত্তিক পুনরুদ্ধার তৈরি না হওয়া পর্যন্ত গুরুত্বপূর্ণ হিসাবের জন্য PIN চালু না রাখাই নিরাপদ।
- ব্যবহারকারীর Google পাসওয়ার্ড কখনো অ্যাপের মধ্যে চাওয়া হবে না।
- debug APK পরীক্ষার জন্য; Play Store বা public distribution-এর জন্য release signing, privacy policy, data safety ও security review প্রয়োজন।


অ্যাপ পরিচিতি ও উদ্যোগের স্বীকৃতি:
- পরিকল্পনা ও উদ্যোগ: MD MEHADI HASAN ARIF
- যোগাযোগ: 01711734524
- উদ্দেশ্য: ছোট ব্যবসায়ীদের সহজে ও বিনামূল্যে দৈনন্দিন বাকি-জমার হিসাব রাখার সুযোগ করে দেওয়া।
- ঘোষণা: এই অ্যাপটি কোনো বাণিজ্যিক লাভের উদ্দেশ্যে তৈরি নয়। এটি সবার ব্যবহারের জন্য সম্পূর্ণ বিনামূল্যে।
- এই পরিচিতি অ্যাপের “অ্যাপ পরিচিতি” অংশে এবং সোর্স কোডে রাখা হয়েছে।

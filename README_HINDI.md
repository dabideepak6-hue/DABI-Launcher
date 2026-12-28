# DABI Launcher — Android Home App

यह एक शुरुआती native Android launcher project है। इसमें Futuristic Black UI, clock/date, app search और installed apps grid है।

## APK बनाना
1. ZIP Extract करें।
2. Android Studio में `DABI_Launcher` folder खोलें।
3. Gradle Sync पूरा करें।
4. Build > Build Bundle(s) / APK(s) > Build APK(s) चुनें।
5. APK `app/build/outputs/apk/debug/app-debug.apk` में मिलेगा।
6. Moto G57 में install करें।

## Default Launcher बनाना
1. Home button दबाएं या Settings खोलें।
2. Apps > Default apps > Home app (या Home app selection) पर जाएं।
3. DABI Launcher चुनें।

Moto/Android version के अनुसार Settings के नाम थोड़े अलग हो सकते हैं। वापस बदलने के लिए उसी जगह Moto Launcher चुनें।

## मौजूदा सीमाएं
- यह launcher prototype है: app drawer/search और clock/date उपलब्ध हैं।
- अभी wallpaper picker, icon packs, gesture controls, folders, widgets host customization और weather feed शामिल नहीं हैं।
- Android 11+ पर installed apps दिखाने के लिए QUERY_ALL_PACKAGES permission manifest में दी गई है; इसे केवल निजी तौर पर build/install किए गए APK में उपयोग करें।
- APK इस ZIP में prebuilt नहीं है; Android Studio से build करना होगा।

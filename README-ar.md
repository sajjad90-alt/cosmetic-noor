# كوزمتك نور (نسخة مجانية بالكامل)

صفحة واحدة (index.html) + Firebase على الخطة المجانية Spark: Firestore للبيانات والصور، وAuthentication لدخول الإدارة. لا Storage ولا بطاقة دفع.

## التشغيل (من الموبايل)
1. ارفع الملفات إلى مستودع GitHub، وفعّل GitHub Pages من الفرع main.
2. في Firebase Console أنشئ مشروعاً، وفعّل Firestore وAuthentication (Email/Password) وأضف مستخدم الإدارة.
3. من Project settings أضف تطبيق ويب، وانسخ الإعدادات إلى firebase-config.js، وضع بريد الإدارة في ADMIN_EMAILS.
4. الصق محتوى firestore.rules في Firestore > Rules (بعد تغيير البريد) واضغط Publish.
5. أضف نطاق github.io في Authentication > Settings > Authorized domains.
6. افتح الموقع > حسابي > دخول الإدارة > لوحة التحكم، عدّل واضغط "حفظ التغييرات".

## الصور
تُضغط تلقائياً وتُحفظ داخل مجموعة images في Firestore (الصورة الواحدة أقل من نحو 900 كيلوبايت). تُخزَّن على جهاز الزائر بعد أول تحميل لتقليل القراءات.

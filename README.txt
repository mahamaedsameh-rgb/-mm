ذكرياتنا | ZEKRAYATNA — موقع ويب متصل بـ Firebase
==================================================

محتويات المشروع:
- index.html           واجهة الموقع
- style.css            التصميم والحركات المتجاوبة
- app.js               تسجيل الدخول والذكريات والمجموعات
- firebase-config.js   إعدادات Firebase التي أرسلتها
- firestore.rules      قواعد حماية قاعدة البيانات
- storage.rules        قواعد حماية الصور والفيديوهات

تشغيل الموقع:
1) فك ضغط ملف ZIP.
2) افتح Firebase Console واختر مشروع elzekra.
3) من Authentication > Sign-in method فعّل Email/Password.
4) من Firestore Database أنشئ قاعدة البيانات.
5) من Storage فعّل مساحة التخزين.
6) انسخ محتوى firestore.rules إلى تبويب Firestore Rules ثم اضغط Publish.
7) انسخ محتوى storage.rules إلى تبويب Storage Rules ثم اضغط Publish.
8) شغّل الموقع من خلال خادم محلي (لا تفتح index.html مباشرة):
   - الأسهل: افتح المجلد في VS Code وثبّت إضافة Live Server ثم اضغط Go Live.
   - أو استخدم Python من داخل المجلد: python -m http.server 5500
     ثم افتح http://localhost:5500

ملاحظات:
- إعدادات Firebase الموجودة في firebase-config.js هي إعدادات Web App التي زودتني بها.
- لا تضع كلمة مرور Firebase أو Service Account داخل ملفات الواجهة.
- قواعد الخصوصية تمنع المستخدم من قراءة ذكريات الآخرين الخاصة.
- ذكريات المجتمع العامة تظهر للمستخدمين المسجلين.
- المجموعات حالياً توفر إنشاء مجموعة ورمز دعوة وانضماماً للأعضاء.
- لا توجد حالياً شاشة لعرض منشورات المجموعة أو دردشة جماعية؛ يمكن إضافتها كمرحلة تالية.
- رفع الملفات محدود بـ 20MB لكل ملف، ويقبل الصور والفيديو فقط.
- قبل الإطلاق الفعلي، اختبر قواعد Firestore وStorage من Firebase Rules Playground.

تنبيه مهم:
الـ apiKey الخاص بتطبيق Firebase Web عادةً ليس كلمة مرور، لكن يجب الاعتماد على قواعد Firebase لحماية البيانات. لا تشارك مفاتيح Service Account أو مفاتيح Admin مطلقاً.

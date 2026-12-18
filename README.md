# زين لإدارة الصيانة والمبيعات

موقع من ملف واحد (index.html) — كل المكتبات (PDF / Word / Excel / السكانر) جوّاه ومفيش حاجة بتتحمّل من النت.

## الرفع على GitHub Pages
1. ادخل github.com وسجّل دخول، ثم New repository، اكتب اسم مثل `zain` واختار Public، ثم Create repository.
2. داخل الريبو دوس Add file ← Upload files، واسحب محتويات المجلد (index.html و .nojekyll و README.md)، ثم Commit changes.
3. من Settings ← Pages: في Source اختار Deploy from a branch، والفرع main والمجلد (root)، ثم Save.
4. بعد دقيقة أو اتنين الرابط بيبقى: https://اسمك.github.io/zain/

## ملاحظات
- البيانات بتتحفظ في متصفح كل جهاز (مفيش سيرفر)، فكل جهاز له بياناته. خُد نسخة احتياطية من System بشكل دوري.
- الكاميرا (سكانر السيريال) بتشتغل لأن GitHub Pages بيستخدم https.
- لو عندك سيرفر للمزامنة (/api/state و /api/set) فعّله بإضافة السطر `<script>window.ZAIN_SYNC=true</script>` في أول index.html.

## حساب التجربة (مؤقت)
اليوزر `demo` والباسورد `demo`، بيظهروا في رسالة على شاشة الدخول. لإلغائه لاحقًا احذف الكود المحصور بين `DEMO_ACCOUNT_START` و`DEMO_ACCOUNT_END` في أول index.html.

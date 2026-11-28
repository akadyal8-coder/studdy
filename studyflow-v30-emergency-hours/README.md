# StudyFlow AI — Zero Cost Edition (20)
نسخة ثابتة لا تحتاج خادم AI أو مفتاح API أو فوترة. يستخدم مساعد الدراسة ChatGPT في نافذة منفصلة بحسابك الحالي، وفق حدود حسابك.
## النشر
فك الضغط وارفع الملفات إلى جذر مستودع GitHub عام، ثم Settings → Pages → Deploy from a branch → main → / (root). أو استخدم GitHub Actions المرفق. افتح رابط Pages في Safari ثم مشاركة → إضافة إلى الشاشة الرئيسية.
## الذكاء الاصطناعي
اختر الأداة والمادة، جهز الطلب وانسخه، افتح ChatGPT والصق الطلب وارفع PDF أو الصور هناك عند الحاجة. انسخ الرد إلى التطبيق واحفظه أو استورد JSON للأسئلة أو البطاقات. راجع الإجابات قبل الاعتماد عليها. لا يتم إرسال الملفات أو البيانات تلقائيًا. حدود ChatGPT ورفع الملفات تعتمد على حسابك.
## البيانات والاختبار
صدّر نسخة احتياطية شاملة قبل التحديث، وحافظ على عنوان الموقع نفسه. لا ترفع بياناتك الشخصية أو النسخ الاحتياطية إلى مستودع عام. اختبر المؤقت والملفات والاستيراد على الآيباد قبل الاعتماد عليه. npm test يفحص الصياغة وملفات الأيقونات فقط؛ لم يتم اختبار Safari أو ChatGPT فعليًا.

### عد صفحات PDF
من الملفات اختر المادة وتصنيف محاضرة وارفع PDF. يتطلب العد الإنترنت لتحميل PDF.js، ولا يرسل محتوى الملف إلى الخدمة. وافق على تحديث مجموع الصفحات عند الحاجة ثم أعد بناء الخطة.

## Round 22 — Smart import
In an existing campaign, open Subjects or Files and select PDFs in Smart Import. Reads first five pages locally using PDF.js CDN, counts all pages, infers metadata with rules, and previews editable results. Unknown subjects require confirmation; no OCR or AI API. Existing subject page totals increase by newly imported chapter pages; rebuild plan explicitly. Difficulty defaults to 2, exam dates remain unset. Browser and real PDF tests pending.

Round 25: select study mode in Plan, rebuild after changing mode, record pages and learning time for adaptive estimates.


## Round 26
PDF-first campaign creation without mandatory subject names. Unknown readable PDFs can be saved under an unclassified subject. Review classification before relying on the plan. Browser/iPad test pending.


## تحديث الجولة 27
ارفع محتويات هذا المجلد فوق ملفات المستودع الحالي (لا ترفع ZIP نفسه)، ثم انتظر GitHub Actions. لا تحذف بيانات Safari/الموقع. صدّر نسخة JSON احتياطية قبل التحديث.


## الإصدار 28 — التدريب داخل يوم المادة
- حل الأسئلة والتدريب ومراجعة الأخطاء تظهر ضمن يوم المادة نفسه، ولا تُنشأ أيام مستقلة للتدريب.
- وقت التدريب ومراجعة الأخطاء محسوب ضمن سقف اليوم (12 ساعة كحد أعلى).
- في شاشة تفاصيل اليوم يظهر توزيع منفصل للفهم/الصفحات، وحل الأسئلة، ومراجعة الأخطاء.
- الاختبارات: `npm test` تشمل فحص تضمين التدريب وعدم إنشاء أيام تدريب منفصلة.


### ساعات الإنقاذ (الإصدار 30)
الهدف المعتاد 12 ساعة. عند عدم كفاية الوقت، يمكن لمحرك الإنقاذ اقتراح رفع الساعات تدريجيًا حتى 16 ساعة يوميًا، ولا يتم التغيير إلا بعد موافقتك. هذا خيار طارئ وليس توصية صحية أو هدفًا يوميًا؛ حافظي على النوم والاستراحات. إذا لم تكفِ السعة القصوى فسيعرض التطبيق المحتوى المتبقي بدل إخفائه.

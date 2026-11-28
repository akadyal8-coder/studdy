
الجولة 5: لا تعدّل الخطة (S.plan) دون موافقة صريحة (ask). لا تفعّل skipWaiting تلقائيا ولا تعد تحميل الصفحة أثناء مؤقت/اختبار/بطاقات (busy()). لا تستدع today() داخل mig(). الحقول الجديدة: S.cards، S.cr، mist.{cnt,rsn,wa,exp,srcn,pg,lec,note,d,rn,ru}، att.{man,rid}، lec.u، plan.ex. حدّث snap()/newCamp/restC عند إضافة بيانات حملة جديدة.

الجولة 6A: S.rw أوزان الجاهزية العامة؛ تبويب analytics. لا تخترع تاريخ إنجاز غير محفوظ. راجع المتبقي في PROGRESS.md قبل متابعة الجولة 6.


## الجولة 27
محرك build يوزع يومًا واحدًا لمادة واحدة حسب ضغط عبء العمل/الأيام حتى الاختبار. لا تُنشئ ساعات لمادة بلا محتوى. حافظ على سقف 12 ساعة.


## الإصدار 28 — التدريب داخل يوم المادة
- حل الأسئلة والتدريب ومراجعة الأخطاء تظهر ضمن يوم المادة نفسه، ولا تُنشأ أيام مستقلة للتدريب.
- وقت التدريب ومراجعة الأخطاء محسوب ضمن سقف اليوم (12 ساعة كحد أعلى).
- في شاشة تفاصيل اليوم يظهر توزيع منفصل للفهم/الصفحات، وحل الأسئلة، ومراجعة الأخطاء.
- الاختبارات: `npm test` تشمل فحص تضمين التدريب وعدم إنشاء أيام تدريب منفصلة.


## Emergency hours behavior (v30)
Normal daily target is 12h. rescue() may compute and propose a temporary target up to 16h/day using total workload and exam deadlines; it must ask confirmation before applying and warn about fatigue/rest. Never silently overbook or claim completion if work remains.

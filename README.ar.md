[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextCollect


## الغرض

يجلب NextCollect البيانات تلقائيًا من المصادر المصرح بها وفق فترات زمنية محددة، ويسجل المشاهدات المجمعة مع معلومات مصدرها. ويدعم بناء مجموعات بيانات تاريخية موثوقة للتحليل وإعداد التقارير المتمحورة حول الإنسان، مع تقليل العمل اليدوي المتكرر.

**مصدر مصرح به ← جمع مجدول ← تحقق وتوحيد ← حفظ دون تكرار ← سجل التشغيل والمراقبة.**

## النطاق المقترح

- تحديد المصدر والموصل والجدول (فترة أو تقويم) والمنطقة الزمنية والحقول المسموح بها والوجهة والمسؤول وسياسة الاحتفاظ لكل مؤسسة.
- جلب البيانات من واجهات API أو قواعد البيانات أو الملفات المعتمدة عبر موصلات ذات إصدارات محددة وبأقل صلاحيات؛ وحفظ وقت المصدر ووقت الجمع ومعرّف المصدر ومعرّف التشغيل وإصدار المخطط.
- التحقق من السجلات وحفظ الصحيحة دون تكرار عند إعادة المحاولة؛ والاحتفاظ بلقطات تاريخية أو سجلات تزايدية وفق السياسة. تسجيل الفترات الفائتة والأخطاء ونتائج إعادة المحاولة ودعم الاستدراك المنضبط.
- عرض حالة التشغيل وآخر جمع ناجح وحداثة البيانات وإبلاغ المسؤولين عند استمرار الأعطال. عدم تضمين بيانات الاعتماد في الشفرة أو السجلات أو صادرات البيانات.

## حدود الوحدات

يتولى NextCollect مهام الجمع المجدولة ونقاط الاستئناف وتاريخ الجمع. يتولى NextIntegration الموصلات القابلة لإعادة الاستخدام؛ وNextData حوكمة البيانات المنظمة ومخططاتها؛ وNextStorage تخزين الملفات والكائنات. يتولى NextForm إدخالات النماذج البشرية وليس الاستعلام الدوري عن المصادر. يدير NextConfig إعدادات المؤسسات؛ ويمنح NextID/NextRole صلاحيات الأشخاص وهويات الخدمات؛ ويوفر NextLog/NextMonitor وNextAudit المراقبة وأدلة التدقيق المستقل.

## معايير القبول (مقترحة)

استخدام بيانات اصطناعية أو مصرح بها صراحة لإثبات الجمع في الفترات المضبوطة ودقة أوقات السجلات ومصدرها وإعادة المحاولة دون تكرار والتعافي من انقطاع المصادر والتحقق من السجلات غير الصالحة وعزلها وعزل المؤسسات والوصول المصرح به وتطبيق سياسة الاحتفاظ. مقارنة الجهد اليدوي وحداثة البيانات بخط أساس محدد مسبقًا؛ لا يعد تطوير البرمجيات وحده دليلاً على منفعة بشرية مثبتة.

- **مستودع المنتج المستقل:** [NextCollect](https://github.com/human-centered-computing/nextcollect)
- [مواصفات إطار العمل](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextCollect/README.ar.md) · [دليل إطار العمل](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.ar.md) · [تحليل NextRoadmap](https://github.com/human-centered-computing/nextroadmap/tree/main/NextCollect)
- [NextIntegration](https://github.com/human-centered-computing/nextintegration) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextStorage](https://github.com/human-centered-computing/nextstorage) · [NextConfig](https://github.com/human-centered-computing/nextconfig) · [NextID](https://github.com/human-centered-computing/nextid) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextLog](https://github.com/human-centered-computing/nextlog) · [NextMonitor](https://github.com/human-centered-computing/nextmonitor) · [NextAudit](https://github.com/human-centered-computing/nextaudit) · [NextForm](https://github.com/human-centered-computing/nextform)

**الحالة:** مساحة عمل خاصة للتوثيق والتخطيط. لا يجيز إنشاء المستودع ولا يثبت وجود خدمة جمع عاملة أو مجدول أو مصدر متصل أو مهمة دورية أو جمع بيانات إنتاجية أو نشر.

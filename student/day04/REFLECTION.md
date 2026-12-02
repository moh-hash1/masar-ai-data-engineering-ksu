# Day 4 reflection

## Question

A candidate contains 82 rows and fails validation because seven rows are invalid. What must happen before the remaining 75 rows can be approved?

## My first answer

نمنع اعتماد الـ82 صف كاملة، ثم نعزل الـ7 صفوف الخاطئة في Quarantine مع تسجيل سبب رفض كل صف. بعد ذلك ننشئ مجموعة بيانات جديدة تحتوي على الـ75 صفًا المتبقية، ونعيد فحصها باستخدام Quality Gate. إذا نجحت جميع اختبارات الجودة، نعتمدها ونستخدمها بأمان. السبب: استبعاد الصفوف الخاطئة وحده لا يضمن سلامة البيانات المتبقية، لذلك يجب إجراء Revalidation قبل اعتمادها.

## Evidence from my run

في التشغيل: المرشح المختلط 82 صفًا فشل في GX، وتم عزل 7 صفوف في الحجر مع أسباب الرفض (نسبة الرفض 7/82 = 8.54%)، ثم نجح فحص المرشح الجديد بـ75 صفًا وتم اعتماد 75 صفًا (إجمالي الأجرة 1880.60). المصدر: reports/day04_quality_latest.json وخلية Lab 06.

## What I corrected after discussion

[Add a correction if needed, keeping your first answer.]

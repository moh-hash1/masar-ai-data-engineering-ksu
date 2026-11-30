# Day 2 reflection

## Question

Silver contains 75 trips after three late arrivals. If you deliver the same late file again, should Silver contain 78 trips? Explain the key used by your pipeline.

## My first answer

No, because the system identifies each trip by trip_id, so when the same file arrives again it recognises the trips that already exist and does not add them to Silver again. I saw that Bronze rows rose from 147 to 150 when the data was sent again as a new batch, but Silver stayed at 75 trips and the fare total stayed at 1875.60 SAR.

Original (Arabic): لا، لأن النظام يميز كل رحلة باستخدام `trip_id`، فلما يوصل الملف مرة ثانية يتعرف النظام على الرحلات الموجودة مسبقًا وما يضيفها مرة ثانية إلى Silver. وشفت في النتائج أن عدد السجلات في Bronze زاد من 147 إلى 150 عند إعادة إرسال البيانات كدفعة جديدة، لكن عدد الرحلات في Silver بقي 75، ومجموع الأجرة بقي 1875.60 SAR.

## Evidence from my run

Lab 03b report reports/day02_silver.json, stage intentional_redelivery: bronze_receipts 150 (147 before), silver_rows 75; final_fare_sar 1875.60. dbt cell, phase late_replay: 75 rows, 1875.60 SAR.

## What I corrected after discussion

No correction added.

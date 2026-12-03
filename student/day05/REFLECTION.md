# Day 5 reflection

## Question

Your BI fact table has 75 rows, while the AI feature table has three. Does this show that 72 trips were lost? Explain what a row represents in each table.

## My first answer

لا، ما ضاعت أي رحلة. جدول الـBI يأخذ كل رحلة في صف مستقل، فعندنا 75 صف. أما جدول الـAI فيأخذ كل مدينة في صف واحد، ويحسب لها متوسط مدة رحلاتها السابقة، فصار 3 صفوف لأنه يتكلم عن المدن لا عن الرحلات. الفرق بسبب التلخيص، وليس لأن 72 رحلة ضاعت.

## Evidence from my run

Lab 08, reports/day05_serving_latest.json: 75 trips, 3 feature rows and 3 unobserved labels. Each city had eight eligible completed trips.

## What I corrected after discussion

No correction added.

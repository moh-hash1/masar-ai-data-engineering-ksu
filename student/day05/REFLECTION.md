# Day 5 reflection

## Question

Your BI fact table has 75 rows, while the AI feature table has three. Does this show that 72 trips were lost? Explain what a row represents in each table.

## My first answer

No. The two tables have different levels of granularity. Each row in the BI fact table represents one trip, while each row in the AI feature table summarizes trips for one city at the same decision cutoff. That is why the feature table has fewer rows. The difference does not mean that any trips were lost.

## Evidence from my run

Lab 08, reports/day05_serving_latest.json: 75 trips, 3 feature rows and 3 unobserved labels. Each city had eight eligible completed trips.

## What I corrected after discussion

[Add a correction if needed, keeping your first answer.]

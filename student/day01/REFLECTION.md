# Day 1 reflection

## Question

Bronze contains 144 trip receipt rows, but only 72 unique trip IDs. How many business trips do you have, and why should the raw receipt history be retained?

## My first answer

I have 72 trips, not 144: it is like one message that was delivered twice. We keep the records so that if any problem happens, we have a second copy.

## Evidence from my run

bronze_trip_receipts = 144 and unique_trips = 72, from the Lab 01 Bronze cell output.

## What I corrected after discussion

(Addition written with AI help; my first answer is kept above.)

The 144 rows are delivery receipts and the 72 distinct trip_id values are the business trips. Keeping both deliveries, with _batch_id and _source_file, shows what arrived and from where, and lets Silver choose one record per trip without losing the raw history.

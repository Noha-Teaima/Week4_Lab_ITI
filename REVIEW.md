# Review Notes

1. **Wrong displayed identity:** The notebook code uses `row[0]`, which is `student_id` in this CSV, so the report prints `S001` instead of `Ahmed Hassan`. This matters because the output should identify each student by name. I checked the CSV header (`student_id,name,...`) against the notebook's first-column lookup.

2. **Malformed values are silently ignored:** The notebook catches `ValueError` and continues, so text in a mark column can be dropped and the remaining marks still produce a plausible-looking average. This can hide corrupt input. I checked the exception branch: it has no warning or row rejection.

3. **Scores above 100 are accepted:** The notebook converts `105` to a float and includes it in the average, despite marks ordinarily being on a 0–100 scale. This can inflate a student's result. I checked Laila Samir's CSV row and confirmed the 105 value passes the conversion without range validation.

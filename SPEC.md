# Student Marks Report

The script reads a UTF-8 CSV with a `name` column and one or more mark columns; an optional `student_id` column is ignored. By default it reads `marks.csv` beside the current working directory, or it can read a path supplied on the command line. It prints each valid student's name, average to two decimal places, and letter grade. A blank mark is omitted from that student's average. A nonnumeric mark or a mark outside 0–100 makes that student's row invalid; the script reports the line and skips that student. A student with no marks gets `N/A` for both average and grade. An empty file or a file with no student rows prints `No student records found.`

Grade bands: A = 90 and above; B = 80 to below 90; C = 70 to below 80; D = 60 to below 70; F = below 60.

Checks:
1. Run on `marks.csv`: Ahmed Hassan should show 91.25 and A; the displayed student should be the name, not the ID.
2. Verify averages 90, 80, 70, 60, and 59.99 map to A, B, C, D, and F.
3. Salma Mostafa's blank mark is omitted: average 76.00, grade C.
4. Laila Samir's 105 mark is reported as invalid and her row is skipped; other rows still print.
5. Run with an empty CSV: it prints `No student records found.`

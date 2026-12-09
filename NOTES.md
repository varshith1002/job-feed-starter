# NOTES

- **What broke:** Fresher jobs were missing because `min_years()` picked the last number (`0-2 yrs` → 2) instead of the smallest.

- **What broke (2):** City matching and duplicate check were case-sensitive, so `Bangalore`/`Pune` mismatches and duplicate jobs were not handled.

- **What I changed:** Made `normalize_city()` case-insensitive, made `min_years()` return the smallest year, and made `dedupe()` compare normalized company/title/city.

- **What I built (Frontend):** A mobile-first fresher jobs page (`index.html`) with city filter + search box using `data/jobs.json`.

- **What I threw away:** No framework or heavy setup — kept it as one simple HTML file.
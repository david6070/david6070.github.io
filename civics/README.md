# Civics Coach

Study site for the 2025 U.S. naturalization civics test (128 questions, USCIS form M-1778, 09/25).

- Live at https://david6070.github.io/civics/
- Pick a state to see its senators, governor and capital; set an interview date to see who will be in office then.
- Study list, flashcards, practice interview (20 questions, 12 to pass; 65/20 mode), and a table of answers that change.

## Updating officeholders

All names live in the `DATA` block near the top of the `<script>` in `index.html`.
Each entry has a `from` date, so the page switches automatically when someone takes office.
Change `verified` to the date you last checked. Always confirm against
https://www.uscis.gov/citizenship/testupdates.

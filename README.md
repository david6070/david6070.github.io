# Interlinear — The Bible in Its Original Tongues

A complete, hostable interlinear Bible: the Hebrew and Aramaic Old Testament and
the Koine Greek New Testament, shown word-by-word with transliteration, English
glosses, and Strong's numbers, beside the King James Version.

- **66 books · 31,140 verses**, every verse in its original language.
- **Aramaic passages** (parts of Daniel, Ezra, Jeremiah, Genesis) are detected
  per-verse and marked as you read.
- **Click any word** in the word-by-word view for a lexicon panel: full Strong's
  definition, KJV renderings/synonyms, pronunciation, and derivation.
- Fully static — no server code, no build step, no dependencies. Just files.

## How to host it

This is a plain static site. Any of these work:

**Option 1 — Netlify / Vercel / Cloudflare Pages (easiest):**
Drag this whole folder into the dashboard, or connect a Git repo. Done.

**Option 2 — GitHub Pages:**
Push this folder to a repo, enable Pages on the branch. Done.

**Option 3 — Any web host / S3 / your own server:**
Upload the folder. Point the domain at `index.html`.

**Test locally first:**
```
cd this-folder
python3 -m http.server 8000
# open http://localhost:8000
```
Note: it must be served over HTTP (not opened as a `file://` path), because it
fetches book data from the `data/` folder.

## Structure

```
index.html          the entire app (HTML + CSS + JS, no dependencies)
data/
  manifest.json     list of books, chapter counts, Aramaic flags
  lexicon.json      Strong's lexicon (loaded once when you first click a word)
  Genesis.json      one file per book, loaded on demand
  ...
  Revelation.json
```

Each book file holds every chapter and verse; each verse carries its words
(`o` original, `t` transliteration, `g` gloss, `s` Strong's number), the KJV
English (`e`), and an Aramaic flag (`a`).

## Sources & licensing

All public domain or CC-BY-SA:

- **Westminster Leningrad Codex** — Hebrew & Aramaic Old Testament
  (OpenScriptures `morphhb`).
- **SBL Greek New Testament / MorphGNT** — Greek New Testament.
- **King James Version** — English translation (public domain).
- **Strong's Hebrew & Greek Dictionaries** — transliteration and glosses
  (OpenScriptures, CC-BY-SA).

Keep the attribution in the footer to comply with CC-BY-SA.

# Result Studio

An open-source, browser-only result sheet maker for schools, coaching centres and exam cells. Feed it a CSV of OMR or Excel responses and it produces a ranked result sheet with the answer key, marking scheme, sections and question analysis. No account, no upload, no server, no paid API.

**Live:** https://arindamsarkar.github.io/resultstudio/

## Run it

Open `index.html` in a browser. That is the whole app: one self-contained file, no build step, no dependencies, no network calls. It works offline after the first load, and you can keep a copy on a USB stick or a school PC.

To host it yourself, put `index.html` on any static host (GitHub Pages, Netlify, a school intranet folder).

## What it does

- **Import responses** from a CSV export: one row per student, one column per question. Pick which column is the roll number, which is the name, and which columns hold answers. Answers may be `A`, `a`, `(a)`, `1`, `2` and so on; blanks count as unattempted.
- **Answer key** three ways: paste a string (`ABCDA...`), paste numbered lines (`1 A`, `2 C`, ...), or fill each question by hand. A "guess key from most common answers" button is there for a first pass, and it says so.
- **Marking scheme**: marks per correct answer, negative marking per wrong answer, and different marks per section.
- **Bonus and dropped questions**: mark a question as bonus and everyone gets its marks regardless of what they answered (including the students who got it wrong, whose negative marking is removed).
- **Sections**: split the paper (for example 1-25 and 26-50) with their own marks, so you get a section-wise breakdown per student.
- **Rank list** with competition ranking (tied totals share a rank, the next rank skips) and percentile.
- **Analysis**: score distribution histogram, section averages, and a hardest-questions table ranked by how few students got each question right.
- **Exports**: sortable and searchable result table, `results.csv` download, and an A4 landscape print sheet for the notice board.
- **Sample test** built in, with its own key, so you can see the whole flow before touching real data.

## Honest limits

- It reads CSV, not `.xlsx` directly. Use "Save as CSV" from Excel or Google Sheets first.
- Everything stays in the browser tab. Reloading clears the work; download `results.csv` before you close it.
- The ranking is only as right as the key and the marking scheme you type in. It does not know your board's official evaluation rules, and it does not replace them.
- No student data leaves the machine, which also means there is no cloud backup and no multi-user editing.

## Licence

MIT.

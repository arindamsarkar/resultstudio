# Result Studio: score and verify an exam

Result Studio turns a CSV of answers into a ranked result list in your browser.
You can try it with the built-in sample and keep real student records out of bug reports.

![Rank list for the built-in synthetic exam](screenshots/rank-list.webp)

1. Import a CSV with one row per student and one column per question. Check the preview for correct roll numbers, names, and answers.
2. Set marks, penalties, sections, dropped questions, and bonuses for **this** exam. Paste the official key and confirm it.
3. Compare a couple of scores by hand before printing or downloading the rank list.
4. Keep the original responses, official answer key, and marking scheme separately. Reloading the page clears work; there is no cloud backup.

Every successful CSV import starts with a blank, unverified key and default
marking settings, even if two exams have identical columns. Changing the
answer-column mapping also clears the question-specific rules and requires
reconfirming the key. The built-in sample is the only import with a preset,
already-confirmed key. Unconfirmed exports are labelled draft.

## Local review

Open `index.html` in a browser, or serve the folder on localhost using
`python -m http.server 8080 --bind 127.0.0.1`. It runs without third-party
dependencies. Test with a synthetic CSV, for example:

```text
Roll,Name,Q1,Q2
101,Sample One,A,A
102,Sample Two,B,B
```

Load that CSV, confirm `AA`, then upload the same CSV again. The key should
be blank and any export must be marked draft. Enter and confirm `BB`.
With default scoring, roll 102 ranks first with 2; roll 101 scores −0.5.

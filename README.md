# CHSL Practice Arena

A small dark-mode SSC CHSL Tier-I practice app built with React + Vite. It has no login, backend, or database.

## Run locally

```bash
npm install
npm run dev
```

## Deploy to Vercel

1. Upload this project folder to a GitHub repository.
2. Import the repository in Vercel.
3. Framework preset: **Vite**.
4. Build command: `npm run build`.
5. Output directory: `dist`.

## Included papers

The question bank currently includes 10 unique uploaded paper files (100 questions each except the 18 Nov Shift 1 file, which has 98 question entries in its PDF text). The 13 Nov Shift 2 Hindi-named PDF was omitted because its extracted question bank duplicates the English-named 13 Nov Shift 2 file.

Questions are grouped by Tier-I sequence: Q1–25 English, Q26–50 Reasoning, Q51–75 Quantitative Aptitude, Q76–100 General Awareness.

## Extraction notes

- Questions, four options, and answer keys were extracted from the uploaded PDFs. Explanations are intentionally not included.
- Some diagram/figure-based questions in the 14 Nov and 20 Nov PDFs have visual answer options that could not be recovered from the text layer. They are marked in the app as figure-based placeholders and need manual visual import before those questions are fully usable.
- The 18 Nov Shift 1 PDF text has no entries for Q34 and Q42; the app includes the 98 questions present in its extracted text.
- The filenames for 19 Nov Shift 2 and 21 Nov Shift 3 conflict with the internal paper heading, which says 13 Nov Shift 2. The app uses the uploaded filenames for their display labels; verify these labels against the original source before relying on the date/shift metadata.
- Scoring is currently set to +2 for correct and -0.5 for incorrect. Change the constants in `src/main.jsx` if you want a different marking scheme.

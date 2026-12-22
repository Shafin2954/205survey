# ৳ BD University Student Money Personality Survey & Gamification App

A Next.js gamified survey web application for the university demography research study: **"Living Conditions, Background, and Financial Behavior of University Students in Bangladesh"**.

---

**Live:** https://money-personality-survey.netlify.app

![Two of the 18 result cards](docs/cards.webp)

## 🎯 Features

1. **Survey**: embeds the 40-item [Tally](https://tally.so) form. When it is submitted, the visitor goes to their result card.
2. **Scoring (`lib/scoring.ts`)**:
   - Averages the budgeting and online impulse-buying items.
   - People who never shop online get **The Untouchable**; people who skip too many items get **The Enigma**.
   - The other 16 types each earn points from the answers, and the highest score wins. If none reaches its minimum, budgeting and impulse scores decide between four base types.
   - Badges: Family's Safety Net 🛡️, Low-Key Secret Shopper 🤫, EMI Enthusiast 💳.
3. **Result card (`components/ResultCardCanvas.tsx`)**: drawn in the browser in English and Bangla, with download, copy and share buttons.

Answers stay in the browser tab and Tally; the site has no database. Result cards are for fun and are not research findings.

Preview any card with `/result?type=hustler` (ids are in `lib/archetypes.ts`), or a sample result with `/result?demo=1`.

---

## 🚀 Quick Start

### 1. Install Dependencies
```bash
npm install
```

### 2. Run Development Server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

### 3. Build for Production
```bash
npm run build
npm start
```

---

## ⚙️ Environment Variables (Optional)

Create a `.env.local` file:
```env
NEXT_PUBLIC_TALLY_FORM_ID=your_tally_form_id_here
```

---

## 🧪 Checks and analysis

```bash
npm test
npm run typecheck
npm run analyze-csv path/to/tally-export.csv
```

`analyze-csv` runs a Tally export through the same scoring. Exports hold people's answers, so `.csv` files are git-ignored: keep them out of the repo.

`imgs/` holds the original artwork; `public/characters/` holds the compressed copies the site serves.

---

## 📊 Calibrating Thresholds from Pilot Data

In `lib/scoring.ts`, the default scale midpoint threshold is `3.0`. Once your first 50 pilot responses arrive in Tally / Google Sheets:
1. Compute the empirical sample medians for Budgeting Score and Impulse Score.
2. Update the `budgetThreshold` and `impulseThreshold` constants in `lib/scoring.ts` to reflect the actual sample distribution!

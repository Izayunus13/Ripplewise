# Ripplewise

A budgeting app for students and young professionals. It tracks daily spending, warns you before you overspend, and predicts the date your money will run out.

**[Open the live app](https://ripplewise-lime.vercel.app/en)**

![Ripplewise landing page with Plip, the water droplet mascot](docs/screenshot.jpg)

## Features

- **Run-out date** based on your current pace, and a safe amount to spend today.
- **Early warnings** when a budget is about to overflow.
- **Savings goals**, budgets and recurring bills.
- **Plip, the AI assistant**, answers questions like "Can I afford this?".
- **23 languages**, including right-to-left layouts for Arabic and Urdu.

## How it is built

Next.js 16, React 19, strict TypeScript, Tailwind 4, Firebase (Authentication, Firestore, Cloud Functions), React Three Fiber, next-intl, Vitest and Playwright.

- **The AI never does the math.** All money calculations live in one pure TypeScript engine, [`src/engine`](src/engine), using whole minor units instead of decimals. The model calls tools that read from this engine and only phrases the answer.
- **It works without AI.** If no model is available, Plip answers from written templates.
- **Less personal data in prompts.** Emails and card-like numbers are removed from questions, and the model's tools return goal IDs instead of goal names.
- **Same rules in the browser and on the server.** The app and the Cloud Functions import the same engine.
- **170 unit tests**, plus Firestore rules tests, Playwright tests, and checks for colour contrast and missing translations.

[ARCHITECTURE.md](ARCHITECTURE.md) has the system diagram and data model. [DECISIONS.md](DECISIONS.md) explains the trade-offs.

## Run it locally

Needs Node.js 22 or newer.

```sh
npm ci
npm test
npm run dev
```

The app needs a Firebase project or the Firebase emulators. [SETUP.md](SETUP.md) covers both.

## Status

- Live on Vercel. Paid plans are not open yet, and every account starts on Free.
- Plip's replies in languages other than English are still marked for review.

## Credits

Built with Claude Code from the brief in [PROMPT.md](PROMPT.md). The landing page layout is based on an MIT-licensed template, see [CREDITS.md](CREDITS.md).

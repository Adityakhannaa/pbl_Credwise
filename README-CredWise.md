# CredWise

A browser-based credit dashboard that brings credit cards, EMIs and buy-now-pay-later balances into one view. Built as a project-based learning (PBL) assignment.

**[Live demo](https://adityakhannaa.github.io/pbl_Credwise/)**

## Features

- **Credit overview:** combined limits, outstanding balances, utilisation, EMI burden, debt-to-income ratio and cash left after EMIs.
- **Card wallet:** each card's limit, balance, due date and reward rate.
- **EMI and BNPL tracker:** recurring instalments and pay-later balances with days until the next due date.
- **Statement reader:** extracts text from PDF statements in the browser with PDF.js and summarises it with the Gemini API, falling back to a local summary if the request fails.
- **Rewards optimiser:** compares the reward rates entered for each card against estimated spending by category.
- **Charts and insights:** utilisation and per-card charts with Chart.js, upcoming due dates and generated insights.

Accounts and data are stored with Firebase Authentication and Cloud Firestore.

## Tech stack

| Technology | Used for |
|---|---|
| HTML, CSS, vanilla JavaScript | Interface and application logic |
| Firebase Authentication | Sign-up and login |
| Cloud Firestore | Per-user records |
| Chart.js | Dashboard charts |
| PDF.js | Client-side PDF text extraction |
| Google Gemini API | Statement summaries |

## Run locally

```bash
git clone https://github.com/Adityakhannaa/pbl_Credwise.git
cd pbl_Credwise
python3 -m http.server 8000
```

Open `http://localhost:8000`. To use your own backend, replace the Firebase configuration in `index.html` and `dashboard.js` and set Firestore security rules so each user can read only their own documents.

## Project structure

```text
pbl_Credwise/
├── index.html       # Login and sign-up
├── dashboard.html   # Dashboard layout
├── dashboard.js     # Data, calculations, charts and integrations
└── style.css        # Styling
```

## Limitations

This is a prototype, not a production financial service. Credit scores and insights are estimates from the data entered, not credit-bureau data or financial advice. In a production version the Gemini requests would go through a backend so that no API key is shipped to the browser.

# PACEUP — Your Personal Running Coach (Static HTML Edition)

PACEUP is a responsive, single-page running companion built with **one main `index.html` file** using plain HTML, CSS, and JavaScript. It does not require Next.js, React, Node.js, npm, a build step, or an API key for its core features.

## Features

- Personal running assessment and four-week starter training plan
- Dashboard with weekly/monthly mileage, average pace, run streak, and weekly chart
- Training plan with completion toggles
- Pace calculator with Riegel-style race-time estimates
- Manual run log with automatic pace calculation, edit, and delete
- Offline-ready rule-based running coach chat
- Performance analytics using real user-entered run data
- Recovery and wellness check-ins
- Achievement milestones and XP
- LocalStorage persistence, JSON export, and JSON import
- Responsive layout for desktop and mobile

## Project structure

```text
paceup/
├── index.html       # Entire application (HTML + CSS + JavaScript)
├── vercel.json      # Static hosting configuration
└── README.md        # Setup and deployment guide
```

## Run locally

You can simply double-click `index.html` to open it in a modern browser. For a local web server, use VS Code Live Server or run:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy to Vercel

1. Create a GitHub repository.
2. Upload `index.html`, `vercel.json`, and `README.md` to the repository root.
3. In Vercel, select **Add New → Project** and import the repository.
4. Select **Other** as the Framework Preset (or leave it as a static project if detected).
5. Leave Build Command and Output Directory empty; no build is required.
6. Click **Deploy**. Vercel will serve the root `index.html` file.

## Data and privacy

The app stores the profile, runs, training plan, recovery check-ins, and coach chat in the current browser's LocalStorage. Data is not synced between browsers or devices. Use Settings → Export backup to save a JSON copy. Clearing browser storage may remove local data.

## Notes and limitations

- The coach uses local rule-based responses. It does not call an AI model or send user data to a server.
- The training plan is a conservative general-purpose starter template, not an individualized medical or coaching prescription.
- Pace zones are not laboratory-measured training zones. Race estimates are approximate projections.
- No GPS/live tracking, Garmin/Strava import, account login, or cloud synchronization is included in this static edition.
- Stop exercising and seek medical assessment for chest pain, faintness, unusual shortness of breath, sharp pain, or other concerning symptoms.

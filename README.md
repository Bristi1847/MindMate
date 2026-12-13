# MindMate — React + Vite

A pink-themed mental wellness companion website packaged as a React application with Vite. The project preserves the complete existing MindMate experience and its browser-side interactions while providing a React entry point and Vercel-ready build configuration.

## Included features

- Mood check-in and personal journal
- Emotional companion demo and text-based emotion check
- Personalized wellness coach demo
- Sleep schedule and meditation timer
- Manual SpO₂ and heart-rate logs
- Walking and water-intake trackers
- Stress self-check and positive affirmations
- Habit tracker and weekly wellness report
- Browser-generated music soundscape and reminder controls
- Doctor appointment request form (local demo; not a confirmed booking)
- Daily goals, points and rewards
- Gratitude journal, grounding exercise and focus timer
- Wellness preferences, data export and privacy controls
- India support contacts: Tele-MANAS 14416 and emergency 112

## Requirements

- Node.js 20 LTS or newer (Node.js 18.18+ also works with this Vite version)
- npm
- VS Code (recommended)

## Run on your laptop

1. Extract `mindmate-react-vercel.zip`.
2. Open the extracted `mindmate-react` folder in VS Code.
3. Open **Terminal → New Terminal**.
4. Run:

   ```bash
   npm install
   npm run dev
   ```

5. Open the local URL printed in the terminal, usually `http://localhost:5173`.

## Create a production build

```bash
npm run build
npm run preview
```

Vite writes the production website to `dist/`.

## Deploy on Vercel

### Option A — GitHub import (recommended)

1. Create a new repository on GitHub.
2. Upload the contents of this `mindmate-react` folder to the repository root (not the ZIP file itself).
3. Sign in to Vercel and choose **Add New → Project**.
4. Import the GitHub repository.
5. Use these settings:
   - Framework preset: **Vite**
   - Build command: `npm run build`
   - Output directory: `dist`
   - Install command: `npm install`
6. Select **Deploy**. Vercel will provide a public URL after the build succeeds.

### Option B — Vercel CLI

```bash
npm install -g vercel
vercel
```

Follow the prompts. For a production deployment, run `vercel --prod`.

`vercel.json` is included with the Vite build and SPA rewrite configuration.

## Prototype and safety notes

- The companion, emotion analysis and wellness coach currently use local demo logic; no real AI provider is connected.
- Heart rate and SpO₂ readings must be entered from a suitable device. This website cannot measure them itself.
- Step counts are manually entered; automatic phone sensor integration is not enabled.
- Doctor appointment requests are saved in this browser only. They are not sent to a clinic and are not confirmed bookings.
- Data is stored locally in the browser. This prototype does not include cloud accounts or a secure backend.
- MindMate is a wellness tool, not a diagnostic or emergency medical service.

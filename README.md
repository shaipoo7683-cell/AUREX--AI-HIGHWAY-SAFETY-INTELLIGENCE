# ΛURΞX — Predictive Highway Safety Intelligence

A frontend starter for the ΛURΞX concept. It uses Next.js, TypeScript and CSS.
The current data is illustrative demo data only. No real vehicle detection,
tracking, speed estimation or risk prediction is performed yet.

## Run in VS Code

1. Install Node.js LTS from https://nodejs.org/ if it is not already installed.
2. Extract this ZIP.
3. Open the extracted `AUREX_VSCode_Starter` folder in VS Code.
4. Open Terminal → New Terminal.
5. Run:

   ```bash
   npm install
   npm run dev
   ```

6. Open http://localhost:3000

Stop the server with `Ctrl + C`.

## Included pages

- `/` — public landing page
- `/platform` — platform overview
- `/technology` — system pipeline and architecture
- `/about` — project purpose and responsible-use principles
- `/login` — demo operator entry
- `/dashboard` — central monitoring dashboard
- `/dashboard/detection`
- `/dashboard/tracking`
- `/dashboard/speed`
- `/dashboard/risk`
- `/dashboard/analytics`
- `/dashboard/events`
- `/dashboard/system`

## Important prototype labels

- Core prototype: interface / workflow concept currently represented in this frontend.
- Requires calibration: speed estimation needs camera geometry calibration.
- Requires validation: risk logic and alerts need testing against suitable data.
- Demo mode: all displayed counts, alerts and visualisations are sample values.

Do not present sample values as measured accuracy or real-world safety outcomes.

## Next development stage

Build the Python computer-vision pipeline separately, then connect it through a FastAPI
backend. Keep human review in the loop; this interface must not automatically penalise
drivers or dispatch emergency services.

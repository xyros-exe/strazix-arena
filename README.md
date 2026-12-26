# STRAZIX ARENA — Android-ready MVP

A free, mobile-first tournament management prototype for STRAZIX Esports.

## Included
- Tournament creation, editing and deletion
- Team roster registration
- Match result entry
- Automatic placement + kill-point calculation
- Leaderboard sorted by total points, then kills
- Editable scoring rules
- JSON backup and restore
- Offline caching after first successful load

## Important prototype limits
This version stores data in the browser on one device using localStorage. It has no secure admin login, shared player registration, cloud sync, live updates, anti-cheat verification, or protected room credential delivery. Do not use it as the production system for a live public tournament yet.

## Run locally
Open `index.html` in a browser. For PWA installation and offline caching, serve the folder over HTTPS (or localhost). You can use GitHub Pages for free hosting:
1. Create a GitHub repository.
2. Upload all files in this folder to the repository root.
3. Enable GitHub Pages in repository Settings → Pages.
4. Open the generated HTTPS site in Chrome on Android.
5. Chrome menu → Install app / Add to Home screen.

## Package as an Android app (free tooling)
Recommended route: Capacitor + Android Studio.
1. Install Node.js LTS and Android Studio.
2. Create a Capacitor project: `npm create @capacitor/app`
3. Copy this folder's web files into the project's `www` directory (create it if needed).
4. Configure `webDir: 'www'` in `capacitor.config.ts`.
5. From the project folder run:
   - `npm install`
   - `npm install @capacitor/android`
   - `npx cap add android`
   - `npx cap sync android`
   - `npx cap open android`
6. In Android Studio, run on a device or build an APK using Build → Build Bundle(s) / APK(s) → Build APK(s).

## Production upgrade path
For multiple devices and real tournament operations, add:
- Supabase Auth with organizer roles
- Supabase Postgres tables for tournaments, teams, players, matches and results
- Row Level Security policies
- Server-side scoring validation and audit log
- Public read-only tournament/leaderboard pages
- Admin-only result editing and room-detail access
- Realtime updates, backups and abuse reporting

## Scoring
Default placement points: 1st–12, 2nd–9, 3rd–8, 4th–7, 5th–6, 6th–5, 7th–4, 8th–3, 9th–2, 10th–1. Default kill points: 1 each. Both are configurable in Admin.

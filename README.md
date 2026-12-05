# 🛰️ Jarvis — Phone Companion (PWA)

The mobile half of my **Jarvis / Polaris** voice assistant. An installable Progressive Web App that listens, talks back and shares memory with the desktop assistant through Supabase.

## ✨ Features
* **Voice in / voice out** — Web Speech API recognition + speech synthesis, animated "orb" HUD.
* **Reminders & notes** — natural-language time parsing ("in twenty minutes", "tomorrow at 9 pm"), synced with the PC.
* **Control the PC from the phone** — commands are queued in a `commands` table; the desktop assistant picks them up and acknowledges (online dot turns green).
* **Navigation** — place search (Photon / Nominatim, by shop type and synonyms), OSRM routing, Leaflet map, hand-off to Google Maps / Waze.
* **Quick knowledge** — Wikipedia summaries, Open-Meteo weather brief.
* **Cloud brain** — a Supabase Edge Function (`ask`) answers free-form questions and returns structured actions (route, reminder, note, pc, music).
* **Diagnostics** — JS errors and spoken replies are logged to the user's own `events` table.

## 🏗️ Architecture
```
Phone (this PWA) ──► Supabase (Auth + Postgres with Row-Level Security + Edge Function)
                                   ▲
Desktop Jarvis (Python) ───────────┘   reminders · notes · commands · events
```
Every row is owned by `auth.uid()` and protected by RLS — the public *anon* key in `app.js` cannot read anybody's data without logging in.

## 🚀 Run
Static files only: serve the folder over HTTPS (GitHub Pages works) and "Add to Home Screen". To use your own backend replace `SUPABASE_URL` / `SUPABASE_ANON` in `app.js` and create the tables from the desktop project's `supabase/schema.sql`.

## 🧰 Tech
Vanilla JavaScript · Service Worker · Web Speech API · Supabase · Leaflet · OpenStreetMap / OSRM · Open-Meteo

## 👤 Author
**Mert Konyar** · [Portfolio](https://mert-portfolio.web.app/) · [GitHub](https://github.com/lThePhysicist)

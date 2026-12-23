## Hi, I'm Rounak

CSBS @ BMSIT, Bengaluru · Android, Python, Rust · I ship products end to end: Full-stack and UI/UX developer. I design interfaces and build the product behind them — mobile, web, desktop and the data layer underneath. I care about offline-first architecture, clean database isolation, and honest documentation backed by tests.

**Open to internships.** Reach me at [wicked1codes@gmail.com](mailto:wicked1codes@gmail.com).

| Project | What it does | Stack |
|---|---|---|
| [**SecureMesh**](#flagship-project-securemesh) | Offline disaster-response app with P2P sync and on-device AI | Rust · Tauri · React · libp2p · llama.cpp |
| [**SetOne**](#coming-to-google-play-setone) | Offline-first day planner with photo meal tracking (Google Play soon) | React Native · Expo · SQLite · Supabase |
| [**Forkcast**](#forkcast) | Batch expiry, FEFO issuing & ML demand forecasting for kitchens | FastAPI · scikit-learn · React · PostgreSQL |
| [**CampusCare**](#more-projects) | Campus issue reporting with college-email OTP & tested Postgres RLS | Next.js · Tailwind CSS · Supabase |

---

## Flagship project: SecureMesh

[![SecureMesh incident feed](assets/securemesh-incidents.png)](https://github.com/Rounak1codes/SecureMesh)

**Coordinates disaster response when the internet is down.** Built for single-board computers like the Raspberry Pi and NVIDIA Jetson as well as laptops. Nearby devices discover each other, sync incident reports with no server, and analyse them with an AI model running on the device.

- **Peer-to-peer sync with no server.** Each node keeps its own SQLite database and Ed25519 identity, syncing over libp2p QUIC on the local network (plus an experimental LoRa radio link for longer range).
- **Only trusted peers.** An administrator approves each node before it can sync and can revoke access later.
- **AI that stays on the device.** A local Qwen2.5 1.5B model (llama.cpp) classifies reports, and bge-small embeddings search installed field manuals. Also fine-tuned a candidate model with LoRA in PyTorch.
- **Designed for touchscreens in the field.** Every control has a 44px tap area; on 7-inch panels, navigation shifts to a side rail so the map keeps its height.
- **Honest about its limits.** The README documents what isn't done yet, including end-to-end encryption and on-board hardware testing.

Rust · Tauri 2 · React 19 · TypeScript · SQLite · libp2p · llama.cpp · PyTorch

**[View the repository →](https://github.com/Rounak1codes/SecureMesh)**

---

## Coming to Google Play: SetOne

<img src="assets/setone-today.png" alt="SetOne Today screen: water tracker with a bottle filling to 18%, drink history, and sleep check-in" width="260" align="right">

A day planner for Android and iOS that puts meals, classes, tasks, workouts and study reviews on one timeline. Photograph a meal and it estimates calories and macros for you to confirm. Co-built with a friend; I designed its "Ink & Highlighter" interface.

- **Works without a connection.** SQLite on the phone is the source of truth, so every core flow works offline and survives a restart.
- **Sync that can retry safely.** Each change and its outbox entry commit in one transaction with a stable operation ID, preventing duplicate uploads on retry.
- **A scheduler you can predict.** Flexible tasks fill gaps around fixed classes and pinned blocks in a deterministic order; anything that can't fit before its deadline explains why.
- **Fits different routines.** Students, gym-goers, athletes and professionals each start with a tailored toolset they can toggle on or off later.
- **Guided setup with a calorie plan.** Height, weight, age, activity and goal calculate editable daily calorie and macro targets for adults.
- **Bring-your-own AI.** Users pick Gemini, Grok or OpenAI with their own key stored in secure device storage; AI output is validated with Zod before saving.
- **Built for release.** Email and Google sign-in, guided onboarding, in-app account deletion, a [published privacy policy](https://rounak1codes.github.io/setone-privacy/privacy/), and automated tests for scheduling and sync rules.

React Native · Expo · TypeScript · SQLite · Zustand · Supabase (Auth, Postgres, Edge Functions) · Zod

*Private repository (`Rounak1codes/setone`) until launch.*

<br clear="right">

---

## Forkcast

[![Forkcast dashboard showing the 14-day store-room batch tray, FEFO use-first card for Pasteurized Cow Milk, stock value, expiring batches, wastage, and 60 of 60 active items forecasted](assets/forkcast-dashboard.png)](https://github.com/Rounak1codes/forkcast)

**Inventory, expiry and demand forecasting for institutional kitchens** — hostel messes, college canteens, corporate cafeterias and hospital kitchens. Replaces paper registers and spreadsheets by tracking every delivery as its own batch, guiding staff to use older stock first, and forecasting what to reorder.

- **Batch-level stock with FEFO issuing.** Each delivery records received date, expiry date, supplier, cost and storage bay. First-expired, first-out pick lists map directly to bays so older batches move before newer ones.
- **Per-item ML demand forecasting.** Produces 7- and 14-day forecasts per ingredient by comparing a 7-day baseline, Ridge regression, Random Forest and Gradient Boosting and selecting the most accurate model.
- **Reorder suggestions & menu planning.** Calculates `forecast demand × lead time + safety stock − usable stock`, groups orders by supplier with CSV export, and flags ingredient shortfalls on weekly menus.
- **Multi-tenant with tested isolation.** SQLAlchemy session events bind every query, update and delete to the signed-in user's organization (`organization_id`), backed by role-based access (administrator, kitchen manager, store staff), invite codes, audit logs and CI tests on both SQLite and PostgreSQL.
- **Built for shared kitchen tablets.** Warm, light-only interface with clear status colors for critical and near-expiry batches, Alembic migrations and Docker Compose deployment.

Python · FastAPI · SQLAlchemy · scikit-learn · pandas · React 19 · TypeScript · Tailwind CSS · Recharts · PostgreSQL · Alembic

**[View the repository →](https://github.com/Rounak1codes/forkcast)**

---

## More projects

**[CampusCare](https://campuscare-lac-two.vercel.app)**: students report campus problems with a photo and location, and staff track each one to a fix. Each college's data is private, sign-in uses a one-time code sent to the college email, and Postgres row-level security rules are tested for every role.  
<sub>Next.js 16 · React 19 · Tailwind CSS 4 · Supabase · [Live demo →](https://campuscare-lac-two.vercel.app) · *Private repository*</sub>

---

### What I work with

**UI/UX:** interface and visual design, design systems, responsive and touch-first layouts, accessibility, motion  
**Languages:** TypeScript, JavaScript, Rust, Python, SQL  
**Mobile & frontend:** React Native, Expo, React, Next.js, Vite, Tailwind CSS, Recharts  
**Backend & data:** Supabase, PostgreSQL, SQLite, FastAPI, SQLAlchemy, Alembic  
**Desktop & systems:** Tauri, libp2p  
**AI & ML:** scikit-learn, pandas, llama.cpp, PyTorch, LoRA fine-tuning, Gemini and OpenAI APIs  
**Tools:** Git, GitHub, Docker, PowerShell, Vercel

Outside code I automate repetitive tasks, generate PDF and Excel reports, and edit short-form video.

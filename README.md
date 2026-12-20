## Hi, I'm Rounak

Third-year student building full-stack products end to end: mobile, web, desktop and the data layer underneath. I like offline-first software, honest READMEs and tests that check the rules that matter, such as who can see whose data.

**Open to internships.** Reach me at [wicked1codes@gmail.com](mailto:wicked1codes@gmail.com).

| Project | What it is | Stack |
|---|---|---|
| [SecureMesh](#securemesh) | Offline disaster-response app that syncs peer-to-peer and runs AI on the device | Rust, Tauri, React, libp2p, llama.cpp |
| [SetOne](#setone) | Mobile day planner with photo-based meal tracking, heading to Google Play | React Native, Expo, SQLite, Supabase |
| [Forkcast](#forkcast) | Inventory and demand forecasting for institutional kitchens | FastAPI, scikit-learn, React, PostgreSQL |
| [CampusCare](#campuscare) | Campus issue reporting, from student photo to fixed ticket | Next.js, Supabase, Postgres row-level security |

---

### SecureMesh

[![SecureMesh incident feed](assets/securemesh-incidents.png)](https://github.com/Rounak1codes/SecureMesh)

Coordinates disaster response when the internet is down. It runs on single-board computers such as the Raspberry Pi and NVIDIA Jetson, as well as laptops. Nearby devices find each other, sync incident reports without a server, and analyse them with an AI model that runs on the device.

- **Peer-to-peer sync with no server.** Each node keeps its own SQLite database and Ed25519 identity, and syncs over libp2p QUIC on the local network. An experimental LoRa radio link reaches further.
- **Only trusted peers.** An administrator approves each node before it can sync, and can revoke it later.
- **AI that stays on the device.** A local Qwen2.5 1.5B model (llama.cpp) classifies reports, and bge-small embeddings search installed field manuals. I also fine-tuned a candidate model with LoRA in PyTorch.
- **Made for touchscreens.** Every control has a 44px tap area, and on 7-inch panels the navigation moves to a side rail so the map keeps its height.
- **Honest about its limits.** The README lists what it doesn't do yet, such as end-to-end encryption and testing on the boards themselves.

Rust · Tauri 2 · React 19 · TypeScript · SQLite · libp2p · llama.cpp · PyTorch

[Repository](https://github.com/Rounak1codes/SecureMesh)

---

### SetOne

A portrait-first Android and iOS app that puts meals, classes, tasks, workouts and study reviews on one timeline. Photograph a meal and it estimates calories and macros for you to confirm. Co-built with a friend and preparing for release on Google Play.

- **Offline first.** SQLite on the phone is the source of truth, so every core flow works without a connection and survives a restart.
- **Sync that can retry safely.** Each change and its outbox entry are written in one transaction with a stable operation ID, so a retried upload never duplicates data.
- **A scheduler you can predict.** Flexible tasks fill the gaps around fixed classes and pinned blocks in a deterministic order, and anything that can't fit before its deadline shows why.
- **Bring-your-own AI.** Users choose Gemini, Grok or OpenAI with their own key. Keys stay in the phone's secure storage, and AI output is validated with Zod before anything is saved.
- **Ready for the store.** Email and Google sign-in, in-app account deletion, a published privacy policy written for India's DPDP Act, and automated tests for the scheduling and sync rules.

React Native · Expo · TypeScript · SQLite · Zustand · Supabase (Auth, Postgres, Edge Functions) · Zod

*Private repository until launch.*

---

### Forkcast

[![Forkcast](assets/forkcast.png)](https://github.com/Rounak1codes/forkcast)

Inventory, expiry and demand-forecasting software for hostel messes, canteens, cafeterias and hospital kitchens, which often run on paper registers and lose food to expired stock.

- **Batch-level stock with FEFO picking.** Every delivery is a batch with its own expiry date and storage bay, and pick lists use the batch that expires first.
- **Forecasts that pick their own model.** For each ingredient, a baseline, Ridge regression, Random Forest and Gradient Boosting are compared, and the most accurate one produces the 7- and 14-day forecast.
- **Reorder suggestions** combine forecast demand, lead time and safety stock, grouped by supplier into exportable purchase orders.
- **Multi-tenant by design.** Every customer table carries an organization ID, and SQLAlchemy session events scope each request to the signed-in user's organization. It also has roles, invite codes and an audit log.

Python · FastAPI · SQLAlchemy · scikit-learn · pandas · React 19 · TypeScript · Tailwind CSS · PostgreSQL · Alembic

[Repository](https://github.com/Rounak1codes/forkcast)

---

### CampusCare

Students report campus problems such as broken lights, leaking taps or dead Wi-Fi with a photo and location. The college office assigns them, maintenance staff fix them, and the student sees every step on the ticket.

- **Built for any college.** Each college's data is private, and people join with their official college email and a one-time code, with no passwords.
- **Security in the database.** Access rules are enforced with Postgres row-level security and checked by a test suite that runs the schema in an in-memory Postgres for every role.
- **Phone-friendly reports.** Photos are shrunk on the phone before upload, and each ticket keeps a full history of status changes, assignments and notes.

Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · Supabase (Auth, Postgres, Storage) · Zod

[Live demo](https://campuscare-lac-two.vercel.app) · *Private repository*

---

### What I work with

**Languages:** TypeScript, JavaScript, Rust, Python, SQL  
**Mobile and frontend:** React Native, Expo, React, Next.js, Vite, Tailwind CSS  
**Backend and data:** Supabase, PostgreSQL, SQLite, FastAPI, SQLAlchemy  
**Desktop and systems:** Tauri, libp2p  
**AI and ML:** scikit-learn, pandas, llama.cpp, PyTorch, LoRA fine-tuning, Gemini and OpenAI APIs  
**Tools:** Git, GitHub, PowerShell, Vercel

Outside code I automate repetitive tasks, generate PDF and Excel reports, and edit short-form video.

## Hi, I'm Rounak

Full-stack and UI/UX developer. I design interfaces and build the product behind them: mobile, web, desktop and the data layer underneath.

**Open to internships.** Reach me at [wicked1codes@gmail.com](mailto:wicked1codes@gmail.com).

---

## Flagship project: SecureMesh

[![SecureMesh incident feed](assets/securemesh-incidents.png)](https://github.com/Rounak1codes/SecureMesh)

**Coordinates disaster response when the internet is down.** SecureMesh runs on single-board computers such as the Raspberry Pi and NVIDIA Jetson, as well as laptops. Nearby devices find each other, sync incident reports without a server, and analyse them with an AI model that runs on the device.

- **Peer-to-peer sync with no server.** Each node keeps its own SQLite database and Ed25519 identity, and syncs over libp2p QUIC on the local network. An experimental LoRa radio link reaches further.
- **Only trusted peers.** An administrator approves each node before it can sync, and can revoke it later.
- **AI that stays on the device.** A local Qwen2.5 1.5B model (llama.cpp) classifies reports, and bge-small embeddings search installed field manuals. I also fine-tuned a candidate model with LoRA in PyTorch.
- **Designed for touchscreens in the field.** Every control has a 44px tap area, and on 7-inch panels the navigation moves to a side rail so the map keeps its height.
- **Honest about its limits.** The README lists what it doesn't do yet, such as end-to-end encryption and testing on the boards themselves.

Rust · Tauri 2 · React 19 · TypeScript · SQLite · libp2p · llama.cpp · PyTorch

**[View the repository →](https://github.com/Rounak1codes/SecureMesh)**

---

## Coming to Google Play: SetOne

<img src="assets/setone-today.png" alt="SetOne Today screen: water tracker with a bottle filling to 18%, drink history, and sleep check-in" width="260" align="right">

A day planner for Android and iOS that puts meals, classes, tasks, workouts and study reviews on one timeline. Photograph a meal and it estimates calories and macros for you to confirm. Co-built with a friend, and I designed its "Ink & Highlighter" interface.

- **Works without a connection.** SQLite on the phone is the source of truth, so every core flow works offline and survives a restart.
- **Sync that can retry safely.** Each change and its outbox entry are written in one transaction with a stable operation ID, so a retried upload never duplicates data.
- **A scheduler you can predict.** Flexible tasks fill the gaps around fixed classes and pinned blocks in a deterministic order, and anything that can't fit before its deadline shows why.
- **Fits different routines.** Students, gym-goers, athletes and professionals each get their own starting set of tools, and can switch tools on or off later.
- **Short setup with a calorie plan.** For adults, height, weight, age, activity and goal become daily calorie and macro targets they can edit.
- **Bring-your-own AI.** Users choose Gemini, Grok or OpenAI with their own key. Keys stay in the phone's secure storage, and AI output is validated with Zod before anything is saved.
- **Built for release.** Email and Google sign-in, guided onboarding, in-app account deletion, a [published privacy policy](https://rounak1codes.github.io/setone-privacy/privacy/), and automated tests for the scheduling and sync rules.

React Native · Expo · TypeScript · SQLite · Zustand · Supabase (Auth, Postgres, Edge Functions) · Zod

*Private repository (`Rounak1codes/setone`) until launch.*

<br clear="right">

---

## More projects

**[Forkcast](https://github.com/Rounak1codes/forkcast)**: inventory, expiry and demand forecasting for hostel messes, canteens and hospital kitchens. Every delivery is tracked as a batch and used first-expired, first-out. For each ingredient, four models (a baseline, Ridge, Random Forest and Gradient Boosting) are compared and the most accurate one forecasts demand. Every customer's data is isolated by organization.  
<sub>FastAPI · SQLAlchemy · scikit-learn · React 19 · TypeScript · PostgreSQL</sub>

**[CampusCare](https://campuscare-lac-two.vercel.app)**: students report campus problems with a photo and location, and staff track each one to a fix. Each college's data is private, sign-in uses a one-time code sent to the college email, and Postgres row-level security rules are tested for every role.  
<sub>Next.js 16 · React 19 · Tailwind CSS 4 · Supabase · Live demo, private repository</sub>

---

### What I work with

**UI/UX:** interface and visual design, design systems, responsive and touch-first layouts, accessibility, motion  
**Languages:** TypeScript, JavaScript, Rust, Python, SQL  
**Mobile and frontend:** React Native, Expo, React, Next.js, Vite, Tailwind CSS  
**Backend and data:** Supabase, PostgreSQL, SQLite, FastAPI, SQLAlchemy  
**Desktop and systems:** Tauri, libp2p  
**AI and ML:** scikit-learn, pandas, llama.cpp, PyTorch, LoRA fine-tuning, Gemini and OpenAI APIs  
**Tools:** Git, GitHub, PowerShell, Vercel

Outside code I automate repetitive tasks, generate PDF and Excel reports, and edit short-form video.

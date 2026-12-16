## Rounak1codes

Third-year student. I build desktop apps, websites and the small tools that automate my own day.
Most of my time right now goes into **SecureMesh**, an offline-first app for disaster response, written in Rust and TypeScript.

Open to internships.

---

### SecureMesh

[![SecureMesh incident feed](assets/securemesh-incidents.png)](https://github.com/Rounak1codes/SecureMesh)

A desktop app for coordinating disaster response when the internet is down. Nearby devices find each other, sync incident reports without a server, and analyse them with an AI model that runs on the device.

- **Peer-to-peer sync with no server.** Each node keeps its own SQLite database and Ed25519 identity, and syncs over libp2p QUIC on the local network. An experimental LoRa radio link reaches further.
- **Only trusted peers.** An administrator approves each node before it can sync, and can revoke it later.
- **AI that stays on the device.** A local Qwen2.5 1.5B model (via llama.cpp) classifies reports, and bge-small embeddings search installed field manuals. I also fine-tuned a candidate model with LoRA in PyTorch.
- **Honest about its limits.** The README lists what it does not do yet, such as end-to-end encryption and hardware key protection.

Rust · Tauri 2 · React 19 · TypeScript · SQLite · libp2p · llama.cpp

[View the repository](https://github.com/Rounak1codes/SecureMesh)

---

### What I work with

**Languages:** Rust, TypeScript, JavaScript, Python  
**Frontend:** React, Vite, HTML, CSS  
**Desktop:** Tauri  
**Data and AI:** SQLite, llama.cpp, PyTorch, PEFT (LoRA fine-tuning)  
**Tools:** Git, GitHub, PowerShell, Windows

Outside code I script away repetitive tasks, generate PDF and Excel reports, and edit short-form video.

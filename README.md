## Rounak1codes

Third-year student. I build desktop apps, websites and the small tools that automate my own day.
Most of my time right now goes into **SecureMesh**, an offline-first app for disaster response, built to run on small boards like the Raspberry Pi and NVIDIA Jetson and written in Rust and TypeScript.

Open to internships.

---

### SecureMesh

[![SecureMesh incident feed](assets/securemesh-incidents.png)](https://github.com/Rounak1codes/SecureMesh)

An app for coordinating disaster response when the internet is down. It is built to run on single-board computers such as the Raspberry Pi and NVIDIA Jetson, as well as ordinary laptops. Nearby devices find each other, sync incident reports without a server, and analyse them with an AI model that runs on the device.

- **Made for touchscreens.** With a screen attached to a board, the interface is designed for fingers: every control has a 44px tap area, and on 7-inch panels the navigation moves to a side rail so the map keeps its height.

- **Peer-to-peer sync with no server.** Each node keeps its own SQLite database and Ed25519 identity, and syncs over libp2p QUIC on the local network. An experimental LoRa radio link reaches further.
- **Only trusted peers.** An administrator approves each node before it can sync, and can revoke it later.
- **AI that stays on the device.** A local Qwen2.5 1.5B model (via llama.cpp) classifies reports, and bge-small embeddings search installed field manuals. I also fine-tuned a candidate model with LoRA in PyTorch.
- **Honest about its limits.** The README lists what it does not do yet, such as end-to-end encryption, hardware key protection and testing on the boards themselves.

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

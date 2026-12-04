# Hey, I'm Sam 👋

**Math & CS @ McGill University**

Check out what I'm building! Side interests in games, fashion, and design.

---

### What I'm building

- 🔥 **[Margin](https://github.com/Pajammmy2/Cal_Hacks_Project)** · [Devpost](https://devpost.com/software/margin-q8z4sl)
  Offline wildfire-evacuation navigator for wheelchair users and older adults, built at CalHacks. An alert tells you the fire is coming; Margin tells *this* person which way to go, for their body, in a voice they can hear, with the phone offline.
  - A Python planner builds a county bundle from public data (OpenStreetMap roads, USGS elevation, LANDFIRE fuel, CAL FIRE perimeters) and runs a mobility-aware A* (per-profile speed, grade and curb rules) to score refuges and route each client. Tested on Paradise, CA: 32 refuges; the same town gives a power-chair user a 33-minute plan and a walker user 119.
  - County or nonprofit staff review the plans in a FastAPI/HTMX tool and print large-print QR cards, so a neighbour's phone can take over navigation for someone without a smartphone.
  - A native Swift/SwiftUI iOS app carries the same bundle and the same A* on-device: GPS, compass, haptics, VoiceOver, Dynamic Type, and rerouting around blocked roads or new fire in airplane mode. Say "blocked" or "fire" and it reroutes; if nothing is reachable it says shelter here, reads your coordinates and offers to call 911.
  - Every spoken sentence (about 16,000 clips) is pre-recorded with Cartesia and cached on the phone, so no line ever depends on the cloud or falls back to a robotic system voice; an overnight fuzz of ~230k utterances found no sentence without a clip. 179 Swift, 92 engine and 66 staff tests.

- 🏁 **[Notion Job Board Race Watcher](https://github.com/Pajammmy2/notion-internship-race)**
  A monitoring tool that detects new postings on a Cloudflare-cached job board and alerts across redundant channels.
  - Won a public first-to-send race against several thousand entrants.
  - The core finding was that Cloudflare's `max-age=60` plus `stale-while-revalidate=60` meant cached responses could run up to 120s stale, so polling faster couldn't help. Cache-busted query strings force origin misses and buy a ~60s head start.
  - Multithreaded with staggered workers, per-thread HTTP sessions, conditional GETs that reduce unchanged polls to ~200-byte 304s, and three independent alert paths with retry.
  - The README has a full postmortem, including the bugs I shipped and had to fix mid-race.

- 📈 **[CS2 Skins Quant Pricing Model](https://github.com/Pajammmy2/CS2_Quant)**
  Interpretable hedonic pricing model for CS2 skin listings, benchmarked against CSFloat's proprietary predictor.
  - Started as an arbitrage detector. Real transaction costs (7-day trade holds, 15% fees, non-cashable balances) ate the entire spread, so I rebuilt it as a price-explanation model instead.
  - Python pipeline across the Steam, CSFloat, and Skinport APIs with defensive parsing, exponential backoff, and Brotli decoding.
  - Decomposes price drivers (float, pattern seed, StatTrak, stickers) via regression.

- ⚙️ **MIPS Template Matcher**
  Template matching over pixel-art images, written in MIPS assembly and optimized to roughly 7x its first working version.
  - Profiled cache miss rates across varying cache sizes, block sizes, and associativity to find the access patterns driving the bottleneck.
  - Loop reordering and register hoisting, with memory layout managed by hand below the compiler.

- 🎮 **Jumpy Doodle**
  Foddian precision platformer built in Godot. Movement and knockback tuning, checkpointless progression, timer and attempt tracking, and a basic speedrun mode.

---

### Tech I use

- **Languages:** Python, Swift, Java, C, MIPS Assembly, SQL, JavaScript
- **Concepts:** concurrency, computer architecture and caching, data structures and algorithms, graph search and routing, regression and probability, HTTP semantics, accessibility (VoiceOver, Dynamic Type)
- **Tools:** Git/GitHub, Linux/bash, PostgreSQL, pandas + scikit-learn, FastAPI, SwiftUI/Xcode, Godot, Claude Code, VS Code

Currently looking for a Summer 2027 internship.

---

### Elsewhere

- 💼 [LinkedIn](https://www.linkedin.com/in/sam-knowlton-8b0b01382/)

---

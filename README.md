# Hey, I'm Sam 👋

**Math & CS @ McGill University**
Interested in systems, quantitative modelling, and anything where the interesting part is figuring out where the real bottleneck is. Side interests in games, fashion, and design.

---

### What I'm building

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

- **Languages:** Python, Java, C, MIPS Assembly, SQL, JavaScript
- **Concepts:** concurrency, computer architecture and caching, data structures and algorithms, regression and probability, HTTP semantics
- **Tools:** Git/GitHub, Linux/bash, PostgreSQL, pandas + scikit-learn, Godot, Claude Code, VS Code

Currently looking for a Summer 2027 internship in software, systems, or quantitative work.

---

### Elsewhere

- 💼 [LinkedIn](https://www.linkedin.com/in/sam-knowlton-8b0b01382/)
- 🌐 [Had To Be There live demo](https://had-to-be-there-18cd7.web.app/)

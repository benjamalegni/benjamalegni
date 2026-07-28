```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│   ██╗     ██╗   ██╗██╗  ██╗ █████╗                                           │
│   ██║     ██║   ██║██║ ██╔╝██╔══██╗                                          │
│   ██║     ██║   ██║█████╔╝ ███████║                                          │
│   ██║     ██║   ██║██╔═██╗ ██╔══██║                                          │
│   ███████╗╚██████╔╝██║  ██╗██║  ██║                                          │
│   ╚══════╝ ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝                                        │
│                                                                              │
│   Luka Benjamin Malegni                                                      │
│   Full Stack Engineer · Applied AI · Security Research · Systems             │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

```
$ whoami
```

I am a Full Stack Software Engineer specializing in applied AI and cybersecurity, based in Tandil, Argentina. I build product-grade systems end to end — from mobile and web frontends through backend APIs and infrastructure — with a gravitational pull toward AI integration, security research, and systems-level thinking.

I am currently finishing my Systems Engineering degree at UNICEN while working in Identity & Access Management at Accenture. Outside of that, I ship open-source tools, hunt vulnerabilities for fun, and study for my CCNA.

```
┌─ current ──────────────────────────────────────────────────────────────────┐
│                                                                            │
│  ROLE      Security Delivery IAM @ Accenture         Mar 2024 – present   │
│            ├─ User access migration: on-prem → centralized cloud           │
│            ├─ Managing 1700+ roles across 450+ applications                │
│            └─ SOX compliance, group policies, cloud resource mgmt          │
│                                                                            │
│  ROLE      Founding Developer @ Aplicar               2024 – present       │
│            ├─ Backend API: job scraping, LLM-powered cover letters,        │
│            │   ATS autofill via headless browser automation (Patchright)    │
│            ├─ Mobile app: React Native + Expo, swipe-to-apply UX,          │
│            │   onboarding flows, CV management                             │
│            ├─ TUI client: Go terminal interface (Bubbletea + Lipgloss)     │
│            ├─ Landing pages, waitlist funnels, architecture diagrams        │
│            ├─ Auth: Supabase (email, Google OAuth, LinkedIn OIDC)           │
│            ├─ Observability: Sentry + OpenTelemetry + Grafana + Mixpanel   │
│            └─ AI skill tooling for contributor onboarding (Claude Code)     │
│                                                                            │
│  STUDY     BSc Systems Engineering @ UNICEN           Mar 2023 – present   │
│            ├─ Intermediate title (AUDeS) target: Dec 2027                  │
│            └─ Current: Databases, Networks II, Software Quality,           │
│               Linear Algebra, Computer Architecture                        │
│                                                                            │
│  STUDY     DUIA — AI University Diploma @ UNICEN      May – Nov 2026       │
│            6 modules · 1 year · virtual synchronous                        │
│            ├─ ✔ Intro to AI: classification, clustering, planning,         │
│            │   genetic algorithms, reinforcement learning                   │
│            ├─ ✔ Machine Learning: regression, anomaly detection,           │
│            │   cross-validation, dimensionality reduction                   │
│            ├─ ▶ NLP: tokenization, embeddings, text classification,        │
│            │   syntactic/semantic analysis, LLMs, fairness                  │
│            │   └─ NVIDIA cert: Building Transformer-Based NLP Apps          │
│            ├─ ○ Neural Networks: deep learning, model design               │
│            ├─ ○ Computer Vision: image/video analysis with ML              │
│            └─ ○ Emerging Tech: feature engineering, LLM-based apps         │
│            + 2 complementary seminars                                       │
│                                                                            │
│  CERTS     ▓▓▓▓▓▓▓▓░░  CCNA (Cisco)            target Sep 2026            │
│            ▓▓▓▓▓▓░░░░  Google Project Management    in progress            │
│            ▓▓▓▓░░░░░░  Google Cybersecurity          in progress            │
│            ░░░░░░░░░░  CompTIA Security+               planned             │
│                                                                            │
│  LANGS     es ████████████ native                                          │
│            en ██████████░░ C1 Advanced (Cambridge)                         │
│            fi ██████░░░░░░ B1 (Helsinki University)                        │
│            it ████░░░░░░░░ Elemental (UNICEN)                              │
│            fr ███░░░░░░░░░ Elemental                                       │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## Projects

```
$ ls -la ~/projects/
```

### Aplicar Ecosystem — `aplic.ar`

A multi-repo platform that automates the job search and application process for the Argentine market. Users receive job cards, swipe to apply, and the system generates personalized cover letters and auto-fills ATS portals via browser automation.

```
┌─ aplicar ──────────────────────────────────────────────────────────────────┐
│                                                                            │
│  aplicar-api          Backend API: Express + TypeScript, Anthropic/GenAI   │
│                       LLMs, Patchright browser automation, SendGrid,       │
│                       Supabase auth, Sentry + OpenTelemetry + Grafana      │
│                                                                            │
│  aplicar-mobile       React Native + Expo 54, swipe-based UI,             │
│                       Zustand, TanStack Query, Skia, Maestro e2e          │
│                                                                            │
│  aplicar-tui          Terminal UI client in Go (Bubbletea + Lipgloss)     │
│                                                                            │
│  web-aplicar          Landing page: Vite + React, Framer Motion,          │
│                       Supabase waitlist with RLS                           │
│                                                                            │
│  aplicar-waitlist     Waitlist signup: React 19 + Vite + Tailwind         │
│                                                                            │
│  aplicar-diagrams     Architecture diagrams and use-case assets            │
│                                                                            │
│  aplicar-mobile-skill Claude Code skill for UX/UI contributions           │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

### Komanda — `komanda.com`

Multi-tenant SaaS for restaurant/commerce ordering. Tenant storefronts, catalog management, MercadoPago payments with multi-tenant OAuth, PostgreSQL Row Level Security for isolation, thermal receipt printing through Raspberry Pi agents, and infrastructure declared with OpenTofu.

```
┌─ komanda ──────────────────────────────────────────────────────────────────┐
│                                                                            │
│  komanda              Next.js 16, Drizzle ORM, PostgreSQL (Azure/Neon),   │
│                       MercadoPago SDK, AWS S3, Playwright e2e,            │
│                       k6 load tests, Python print service on RPi,         │
│                       OpenTofu infra-as-code, Dokploy deployment          │
│                       19 formal specs │ 5 test layers                     │
│                                                                            │
│  komanda-business     Acquisition site: Astro 7, static-first delivery    │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

### Exploitarium

Consolidated archive of 23+ public proof-of-concept vulnerability research and writeups targeting real-world software: FFmpeg, libssh2, c-ares, RustDesk, Docker, Nmap, PHP, VLC, Ghidra, 7-Zip, AnyDesk, OpenVPN, ImageMagick, Gitea, Firefox extensions, and more.

PoCs written in C, Rust, Python, JavaScript, and shell. Custom fuzzing harnesses with AI-assisted generation.

### Other Projects

```
┌─ ls ───────────────────────────────────────────────────────────────────────┐
│                                                                            │
│  financialfeeling     AI financial sentiment analysis: Next.js 15,        │
│                       Three.js, Supabase, Alpha Vantage, FinBERT          │
│                                                                            │
│  chamuyame            OCR web app: Next.js 16 + Tesseract.js              │
│                                                                            │
│  hackaton-midu        Q&A platform: React 19 + Express + Sequelize,       │
│                       Xenova Transformers for ML embeddings               │
│                                                                            │
│  codecrafters-cpp     Claude Code clone from scratch in C++23:            │
│                       FTXUI terminal UI, cpr HTTP, agent loop             │
│                                                                            │
│  ccna-prep            CCNA study platform: Astro 5 + MDX + Netlify       │
│                                                                            │
│  portfolio            malegni.com: Next.js 15 + Three.js globe +         │
│                       Anime.js, deployed on GitHub Pages                  │
│                                                                            │
│  calentrack           CalDAV calendar tracking: Python + caldav            │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## Technical Toolkit

```
$ cat /proc/stack
```

```
┌─ languages ────────────────────────────────────────────────────────────────┐
│                                                                            │
│  TypeScript    ████████████████████  primary                               │
│  Python        ██████████████░░░░░░  AI, automation, agents               │
│  Go            ████████░░░░░░░░░░░░  TUI, tooling                         │
│  C++           ██████░░░░░░░░░░░░░░  systems, algorithms                  │
│  Rust          ████░░░░░░░░░░░░░░░░  security PoCs                        │
│  SQL           ████████████░░░░░░░░  PostgreSQL, Drizzle, Sequelize       │
│  Bash          ██████░░░░░░░░░░░░░░  scripting, automation                │
│                                                                            │
├─ frontend ─────────────────────────────────────────────────────────────────┤
│                                                                            │
│  React 18/19 · React Native · Expo 54 · Next.js 15/16 · Astro 7          │
│  Vite · Tailwind CSS · Three.js / R3F · Framer Motion · Anime.js         │
│  Zustand · TanStack Query · shadcn/ui · Radix · Skia                     │
│                                                                            │
├─ backend ──────────────────────────────────────────────────────────────────┤
│                                                                            │
│  Node.js · Express · FastAPI · REST APIs · OAuth/PKCE · JWT/JOSE          │
│  Supabase · Neon · PostgreSQL · Drizzle ORM · Sequelize · SQLite          │
│  SendGrid · MercadoPago · Zod validation                                  │
│                                                                            │
├─ ai / ml ──────────────────────────────────────────────────────────────────┤
│                                                                            │
│  Anthropic SDK · Google GenAI · Ollama · LangChain · LangGraph · Groq     │
│  HuggingFace Transformers · Xenova · Replicate · Tesseract.js             │
│  scikit-learn · XGBoost · LightGBM · FinBERT · prompt engineering         │
│                                                                            │
├─ devops / infra ───────────────────────────────────────────────────────────┤
│                                                                            │
│  Docker · Docker Compose · OpenTofu · GitHub Actions · Dokploy            │
│  Vercel · Netlify · Azure · AWS S3 · Cloudflare Workers                   │
│  Sentry · OpenTelemetry · Grafana Cloud · Mixpanel                        │
│                                                                            │
├─ security / networking ────────────────────────────────────────────────────┤
│                                                                            │
│  nmap · Wireshark · Burp Suite · sqlmap · wfuzz · OWASP Top 10            │
│  Fuzzing (custom harnesses) · Vulnerability research · PoC development    │
│  TCP/IP · IPv4/IPv6 · Routing · VLANs · Cisco IOS · Playwright           │
│                                                                            │
├─ environment ──────────────────────────────────────────────────────────────┤
│                                                                            │
│  Linux (Hyprland/Wayland) · Git · Claude Code · Codex · Gemini CLI        │
│  Obsidian · Zsh · FFmpeg · Raspberry Pi · gpu-screen-recorder             │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## Find Me

```
┌─ links ────────────────────────────────────────────────────────────────────┐
│                                                                            │
│  portfolio   https://malegni.com                                           │
│  github      https://github.com/benjamalegni                              │
│  linkedin    https://linkedin.com/in/lukamalegni                          │
│  email       lukabenjaminmalegni@gmail.com                                │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

```
$ echo $LOCATION
Tandil, Buenos Aires, Argentina · UTC−3
```

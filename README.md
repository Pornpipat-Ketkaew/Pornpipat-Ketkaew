# Pornpipat Ketkaew

Computer Engineering and Digital Technology (CEDT) student at Chulalongkorn University, Bangkok.
I build software people can open and use, and take each project all the way: plan, build, test, ship.

Looking for a **software engineering internship for summer 2027**.

**[Website](https://pornpipat-ketkaew.github.io)** · **[Resume (PDF)](https://pornpipat-ketkaew.github.io/Pornpipat_Ketkaew_Resume.pdf)** · **[Email](mailto:lookmoo10850@gmail.com)**

## Projects

| Project | What it is | Built with | Tested by |
|---|---|---|---|
| **[CEDT Lost & Found](https://github.com/Pornpipat-Ketkaew/cedt-lost-found)** · [live](https://cedt-lost-found.vercel.app) | Full-stack site where CEDT students and TAs return lost items to their real owners | React, FastAPI, PostgreSQL | 50 pytest + 11 Vitest |
| **Nudgebook** · [live](https://getnudgebook.com) · private repo | Web app for small bookkeeping firms: each client gets one private link to answer transaction questions, upload documents and approve extra work, with no account | TypeScript, Hono, Cloudflare Workers + D1, React, Tailwind | 2,832 unit + API tests, 97.6% line coverage |
| **[ScamSense](https://github.com/Pornpipat-Ketkaew/scamsense)** · [live](https://scamsense-rust.vercel.app) | Thai/English scam-defense trainer: practise against an AI scammer (fictional banks only), then check suspicious messages | Next.js, TypeScript, PostgreSQL | 49 Vitest + 4 Playwright |
| **[CHIP-8 Emulator](https://github.com/Pornpipat-Ketkaew/chip8-emulator)** · [play](https://pornpipat-ketkaew.github.io/chip8-emulator/) | A 1970s computer re-created in C++, on desktop and in the browser, with a debugger | C++, SDL2, CMake, WebAssembly | 34 GoogleTest + test-suite ROMs |
| **[PlodNee ปลดหนี้](https://github.com/Pornpipat-Ketkaew/plodnee)** · [live](https://pornpipat-ketkaew.github.io/plodnee/) | Free Thai debt payoff planner; every number stays on your device | React, TypeScript, Vite | 43 Vitest + 30 Playwright |
| **[Breathe TH](https://github.com/Pornpipat-Ketkaew/Breathe-th)** · [live](https://pornpipat-ketkaew.github.io/Breathe-th/) | PM2.5, a 72-hour forecast and health advice for all 77 provinces of Thailand | JavaScript, SVG, PWA | 28 unit + 26 Playwright |
| **Mansion Bill** · private repo | Thai app that runs my family's 68-room dormitory: tenants, meter readings, billing, payments, reports | Flutter, Dart, Firebase Firestore | 17 Flutter tests |

**CEDT Lost & Found.** A claimer must prove ownership with a hidden detail only the finder knows and a private photo; contact details are shared only after the finder approves.
bcrypt, JWT, emailed sign-up codes, login rate limits, GPS stripped from photos. Deployed on Vercel, Render and Neon.

**Nudgebook.** A multi-tenant data layer rejects any query without a tenant filter, and every non-public route (85 API routes) needs a cross-tenant isolation test. Passwordless emailed sign-in, authenticator-app two-step and HMAC-signed client links. GitHub Actions with staged deploys, automatic rollback on failed health checks, and encrypted backups with a restore rehearsed on staging. Automated browser and WCAG 2.2 AA rule checks on every main-branch build. One validated sending path for all email; a redesign with an interactive product example. In production since December 2026. Private repository; code walkthrough on request.

**ScamSense.** Scoring is plain tested code, not the AI; personal data is masked before the model and an output filter removes real links, brands and phone numbers. A rules engine blended with an AI check catches 93% of scams with no false alarms on my own 112-message test set (rules only, F1 0.96; self-made, so real accuracy is lower), and CI fails if it drops. Rate limits, a daily AI budget, delete-my-data.

**CHIP-8 Emulator.** 34 of 35 instructions with COSMAC VIP, SUPER-CHIP and XO-CHIP quirk settings. The CPU core has no graphics code, so tests drive it directly.
CI on Linux, macOS and Windows with sanitizers and a 90% coverage gate; Windows releases and the web build are automatic.

**PlodNee.** Compares highest-rate-first, smallest-first and minimum-only plans and converts flat installment rates to the real rate.
No server and no account; a Content Security Policy blocks every network request. Lighthouse 99 performance, 100 accessibility.

**Breathe TH.** The Pollution Control Department's 2023 Thai AQI on 24-hour averages, the cleanest 2-hour window to go outside, a map of all 77 provinces. About 49 KB, works offline.

**Mansion Bill.** Rent is billed per tenant's check-in cycle, not the calendar month. Firestore keeps data usable offline and synced across devices; Windows first, Android supported. In daily use by the family business on 2 PCs since December 2026, and still actively developed. The repository is private because the app holds real tenant data.

Every public project has CI on every push, CodeQL scanning, a changelog and a README that explains how it works.

## Skills

| | |
|---|---|
| **Languages** | C++, Python, TypeScript, JavaScript, Rust, SQL, HTML/CSS |
| **Frameworks** | React, Next.js, Hono, Tailwind CSS, FastAPI, SQLAlchemy, SDL2 |
| **Testing** | GoogleTest, pytest, Vitest, Playwright, axe |
| **Tools & cloud** | Git, GitHub Actions, CodeQL, CMake, Emscripten, Vite, PostgreSQL, Cloudflare Workers + D1, Vercel, Render, Neon, Firebase, GitHub Pages |
| **Spoken** | Thai (native), English (TOEIC 875/990, CEFR B2; CU-TEP 91/120) |

## How I build

I use Claude Code as a pair programmer, and as a tutor when I am learning something new. I decide what to build, plan it, review what it writes and test it.

- **CEDT Lost & Found:** with Claude Code as pair programmer; I planned the features and data model, and deployed it.
- **Nudgebook:** Directed. AI agents (Claude) wrote the code, tests and CI under my direction; I wrote the brief, chose the niche, set a $10 spending limit and approval gates, chose the visual direction, and approved every merge and the launch.
- **ScamSense:** with Claude Code as pair programmer; I chose the problem, scope and safety rules, and deployed it.
- **CHIP-8 Emulator:** core typed by hand while learning, with Claude as tutor; debugger and quirk settings added with Claude.
- **PlodNee:** with Claude Code as pair programmer, on a problem I chose; I set the scope and published it.
- **Breathe TH:** with Claude Code as pair programmer, from my idea; I chose the design and published it.
- **Mansion Bill:** Claude wrote almost all of the code; I set the requirements and billing rules, tested it on Windows, set up Firebase and GitHub, and made every decision.

## Contact

[lookmoo10850@gmail.com](mailto:lookmoo10850@gmail.com) · [pornpipat-ketkaew.github.io](https://pornpipat-ketkaew.github.io)

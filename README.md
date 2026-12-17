<!--
  ============================================================
  Profile README for github.com/Hishamwalid
  ------------------------------------------------------------
  Visual system: charcoal / white / powder blue / baby pink / soft green.
  Local SVG assets live in ./assets.

  The streak card (./profile/streak.svg) is generated automatically
  by .github/workflows/streak-stats.yml — do not edit it by hand.

  To add a project: copy a "###" block under Selected Projects.
  To add a publication: use the commented template at the bottom.
  To update academic status: edit the first bullet under Current Focus.
  ============================================================
-->

<p align="center">
  <img src="./assets/header.svg" alt="Hisham Walid — Computer Science and Engineering undergraduate at BAUET, interested in cryptography, information, and algorithms" width="100%">
</p>

## Introduction

I'm **Hisham Walid**, a Computer Science and Engineering undergraduate at **Bangladesh Army University of Engineering & Technology (BAUET)**. I'm interested in cryptography, information, and algorithms, and in testing unconventional approaches against established ones — not only for theoretical improvement, but for implementation cost, resource use, and practical value.

I'm early in my degree and still exploring where to specialize. This page is a working record of what I'm building, reading, and trying to understand.

## Current Focus

- **Academic status** — Completed semester 3.1 of the bi-semester CSE program and awaiting results. Semester 3.2 is expected to begin in January 2027. <!-- update after results / when 3.2 starts -->
- **Research goal** — Gain meaningful research experience and work toward a publication before completing semester 4.2.
- **Direction** — Cryptography is my strongest current interest. My specialization is not fixed yet; I'm exploring encryption, information theory, compression, and algorithm design before committing.
- **Long-term** — Pursue an MSc abroad.
- **Approach** — Evaluate technical ideas beyond theory: implementation cost, resource requirements, limitations, and whether they offer a practical or economic advantage.

## Selected Projects

A few projects that show how I think and build. Each entry covers the problem, the approach, and what was technically interesting or practically relevant.

### VeilCal — silent emergency alerts behind a calculator

**[Hishamwalid/EmergencyShake](https://github.com/Hishamwalid/EmergencyShake)** · `Java` `Android` · 3-person team

- **Problem** — In an unsafe situation, opening an obvious SOS app can itself draw attention or escalate the threat.
- **Approach** — An Android app that behaves as a normal calculator. Behind that interface it tracks location in the background and, when triggered, sends coordinates by SMS to up to three contacts, then calls them in sequence without opening a visible screen.
- **Technical notes** — Java, Android SDK 24–34, OpenStreetMap through OSMDroid, background location, SMS and call handling.
- **Practical relevance** — A personal-safety tool whose main design constraint is concealment as much as reliability.

### Mars Horizon — a Mars outpost survival game

**[Theteamakrasia/Mars-Horizon-Junior-Astronaut-Mission-Trainer](https://github.com/Theteamakrasia/Mars-Horizon-Junior-Astronaut-Mission-Trainer)** · `TypeScript` `Vite` `Vitest` · Team Lead, NASA Space Apps Challenge 2026

- **Problem** — Keeping a crew alive on Mars is a lesson in trade-offs. The game teaches those trade-offs through play.
- **Approach** — A browser strategy game for ages ~8–16 where players run a Martian research outpost, balancing power, oxygen, water, food, and morale. There are no enemies; the constraint is the budget, and the scenarios draw on NASA open data.
- **Technical notes** — TypeScript 5.9, Vite 7.3, Vitest 3.2, continuous integration on every push, automated Vercel deployment, MIT licensed.
- **Practical relevance** — An educational game built for the 2026 NASA Space Apps Challenge to make systems thinking and resource management tangible.

### Forecast Farm — a farming game driven by real weather

**[Shabab47/CSE-3108-WebProgramming-Group-Project-Forecast-Farm](https://github.com/Shabab47/CSE-3108-WebProgramming-Group-Project-Forecast-Farm)** · `JavaScript` `node:test` · [Live](https://forecast-farm.vercel.app) · CSE-3108 group project

- **Problem** — Farming games usually invent their weather. What if the farm depended on the weather where the player actually is?
- **Approach** — A 2D browser game using the player's location and a live Open-Meteo forecast: rain waters crops, heat dries them, and frost damages them. Crops grow in real time, with 16 plots, five crops, and a pump upgrade path.
- **Technical notes** — Vanilla ES modules and plain CSS, with no framework and no runtime dependencies; a `node:test` suite; deployed on Vercel.
- **Practical relevance** — Real data changes every decision, and the farm keeps running on real time whether or not the game is open.

### BAUET Cover Generator — print-ready cover pages without the manual rebuild

**Live app: [cover-lagbe.teamtheakrasia.workers.dev](https://cover-lagbe.teamtheakrasia.workers.dev)** · `Next.js` `TypeScript` `Tailwind CSS` `Zod` · AKRASIA team

- **Problem** — Students rebuild the same formatted cover pages by hand for every assignment and lab report. It is repetitive and easy to get wrong.
- **Approach** — Fill in a form once and get an A4 PDF matched to the department's format, generated in the browser instead of through server-side Chromium.
- **Technical notes** — Next.js 14 App Router, TypeScript, Tailwind CSS, and Zod. PDF export uses SnapDOM and jsPDF client-side; content is kept in flat JSON, CSV, and HTML files rather than a database or CMS. Deployed on Cloudflare.
- **Practical relevance** — A live tool built for BAUET students, with flat-file content that keeps updates as simple as a commit.

#### More repositories

- **[Hollow_beneath](https://github.com/Hishamwalid/Hollow_beneath)** — A narrative roguelite board game set in the world of The Hollow Beneath. `TypeScript` `Phaser`
- **[Faculty Evaluation Bot](https://github.com/Hishamwalid/Faculty-evaluation)** — A bot that automates BAUET iEMS faculty evaluations, including the portal's AngularJS rendering. `Python` `Playwright`
- **[CSE-3108](https://github.com/Hishamwalid/CSE-3108)** — Web programming lab evaluations: registration form, recipe page, and a PokéAPI app. `HTML` `CSS` `JavaScript` · [Live](https://hishamwalid.github.io/CSE-3108/)
- **[Data-Structures-Algorithms](https://github.com/Hishamwalid/Data-Structures-Algorithms)** — Data structures and algorithms visualised the way I understood them. `HTML` `JavaScript`

## Research Interests

Areas I am reading about and exploring. This is not a list of active research projects.

- **Cryptography and encryption** — how encryption schemes are designed, what assumptions they rest on, and where their real costs appear. *(Strongest current interest.)*
- **Information and representation** — data compression, encoding, information theory, and entropy.
- **Algorithms and efficiency** — algorithm design and optimization, resource-aware computation, and unconventional approaches to established problems.

Across all three, I care about the same test: beyond a theoretical improvement, what does an idea cost to implement and run, where does it break, and does it offer a practical or economic advantage?

## Current Investigations

<details>
<summary>Open questions I am exploring</summary>

- Where does the practical cost of an encryption scheme actually sit — computation, memory, key management, or implementation complexity?
- When do compression and encoding methods trade theoretical optimality for speed, memory, or simplicity, and on what kind of data does that trade pay off?
- When does an unconventional algorithm become a real improvement over the established baseline once implementation overhead and resource cost are counted?

</details>

## Technical Toolkit

Only tools that appear in the projects above.

- **Languages** — `Java` `TypeScript` `JavaScript` `Python` `HTML` `CSS`
- **Frameworks & libraries** — `Phaser` `Next.js` `Tailwind CSS` `Zod`
- **Tools & platforms** — `Playwright` `Vite` `Vitest` `node:test` `Git` `GitHub Actions` `Vercel` `Cloudflare`

<p align="center"><img src="./assets/divider.svg" alt="" width="100%"></p>

## Activity

<p align="center">
  <a href="https://github.com/DenverCoder1/github-readme-streak-stats"><img src="./profile/streak.svg" alt="GitHub streak and total contributions" width="520"></a>
</p>

## Contact

- **GitHub** — [@Hishamwalid](https://github.com/Hishamwalid)
- **Email** — [hishamwalid666555@gmail.com](mailto:hishamwalid666555@gmail.com)

<p align="center">
  <img src="./assets/footer.svg" alt="Working principle: A technically interesting solution is only meaningful when it can also be practically useful." width="100%">
</p>

<!--
  ============================================================
  Research & Publications
  ------------------------------------------------------------
  Hidden while empty — do not list planned or unsubmitted work
  as a publication. When there is something to list, uncomment
  and edit this section and place it before Activity:

  ## Research & Publications

  - **Paper title** — Authors. *Venue or preprint server*, year. [PDF](url) · [Code](url) · [DOI](url)
  ============================================================
-->

<div align="center">

<a href="https://evolvingatlas.com/">
  <img src="https://evolvingatlas.com/og-image.jpg" alt="Evolving Atlas — Map how nations are born" width="100%">
</a>

# Evolving Atlas

### Map how nations are born.

**A history map maker in your browser.** Draw nations and borders, date every change, step through the years and export a map — or an animated GIF — for a class, a video or a project.

[![Website](https://img.shields.io/badge/evolvingatlas.com-live-8B5E34?style=for-the-badge&logo=googlemaps&logoColor=white)](https://evolvingatlas.com/)
[![Open the editor](https://img.shields.io/badge/Open%20the%20editor-free-2F6B4F?style=for-the-badge&logo=openstreetmap&logoColor=white)](https://evolvingatlas.com/editor)
[![Version](https://img.shields.io/badge/version-1.19.3-3C5A80?style=for-the-badge)](https://evolvingatlas.com/versions)

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![MapLibre](https://img.shields.io/badge/MapLibre-396CB2?style=flat-square&logo=maplibre&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white)

[**Website**](https://evolvingatlas.com/) · [**Editor**](https://evolvingatlas.com/editor) · [**Maps**](https://evolvingatlas.com/maps) · [**Release notes**](https://evolvingatlas.com/versions) · [**AI team**](#ai-architecture) · [**Creator's portfolio**](https://freis.evolvingatlas.com/)

</div>

---

## What is Evolving Atlas?

Evolving Atlas is a web editor for **historical and alternate-history maps**. You start from real-world geography, draw the borders yourself, assign land to peoples and nations, and give every change a date. Then you move through the years — BC included — and watch the map evolve.

Every map is **authored by its user**. Evolving Atlas does not generate maps with AI. AI is used to help *build* the product, as described in [AI architecture](#ai-architecture).

<div align="center">
  <img src="https://evolvingatlas.com/home/example-norman-conquest-1066-natural.webp" alt="The Norman conquest of 1066 in satellite mode, with painted nations and invasion arrows" width="85%">
</div>

## Example maps

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://evolvingatlas.com/home/example-roman-empire-117-blank.webp" alt="Roman Empire in 117 CE"><br>
      <b>Roman Empire · 117 CE</b>
    </td>
    <td width="50%" align="center">
      <img src="https://evolvingatlas.com/home/example-norman-conquest-1066-blank.webp" alt="Norman conquest of England, 1066"><br>
      <b>Norman conquest · 1066</b>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://evolvingatlas.com/home/example-mali-empire-1312-blank.webp" alt="Mali Empire in 1312"><br>
      <b>Mali Empire · 1312</b>
    </td>
    <td width="50%" align="center">
      <img src="https://evolvingatlas.com/home/example-swedish-empire-1721-year-1721.webp" alt="Alternate-history Swedish Empire in 1721"><br>
      <b>What if? Swedish Empire · 1721</b>
    </td>
  </tr>
</table>

## How it works

<table>
  <tr>
    <td width="33%" align="center">
      <br><h1>🗺️</h1>
      <b>1. Pick a starting map</b><br>
      <sub>A blank world, a satellite-style natural world, or a World 2026 template.</sub>
    </td>
    <td width="33%" align="center">
      <img src="https://evolvingatlas.com/home/step-new-nation.webp" alt="Creating a new nation"><br>
      <b>2. Create your nations</b><br>
      <sub>Name peoples and nations, choose their colours, and paint their land.</sub>
    </td>
    <td width="33%" align="center">
      <img src="https://evolvingatlas.com/home/step-editor-rome.webp" alt="Editing the Roman Empire across the years"><br>
      <b>3. Date every change</b><br>
      <sub>Step through the years and watch borders grow, split and fall.</sub>
    </td>
  </tr>
</table>

## Meet Gama

<div align="center">
  <img src="https://evolvingatlas.com/brand/gama-explorer-960w.webp" alt="Gama, a turtle explorer with a world map on its shell, round glasses, a red scarf and a compass" width="420">
</div>

**Gama** is the Evolving Atlas mascot: a turtle explorer who carries the world on its shell, with round glasses, a red scarf, a compass and a satchel of rolled-up maps. A slow, patient traveller suits a product about history that unfolds over centuries.

Gama turns up in the quiet corners of the site: the "page not found" screen, a maps page with nothing saved yet, and a map with no nations. The editor's tools and the maps themselves stay mascot-free.

## Features

| | Feature | What it does |
| --- | --- | --- |
| ✏️ | **Borders & territories** | Draw borders as lines or circles and fill closed land with one click. Coasts and rivers count as borders, and the sea can't be painted. |
| 🏝️ | **Group tool** | Lasso islands or scattered lands into a single territory, freehand or as a circle, with a mouse or a finger. |
| 🧩 | **Territory manager** | See the provinces of a territory in one dialog and move them in or out with a click. |
| 🕰️ | **Timeline** | Date every change and view any year, BC included. Each zone keeps its own ownership history. |
| 📍 | **Places** | Cities, capitals, ports, castles, religious sites and battles — each with its own dated record. |
| ➡️ | **Arrows & routes** | Free arrows for migrations, marches and campaigns, plus land and sea routes, with names, colours and years. |
| 🗺️ | **Base maps** | Blank mode for clean political maps, or Satellite mode for the natural world. |
| 🌐 | **World 2026 templates** | Start from today's borders, by country or by administrative division, and search for a place on the map. |
| 🖼️ | **Export** | The whole world or the current view as PNG or JPEG, with year and legend. |
| 🎞️ | **Animated GIF** | Play a map's history back as a GIF of its timeline. |
| 📱 | **Any device** | An old-atlas look with a tool rail and panels that work on desktop, tablet and phone. |

<div align="center">
  <img src="https://evolvingatlas.com/home/feature-locations-arrows-routes.webp" alt="Places, arrows and routes on an Evolving Atlas map" width="85%">
</div>

## Who it's for

- **Teachers & students** — lesson images that show expansions, conquests and reconquests, with dates.
- **Strategists** — fronts, supply routes and campaign arrows.
- **Storytellers, creators & history buffs** — maps for videos, posts, books and alternate-history scenarios.

> Alternate history is supported; fantasy worlds are not — the editor is built on real geography.

## Pricing

**Free to use.** Drawing needs no account. A free account lets you save maps and export PNG, JPEG or GIF (free GIFs: up to 15 s, 640 px wide, with a small watermark).

> Features and limits evolve with the product. The [live site](https://evolvingatlas.com/) and the [release notes](https://evolvingatlas.com/versions) are the source of truth.

## Recent milestones

| Version | Highlight |
| --- | --- |
| **1.19.x** | Click any place, route or territory in the panel to find it on the map; better tablet and phone editing |
| **1.18.0** | Password-change notices and a steadier editor start |
| **1.17.0** | Territory manager and place search on template maps |
| **1.16.2** | One Export dialog for images and GIFs; new maps start blank |
| **1.16.1** | Group tool and World 2026 templates |
| **1.15.2** | Animated GIF of a map's history |
| **1.14.0** | New old-atlas visual identity and touch-friendly tools |
| **1.13.0** | Example maps on the home page |
| **1.9.0** | Image export |
| **1.8.0** | Free arrows for migrations and campaigns |

Full changelog: [evolvingatlas.com/versions](https://evolvingatlas.com/versions)

## AI architecture

Evolving Atlas is built by **one person and a team of AI agents**. I set the direction and make the decisions; the agents, running in [Claude Code](https://claude.com/product/claude-code), help plan, build, test and review.

### The team

```mermaid
flowchart TD
    F["Fábio Reis<br/>Founder · product, decisions, release approval"]
    C["Coordinator & Architect<br/>Claude Opus · plans, delegates, diagnoses"]
    F <--> C

    C --> B
    C --> Q
    C --> P

    subgraph B["Build"]
        direction TB
        UX["UX/UI Designer"]
        FE["Frontend Developer"]
        BE["Backend & Integrations"]
        DB["Cartography & Database"]
    end

    subgraph Q["Verify"]
        direction TB
        QA["QA & Test Engineer"]
        SEC["Security Engineer"]
        REV["Code Reviewer & Release Manager"]
    end

    subgraph P["Content"]
        direction TB
        HIS["Historical & Demo"]
        MKT["Product Marketing & SEO"]
    end
```

| Who | Role | Default model |
| --- | --- | --- |
| 👤 **Fábio Reis** | Product, priorities, design and technical decisions, approval of every production release | Human |
| 🧭 **Coordinator & Architect** | Sizes each task, writes the plan, hands out the work and handles failures | Claude Opus |
| 🎨 **UX/UI Designer** | Interface, interaction and accessibility | Claude Sonnet |
| 🖥️ **Frontend Developer** | Pages, components and editor features | Claude Sonnet |
| 🔌 **Backend & Integrations** | Server logic, accounts and external services | Claude Sonnet |
| 🗺️ **Cartography & Database** | Geometry, base maps and data storage | Claude Sonnet |
| 🛡️ **Security Engineer** | Reviews sensitive changes; reports problems, never edits code | Claude Sonnet |
| 🔍 **Code Reviewer & Release Manager** | Code review, pull requests and release preparation | Claude Sonnet |
| 🧪 **QA & Test Engineer** | Tests, and exploratory checks on the test site | Claude Haiku |
| 📜 **Historical & Demo** | Example maps and historical content | Claude Haiku |
| 📣 **Product Marketing & SEO** | Positioning, site copy and search | Claude Haiku |

### How the team works

- **One coordinator.** Requirements, design and plan stay in one place, and only the coordinator delegates. Specialists get a short brief with a clear definition of done.
- **Effort follows risk.** A text fix goes straight through. A change to geometry, data or security gets a written plan and a specialist review.
- **The model fits the job.** The strongest model plans and decides, mid-size models write code, and light models take on well-bounded work.
- **Separate eyes.** QA does not edit application code, and the security agent only reviews.
- **People decide.** Unclear product or design questions come back to me, and nothing reaches production without my approval.

### Development cycle

```mermaid
flowchart TD
    I["Idea or issue"] --> PL["Size and plan<br/>Coordinator"]
    PL --> RK{"High risk?"}
    RK -- yes --> PR["Plan review"]
    PR --> BU
    RK -- no --> BU["Build<br/>specialist agents"]
    BU --> CR["Automated checks<br/>and code review"]
    CR -- fixes --> BU
    CR --> FS["Full test suite<br/>on the release candidate"]
    FS -- fixes --> BU
    FS --> TS["Test site<br/>end-to-end, accessibility, performance, QA agent"]
    TS -- fixes --> BU
    TS --> OK{"Fábio approves?"}
    OK -- not yet --> PL
    OK -- yes --> PD["Production<br/>and smoke tests"]
    PD -- feedback --> I
```

Work moves in small changes. Only a version that has passed on the test site can be released.

## Built with

| Layer | Technology |
| --- | --- |
| Frontend | React · TypeScript · React Router · Vite · SCSS |
| Maps | MapLibre GL JS · PMTiles |
| Data & auth | PostgreSQL · Supabase |
| Hosting & delivery | Cloudflare |
| Base map data | [Natural Earth](https://www.naturalearthdata.com/) · [NASA Visible Earth](https://visibleearth.nasa.gov/) |
| Testing & quality | Vitest · Playwright · axe · Lighthouse · ESLint · Prettier |
| AI development | Claude Code · Claude Opus, Sonnet and Haiku |
| Workflow | GitHub · GitHub Actions |

This is a high-level overview, not the production architecture. More in the [engineering notes](docs/engineering.md).

## The builder

**Fábio Reis — Founder & Builder**

I lead the product direction and development of Evolving Atlas: product planning, technical decisions, full-stack development, deployment and AI-assisted engineering workflows.

- Web application architecture and maintainability
- Geospatial and time-dependent data modelling
- Interactive map UX and visualisation
- Security, reliability and iterative delivery
- Design and direction of the AI agent team

## About this repository

This is a **public showcase**, not the application's source repository. The Evolving Atlas source code is maintained privately, and this repository contains no production configuration, credentials, private architecture details or proprietary code. Images are served from the live site, so they stay in sync with production.

## Contact

[![Portfolio](https://img.shields.io/badge/Portfolio-freis.evolvingatlas.com-8B5E34?style=flat-square)](https://freis.evolvingatlas.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-fabiodcreis-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fabiodcreis/)
[![GitHub](https://img.shields.io/badge/GitHub-fabiodcreis-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/fabiodcreis)
[![Email](https://img.shields.io/badge/Email-info%40evolvingatlas.com-2F6B4F?style=flat-square&logo=maildotru&logoColor=white)](mailto:info@evolvingatlas.com)

---

<div align="center"><sub>© Fábio Reis · Evolving Atlas is an independently developed product.</sub></div>

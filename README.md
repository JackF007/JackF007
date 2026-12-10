<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img src="assets/banner-light.svg" width="100%" alt="A terminal in a forest at night: ./trail --start prints Giacomo Ferlaino, IT Project Manager, Founder &amp; Engineer, Paris, open-source contributor">
  </picture>
</p>

<p align="center">
  <a href="https://www.giacomoferlaino.com/en/"><img src="https://img.shields.io/badge/website-giacomoferlaino.com-111111?style=flat-square&logo=safari&logoColor=white" alt="Website"></a>
  <a href="https://www.linkedin.com/in/giacomo-ferlaino/"><img src="https://img.shields.io/badge/LinkedIn-Giacomo%20Ferlaino-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://x.com/GFerlaino_"><img src="https://img.shields.io/badge/X-@GFerlaino__-000000?style=flat-square&logo=x&logoColor=white" alt="X"></a>
  <a href="mailto:contact@giacomoferlaino.com"><img src="https://img.shields.io/badge/email-contact@giacomoferlaino.com-111111?style=flat-square&logo=maildotru&logoColor=white" alt="Email"></a>
  <a href="https://cal.com/giaco-ferla"><img src="https://img.shields.io/badge/book%20a%20call-cal.com-111111?style=flat-square&logo=googlecalendar&logoColor=white" alt="Book a call"></a>
</p>

<p align="center">
  <code>$ trail --map</code><br><br>
  <a href="#start">🌲 start</a> ──▶
  <a href="#camp">🏕️ camp</a> ──▶
  <a href="#shared-trails">🤝 shared trails</a> ──▶
  <a href="#journey">🧭 journey</a> ──▶
  <a href="#backpack">🎒 backpack</a> ──▶
  <a href="#lookout">🔭 lookout</a>
</p>

---

<a id="start"></a>

## 🌲 Start · about me

```ts
// ~/forest/start/about.ts
const giacomo = {
  role: ["IT Project Manager", "Founder & Engineer"],
  focus: ["digital transformation", "ITSM / ITIL", "cloud & ops"],
  appliedAI: ["LLMs", "AI agents", "RAG & semantic search", "local models"],
  basedIn: "Paris, France",
  shipping: "software from the idea to production, since 2017",
  previously: "Co-founder & CTO @ Registered",
  building: ["Scripta", "TaBello"],          // agentic AI · open source
  contributesTo: ["open-source tools", "DoveVannoINostriSoldi"],  // owned by others
  speaks: ["it", "fr", "en", "es"],
} as const;
```

I work between the people who ask for software and the people who build it. I co-founded **[Registered](https://registered.store)**, an e-commerce marketplace for sport and performing-arts organizers, and was its CTO all the way to the Culttech accelerator in Vienna; along the way I worked as an independent consultant and IT project manager for SMEs and startups. Today I build generative and agentic AI apps (LLM integration, AI agents, RAG, models running locally) and my own open-source tools, and I contribute to open-source tools and projects maintained by others.

> My full CV is a 3D forest you can walk through: **[giacomoferlaino.com](https://www.giacomoferlaino.com/en/)** · or the [classic CV](https://www.giacomoferlaino.com/en/cv)

<a id="camp"></a>

## 🏕️ Camp · my projects

```console
$ ls ~/projects
taBello/   scripta/   giacomoferlaino.com/   demopen/
```

<table>
<tr>
<td>

**📂 [taBello/](https://github.com/JackF007/taBello)** · turn any recording into guitar, bass and ukulele tabs · `[LIVE · BETA]`  
Creator · 2025 -  
A free, open-source desktop app I built for my own guitar, powered by AI models that run locally: no cloud, no account, no data upload. It isolates the instrument from a band recording (Demucs), detects the notes (basic-pitch), follows the hand in videos (MediaPipe) and writes notation plus tablature with chords, techniques and tempo changes. Playback, loop and slow-down, export to Guitar Pro and MIDI.  
`TypeScript` `React` `Electron` `TensorFlow.js` `ONNX Runtime` `Demucs` `basic-pitch` `MediaPipe` `FFmpeg`  
[Source code](https://github.com/JackF007/taBello) · GPL-3.0

</td>
</tr>
<tr>
<td>

**📂 scripta/** · agentic AI coaching in your pocket · `[IN PROGRESS]`  
Concept &amp; development · 2026 -  
An agentic AI mobile app for writing, personal growth and conversational coaching. I designed the agent architecture, integrated LLMs via Groq, containerised the back-end and set up in-app monetisation.  
`TypeScript` `Python` `Vercel AI SDK` `Groq` `PostgreSQL` `RevenueCat` `Hetzner` `Cloudflare` `Docker`

</td>
</tr>
<tr>
<td>

**📂 [giacomoferlaino.com/](https://www.giacomoferlaino.com/en/)** · my CV as a 3D forest · `[LIVE]`  
Concept, writing &amp; development · 2026 -  
A narrative CV and portfolio in three languages (EN, FR, IT): a path through a 3D forest where every stop holds a chapter of my journey, with ambient sound, a 2D fallback and a chess board where you can play against an easy version of me. Designed, written and built by me.  
`TypeScript` `Three.js` `Vite` `Web Audio` `Cloudflare`

</td>
</tr>
<tr>
<td>

**📂 demopen/** · public-administration services as a social network · `[NEVER LAUNCHED]`  
Founder &amp; project manager · 2018  
A social network to access Italian public administration services, before the official IO app existed: news, investment calls, public competitions by field, downloadable documents and open data. Finished, never reached the market.  
`Java` `Android` `PHP` `JavaScript` `AWS`  
[Android app](https://github.com/JackF007/demOpen_Android) · [Back-end](https://github.com/JackF007/dmeOpen_PHP)

</td>
</tr>
</table>

<a id="shared-trails"></a>

## 🤝 Shared trails · open-source contributions

I contribute to open-source tools and projects **owned and maintained by others**. A few of them:

```console
$ gh search prs --author=JackF007 --merged
✔ #768  Italian-Builders-Org/DoveVannoINostriSoldi
        fix(siope): headline without the partial month, consolidated totals side by side
```

| Project | Owner | My contribution |
| --- | --- | --- |
| **[DoveVannoINostriSoldi](https://github.com/Italian-Builders-Org/DoveVannoINostriSoldi)** | [Italian Builders](https://github.com/Italian-Builders-Org) | Civic open-source atlas of Italian public spending, from official sources. [PR #768](https://github.com/Italian-Builders-Org/DoveVannoINostriSoldi/pull/768) (merged): SIOPE headline without the partial month, with consolidated totals side by side. |
| **[AlboPOP](https://albopop.it/)** | AlboPOP community | Open-source civic project that turns municipal notice boards into RSS feeds and Telegram channels. I deployed and launched its automatic Telegram publishing in 6+ municipalities in Calabria (Terranova da Sibari, Tarsia, Platania, Spezzano Albanese and others) and I'm [credited](https://albopop.it/comune/terranovadasibari/) as the author of their pages. `RSS` `IFTTT` `Telegram Bot` |

<a id="journey"></a>

## 🧭 Journey · work

<p align="center">
  <img src="assets/journey.svg" width="100%" alt="My career as a colored git graph. Career lane: 2017 Alteredu, Digital PM; 2019 Servizi s.t., IT PM and L2 support; 2020 co-founded Registered as CTO; 2026 Registered closed; 2026 Scripta, in progress. Freelance lane, 2020 to 2025: Labconsulenze, APL System, DenunciaOnline. Side projects and open source lane: 2018 Demopen (mine) and AlboPOP (contribution), 2025 TaBello (mine), 2026 DoveVannoINostriSoldi PR #768 (contribution).">
</p>

<p align="center"><sub>🟢 career · 🔵 freelance · 🟣 side projects &amp; open source</sub></p>

<table>
<tr>
<td>

🟢 **[Registered](https://registered.store)** · e-commerce marketplace for sport and performing-arts organizers  
<img src="https://img.shields.io/badge/Co--founder%20%26%20CTO-Mar%202020%20%E2%86%92%20Jun%202026-3fb950?style=flat-square&labelColor=0d1117" alt="Co-founder &amp; CTO · Mar 2020 → Jun 2026"> <img src="https://img.shields.io/badge/closed-6e7681?style=flat-square" alt="closed"> · Rome, remote

- Led the initial migration to **AWS** (cost optimisation, high availability) and ran the cloud infrastructure, while leading platform development with 3 external developers.
- Ran registrations for nearly 50 national and international events (sport and dance), including Hip Hop International Italy and Switzerland: tens of thousands of online registrations and about **€500k** in payments processed.
- Grew the business offer to 15 client organizations; handled client and investor relations up to incubation by the Culttech accelerator in Vienna.
- **[registered.store](https://registered.store)**: multilingual web app (IT, EN, FR, DE) with a shop for every organizer, group registrations and Stripe payments.

`AWS` `Stripe` `Vue.js` `Laravel` `MySQL` `Redis`

</td>
</tr>
<tr>
<td>

🔵 **Independent IT consultant** · development, integrations and technical consulting for SMEs and startups  
<img src="https://img.shields.io/badge/Freelance-Oct%202020%20%E2%86%92%20Nov%202025-58a6ff?style=flat-square&labelColor=0d1117" alt="Freelance · Oct 2020 → Nov 2025"> · Italy and remote

- **[APL System](https://www.aplsystem.it/)** (2022-2025) · analyst developer, first as an intern then in an ongoing collaboration, for a software house with 40+ client companies: built from scratch *Contratti APL*, the in-house CRM for e-invoices and contracts; integrated bulk invoice sending with the FTPA TosNet REST APIs; administered about 15 VMware ESXi virtual machines, in-house and at clients' sites; coordinated the new company website with the CFweb agency.  
  `Visual FoxPro 9` `SQL Server` `JavaScript` `REST API` `XML` `VMware ESXi` `WordPress`
- **[DenunciaOnline](https://www.denunciaonline.eu/)** (2024) · back-end developer: APIs, webhooks, Slack and Calendly integrations.  
  `JavaScript` `React` `REST API` `JSON` `Bitbucket`
- **[Labconsulenze](https://www.labconsulenze.it/)** (2020-2022) · ran the whole office processing and verifying traffic-violation reports (Highway Code) for municipal police: prepared the print and mailing data flows, checked the files and handled the electronic submissions. Also the technical contact for municipal police departments: requirements gathering, technical advice and officer training.  
  `data flows` `file validation` `electronic submission`
- **Client websites**: [rosaneldeserto.it](https://rosaneldeserto.it/) (Flazio), [boskiebowloskie.com](https://boskiebowloskie.com/) (Webflow).

</td>
</tr>
<tr>
<td>

🟢 **[Servizi s.t.](https://www.servizist.it/)** · ITSM for a transport company in South Tyrol  
<img src="https://img.shields.io/badge/IT%20PM%20%26%20L2%20support-Jan%202019%20%E2%86%92%20Mar%202020-3fb950?style=flat-square&labelColor=0d1117" alt="IT PM &amp; L2 support · Jan 2019 → Mar 2020"> · Bolzano  


- Deployed CMDBuild (open-source CMDB and ITSM platform) for a transport company in South Tyrol: CI modelling, configuration and go-live.
- Modelled and digitised the ITIL incident, problem and request-fulfilment processes, together with management.
- Trained about 20 support staff on the tool and the new processes; ran daily operations and level-2 escalations (about ten tickets a day from go-live).

`CMDBuild` `CMDB` `ITSM` `ITIL`

</td>
</tr>
<tr>
<td>

🟢 **[Alteredu](https://www.alteredu.it/)** · certified online learning platform · the trailhead  
<img src="https://img.shields.io/badge/Digital%20Project%20Manager-Sep%202017%20%E2%86%92%20Dec%202018-3fb950?style=flat-square&labelColor=0d1117" alt="Digital Project Manager · Sep 2017 → Dec 2018"> · Rende · early employee

- Led the development of Demopen, coordinating a remote outsourced team of 5 mobile developers.
- Deployed and launched AlboPOP's automatic Telegram publishing of official notices in 6+ municipalities.
- Improved the product (website, online courses) together with the lead developer.

`WordPress` `WooCommerce` `RSS` `IFTTT` `Telegram Bot`

</td>
</tr>
</table>

<a id="backpack"></a>

## 🎒 Backpack · tech stack

```console
$ cat ~/backpack.json
```

```json
{
  "languages": ["TypeScript", "JavaScript", "PHP", "Python", "Java", "SQL", "PowerShell"],
  "frontend":  ["React", "Vue.js", "Three.js", "Tailwind CSS", "Vite", "HTML/CSS"],
  "backend":   ["Laravel", "Node.js", "Electron", "PostgreSQL", "MySQL", "SQL Server",
                "Redis", "NoSQL", "REST APIs", "webhooks", "application architecture"],
  "ai":        ["generative & agentic AI", "LLM integration", "RAG", "semantic search",
                "local models", "Groq", "TensorFlow.js", "ONNX Runtime", "Demucs",
                "basic-pitch", "MediaPipe"],
  "cloud":     ["AWS", "IAM", "Cloudflare", "Hetzner", "Docker", "CI/CD", "Git"],
  "sysadmin":  ["Linux", "Windows Server", "VMware ESXi", "Active Directory",
                "Microsoft 365", "Plesk", "systems & networks"],
  "delivery":  ["IT project management", "ITSM / ITIL", "CMDBuild", "Agile",
                "digital transformation", "requirements & user stories", "L2 support"],
  "product":   ["product design", "roadmap & prioritisation", "MVP", "e-commerce",
                "online payments", "subscriptions & in-app", "Stripe", "RevenueCat"],
  "learning":  ["Kubernetes"]
}
```

<details>
<summary><code>$ ls -la ~/archive</code> · older and smaller repositories</summary>

<br>

| Repository | What |
| --- | --- |
| [ecommerce_crud_app](https://github.com/JackF007/ecommerce_crud_app) | Laravel CRUD API for an e-commerce product catalog, with Eloquent factories. |
| [Gestione_Palestra_Battle_CADMO](https://github.com/JackF007/Gestione_Palestra_Battle_CADMO) | Gym management web app: members, slot bookings, back-office. Plain PHP and MySQL. |
| [MasterZ-Giaco-Ferlaz-Token](https://github.com/JackF007/MasterZ-Giaco-Ferlaz-Token) | Solana experiments in TypeScript: SPL token mint and transfers, NFT minting, airdrops, Jupiter swaps. |
| [demOpen_Android](https://github.com/JackF007/demOpen_Android) · [dmeOpen_PHP](https://github.com/JackF007/dmeOpen_PHP) | Demopen's Android app and PHP back-end (2018). |

</details>

<a id="lookout"></a>

## 🔭 Lookout · contact

```console
$ exit
logout: the trail ends here, the conversation doesn't.
```

<p align="center">
  For a project, a role or a question:<br>
  <a href="https://www.giacomoferlaino.com/en/"><strong>giacomoferlaino.com</strong></a> ·
  <a href="https://cal.com/giaco-ferla">book a call</a> ·
  <a href="mailto:contact@giacomoferlaino.com">contact@giacomoferlaino.com</a> ·
  <a href="https://www.linkedin.com/in/giacomo-ferlaino/">LinkedIn</a> ·
  <a href="https://x.com/GFerlaino_">X</a>
</p>

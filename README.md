# Irina H. Fylyppova — CV & Resume

👋 Welcome! This repository contains my professional CV and resume in multiple formats, plus my developer philosophy collection.

## 📄 Documents

- **[:round_pushpin: pdf](https://garevna.github.io/cv-resume/RESUME-eng.pdf)**
- **[RESUME.md](./RESUME.md)** — English version for international opportunities
- **[PROJECTS.md](./PROJECTS.md)** — the full project catalogue behind it
- **[CV_UA.md](./CV_UA.md)** — Ukrainian version
- **[Interactive web version](https://garevna.github.io/cv-resume/index.html)**
- **[Academic publications](https://garevna.github.io/cv-resume/publications/)** — 64 works in economics and management

## 🎨 Developer Philosophy

💡 **[JavaScript Philosophy Memes](./media/js-memes/)** — A collection of 17 humorous memes explaining fundamental JS concepts through the lens of developer thinking. From functions as first-class citizens to prototypal inheritance, these memes are both funny and educational.

**Concepts covered:**
- Functions as the heart of JavaScript
- Objects and constructors
- References and access
- Arrow functions and `this` binding
- Developer mindset vs user perspective

*Created for teaching, learning, and celebrating JavaScript's quirks.* 😄

## 🔗 Quick Links

- 🧑‍💻 **GitHub:** [github.com/garevna](https://github.com/garevna)
- 💼 **LinkedIn:** [linkedin.com/in/garevna](https://www.linkedin.com/in/garevna/)
- 📧 **Email:** <!--p:email-->irina.h.fylyppova@gmail.com<!--/p-->
- 📚 **JS Lessons:** [garevna.github.io/js-lessons/](https://garevna.github.io/js-lessons/)
- 🧠 **JS Quiz:** [garevna.github.io/js-quiz/](https://garevna.github.io/js-quiz/)

## 🚀 About Me

Senior Frontend Developer with <!--p:years-->8+<!--/p--> years of experience building high-performance web applications. Specialized in:

- **Vue 3 and Nuxt 4** with TypeScript, Pinia, Composition API
- **Performance optimization:** Web Workers, IndexedDB, bundle optimization
- **Real-time systems:** WebSocket synchronization, live updates
- **Complex architectures:** white-label cores, multi-step workflows, dynamic theming
- **Serverless back ends:** Cloudflare Workers with D1, KV and scheduled jobs, SQL migrations, roles enforced on the server
- **AI-assisted engineering:** an AI coding agent writes a substantial share of the code, and every change is tested in a real browser
- **Teaching & mentoring:** <!--p:yearsMentoring-->10+<!--/p--> years in IT schools, front-end since 2017

## 💰 Key Stats

- <!--p:years-->8+<!--/p--> years building web applications
- <!--p:records-->100k+<!--/p--> records database experience
- 8+ complete projects from architecture to deployment
- <!--p:yearsMentoring-->10+<!--/p--> years teaching in IT schools
- <!--p:packages-->39<!--/p--> NPM packages published
- Remote-only specialist

## 💼 Recent Work

**Pagewright** — a shipyard for multilingual websites *(my own product)*

Websites are built here the way ships are: from ready-made blocks, on the page itself, without touching code. Then they leave the yard: the ship that sails is an application of its own, not a page living inside somebody's tool. About 90,000 lines across 714 files: the Pageyard, the ship (a separate Nuxt 4 application), a content API and three Cloudflare Workers. A client's own API is moored by configuration rather than code, and the server enforces roles per path.

→ **[pagewright.pp.ua](https://pagewright.pp.ua/)** · **[the Pageyard, live](https://dock.pagewright.pp.ua/)** · **[a ship it built](https://demo.pagewright.pp.ua/)** · [at full length](./PROJECTS.md#pagewright) · [source](https://github.com/garevna/sve-studio)

**Church Management Platform** — what a church runs its ministries on *(my own project)*

Started in 2023 as a Bible reader. Now about 51,000 lines across 288 files: duty rotas with substitutes, church services, prayer marathons, posts approved by a pastor before they are published, and two Telegram bots. Vue 3 and TypeScript in front, a Cloudflare Worker with D1 behind twenty SQL migrations at the back, Playwright and Vitest around both.

→ **[kcc-bible.pp.ua](https://kcc-bible.pp.ua/)** · [source](https://github.com/garevna/bible)

**Client-Side JS** — an open JavaScript course

164 lessons in Ukrainian, Russian and English, on a rendering platform I wrote without a framework: native custom elements, a service worker for offline reading, and code-repair exercises that run the reader's code in a sandbox.

→ **[garevna.github.io/js-lessons](https://garevna.github.io/js-lessons/)**

**VD Express Platform** — white-label booking core *(in development)*

A pnpm monorepo split by responsibility: a booking core, a typed domain contract, an API layer, a shared UI library and an event bus. The core never imports host stores — the application registers them via `registerStoresFor*()`, so one core serves several independent carriers. Step order is declarative too: `WizardStep` predicates (`isEnabled` / `canEnter` / `canLeave`) instead of a hard-coded flow.

**BUSPORTAL** — multilingual marketing site

`vite-ssg` static generation with hydration: 20+ pre-rendered routes across four locales, Pinia state serialised into the markup, and the SEO layer (canonical, hreflang, Open Graph, generated sitemap) extracted into a standalone composable.

**DGtek Provisioning Portal** — B2B platform for a fibre network operator

Three applications over <!--p:records-->100k+<!--/p--> customer and building records, with the entire data layer behind a single Web Worker message boundary — API traffic, credentials and a versioned IndexedDB cache of ten object stores. Monthly revenue, churn and ARPU are computed in the browser over IndexedDB cursors instead of a slow server endpoint.

→ **[Read the case study](https://garevna.github.io/cv-resume/dgtek_portal.html)**

**Coverage-check packages** — shipped by DGtek to its reseller ISPs

Published packages that draw the operator's live coverage polygons on any site and resolve a visitor's address against them, then read that zone's settings back from the operator's admin to quote a realistic connection time — two days or two weeks by zone — before handing the visitor to a request form. Coverage is edited in one place and every downstream site follows, including sites the operator doesn't control.

**Pineapple** — an ISP reselling DGtek's fibre network

A Nuxt 2 public site, statically generated and composed from **10 npm packages I published**, with selective hydration via `vue-lazy-hydration` and navigation resolved from the CMS at runtime — plus the headless CMS itself (Vue frontend, Node.js/Express backend) storing landing pages as JSON with a publish/hide lifecycle.

→ **[nuxt-app](https://github.com/garevna/nuxt-app)**

## 🛠️ Tech Stack

Vue 2/3 (Composition API) | Nuxt 2/4 | TypeScript | Pinia/Vuex | Vuetify | Web Workers | IndexedDB | WebSocket | Cloudflare Workers (D1, KV) | Firebase Auth | Telegram Bot API | REST API | Postman | Swagger | Node.js/Express | Google Maps | MapLibre GL | Vite/Webpack | Vitest | Playwright | Cypress | <!--p:packages-->39<!--/p--> NPM packages

## 🌐 Current Status

- ✅ **Open to opportunities** | <!--p:availability.en-->Remote only<!--/p-->
- 💵 **Rate:** <!--p:salary.en-->Depends on scope and engagement — happy to discuss<!--/p-->
- 📍 **Timezone:** <!--p:timezone-->UTC+2 (Kyiv)<!--/p-->
- 🗣️ **Languages:** Ukrainian, Russian, English (C1 — Advanced)

## 🔧 Maintaining This Repo

Values that appear in more than one document — contacts, years of
experience, employment periods — live in [`data/profile.json`](./data/profile.json)
and are wrapped in the documents by invisible markers.

```bash
npm run sync    # push profile.json values into all documents
npm run html    # rebuild index.html from RESUME.md
npm run pdf     # rebuild RESUME-eng.pdf from RESUME.md
npm run build   # all three
npm run check   # fail if any document has drifted (runs in CI)
```

Change a value in `data/profile.json`, not in the documents.

## 📱 How to Use

1. **For PDF:** `npm run pdf` rebuilds `RESUME-eng.pdf` from `RESUME.md` with headless Chrome (CI does this automatically on push)
2. **For Markdown:** Copy content from [RESUME.md](./RESUME.md) or [CV_UA.md](./CV_UA.md)
3. **For Web:** [index.html](./index.html) is generated from `RESUME.md` — edit the markdown, never the page (CI rebuilds it on push)
4. **For Philosophy:** Browse [JS Philosophy Memes](./media/js-memes/) for fun insights

---

**Last Updated:** <!--p:lastUpdated-->December 2026<!--/p-->

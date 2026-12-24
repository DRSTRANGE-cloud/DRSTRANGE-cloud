<!-- Portfolio profile README | Existing SVG artwork retained -->

<p align="center"><img src="./assets/hero.svg" width="100%" alt="Deepak Yadav — DR.STRANGE | Full-stack engineering, backend systems and applied AI" /></p>

<p align="center"><a href="https://deepak-yadav-dev.vercel.app/"><img src="./assets/portal.svg" width="420" alt="Explore my portfolio" /></a></p>

<p align="center">
  <a href="https://deepak-yadav-dev.vercel.app/resume">Resume</a> ·
  <a href="https://linkedin.com/in/deepakyadav100">LinkedIn</a> ·
  <a href="mailto:deepak.yadav887900@gmail.com">Email</a>
</p>

<p align="center"><img src="./assets/thread.svg" width="100%" alt="" /></p>

## What I Build

**I engineer full-stack products—and the systems that make them dependable.**

My work spans interfaces, APIs, data models, authentication, AI integration and deployment. I care about the full lifecycle: turning a clear problem into a working product, understanding how its parts behave together, and improving it when real-world constraints expose the gaps.

I’m especially drawn to the engineering behind the feature: reliable data flow, secure access, useful AI, observable systems and the decisions that keep software maintainable as it grows.

## The Journey, in Code

The projects here are more than a collection of demos. Each one pushed me into a new layer of software engineering—and the lessons carried into the next build.

| Stage | What I explored | What it taught me |
|---|---|---|
| **Build the product** | Handmade Haven · Criticizer | Full-stack workflows, authentication, data modeling, third-party integrations and user-facing features. |
| **Make it intelligent** | Cerevix AI | Structured LLM outputs, adaptive interview flows, document generation and designing around model limitations. |
| **Understand the system** | Sentinel Axon | Security telemetry, event contracts, rule-based detection, incident correlation and AI-assisted investigation. |
| **Connect the pieces** | Handmade Haven ↔ Sentinel Axon | Instrumenting a real application, delivering operational events and turning application activity into security insight. |
| **Keep refining** | Every project | Debugging production behavior, tracing failures across boundaries and improving the implementation instead of hiding the edge cases. |

<p align="center"><img src="./assets/thread.svg" width="100%" alt="" /></p>

## Engineering Principles

| Principle | How it shows up in my work |
|---|---|
| **Trace the whole path** | Follow a feature through the interface, API, persistence layer and failure states. |
| **Prefer clarity over complexity** | Choose the simplest architecture that meets the actual requirements. |
| **Use AI with intent** | Apply models where they add value; validate outputs and account for failure. |
| **Build for real conditions** | Treat auth, deployment, observability and edge cases as part of the product—not afterthoughts. |
| **Ship, learn, improve** | Release, inspect behavior, find the root cause and iterate. |

<p align="center"><img src="./assets/thread.svg" width="100%" alt="" /></p>

## Selected Projects

<a href="https://cerevix-ai.vercel.app"><img src="./assets/cerevix.svg" width="100%" alt="Cerevix AI — resume intelligence and interview preparation" /></a>

<details>
<summary><b>Cerevix AI · Resume intelligence and interview preparation</b></summary>
<br>

- Turns a resume and job description into an ATS-oriented analysis, keyword gaps and targeted interview practice.
- Supports adaptive follow-up questions with interview context and PDF resume generation.
- Engineering lesson: reworked cross-origin authentication after deployment constraints exposed weaknesses in the initial approach.

**Stack:** React · Vite · Express · MongoDB · Gemini

</details>

<p align="right"><a href="https://cerevix-ai.vercel.app">Live product</a> · <a href="https://github.com/DRSTRANGE-cloud/Cerevix-AI">Source</a></p>

<a href="https://criticizer.vercel.app"><img src="./assets/criticizer.svg" width="100%" alt="Criticizer — movie discovery, reviews and an AI assistant" /></a>

<details>
<summary><b>Criticizer · Movie discovery and community reviews</b></summary>
<br>

- Brings movie discovery, reviews, watchlists and TMDB data into one experience.
- Evolved a rule-based assistant into an LLM chatbot with 15-intent classification and conversation history.
- Implements Google and GitHub OAuth with JWT-based sessions.

**Stack:** React · Node.js · Express · MongoDB · TMDB · LLM integration

</details>

<p align="right"><a href="https://criticizer.vercel.app">Live product</a> · <a href="https://github.com/DRSTRANGE-cloud/Criticizer">Source</a></p>

<a href="https://sentinel-axon.vercel.app"><img src="./assets/sentinel.svg" width="100%" alt="Sentinel Axon — security event detection and AI-assisted investigation" /></a>

<details>
<summary><b>Sentinel Axon · Security telemetry and incident investigation</b></summary>
<br>

- Ingests application security events, applies deterministic detection rules and surfaces risk-scored incidents.
- AI-assisted agents analyze evidence, investigate activity and recommend response actions.
- Integrates with Handmade Haven to process application telemetry through an event contract.
- Built with a FastAPI and SQLAlchemy backend, PostgreSQL (Neon) and a Next.js / TypeScript analyst dashboard.

**Stack:** Python · FastAPI · SQLAlchemy · PostgreSQL · Next.js · TypeScript · Groq

</details>

<p align="right"><a href="https://sentinel-axon.vercel.app">Live dashboard</a> · <a href="https://github.com/DRSTRANGE-cloud/Sentinel-Axon">Source</a></p>

<a href="https://handmade-haven-live.vercel.app"><img src="./assets/haven.svg" width="100%" alt="Handmade Haven — artisan marketplace with connected security telemetry" /></a>

<details>
<summary><b>Handmade Haven · Artisan marketplace</b></summary>
<br>

- Supports product discovery, cart, checkout, order tracking and role-based user flows.
- Integrates PayPal, Cash on Delivery and an AI chat assistant.
- Emits application events to Sentinel Axon, extending the marketplace with security monitoring.
- Architecture covered in a published research paper.

**Stack:** MERN · Redux · PayPal · JWT · Sentinel Axon telemetry

</details>

<p align="right"><a href="https://handmade-haven-live.vercel.app">Live product</a> · <a href="https://github.com/DRSTRANGE-cloud/Handmade-Haven">Source</a></p>

<a href="https://melofy1.netlify.app"><img src="./assets/melofy.svg" width="100%" alt="Melofy — lightweight music player built with browser-native audio" /></a>

<details>
<summary><b>Melofy · Browser-native music experience</b></summary>
<br>

- A Spotify-inspired music player built without a frontend framework.
- Loads album and track data from JSON metadata.
- Implements custom playback controls, seekbar and volume handling on the HTML5 Audio API.

**Stack:** HTML · CSS · JavaScript · HTML5 Audio API

</details>

<p align="right"><a href="https://melofy1.netlify.app">Live experience</a> · <a href="https://github.com/DRSTRANGE-cloud/Melofy">Source</a></p>

<p align="center"><img src="./assets/thread.svg" width="100%" alt="" /></p>

## Technical Toolkit

| Area | Technologies |
|---|---|
| **Languages** | TypeScript · JavaScript · Python · Java · C++ |
| **Frontend** | React · Next.js · Redux Toolkit · Tailwind CSS · Framer Motion |
| **Backend & APIs** | Node.js · Express · FastAPI · Flask · REST |
| **Data & analysis** | MongoDB · PostgreSQL · MySQL · Redis · NumPy · Pandas |
| **Cloud & delivery** | AWS · Docker · Docker Compose · Vercel · Render |
| **Applied AI** | Gemini · Groq · LLM workflows · AI agents |

<p align="center"><img src="./assets/thread.svg" width="100%" alt="" /></p>

## Experience & Credentials

**Cloud Computing Intern · Heuristic Academy**  
*June–July 2024*

Worked across AWS compute, storage, identity, networking, scaling and monitoring, including EC2, S3, IAM, VPC, ELB, Auto Scaling, Route 53, CloudWatch and CloudTrail.

**Published author**  
[Handmade Haven: A Marketplace for Unique Artisan Creations – A Review](https://www.ijprems.com/ijprems-paper/handmade-haven-a-marketplace-for-unique-artisan-creations--a-review) · IJPREMS, Vol. 04, Issue 11, November 2024.

**Credentials**  
AWS Academy Graduate — Machine Learning for NLP (2026) · Python Full Stack Development Internship — EduSkills Academy (2026)

<p align="center"><img src="./assets/thread.svg" width="100%" alt="" /></p>

<p align="center">
  <b>Open to full-stack, backend and applied AI opportunities.</b><br>
  I’m ready to take on meaningful engineering challenges. <a href="https://deepak-yadav-dev.vercel.app/contact">Let’s build something that matters.</a>
</p>

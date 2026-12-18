# Mohamed Elmorshedy

Junior AI builder and web developer in Cairo, with a degree in Business Information Systems. I build agents, automations and web apps, and most of them are live below, so you can try them.

Looking for a fully remote role in AI and automation, web development or software implementation. [Portfolio](https://go.mosalah-77.workers.dev/portfolio) · [LinkedIn](https://www.linkedin.com/in/mohamed-elmorshedy) · [Email](mailto:m.elmorshedy635@gmail.com)

## Projects

### Mattress fitting agent

An AI agent for a mattress store's shoppers: it asks six questions by text or voice, matches them to one of the store's mattresses and books a showroom fitting. It won Best in Mattress & Sleep at Agent Games, a 72-hour hackathon run by Agentplace.

**[Live agent](https://bz8t5r8ywuzj.run.agentplace.io)**

Built on Agentplace with a custom HTML, CSS and JavaScript interface. It reads open times from a calendar, emails a confirmation and adds the lead to a sheet. It's a concept agent, not affiliated with the store.

<a href="https://bz8t5r8ywuzj.run.agentplace.io"><img src="assets/agent.webp" width="720" alt="The agent's start page: a latex mattress drawn layer by layer, buttons to start the six questions or book a fitting, and a box to type or speak a question"></a>

### Samepage

Website briefs for studios and their clients, done as a chat. The studio asks six questions, the client answers and sends the brief, and the studio approves one version or sends it back with a note.

**[Live demo](https://go.mosalah-77.workers.dev/samepage)** · [Code](https://github.com/mosalah-77/samepage) · [How it works](https://github.com/mosalah-77/samepage/blob/main/docs/how-it-works.md) · [One-minute walkthrough](https://github.com/mosalah-77/samepage/blob/main/public/walkthrough.mp4)

React and TypeScript on a Cloudflare Worker with a D1 database. The server keeps each client's work separate, handles two people saving at once and makes retries safe, and tests cover all three.

<a href="https://go.mosalah-77.workers.dev/samepage"><img src="assets/samepage.webp" width="720" alt="Samepage's start page: the heading 'Get your client on the same page' next to a short chat that ends with 'Version 1 approved'"></a>

### CRM cleanup

Finds the same student entered twice in a training centre's lists, for example once in Arabic and once in English, and shows why the two records match. A person approves each match, then n8n updates Airtable and HubSpot. Every run can be undone.

**[Live demo](https://crm-cleanup.mosalah-77.workers.dev)** · [Code](https://github.com/mosalah-77/crm-cleanup-tool)

n8n, Airtable and HubSpot, with JavaScript on a Cloudflare Worker and D1. The matching follows written rules, with no AI involved. You can make the CRM refuse requests, have someone edit a record mid-run, or crash n8n halfway, and watch it recover without writing anyone twice. The training centre and its students are made up.

<a href="https://crm-cleanup.mosalah-77.workers.dev"><img src="assets/crm.webp" width="720" alt="CRM cleanup: two records for the same student with the matching phone number highlighted, the merged record in the middle, and the changes it will make in Airtable and HubSpot"></a>

### FixCity

Report a problem with a road or a streetlight and follow it through staff review to repair.

**[Browser demo](https://go.mosalah-77.workers.dev/fixcity)** · [Android walkthrough](https://github.com/mosalah-77/FixCity/releases/download/v1.1.1-demo.1/fixcity-demo-1.1.1.mp4) · [APK](https://github.com/mosalah-77/FixCity/releases/tag/v1.1.1-demo.1) · [Code](https://github.com/mosalah-77/FixCity)

Flutter, Dart and Supabase. FixCity began as our six-person BIS graduation project. I worked on the user flows, shared the technical direction and built parts of the frontend, then extended it for this portfolio. The demo uses made-up data and is not an official government service. The [original repository](https://github.com/moatazahmedshaker/Fixcity), Ahmed Wael Ali / DoctorJhin and the original team are credited in the project README and history.

<a href="https://go.mosalah-77.workers.dev/fixcity"><img src="assets/fixcity.webp" width="720" alt="FixCity's citizen home screen: a button to report a problem, six problem types such as roads and lighting, and the citizen's latest reports"></a>

### Oriel & Reed

A portfolio site for a fictional interior design studio: three room concepts, a filterable gallery with an accessible image viewer and a consultation form demo.

**[Live site](https://go.mosalah-77.workers.dev/oriel)** · [Code](https://github.com/mosalah-77/oriel-and-reed)

React, TypeScript, Vite and plain CSS, with tests and a build that run on every push.

<a href="https://go.mosalah-77.workers.dev/oriel"><img src="assets/oriel.webp" width="720" alt="Oriel & Reed's home page: the studio name in large serif type above a photo of a calm living room"></a>

### SSH honeypot

A fake SSH server that records every password a client tries and every command it types, and runs none of them. It only listens on my own machine, so there is no live demo.

[Code](https://github.com/mosalah-77/small-ssh-honeypot)

Python and Paramiko, with a JSON log, a stats script and a small dashboard.

<a href="https://github.com/mosalah-77/small-ssh-honeypot"><img src="assets/honeypot.webp" width="720" alt="The honeypot dashboard: login attempts, the most common usernames, passwords, tools and commands, and a live feed of logins"></a>

### Portfolio site

My projects, how I work and how to reach me, on one site.

**[Live site](https://go.mosalah-77.workers.dev/portfolio)** · [Code](https://github.com/mosalah-77/portfolio)

React, TypeScript and React Router, built to static pages and served by a Cloudflare Worker. Plain CSS, with its own WebGL shader for the glass.

<a href="https://go.mosalah-77.workers.dev/portfolio"><img src="assets/portfolio.webp" width="720" alt="The portfolio's home page: a wall of code, tests and logs from my projects seen through a glass lens, with my name in large type below"></a>

## How I work

I plan each project, make the design and technical decisions, and test everything myself before it goes out. I work with various coding tools, including AI, and each project's README explains how it was made.

Earlier I managed a client account and led its team at BPOHive and worked on campaign and interface concepts at Gamyverse. I co-founded Halvern, a web studio now on pause, where I run half of the business, the technical side included, and build its websites.

## Contact

[Portfolio](https://go.mosalah-77.workers.dev/portfolio) · [LinkedIn](https://www.linkedin.com/in/mohamed-elmorshedy) · [Email](mailto:m.elmorshedy635@gmail.com)

Fully remote from Egypt. Arabic is my first language and I work in English at a full professional level.

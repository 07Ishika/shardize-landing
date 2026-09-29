# Shardize — Landing Page

A standalone marketing/explainer landing page for Shardize, a decentralized
cloud storage platform built on IPFS. This page explains the project's idea,
problem it solves, how it works, and its core features to a general audience —
built separately from the main web app (Shardize-Client) and the backend.

---

## What This Project Is

This is a single-page, purely front-end explainer site. It does not connect to
any backend or API — it's meant for presentations, demos, and giving people an
overview of what Shardize does before they try the actual app.

Includes a toggle to switch the messaging between:
- **Storage users** — people who want to upload and store encrypted files
- **Node operators** — people who want to host storage nodes and earn rewards

---

## Tech Stack

- React 18
- Vite
- Mantine UI (`@mantine/core`)

---

## Project Structure

```text
shardize-landing/
├── public/
├── src/
│   ├── components/
│   │   ├── NetworkDiagramPreview.jsx
│   │   ├── NodeDashboardPreview.jsx
│   │   ├── CentralizedServerInfographic.jsx
│   │   ├── WastedHardwareInfographic.jsx
│   │   └── StepGraphic.jsx
│   ├── constants/
│   │   └── landingContent.jsx
│   ├── pages/
│   │   └── Landing.jsx
│   ├── styles/
│   │   ├── theme.css
│   │   └── landing.css
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── package.json
└── vite.config.js
```

---

## Setup Instructions

### 1. Clone the Repository

```powershell
git clone https://github.com/07Ishika/shardize-landing.git
cd shardize-landing
```

### 2. Install Dependencies

```powershell
npm install
```

### 3. Run the Dev Server

```powershell
npm run dev
```

The page will run at:

```text
http://localhost:5173/
```

---

## Notes

- This project has no backend connection — all content is static/hardcoded in
  `src/constants/landingContent.jsx`.
- The "Try it" and role-based CTA buttons link out to the main Shardize web
  app (Shardize-Client repo), currently pointing at `http://localhost:5173/login`
  and `/register` for local development. Update these once the main app is
  deployed.

---

## Related Repositories

- **Shardize-Client** — the actual web app (register, login, upload, dashboard)
- **decentralized-storage** — Django backend + IPFS + node agent

- [Shardize-Client](https://github.com/07Ishika/Shardize-Client) — the actual web app (register, login, upload, dashboard)
- [decentralized-storage](https://github.com/meetrshah2112/decentralized-storage) — Django backend + IPFS + node agent, developed by a teammate

---

## Future Work

- Update CTA links once Shardize-Client is deployed to a real URL
- Add responsive polish for smaller screens
- Possibly merge into Shardize-Client as a `/` route once both are stable


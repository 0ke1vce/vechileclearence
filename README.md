<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:05070c,50:0070f3,100:06b6d4&height=120&text=Vehicle%20Clearance%20%26%20Routing&fontColor=ffffff&fontSize=32&fontAlignY=55" width="100%" alt="Vehicle Clearance Banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-React%2019-05070C?style=for-the-badge&logo=react&logoColor=06B6D4" />
  <img src="https://img.shields.io/badge/Styling-Tailwind%20CSS%204-05070C?style=for-the-badge&logo=tailwindcss&logoColor=0070F3" />
  <img src="https://img.shields.io/badge/Maps-Leaflet-05070C?style=for-the-badge&logo=leaflet&logoColor=06B6D4" />
  <img src="https://img.shields.io/badge/Motion-Framer%20Motion-05070C?style=for-the-badge&logo=framer&logoColor=0070F3" />
</p>

## Overview

A full-stack **vehicle clearance & safe route management** web application built with **React**, **Tailwind CSS**, **Leaflet / React-Leaflet** (`leaflet-routing-machine`), and **Framer Motion**, backed by a modular REST API (`backend/models`, `backend/routes`).

## Architecture

```mermaid
flowchart LR
    User["Driver / Admin"] --> FE["frontend/\n(React + Tailwind + Leaflet)"]
    FE -->|"Axios (REST)"| BE["backend/\n(Routes & Models)"]
    BE --> Area["Area Model\n(backend/models/Area.js)"]
```

## Project Structure

```text
vechileclearence/
├── backend/
│   ├── models/
│   │   └── Area.js         # Area / clearance data model
│   └── routes/             # API route handlers
└── frontend/
    ├── package.json        # React 19, Leaflet, Tailwind CSS, Framer Motion
    ├── public/
    └── src/                # Interactive map & routing UI
```

## Getting Started

```bash
# Start the frontend (proxies API calls to localhost:5000)
cd frontend
npm install
npm start
```

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:05070c,50:0070f3,100:06b6d4&height=80&section=footer" width="100%" />
</p>

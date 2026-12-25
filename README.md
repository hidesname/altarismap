# ALTARIS MAP

<p align="center">
  <img alt="React 18" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" />
  <img alt="Vite 6" src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white" />
  <img alt="Tailwind CSS 3" src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white" />
  <img alt="Mapbox GL JS" src="https://img.shields.io/badge/Mapbox_GL_JS-3-000000?logo=mapbox&logoColor=white" />
</p>

<p align="center">
  <a href="https://altarismap.vercel.app"><strong>Live demo → altarismap.vercel.app</strong></a>
</p>

A dark, cinematic map interface built with React, TypeScript, and Mapbox GL JS. Search for places, switch map styles, locate yourself, and explore a full-screen interactive map with a compact glass-style control layout.

## Overview

ALTARIS MAP is a single-page map experience. The app opens on a western Europe view, then lets you search with the Mapbox Geocoding API, fly to a selected place, and adjust the camera and visual style from on-screen controls.

The interface includes a left sidebar, a search overlay, a settings popover, style and location controls, a compass, and zoom buttons. Mapbox attribution stays visible in the lower-left corner.

## Features

- **Interactive Mapbox map** with dark, standard, satellite, and hybrid styles
- **Place search** powered by the Mapbox Geocoding API, with suggested cities before you type
- **Keyboard-friendly search**: arrow keys to move through results, Enter to select, Escape to close
- **Camera controls** for zoom, reset north, and reset to the original western Europe framing
- **Locate me** using the browser Geolocation API, with a marker on the map
- **Map settings** for dark style, label visibility, and resetting the view
- **Selected place card** that updates after you choose a search result
- **Clear setup states** when the Mapbox token is missing or the map fails to load

## Tech stack

| Layer | Tools |
| --- | --- |
| UI | React 18, TypeScript |
| Bundler | Vite 6 |
| Styling | Tailwind CSS 3, PostCSS, Autoprefixer |
| Maps | Mapbox GL JS, Mapbox Geocoding API |
| Icons | Lucide React |

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or later
- npm
- A [Mapbox](https://account.mapbox.com/) access token

### Installation

```bash
git clone https://github.com/hidesname/altarismap.git
cd altarismap
npm install
```

### Environment variables

Copy `.env.example` to `.env` in the project root and set:

```bash
VITE_MAPBOX_TOKEN=your_mapbox_token_here
```

`VITE_MAPBOX_TOKEN` is the Mapbox public access token used to load map styles and run place search. Restart the dev server after changing `.env`.

### Run locally

```bash
npm run dev
```

Then open the local URL printed by Vite.

### Production build

```bash
npm run build
npm run preview
```

`npm run build` type-checks the project and writes the production bundle to `dist/`. `npm run preview` serves that build locally.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check and build for production |
| `npm run preview` | Preview the production build |

## Project structure

```text
src/
  components/     Map UI: sidebar, search, settings, and camera controls
  hooks/          Shared UI hooks
  lib/map.ts      Mapbox map creation, styles, camera, and labels
  pages/MapPage.tsx
  main.tsx
  index.css
```

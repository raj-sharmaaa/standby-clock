# StandBy Clock — iOS StandBy Mode Inspired Web App

StandBy Clock is a Next.js (App Router) TypeScript project that replicates an iOS StandBy Mode experience optimized for OLED displays. It includes multiple watch faces, a settings bar with Night Mode and theme controls, server-side time/geolocation and weather API endpoints, and utilities to extend as a full-stack app.

## Features

- Oversized digital typography clock with bold overlapping digits, glowing separators, and live per-second updates.
- Dual-widget view: minimalist analog clock with tick marks plus a calendar widget with today's date highlighted and optional weather integration.
- World clock / map view with timezone pins and a simple day/night terminator visualization.
- Settings: 12/24 hour toggle, Night Mode (red OLED tint), theme color picker, and fullscreen toggle. Settings persist to `localStorage`.
- API endpoints: `/api/time` returns server time + IP geolocation; `/api/weather` proxies weather data for given coordinates (supports `OPENWEATHERMAP_API_KEY`).

## Architecture

- Next.js App Router (server + client components)
- Tailwind CSS for utilities and rapid styling
- Lucide React for icons
- `src/lib/time.ts` — server time & IP geolocation helper
- `src/lib/weather.ts` — weather fetch helper (OpenWeatherMap one-call, fallback mock)
- `src/app/api/time/route.ts` — time API route
- `src/app/api/weather/route.ts` — weather API route
- `src/components/*` — UI components (watch faces, settings)

Visual overview (high level):

```mermaid
graph TD
	A[Browser UI] --> B[Next.js Client Components]
	B --> C[Watch Faces]
	B --> D[SettingsBar]
	A --> E[API Routes]
	E --> F["/api/time"]
	E --> G["/api/weather"]
	F --> H["src/lib/time.ts"]
	G --> I["src/lib/weather.ts"]

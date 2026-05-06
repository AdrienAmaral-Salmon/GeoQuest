# GeoQuest

A world geography game with six play modes: Open Map, Direct Route, Population, Hot or Cold, Flag Quiz, and GeoWordle.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/geo-quest run dev` — run the game (port 26202, preview path `/`)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- Required env: `SESSION_SECRET` (optional, no backend yet)

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Game: single-file vanilla JS + SVG (no framework, served via Vite)
- Map data: world-atlas@2 topojson via jsDelivr CDN
- Map rendering: d3-geo@3 (Natural Earth projection)
- API: Express 5 (stub, no routes yet)
- DB: PostgreSQL + Drizzle ORM (schema empty, not used by game)

## Where things live

- `artifacts/geo-quest/index.html` — entire game (HTML + CSS + JS, self-contained)
- `artifacts/api-server/src/` — Express server (currently a stub)
- `lib/db/src/schema/` — Drizzle schema (empty)

## Architecture decisions

- Game is a single self-contained HTML file served by Vite; no React, no backend calls
- Map uses a single `<g id="map-group">` for all SVG layers so pan/zoom applies uniformly
- Pan uses RAF throttling (`requestAnimationFrame`) for smooth 60fps transforms
- TopoJSON world data is cached in `mapDataCache` to avoid re-fetching on mode switch
- Flags use a 3-CDN fallback chain (flagcdn.com → flagpedia.net → hjnilsson GitHub) with emoji as final fallback

## Product

Six game modes:
1. **Open Map** — click any country to see its flag, capital, and population
2. **Direct Route** — guess which countries lie on the shortest path between two nations
3. **Population** — identify a country from its population (10 attempts, hot/cold hints)
4. **Hot or Cold** — find a mystery country; guesses color the map by geographic distance
5. **Flag Quiz** — identify countries from their flag images
6. **GeoWordle** — Wordle-style country name guessing

## User preferences

_Populate as you build._

## Gotchas

- Do NOT add `index.html` to Vite's `root` — Vite serves it automatically as the entry point
- Flag images may fail if CDN is blocked; emoji fallback always displays correctly
- The map loads once per session; switching modes reuses cached topojson data

## Pointers

- See `pnpm-workspace` skill for monorepo conventions
- world-atlas CDN: `https://cdn.jsdelivr.net/npm/world-atlas@2/countries-110m.json`

# Third-party material and credits

Everything not listed here was made for this project: the code, the word lists, the
illustrations, the logo, the icons, the avatars (drawn in code from a seed, see
`apps/game/src/ui/Avatar.tsx`) and the sound cues (synthesised with Web Audio at play time,
see `apps/game/src/lib/sound.ts`, so there are no audio files).

## Fonts

| Font | Licence | Notes |
| ---- | ------- | ----- |
| [Bricolage Grotesque](https://github.com/ateliertriay/bricolage) by Mathieu Triay | SIL Open Font License 1.1 | Display type. Self-hosted from `@fontsource-variable/bricolage-grotesque` (packaging MIT). |
| [Atkinson Hyperlegible Next](https://www.brailleinstitute.org/freefont/) by Braille Institute of America | SIL Open Font License 1.1 | Body type. Self-hosted from `@fontsource/atkinson-hyperlegible-next` (packaging MIT). |

The OFL lets the fonts be bundled and served with the site and the game. They are not sold on their own.

## Data

| Material | Licence | Use |
| -------- | ------- | --- |
| [naughty-words](https://github.com/LDNOOBW/List-of-Dirty-Naughty-Obscene-and-Otherwise-Bad-Words) ("List of Dirty, Naughty, Obscene, and Otherwise Bad Words"), Shutterstock and contributors | CC BY 4.0 | Base of the profanity filter for names, chat and custom words. The project adds its own entries and matching rules on top (`packages/content/src/blocklist/`). |
| Word lists in `packages/content/src/words/` | CC0 1.0 | Original lists written for this project. |

## Libraries shipped to players

| Library | Licence | Copyright |
| ------- | ------- | --------- |
| [fflate](https://github.com/101arrowz/fflate) | MIT | Arjun Barrett |
| [uqr](https://github.com/unjs/uqr) | MIT | Project Nayuki and unjs contributors (QR algorithm modified from nayuki/QR-Code-generator) |
| [Colyseus](https://github.com/colyseus/colyseus) (`@colyseus/core`, `@colyseus/ws-transport`, `@colyseus/sdk`) | MIT | Endel Dreyer |
| [zod](https://github.com/colinhacks/zod) | MIT | Colin McDonnell |
| [React and React DOM](https://github.com/facebook/react) | MIT | Meta Platforms, Inc. and affiliates |

The game server is bundled into one file with esbuild. The licence comments of everything
bundled into it are collected next to it in `apps/server/dist/index.js.LEGAL.txt`.

## Build tools (not shipped)

Astro, @astrojs/sitemap, Vite, @vitejs/plugin-react, esbuild, TypeScript, Turborepo, Vitest,
Playwright, ESLint and Prettier, all under MIT or Apache-2.0 licences.

## Technique credits

- **Polygon rasteriser** (`packages/canvas/src/rasterize.ts`): anti-aliased fill by signed-area
  accumulation, the technique Raph Levien described for
  [font-rs](https://github.com/raphlinus/font-rs) ("Inside the fastest font renderer in the
  world", 2016). This is an independent TypeScript implementation; no code was copied.
- **Flood fill** (`packages/canvas/src/fill.ts`): the classic scanline flood fill.

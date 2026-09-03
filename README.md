# Scavland Wiki

Independent, fan-made reference site for **Scavland**, the open-world survival RPG by NoShadow.

The site focuses on verified survival guides, weapon references, maps, and mechanic explainers. Pre-release pages clearly separate official information from details that still require testing in the Early Access build.

## Status

- Target release: September 4, 2026 (Steam Early Access)
- Language: English
- Hosting target: Cloudflare Pages
- Site URL: `https://scavland-wiki.pages.dev`
- Content: 10 launch-reference articles

## Content Sections

- `guides`: beginner, release, quests, and reputation
- `weapons`: firearms, upgrades, and modifications
- `maps`: Zalesye, ruins, and bunkers
- `mechanics`: radiation, the Mist, abilities, shelters, camps, and trading

## Local Development

Requires Node.js 22+ and pnpm 11.

```bash
pnpm install
pnpm dev
```

Open `http://localhost:4321/`.

## Quality Checks

```bash
pnpm lint
pnpm check
pnpm test
pnpm check-config
pnpm check-content
pnpm build
pnpm check-links
pnpm check-i18n --strict-ui
```

## Content Policy

- Use the official Steam page, developer announcements, patch notes, and repeatable in-game tests as primary evidence.
- Do not invent weapon names, statistics, map coordinates, recipes, task rewards, or reputation thresholds.
- Record `lastModified` and `gameVersion` when verified values change.
- Label pre-release information and replace it with tested guidance after launch.
- Keep screenshots attributable to their official source.

## Deployment

Cloudflare Pages settings:

```text
Production branch: main
Build command: pnpm build
Build output directory: dist
Node version: 22
```

`wrangler.toml` is the deployment configuration source while it remains in the repository. Update `SITE_URL` there when moving from the temporary Pages domain to a custom domain.

## Official Game

- Steam: `https://store.steampowered.com/app/3373500/Scavland/`
- Developer and publisher: NoShadow

Scavland Wiki is not affiliated with or endorsed by NoShadow.

## Template Attribution

Built from [AnvilWiki](https://github.com/PNGTRID/AnvilWiki), an MIT-licensed Astro game-wiki template. The original license is retained in [`LICENSE`](LICENSE).

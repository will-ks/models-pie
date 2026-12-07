# Models Pie

**[modelspie.com](https://modelspie.com)** — find the best LLM for your *fast / cheap / good* priorities.

Every model is "state-of-the-art" according to somebody. Models Pie lets you say what
*you* care about: drag the pie to weight speed, cost and quality, and get a ranked
shortlist computed from live data — no backend, no tracking, no sign-up.

## How it works

1. **Set your weights** on the pie: Good / Cheap / Fast.
2. **Every dimension is scored as a percentile** (100 = best within the eligible set),
   then blended into a composite using your weights. A model only ranks if it has data
   for every weighted dimension — no guessing from gaps.
3. **Filter by category** (agentic, coding, reasoning, multimodal, knowledge,
   multilingual), context window, provider, and more.

Where each dimension comes from:

| Dimension | Source | Detail |
| --- | --- | --- |
| **Good** | [BenchLM](https://benchlm.ai) | Overall and per-category quality scores |
| **Cheap** | [OpenRouter](https://openrouter.ai) | Hosted-API prices, blended at an 8:1 input:output ratio per million tokens |
| **Fast** | [OpenRouter](https://openrouter.ai) | Throughput and latency **ordering**, which reflects real hosted-API serving (absolute values aren't shown: they're measured at varying reasoning-effort tiers and don't align) |

## Highlights

- **Zero backend.** A fully static site: all scoring happens client-side in TypeScript
  ([`src/scoring.ts`](src/scoring.ts)), so the whole product survives as flat files on a CDN.
- **A real data pipeline, not hardcoded numbers.** `npm run setup` fetches raw JSON from
  BenchLM and OpenRouter and compiles ~1.6 MB of source data into one slim
  [`src/compiled-data.json`](src/compiled-data.json) the frontend imports. CI re-runs it
  on a daily schedule, so pricing and leaderboards stay current without manual work.
- **Pre-rendered for speed and SEO.** Vite SSR builds the app once at build time and
  [`scripts/prerender.mjs`](scripts/prerender.mjs) emits static HTML per route — the
  shipped site runs no server code at all.
- **Deploy-on-push + scheduled refresh** via a single GitHub Actions workflow: pushes
  deploy code, the daily cron refreshes data.
- **[Codenames](https://modelspie.com/codenames)** — a sourced decoder for the labs'
  internal model names (Sol, Haiku, Nemotron Ultra, GLM-4.5…), with each lab's naming
  rule, leaked codenames, and links straight into the ranking tool.

## Tech stack

React 19 · TypeScript · Vite 8 · react-router 7 · Cloudflare Workers (static assets) ·
GitHub Actions. No CSS framework, no state library, no analytics.

## Local development

```bash
npm install
npm run setup      # fetch + compile data (raw data JSONs are gitignored)
npm run dev        # vite dev server
```

Other scripts:

| Command | What it does |
| --- | --- |
| `npm run build` | Type-checks, builds the client, builds the SSR bundle, pre-renders routes |
| `npm run typecheck` | `tsc -b --noEmit` |
| `npm run fetch:data` | Re-download raw data JSONs |
| `npm run build:data` | Compile raw data into `src/compiled-data.json` |

## Deployment

Deploys to Cloudflare Workers as static assets ([`wrangler.jsonc`](wrangler.jsonc)),
serving modelspie.com. The GitHub Actions workflow (`.github/workflows/deploy.yml`)
runs on every push to `main` and on a daily schedule (build + `wrangler deploy`), so
the live data refreshes itself.

## License

[MIT](LICENSE)

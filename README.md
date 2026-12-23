# Getimg API Pricing: Exact Costs Per Model, How Prepaid Billing Works, and What You'll Actually Pay

Getimg's API is not subscription software. There is no monthly plan, no seat count, and no minimum spend. You open a prepaid balance, and every image or video you generate draws from it at a per-generation rate that depends on the model and resolution you picked. The cheapest image model costs $0.015 per image, video starts at $0.022 per second, and every single API response comes back with a `usage` object telling you exactly what that request cost.

That's the whole pricing model. The rest of this page is the detail that actually decides your bill: the per-model price list, how top-ups and rate limits work, the traps that quietly burn credits, and how the API compares to getimg's consumer subscription plans — which are a separate product on a separate budget, a fact that surprises a lot of people at renewal time.

If you already know you want it, you can [👉 create your getimg account and check today's rates on the official pricing page](https://partners.dub.co/getimg-ai/apply?via=frvps-nuai). Everything below traces back to getimg's own published pricing and developer documentation, so you can verify any number in this article against the source in a minute.

## The pricing model in 30 seconds

- **Pay per generation.** Images are billed per image, video per second of output. No subscription, no idle GPU costs, no cold starts to worry about.
- **Prepaid balance.** The smallest top-up is $10, and you can enable auto top-up so credits are added automatically when your balance drops below a threshold you set.
- **Two endpoints to learn.** 23 text-to-image models behind one synchronous image endpoint, 20 video models behind an async endpoint where you submit a job and poll until it finishes. Every image model takes the same request body — switching models is a one-string change.
- **Auditable by design.** Each completed generation returns a `usage` object with `total_cost`, `billable_unit`, `unit_price` and `quantity`. You can attribute spend per request instead of reconciling daily totals.

One honest caveat: the catalog is not frozen. Getimg adds and replaces models frequently — the newest addition at the time of writing is Nano Banana 3, and the roster currently spans 43+ models from 7 providers, with over a million generations running through the API daily. Treat every price below as the current published rate, and confirm the live rate for your model via the list-models endpoint before large batches.

## Every image model and its current price

All of these are live behind the same endpoint, priced per image:

| Model | Provider | Added | From / image | Max resolution | Reference images |
| --- | --- | --- | --- | --- | --- |
| Nano Banana 3 | Google | Dec 2026 | $0.04 | 8K | Up to 14 |
| MiniMax H3 Image | MiniMax | Dec 2026 | $0.03 | 4K | Up to 16 |
| Seedream 5.5 | ByteDance | Dec 2026 | $0.02 | 2K | Up to 10 |
| GPT Image 2.6 Flare | OpenAI | Nov 2026 | $0.06 | 2K | Up to 10 |
| GPT Image 2.6 Sunburst | OpenAI | Nov 2026 | $0.06 | 2K | Up to 10 |
| Nano Banana 2.1 | Google | Oct 2026 | $0.04 | 4K | Up to 14 |
| GPT Image 2.5 Sunburst | OpenAI | Sep 2026 | $0.06 | 2K | Up to 10 |
| GPT Image 2.5 Flare | OpenAI | Sep 2026 | $0.06 | 2K | Up to 10 |
| Qwen Image 3.0 Pro | Alibaba | Sep 2026 | $0.04 | 2K | Up to 3 |
| Seedream 5.0 Pro | ByteDance | Sep 2026 | $0.05 | 2K | Up to 10 |
| Grok Imagine Image 2.0 | xAI | Aug 2026 | $0.09 | 2K | Up to 3 |
| Nano Banana 2 Lite | Google | Jun 2026 | $0.035 | 1K | Up to 3 |
| Grok Imagine Image | xAI | Jun 2026 | $0.03 | 2K | Up to 3 |
| Qwen Image 2.0 | Alibaba | Apr 2026 | $0.035 | 2K | Up to 3 |
| Qwen Image 2.0 Pro | Alibaba | Apr 2026 | $0.075 | 2K | Up to 3 |
| Wan 2.7 Image Pro | Alibaba | Apr 2026 | $0.075 | 2K | Up to 9 |
| Wan 2.7 Image | Alibaba | Apr 2026 | $0.03 | 2K | Up to 9 |
| GPT Image 2 | OpenAI | Apr 2026 | $0.06 | 2K | Up to 10 |
| Nano Banana 2 | Google | Feb 2026 | $0.08 | 4K | Up to 4 |
| Seedream 5.0 Lite | ByteDance | Feb 2026 | $0.035 | 2K | Up to 10 |
| Z-Image Turbo | Alibaba | Dec 2025 | $0.015 | 1K | — |
| Seedream 4.5 | ByteDance | Dec 2025 | $0.04 | 4K | Up to 10 |
| Seedream 4 | ByteDance | Nov 2025 | $0.03 | 4K | Up to 10 |

A few things worth reading out of that table:

- **Model choice matters more than you'd think.** The spread between the cheapest and priciest models in the table is six-fold ($0.015 for Z-Image Turbo vs $0.09 for Grok Imagine Image 2.0), and getimg's FAQ puts the full range across current models and resolutions at $0.015 to $0.40 per image — the "from" rates above are each model's floor, and higher resolutions cost more. Picking the right model for the job is your single biggest cost lever.
- **"Newest" is usually the right default.** Prompt adherence and text rendering improve with nearly every generation of these model families, so Nano Banana 3 at $0.04 is the strongest general-purpose starting point, and its 8K ceiling means output survives print and aggressive cropping without an upscaling pass.
- **Reference-image counts differ a lot.** If you need character, product or brand consistency across a set, MiniMax H3 Image accepts up to 16 reference images and Seedream 5.5 accepts 10, while several models cap out at 3. At the API level, requests can carry up to 20 reference images, 10 MiB each, 25 MiB for the whole request.

## Video pricing

Video runs from $0.022 per second on the cheapest models, with rates varying by model and resolution. The recent additions give you a sense of the range: Seedance 2.5 Flash starts at $0.0674 per second (480p and 720p, clips up to 30 seconds with native audio), while Seedance 2.6 starts at $0.2527 per second and adds 720p–4K output, first/last-frame control and up to 30 reference images.

Video is asynchronous: you submit a job, poll its status, and download the result when it completes. Long renders never hold a request open, which is the right shape for production queues.

## What the bill looks like in practice

A completed image request returns something like this:

json
{
  "status": "completed",
  "model": "seedream-5-lite",
  "data": [{ "url": "https://...", "width": 2048, "height": 2048 }],
  "usage": { "total_cost": 0.04, "billable_unit": "image", "unit_price": 0.04, "quantity": 1 }
}


Three billing endpoints cover the rest:

- `GET /v2/billing/balance` — your current prepaid balance, shared by every API key in the workspace. Check it before large batches and warn yourself when it runs low.
- `GET /v2/billing/costs` — daily spend buckets in UTC, queryable over ranges up to 180 days. Getimg is upfront that this is usage telemetry that can lag recent charges, so reconcile against the billing page in the developer dashboard rather than treating it as the authoritative ledger.
- **Auto top-up** — a threshold you set on the billing page; when the balance drops below it, credits are added automatically.

Two practical details that matter for your accounting:

- The balance and `unit_price` fields arrive as decimal strings. Parse them with a decimal type, not a float, or your totals will drift.
- If your users reach the API through your product, your terms need to pass along getimg's use restrictions, and commercial use of generated images is subject to each model's own license — check the license for the specific model you pick.

[👉 If the pay-per-request model fits, set up your key and first top-up here](https://partners.dub.co/getimg-ai/apply?via=frvps-nuai). Authentication is a Bearer token in the `Authorization` header, read from a `GETIMG_API_KEY` environment variable on your server — the key is shown only once when created, so store it immediately and never ship it in browser code. First-party SDKs exist for Node.js (`getimg-ai` on npm) and Python (`getimg` on PyPI), and there's also a hosted MCP server if you'd rather drive it from Claude, ChatGPT, Cursor or Codex with your account sign-in.

## Rate limits, and the errors that quietly burn money

Rate limits are applied per workspace, and your exact numbers show in the developer dashboard:

| Limit | Applies to | Window |
| --- | --- | --- |
| Image RPM | `POST /v2/images/generations` | 60 seconds |
| Video RPM | `POST /v2/videos/generations` | 60 seconds |
| Concurrent requests | Both generation endpoints | Rolling |

Polling a video job is a read operation and doesn't consume RPM, but pending video generations do count against your concurrent limit until they finish. Exceeding RPM returns `HTTP 429` with a `Retry-After` header.

The error-handling rule that saves real money: **retry only 429 and 500, with backoff.** The others fail again until something changes:

- `401` — bad key. Note that v1 keys don't work on the current API; generate a new one.
- `402` — balance exhausted. Top up, then retry.
- `422` — prompt or reference image failed safety checks. Change the input; don't retry as-is.
- `400` — missing parameter, or a retired model. The message names the replacement.

That last one is why you should never hardcode model ids, allowed sizes or prices. Models get retired, parameters change, and the list-models endpoint plus the `pricing` field on each model in the response are the source of truth. Read them before each batch instead of pasting values from a blog post — including this one.

## One detail that catches people out: generated media expires after 24 hours

Generated media is retained for 24 hours, and the signed download URL expires on the same schedule. Save the returned files to your own storage the moment a generation completes; a URL stored in your database today is a dead link tomorrow. This is also why checking your prepaid balance before a large batch (and building in a low-balance warning) is worth the five minutes — a batch that fails mid-run still costs you for the generations that did complete.

## The consumer plans, in case you were comparing them

Getimg also sells browser-based studio subscriptions. These are a different product: studio credits do not transfer to the API, API credits don't transfer to the studio, and buying a studio plan does not include API access. If your goal is programmatic generation, the API alone is what you need. If you also want interactive editing work, here's the full current plan lineup:

| Plan | Monthly | Annual (effective/mo) | Credits/mo | Notes |
| --- | --- | --- | --- | --- |
| Entry | $15 | $180 ($15) | 8,000 | Personal use; no annual discount on this tier |
| Core | $35/seat | $312/seat ($26) | 19,000/seat | Full model roster, team space |
| Plus | $79/seat | $708/seat ($59) | 42,500/seat |  |
| Ultra | $199/seat | $1,788/seat ($149) | 107,500/seat |  |

There is no free plan — new accounts get a one-time 150 starter credits — and the ~25% annual discount applies to Core, Plus and Ultra but not Entry, where yearly billing costs the same $180 as twelve monthly payments. Credits renew monthly on the anniversary of your signup date, not on the first of the month, and unused credits expire — which penalizes occasional use.

For scale context: in the studio, the same 8,000 Entry credits buy about 1,600 Qwen images, 266 Seedream images, 133 GPT Image images — or only 13 auto-mode videos. Studio credit costs per output swing far more widely than API dollar costs, because video generation is expensive in credits.

[👉 You can compare both products and start on the official getimg pricing page here](https://partners.dub.co/getimg-ai/apply?via=frvps-nuai).

## API or subscription: which one should you actually buy?

**The API wins when** generation is part of a product or pipeline: on-demand visuals inside design, writing or chat tools, automated imagery for listings and campaigns, or batch prototyping. Per-request pricing with no minimum spend means a quiet month costs almost nothing, and every model from Google, OpenAI, ByteDance, Alibaba, MiniMax and xAI sits behind one request format — you're not juggling seven vendor integrations.

**The studio wins when** the work is interactive and editorial: hand-tweaking edits, keeping a reusable reference library, working with a fixed monthly volume where a subscription flattens your costs. Commercial rights, lossless output and faster generation come included on every paid studio plan rather than gated to the top tier.

**When neither fits:** if you only ever need one vendor's models, going direct to that vendor's own image API (OpenAI's GPT Image, or Black Forest Labs' FLUX API) skips the middleman; if list price per image is your only criterion, aggregators like Prodia advertise lower per-image rates in their catalogs. And if a free plan is non-negotiable, Krea keeps one, while getimg does not. None of these changes the core calculus, though: getimg's differentiator is breadth — 43+ models, two endpoints, auditable per-request costs — at prices that are mid-pack rather than cheapest.

## Quick answers

**Is the getimg API free?** No. It's pay-as-you-go against a prepaid balance with a $10 minimum top-up, no subscription, and no monthly minimum.

**What's the cheapest an image costs?** $0.015 on Z-Image Turbo at 1K; rates run up to $0.40 per image across the full catalog depending on model and resolution.

**Does a studio subscription include API access?** No. Two products, two balances, two bills.

**How do I see the exact rate for my model?** The `pricing` field on each model returned by the list-models endpoint, plus the `usage` object in every response — your bill is self-reporting, request by request.

**What happens to generated images?** They and their download links are deleted after 24 hours. Download immediately and store them yourself.

**What about rate limits?** Separate per-minute image and video submission limits plus a shared concurrent cap, scaled to your account and visible in the developer dashboard.

If that pricing shape works for you — pay only for what you generate, see the cost of every request, swap models without rewriting your integration — [👉 getimg's official sign-up and pricing page is here](https://partners.dub.co/getimg-ai/apply?via=frvps-nuai). Create a key, add $10 of credit, and you can have your first image generated in minutes.

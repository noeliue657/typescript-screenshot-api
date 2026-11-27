# TypeScript Screenshot API: Geekflare Best Choice, Actually Cheaper Cost, 500 Free Credits for Early Projects — Which Features Outperform Competitors, How Pricing Scales, and Full Integration Guide (Full Feature Breakdown)

> **Quick hook:** If you've ever built a visual-regression pipeline, a storefront monitor, or an audit-trail generator in TypeScript, you know that "screenshot-as-a-service" feels like a maze of hidden credits, rate-limit surprises, and brittle browser sandboxes. This README walks you through the **Geekflare Screenshot API**, the credit-centric pricing model that most teams actually use, and the engineering trade-offs you'll hit when you try to scale a `typescript screenshot api` in production. We'll unpack the exact parameters you'll pass, the real cost per capture, how to wire the official SDK, and when the annual-billing discount beats a one-time credit pack. All of this is framed by **Geekflare**—the company that has been bootstrapped since 2015, trusted by more than 21,000 businesses, and delivering 99.9% uptime across GCP and Cloudflare.  

---

## How Geekflare Approaches Typescript Screenshot API Without Multiplier Surprises

Geekflare treats every visual capture as a **credit transaction** rather than a per-request dollar charge. The core endpoint is a simple `POST https://api.geekflare.com/screenshot` (see the official docs). When you send a request, the service spins a real Chrome/Chromium instance, renders the page with full JavaScript, applies ad-blocking, hides cookie banners, and bypasses most CAPTCHAs—all **included in the base 5-credit cost**.  

**Core capture parameters**

| Parameter | Default | Typical use-case | Credit impact |
|-----------|---------|------------------|---------------|
| `url` | – | Target page (must be publicly reachable) | – |
| `fullPage` | `false` | Capture the entire scrollable document | – |
| `selector` | – | Capture a single CSS selector; `fallbackToFullPage` can be enabled | – |
| `format` | `png` | Choose `png`, `jpeg`, or `webp`; `quality` 10-100 for lossy formats | – |
| `device` | `desktop` | Switch to `mobile` for responsive testing | – |
| `viewportWidth` / `viewportHeight` | 1280 × 720 | Emulate custom screen sizes (320-3840 px, 240-2160 px) | – |
| `scaleFactor` | `1` | Up to `5` for HiDPI/Retina output | – |
| `theme` | `light` | `dark` or `auto` for CSS media queries | – |
| `delay` | `0` | Wait 0-10 s after load before capture (useful for lazy-loaded content) | – |
| `disableAnimations` | `false` | Freeze CSS/JS animations for deterministic screenshots | – |
| `removeBackground` | `false` | Transparent background for PNG output | – |
| `addTimestamp` | `false` | Watermark with capture time for audit trails | – |
| `highlightLinks` | `false` | Draw bounding boxes around interactive elements for AI-vision pipelines | – |
| `inline` | `false` | Return a Base64-encoded data URI instead of a hosted CDN URL (30-day TTL) | – |
| `proxyCountry` | – | Route request through a rotating proxy in any of 194 countries (paid plans only) | **+4 credits** |

All of the above **except `proxyCountry`** are covered by the **5-credit base price**. If you enable a geo-proxy, you add **4 extra credits**, bringing a single capture to **9 credits**. The proxy feature is only available on paid tiers (Starter, Growth, Business, Enterprise); the Free tier has no proxy access.

**Rate limits and reliability**

Geekflare enforces **requests-per-second (req/s)** limits that are baked into each subscription tier:

| Tier | Req/s limit |
|------|-------------|
| Free | 1 |
| Starter | 5 |
| Growth | 10 |
| Business | 25 |
| Enterprise | up to 1,000 (custom) |

If you exceed the limit, the API returns a `429 Too Many Requests` response; the request does **not** consume credits. Failed renders that return a 5xx error also consume **zero** credits, which protects you from accidental over-spending on flaky pages.

### Why this matters for TypeScript projects

When you embed the screenshot call inside a CI pipeline, a nightly cron, or a real-time storefront monitor, you must align three moving parts:

1. **Credit budget** – How many captures can you afford each month?  
2. **Rate limit** – Does your monitor need to poll 50 pages per second, or is a 5 req/s cadence sufficient?  
3. **Feature set** – Do you need geo-targeted captures, timestamp watermarks, or inline Base64 for downstream image processing?  

Geekflare's credit-first model makes it easy to answer "how many captures can I run?" by simply dividing your monthly credit allowance by the per-capture cost (5 or 9 credits). The next sections show you how to map those numbers to actual plan tiers.

---

## How to Wire Geekflare Into Your Stack

Below are two fully runnable examples that demonstrate a typical `typescript screenshot api` call. The first uses the official Node/TypeScript SDK (`@geekflare/api-node`), and the second shows a raw `curl` request for environments where you prefer plain HTTP.

**Example 1: Node/TypeScript SDK**

```typescript
import { GeekflareClient } from '@geekflare/api-node';

const client = new GeekflareClient({
  apiKey: process.env.GEEKFLARE_API_KEY, // set your x-api-key here
});

async function captureHomepage() {
  const payload = {
    url: 'https://developer.mozilla.org/en-US/docs/Web/HTTP',
    fullPage: true,
    format: 'png',
    device: 'desktop',
    viewportWidth: 1920,
    viewportHeight: 1080,
    scaleFactor: 2,
    theme: 'auto',
    delay: 2,
    addTimestamp: true,
    inline: true, // receive Base64 data URI directly
    // proxyCountry: 'US', // uncomment on paid plan for geo-proxy
  };

  try {
    const response = await client.screenshot(payload);
    console.log('Base64 image data:', response.data);
    // If you need the CDN URL instead, set inline: false
  } catch (err) {
    console.error('Screenshot failed:', err);
  }
}

captureHomepage();
```

**What happens under the hood?**  
- The SDK sends a `POST https://api.geekflare.com/screenshot` request with the `x-api-key` header.  
- Because `inline` is `true`, the response body contains a JSON object with a `data` field holding the Base64-encoded PNG.  
- The call consumes **5 credits** (no proxy).  

**Example 2: cURL (pure HTTP)**

```bash
curl -X POST https://api.geekflare.com/screenshot \
  -H "Content-Type: application/json" \
  -H "x-api-key: $GEEKFLARE_API_KEY" \
  -d '{
        "url": "https://developer.mozilla.org/en-US/docs/Web/HTTP",
        "fullPage": true,
        "format": "png",
        "device": "desktop",
        "viewportWidth": 1280,
        "viewportHeight": 720,
        "scaleFactor": 1,
        "theme": "light",
        "delay": 0,
        "addTimestamp": false,
        "inline": false
      }'
```

The response will be a JSON object with a `url` field pointing to a **30-day hosted CDN image**. If you prefer the inline data, set `"inline": true`. This raw request is handy for scripting in Bash, GitHub Actions, or any environment where installing the SDK isn't practical.

---

## The Credit Math Nobody Puts in the Headline

Understanding credit consumption is the key to avoiding surprise bills. Below we map the **per-capture credit cost** to the **effective dollar cost** for each Geekflare plan, then contrast that with three listed competitors (who charge per-render instead of a shared credit pool).

| Capture type | Credits per call | Free tier (500 credits) | Starter ($19/mo) – $0.0019/credit | Growth ($69/mo) – $0.00069/credit | Business ($349/mo) – $0.000349/credit |
|--------------|------------------|------------------------|-----------------------------------|-----------------------------------|----------------------------------------|
| Standard screenshot (no proxy) | 5 | 100 captures/month | $9.50 per 1 K captures (≈ 2,000 captures) | $3.45 per 1 K captures (≈ 20,000 captures) | $1.75 per 1 K captures (≈ 200,000 captures) |
| Geo-proxy screenshot (proxy + 4) | 9 | – (proxy not on Free) | $17.10 per 1 K captures (≈ 1,000 captures) | $6.21 per 1 K captures (≈ 16,000 captures) | $3.14 per 1 K captures (≈ 32,000 captures) |

> **Example:** A Growth plan holder who needs **15,000** standard screenshots per month will consume **75,000 credits** (15,000 × 5). The Growth tier provides **100,000 credits**, so the workload fits comfortably with room for occasional proxy captures.

**Competitor credit comparison (high-level)**

| Vendor | Pricing model | Typical per-capture cost (approx.) | Notable limitation |
|--------|----------------|-----------------------------------|---------------------|
| Site-Shot | Prepaid packages, monthly tiers | See Site-Shot pricing | Limited rendering options, no AI-vision tooling |
| ScreenshotAPI.net | Tiered per-render pricing | See ScreenshotAPI.net pricing | Smaller geo-proxy footprint, no shared credit pool |
| Urlbox | Tiered render-count packages | See Urlbox pricing | Separate API key for screenshots, no unified credit pool |

Geekflare's **single credit pool** across 14 APIs (including search and web-scraping) means you can shift unused credits from a low-traffic month into a high-traffic sprint without juggling multiple subscriptions. This is the "honest" advantage that most competitors lack.

---

## Which Plan Should You Start With — And When to Upgrade?

Below is a practical mapping from **monthly request volume** to the most cost-effective Geekflare tier. All dollar figures are taken directly from the pricing page; we never sum them into annual totals.

| Monthly requests (captures) | Credits needed (standard) | Recommended tier | Price (monthly) |
|-----------------------------|---------------------------|------------------|-----------------|
| ≤ 100 (≈ 500 credits) | ≤ 500 | **Free** | $0 |
| 2,000 – 9,999 | 10,000 – 49,995 | **Starter** | $19 |
| 10,000 – 49,999 | 50,000 – 249,995 | **Growth** | $69 (or $58 billed yearly) |
| 50,000 – 199,999 | 250,000 – 999,995 | **Business** | $349 |
| ≥ 200,000 | Custom | **Enterprise** (contact sales) | Custom |

**When to add a credit pack?**  
If you sit just above a tier's credit limit, a one-time pack is cheaper than an immediate upgrade. For example, a Growth user needing **110,000** standard captures would exceed the 100,000-credit allowance by **10,000 credits** (cost roughly thirty-four dollars). Buying a **Blaze pack** ($50 for 50,000 credits) covers the overage and leaves you with a buffer for the next month.

---

## Using Geekflare Across Code, AI Agents, and No-Code Flows

Geekflare's ecosystem is deliberately language-agnostic:

| Integration | Package / Tool | How to invoke |
|-------------|----------------|---------------|
| **Node / TypeScript** | `@geekflare/api-node` | `new GeekflareClient({ apiKey })` |
| **Python** | `geekflare-api` (`pip install geekflare-api`) | `from geekflare import GeekflareClient` |
| **LangChain** | `langchain-geekflare` (`pip install langchain-geekflare`) | Use `GeekflareScreenshotTool` in a chain |
| **LlamaIndex** | `llama-index-tools-geekflare` (`pip install llama-index-tools-geekflare`) | Add `GeekflareScreenshotTool` to your index |
| **Vercel AI SDK** | `@geekflare/ai-sdk` | Pass `screenshot` as a tool in `vercel-ai` |
| **MCP (hosted)** | `https://mcp.geekflare.com/mcp` | Choose the "screenshot" tool from the UI or CLI (`npx -y @geekflare/mcp`) |
| **No-code** | n8n, Zapier, Make, Google Sheets | Use the pre-built "Geekflare Screenshot" node/integration (links in the docs) |
| **Companion free tools** | Online Screenshot tool, URL-to-PDF tool | Handy for ad-hoc testing; they hit the same credit pool when you're logged in |

Because all 14 Geekflare APIs share **one API key and one credit pool**, you can, for example, run a nightly screenshot job, a real-time price-monitoring search, and a PDF generation workflow without needing separate credentials. This unified model simplifies CI/CD secrets management and reduces the surface area for accidental over-spending.

---

## Should You Pay Yearly or Stack One-Time Credit Packs?

**Annual billing discount**

- **Growth tier**: $69 /mo when billed monthly, **$58 /mo** when billed yearly (two months free).  
- **Starter** and **Business** tiers do not list a yearly discount on the public page, so the safe assumption is monthly pricing for those plans.  

The discount is **purely a price reduction**; Geekflare does **not** roll over any unused credits from one year to the next. Your credit pool resets on the first day of each billing cycle, whether monthly or yearly.

**Refund guarantee**

If you cancel within **7 days** and have consumed **< 10%** of your allocated credits, Geekflare will issue a full refund. This is useful for proof-of-concept pilots: spin up a Starter plan, run a few hundred captures, and decide whether to stay.

**One-time credit packs**

| Pack | Cost | Credits | Approx. cost per 1 K standard captures |
|------|------|---------|----------------------------------------|
| Spark | $10 | 5,000 | $2.00 |
| Blaze | $50 | 50,000 | $1.00 |
| Inferno | $100 | 100,000 | $1.00 |
| Supernova | $200 | 200,000 | $1.00 |

These packs **expire after one year** and can be stacked on any tier, including Free. They are a pragmatic way to handle seasonal spikes (e.g., a holiday sale that requires extra geo-proxy screenshots) without committing to a higher subscription.

---

## Full Geekflare Tier Matrix and Billing Policies

| Tier | Price | Credits / month | Req/s | Team members | Log retention | Proxy access |
|------|-------|-----------------|-------|--------------|---------------|--------------|
| **Free** | $0 | 500 | 1 | 1 | 7 days | No |
| **Starter** | $19 | 10,000 | 5 | 3 | 30 days | Rotating proxy (+4 credits) |
| **Growth** | $69 /mo or $58 /mo (billed yearly) | 100,000 | 10 | 5 | 30 days | Rotating proxy (+4 credits) |
| **Business** | $349 | 1,000,000 | 25 | 25 | 90 days | Rotating proxy (+4 credits) |
| **Enterprise** | Custom | Custom | up to 1,000 | Custom | Custom | Rotating proxy (+4 credits) |

**Billing policies you must know**

- **No credit rollover** – credits reset on the 1st of each billing cycle.  
- **Usage alerts** – you receive an email at **90%** consumption; requests are paused at **100%** until you add a pack or upgrade.  
- **Failed requests** – 5xx errors and failed captures are **free**; they do not deduct credits.  
- **Refund guarantee** – 7-day money-back if less than 10% of credits were used.  

These policies make the service predictable for compliance-focused teams that need audit-ready logs and guaranteed availability.

---

## The Main Alternatives, Honestly Compared

| Feature | Geekflare | Site-Shot | ScreenshotAPI.net | Urlbox |
|---------|-----------|-----------|-------------------|--------|
| Unified credit pool across 14 APIs | ✅ (single API key) | ❌ (separate services) | ❌ (per-render pricing) | ❌ (screenshots only) |
| Real-browser JS rendering with ad-block, captcha bypass | ✅ (included in 5 credits) | ❌ (basic rendering) | ✅ (lightweight) | ✅ (full-browser) |
| Geo-proxy (194 countries) | ✅ (+4 credits on paid plans) | ❌ | ❌ | ❌ |
| AI-vision helpers (`addTimestamp`, `highlightLinks`) | ✅ | ❌ | ❌ | ❌ |
| Rate limits up to 1,000 req/s (Enterprise) | ✅ | ❌ (lower limits) | ❌ | ❌ |
| No-code integrations (n8n, Zapier, Make) | ✅ | ❌ | ❌ | ❌ |
| Pricing transparency (credits, packs) | ✅ | See Site-Shot pricing | See ScreenshotAPI.net pricing | See Urlbox pricing |
| Uptime SLA | 99.9% (GCP + Cloudflare) | — | — | — |

**Takeaway:** Geekflare's biggest advantage is the **credit-first model** that lets you blend screenshot, search, and scraping workloads under one roof, plus the extensive no-code ecosystem. The trade-offs are the lack of direct bucket uploads and the absence of a GPU-accelerated rendering tier, which some ultra-high-throughput visual-testing shops may need.

---

## Key Engineering Criteria Before You Commit to a Plan

1. **Credit efficiency** – Calculate the total credits per month (standard vs. proxy) and compare against the tier's allocation.  
2. **Rate-limit alignment** – Ensure the tier's `req/s` matches your peak concurrency (e.g., nightly batch vs. real-time monitor).  
3. **Feature completeness** – Do you need timestamp watermarks or inline Base64 for downstream image processing? If yes, Geekflare provides them out-of-the-box.  
4. **Compliance & audit** – 30-day log retention (or longer on Business) and 99.9% uptime are essential for regulated environments.  
5. **Cost predictability** – Credits reset each cycle, and failed requests are free, giving you a clear ceiling on spend.

---

## The Honest Bottom Line: When to Pick Geekflare vs an Alternative

If your workflow already consumes **search, scraping, or SERP** endpoints, the **single-credit pool** makes Geekflare a natural fit. The **5-credit standard screenshot** price is competitive, especially when you factor in the built-in ad-blocking, CAPTCHA bypass, and AI-vision flags. The **Growth tier** (whether monthly or yearly) comfortably supports tens of thousands of captures per month while keeping per-capture cost under $0.004.  

However, if you only ever need a handful of screenshots per month, have no need for geo-proxy, and prefer a pure pay-per-render model without worrying about credits, a lightweight competitor like **Site-Shot** might feel simpler. Teams that require **direct bucket uploads** or **GPU-accelerated rendering** will need to look elsewhere, as Geekflare currently returns only a CDN URL or Base64.  

Overall, the **customer sentiment** is extremely positive: 4.9 overall rating, with G2 4.8, Google 4.9, and Product Hunt 5.0. Coupled with **99.9% uptime**, Geekflare is a reliable, credit-transparent choice for any TypeScript-heavy visual verification pipeline.

---

## Frequently Asked Questions

**Does Geekflare roll over unused credits?**  
No. Credits reset on the first day of each billing cycle, whether you are on a monthly or yearly plan.

**Can I use the Screenshot API without a credit pack on the Free tier?**  
Yes, the Free tier includes 500 credits per month, which translates to 100 standard screenshots (5 credits each). Proxy captures are not available on Free.

**What happens if I exceed my plan's request-per-second limit?**  
The API returns a `429 Too Many Requests` response. The request does not consume credits, and you can retry after a short back-off.

**Is there a way to get a direct S3 or GCS upload from the screenshot endpoint?**  
No. The service returns either a 30-day hosted CDN URL or an inline Base64 data URI. You can pipe the result to your own storage in a post-process step.

**How does the annual-billing discount compare to buying a credit pack?**  
The Growth tier's yearly price is $58 /mo (two months free) versus $69 /mo monthly. If you consistently need near-full credit utilization, the yearly discount is cheaper than stacking a Blaze pack ($50) on top of a monthly plan. Use the credit-budget calculator above to decide which is more economical for your workload.

---  

**Sources**

- [About Geekflare – uptime & company info](https://geekflare.com/about/)  
- [Geekflare pricing page](https://geekflare.com/pricing/)  
- [Screenshot API docs](https://docs.geekflare.com/guides/screenshot.md)  
- [API credit mapping rules](https://docs.geekflare.com/api-credit-mapping.md)  
- [Integrations overview](https://docs.geekflare.com/integrations.md)  
- [MCP overview](https://docs.geekflare.com/mcp/overview.md)  
- [Customer testimonials](https://geekflare.com/testimonials/)  
- Site-Shot pricing  
- ScreenshotAPI.net pricing  
- Urlbox pricing  
- [Developer.mozilla.org HTTP reference](https://developer.mozilla.org/en-US/docs/Web/HTTP)

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=soft&color=gradient&customColorList=2&height=150&section=header&text=Elimek&fontSize=50&fontColor=B07A8A&animation=fadeIn" />
</p>

<p align="center">
  <b>Elimek</b> · AI Engineer in Hong Kong
  <br>
  <b>I build LLM agents for ecommerce that run in production — eval first, draft-only by default, no fabricated facts.</b>
  <br>
  <sub>Contact: <a href="mailto:22451455@life.hkbu.edu.hk">22451455@life.hkbu.edu.hk</a> · Site: <a href="https://elimek.pages.dev">elimek.pages.dev</a></sub>
</p>

---

## Proof, not adjectives

- **Support-agent demo eval: 20/20** on its public eval set — drafts must pass a routing gate and a verified fact pack; a fabricated fact vetoes the whole draft.
- The demos below are de-sensitised versions of **real production workflows** (Shopify / Magento support and checkout). No keys, no customer data, no unpublished numbers.
- Working style is public: every production failure becomes a regression test and a written post-mortem with an interview-ready story.

## Now — a 90-day public build log (20 Dec 2026 → 19 Mar 2027)

One shippable work per week, in the open. Current arc:

1. Production support agents: eval harnesses, stale-state guards, human-approval gates
2. Sub-agent orchestration on real tasks: brief → dispatch → independent verification
3. Turning the methods into small sellable products (first one live: the 100x Optimization Prompt Pack)

## Featured work

| Project | What it proves |
|---|---|
| 🎧 **[Support Agent Demo](https://github.com/Elimek/support-agent-demo)** | Customer-support agent that drafts replies with a routing gate + verified fact pack, strict word caps, and an eval harness that vetoes fabricated facts. Eval: 20/20. |
| 🧪 **[Eval & Harness Lab](https://github.com/Elimek/synthetic-cs-draft-checks)** | Synthetic fixtures for the unglamorous part of production agents: [draft checks](https://github.com/Elimek/synthetic-cs-draft-checks), [harness sensitivity audit](https://github.com/Elimek/harness-sensitivity-audit), [ticket-queue harness](https://github.com/Elimek/ticket-queue-harness), [memory fixtures](https://github.com/Elimek/synthetic-cs-draft-memory-checks). All data synthetic; nothing connects to a real store or mailbox. |
| 🛒 **[Checkout Rescue Demo](https://github.com/Elimek/checkout-rescue-demo)** | Checkout agent that scores abandoned checkouts and prepares recovery drafts for human review — no auto-send. Built from a production ecommerce workflow. |
| 🔁 **[Idempotent Returns Guard](https://github.com/Elimek/idempotent-returns-guard)** | Offline guard fixture for Shopify's 2027-01 returns mutations (`returnRequest` / `returnCreate` / `returnProcess`): idempotency keys, synthetic orders only, and a human-approval gate before any refund step. |
| 🧭 **[OPC Board](https://github.com/Elimek/opc-board)** | One-person-company operating system: Naval, Buffett, Musk, Dan Koe and others distilled into deployable SKILLs. |
| 🔍 **[Weibo RAG Pipeline](https://github.com/Elimek/weibo-rag-pipeline)** | Personal RAG knowledge base over Weibo history — full crawl, Chinese embeddings, precise time-based retrieval. |

More skills and perspective repos: [Dan Koe Perspective](https://github.com/Elimek/dan-koe-perspective) · [Lidangzzz Perspective](https://github.com/Elimek/lidangzzz-perspective) · [UI Skill](https://github.com/Elimek/ui-skill) · [Stock Breakout Multi-Agent](https://github.com/Elimek/stock-breakout-multi-agent) · [JobsDB Insight](https://github.com/Elimek/jobsdb-insight-web)

## How I work

1. **Eval before ship.** If it has no test set, it is a demo, not a product.
2. **Draft-only by default.** Anything that sends, refunds, or moves money stops at a human-approval gate.
3. **Failures are assets.** Every bug gets a regression test that pins it, and a post-mortem written to be retold.
4. **Public, but de-sensitised.** Methods and fixtures are open; keys, customer PII and unpublished financials never leave the building.

```yaml
stack:
  - LLM agents & tool-use (Python, TypeScript)
  - Eval harnesses & regression fixtures
  - RAG & retrieval pipelines
  - Multi-agent orchestration (brief / dispatch / verify)
  - Ecommerce: Shopify, Magento, Freshdesk
  - Prototyping: Rust Shopify Functions, Cloudflare Workers
current_focus:
  - Production agent evaluation & stale-state failure modes
  - Sub-agent orchestration on real work, verified against raw data
  - Small digital products built from production methods
```

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Elimek&show_icons=true&theme=shadow_red&hide_border=true&count_private=true&include_all_commits=true&bg_color=FFF0F3&title_color=B07A8A&text_color=8B5E6B&icon_color=FFB5C2&border_color=FFCDD4&border_radius=16" height="160em" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Elimek&layout=compact&theme=shadow_red&hide_border=true&langs_count=8&bg_color=FFF0F3&title_color=B07A8A&text_color=8B5E6B&border_color=FFCDD4&border_radius=16" height="160em" />
</p>

<div align="center">
  <sub>☕ + ✨ = 🚀 · made with 🎀 light pink & glass vibes</sub>
</div>

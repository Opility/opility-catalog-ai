<div align="center">

<img src="./docs/assets/banner.svg" alt="Opility Catalog AI — Product facts in. Multilingual listings out." width="100%" />

# Opility Catalog AI

**Turn verified product details into clear, market-ready listing drafts — in your customers' language.**

Meet Ella, an AI-powered e-commerce listing and localization assistant: multilingual copy,
SEO metadata suggestions, and a built-in pre-publication review, all grounded in the
product facts you provide.

[![Next.js](https://img.shields.io/badge/Next.js-15.5-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![pnpm](https://img.shields.io/badge/pnpm-11-F69220?logo=pnpm&logoColor=white)](https://pnpm.io/)
[![CI](https://github.com/Opility/opility-catalog-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/Opility/opility-catalog-ai/actions/workflows/ci.yml)
[![License: MIT (upstream)](https://img.shields.io/badge/license-MIT_(upstream_Dify)-blue.svg)](./LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/Opility/opility-catalog-ai)](https://github.com/Opility/opility-catalog-ai/commits)

[Opility](https://www.opility.com) · Build • Automate • Grow

</div>

> **Honest status up front:** this is a working, customized frontend for a hosted Dify
> agent, currently intended for **private preview**. The hosted Ella agent has a recorded
> end-to-end listing flow (see below); the custom frontend has passed install, typecheck,
> lint, a standalone production build, integrity checks, and HTTP smoke tests against a
> local fixture. Browser acceptance, an authenticated Dify Service API test, and
> production deployment validation are **not done yet** — see [Status & roadmap](#status--roadmap).

## Why this exists

Writing one good product listing is work. Writing it again for every language and
marketplace — without inventing specs the product doesn't have — is where listings go
wrong. Catalog AI keeps the merchant's verified facts at the center: Ella asks for the
details first, drafts from those details only, flags what's missing or unsupported, and
leaves publishing to a human.

## What Ella helps you create

- **Product listing drafts** — readable titles, selling points, and descriptions based on the facts you provide.
- **Multilingual localization** — language- and market-specific product copy, including demonstrated English and Hebrew drafts.
- **SEO-ready suggestions** — suggested titles, descriptions, and URL handles (not a claim of live keyword research).
- **Listing improvement** — revise existing product content while keeping verified information intact.
- **Platform-oriented drafting** — content structured for Shopify, Amazon, Shopee, and other marketplaces, with platform policy verification left to the publisher.
- **Pre-publication checks** — flags missing details, unsupported claims, and items a merchant should confirm before publishing.

**What it does not do:** it does not automatically publish products to a store, and it
does not verify that a listing complies with every marketplace policy. All outputs are
drafts for human review.

## A real example: one product, two languages

In the captured live test, Ella received facts about a DemoBrand 750 ml blue
stainless-steel water bottle with a leak-resistant lid and reusable design, and was asked
for US English and Hebrew listing drafts, suggested SEO metadata, and a pre-publication
review.

| What was checked | What the captured run shows |
| --- | --- |
| Guided intake | Ella asked for verified product details before drafting |
| Listing content | Title, up to five selling points, and a short description |
| Localization | Separate US English and Hebrew drafts |
| SEO suggestions | Suggested SEO titles, descriptions, and URL handle |
| Claim safeguards | Missing details flagged; the response stated no store changes were made |

<div align="center">
<img src="./public/proof/15_live-public-app-user-flow-begins.webp" alt="Real Opility Catalog AI conversation where Ella asks for verified product facts" width="880" />
<br /><sub>Real conversation · Ella requests product facts before drafting</sub>
<br /><br />
<img src="./public/proof/16_live-public-app-successful-listing-output.webp" alt="Verified product details entered in the live Opility Catalog AI app" width="880" />
<br /><sub>Published-app test input · DemoBrand reusable bottle · US English and Hebrew requested</sub>
</div>

Read the [captured Shopify response](./evidence/tests/live-published-shopify-response.md),
browse the [full build timeline](./evidence/case-study/docs/ACTUAL-BUILD-TIMELINE.md), or
open `/proof` when the frontend runs locally for the visual case study.

## How it works

```mermaid
flowchart LR
    Merchant([Merchant]) -->|verified product facts| UI[Catalog AI frontend<br/>Next.js 15.5 · React 19]
    UI -->|server-side proxy<br/>key never reaches browser| Proxy[API routes / service layer]
    Proxy -->|Dify conversation API| Agent[Ella agent<br/>hosted on Dify]
    Agent -->|drafts + SEO suggestions<br/>+ pre-publication flags| Proxy
    Proxy --> UI
    UI -->|human review| Merchant
    Merchant -.->|publishes manually| Store[Shopify / Amazon / Shopee / …]
```

The Dify API key stays server-side; the browser only talks to this app's own routes.
The development preview is additionally gated by HTTP Basic authentication.

## Quick start

Prerequisites: **Node.js 22+**, **pnpm 11**, and an authorized Dify Service API key for
the Ella agent.

```bash
pnpm install --frozen-lockfile
cp .env.example .env.local
# then edit .env.local (placeholders only — never commit real values)
pnpm dev
```

Open <http://localhost:3000> for the frontend and <http://localhost:3000/proof> for the
evidence page.

### Environment variables

Set these in `.env.local` (see `.env.example`):

| Variable | Purpose |
| --- | --- |
| `DIFY_API_KEY` | Dify Service API key for the Ella agent (server-side only) |
| `DIFY_API_URL` | Dify API base URL |
| `DIFY_PREVIEW_PASSWORD` | Password for the private-preview Basic auth (username `preview`) |

> **Security:** never commit `.env.local`, and never expose the Dify key through
> `NEXT_PUBLIC_` variables. Before inviting public traffic, production access needs
> appropriate abuse controls, rate limits, a privacy review, and deployment validation.

### Scripts

| Command | What it does |
| --- | --- |
| `pnpm dev` | Start the Next.js dev server |
| `pnpm build` | Production build |
| `pnpm start` | Serve the production build |
| `pnpm typecheck` | `tsc --noEmit` |
| `pnpm lint` | ESLint over the repo |

## Project structure

```text
app/                 Next.js application and server routes
app/proof/           Visual build and testing case study
public/opility/      Opility Catalog AI identity assets
public/proof/        Cropped, real app screenshots
service/             API integration layer
config/              Application configuration
i18n/                Internationalization resources (i18next)
evidence/            Build documentation and QA records
docs/                Architecture and implementation notes
tests/               Project-specific checks
```

## Status & roadmap

**Verified so far**

- Hosted Ella agent: recorded Shopify sample with bilingual (English/Hebrew) listing
  drafts, SEO suggestions, and a pre-publication review.
- Custom frontend: dependency install, typecheck, lint (38 warnings), standalone
  production build, 10 integrity checks, and HTTP smoke tests against a local fixture —
  see the [verification report](./docs/WORK-MODE-VERIFICATION.md).

**Not done yet (roadmap)**

- [ ] Browser acceptance testing of the custom frontend
- [ ] Authenticated Dify Service API integration test end to end
- [ ] Rate limiting and abuse controls for public access
- [ ] Dependency audit remediation
- [ ] Production deployment and deployment validation

Until those land, treat this as a private-preview project, not a production service.

## Contributing

Issues and pull requests are welcome. Please keep changes honest and evidence-based:
don't add claims, metrics, or screenshots that aren't real, and run `pnpm typecheck`
and `pnpm lint` before opening a PR. Never commit secrets or `.env.local`.

## Credits & license

Opility Catalog AI is an [Opility](https://www.opility.com) project; Ella is the
assistant identity and user experience.

Portions of the frontend were customized from the upstream
[Dify](https://github.com/langgenius/dify) `langgenius/webapp-conversation` client.
The upstream **MIT** copyright and license notices are preserved in
[`LICENSE`](./LICENSE) — credit to the Dify team and contributors. Opility brand assets
and original project screenshots are not automatically licensed under that third-party
MIT notice. This repository is not a proprietary or independently sellable product; it
is an Opility-branded customization built on open-source foundations.

<div align="center">

**From product facts to multilingual listings — with Ella.**

[Opility — Build • Automate • Grow](https://www.opility.com)

</div>

# Takealot

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Takealot is South Africa's largest online retailer and the flagship brand of the Takealot Group, a Cape Town-headquartered e-commerce holding company that is majority-owned (approximately 96%) by Naspers through its consumer-internet arm Prosus. The Group operates a connected ecosystem of consumer brands — Takealot.com (general merchandise marketplace), Mr D (on-demand food and grocery delivery), Superbalist.com (fashion and homeware, divested in September 2024 to a South African consortium led by Blank Canvas Capital but historically associated with the Group), and TFS (Takealot Fulfilment Services, the Group's first- and last-mile logistics arm) — and employs more than 7,300 people across South Africa. Takealot.com itself is a 1P-plus-3P hybrid marketplace where Takealot Retail sells its own inventory alongside thousands of third-party Marketplace sellers; sellers list, price, fulfil, and analyse their offers through the Seller Portal at seller.takealot.com and programmatically via the public Takealot Seller API. The Seller API is the company's primary external developer surface — a Swagger 2.0 / OpenAPI REST API at seller-api.takealot.com that exposes offer management (single and 10,000-item batch create / update / patch), stock-health and storage-fee diagnostics, and sales / order / customer-invoice reporting, authenticated with per-seller API keys minted from the Seller Portal and governed by per-key rate-limit headers (x-RateLimit-Limit / Remaining / Reset). There is no public buyer-side / catalog / consumer-facing API, no published OAuth flow, no webhook surface, no SDKs, no CLI, and no developer Slack / forum; the Group's GitHub presence (TAKEALOT org) is a small set of archived infrastructure forks (Diamond, statsite, kafka-connect-bigquery, protoc-gen-bq-schema, Newtonsoft.Json, Lithium) rather than a maintained developer platform. The Seller API is the integration point that powers South Africa's marketplace-listing tool ecosystem (Stock2Shop, Wherehouse, Flowgear, OrderEazi, and similar) and is the canonical artifact to profile for any Takealot capability work.

**Areas:** Commerce · E-Commerce · Marketplace · Retail · Marketplace Sellers · Offers · Order · Sales · Stock Management · Fulfilment · Logistics · Food Delivery

## Takealot on APIs.io

Everything profiled for Takealot is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/takealot/](https://apis.io/providers/takealot/)** — or go straight to one of the APIs or properties below.

### APIs (12)

- [Takealot Create a batch API](https://apis.io/apis/takealot/takealot-create-a-batch-api/) — The Create a batch API from Takealot — 1 operation(s) for create a batch.
- [Takealot Create an offer API](https://apis.io/apis/takealot/takealot-create-an-offer-api/) — The Create an offer API from Takealot — 2 operation(s) for create an offer.
- [Takealot Get a batch API](https://apis.io/apis/takealot/takealot-get-a-batch-api/) — The Get a batch API from Takealot — 1 operation(s) for get a batch.
- [Takealot Get an offer API](https://apis.io/apis/takealot/takealot-get-an-offer-api/) — The Get an offer API from Takealot — 2 operation(s) for get an offer.
- [Takealot Get offers API](https://apis.io/apis/takealot/takealot-get-offers-api/) — The Get offers API from Takealot — 1 operation(s) for get offers.
- [Takealot Get offers count API](https://apis.io/apis/takealot/takealot-get-offers-count-api/) — The Get offers count API from Takealot — 1 operation(s) for get offers count.
- [Takealot Get stock counts API](https://apis.io/apis/takealot/takealot-get-stock-counts-api/) — The Get stock counts API from Takealot — 1 operation(s) for get stock counts.
- [Takealot Get stock health API](https://apis.io/apis/takealot/takealot-get-stock-health-api/) — The Get stock health API from Takealot — 1 operation(s) for get stock health.
- [Takealot sales summary API](https://apis.io/apis/takealot/takealot-sales-summary-api/) — The sales summary API from Takealot — 1 operation(s) for sales summary.
- [Takealot Update an offer API](https://apis.io/apis/takealot/takealot-update-an-offer-api/) — The Update an offer API from Takealot — 2 operation(s) for update an offer.
- [Takealot view sales API](https://apis.io/apis/takealot/takealot-view-sales-api/) — The view sales API from Takealot — 1 operation(s) for view sales.
- [Takealot view sales orders API](https://apis.io/apis/takealot/takealot-view-sales-orders-api/) — The view sales orders API from Takealot — 2 operation(s) for view sales orders.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Takealot Agentic Access](https://apis.io/agentic-access/takealot/takealot-agentic-access/)

#### JSON Schema (11)

The data models the API reads and writes.

- [CustomerInvoicesResponse](https://apis.io/schemas/takealot/takealot-customer-invoices-response/)
- [SalesSummaryResponse](https://apis.io/schemas/takealot/takealot-sales-summary-response/)
- [V2Offer](https://apis.io/schemas/takealot/takealot-v2-offer/)
- [V2OfferBatch](https://apis.io/schemas/takealot/takealot-v2-offer-batch/)
- [V2OfferBatchCreateUpdate](https://apis.io/schemas/takealot/takealot-v2-offer-batch-create-update/)
- [V2OfferSingleCreate](https://apis.io/schemas/takealot/takealot-v2-offer-single-create/)
- [V2OfferSingleUpdate](https://apis.io/schemas/takealot/takealot-v2-offer-single-update/)
- [V2OfferUpdateSuccessResponse](https://apis.io/schemas/takealot/takealot-v2-offer-update-success-response/)
- [V2Offers](https://apis.io/schemas/takealot/takealot-v2-offers/)
- [ViewSalesOrdersResponse](https://apis.io/schemas/takealot/takealot-view-sales-orders-response/)
- [ViewSalesResponse](https://apis.io/schemas/takealot/takealot-view-sales-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Takealot Context](https://apis.io/jsonld/takealot/takealot-context/)

#### Collections (13)

Postman and Open Collection request collections.

- [Takealot Seller Create a batch API](https://apis.io/collections/takealot/open-takealot-create-a-batch-api/)
- [Takealot Seller Create a batch Create an offer API](https://apis.io/collections/takealot/open-takealot-create-an-offer-api/)
- [Takealot Seller Create a batch Get a batch API](https://apis.io/collections/takealot/open-takealot-get-a-batch-api/)
- [Takealot Seller Create a batch Get an offer API](https://apis.io/collections/takealot/open-takealot-get-an-offer-api/)
- [Takealot Seller Create a batch Get offers API](https://apis.io/collections/takealot/open-takealot-get-offers-api/)
- [Takealot Seller Create a batch Get offers count API](https://apis.io/collections/takealot/open-takealot-get-offers-count-api/)
- [Takealot Seller Create a batch Get stock counts API](https://apis.io/collections/takealot/open-takealot-get-stock-counts-api/)
- [Takealot Seller Create a batch Get stock health API](https://apis.io/collections/takealot/open-takealot-get-stock-health-api/)
- [Takealot Seller Create a batch sales summary API](https://apis.io/collections/takealot/open-takealot-sales-summary-api/)
- [Takealot Seller API](https://apis.io/collections/takealot/open-takealot-seller/)
- [Takealot Seller Create a batch Update an offer API](https://apis.io/collections/takealot/open-takealot-update-an-offer-api/)
- [Takealot Seller Create a batch view sales API](https://apis.io/collections/takealot/open-takealot-view-sales-api/)
- [Takealot Seller Create a batch view sales orders API](https://apis.io/collections/takealot/open-takealot-view-sales-orders-api/)

#### Overlays (2)

OpenAPI overlays, including conversational phrasing for each operation.

- [Takealot Get Offers Api Certification Overlay](https://apis.io/overlays/takealot/takealot-get-offers-api-certification-overlay/)
- [Takealot Get Offers Count Api Certification Overlay](https://apis.io/overlays/takealot/takealot-get-offers-count-api-certification-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Takealot API Rules](https://apis.io/rules/takealot/takealot-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Takealot Domain Security](https://apis.io/security/takealot/takealot-domain-security/)
- [Takealot Vulnerability Disclosure](https://apis.io/security/takealot/takealot-vulnerability-disclosure/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.takealot.com)
- [Security](https://www.takealot.com/help/responsible-disclosure-policy)
- [Privacy policy](https://www.takealot.com/help-centre/legal/privacy-policy)

## API Evangelist rating

**Kin Score 29.2** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 67.9 |
| Contract quality | 50.6 |
| Contract governance | 13.6 |
| Operational transparency | 14.3 |
| Developer ergonomics | 21.4 |
| Access clarity | 8.5 |

**Agent readiness 21.4** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | verified |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | — |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 21.6** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/takealot/](https://apis.io/providers/takealot/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Takealot: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/takealot/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).

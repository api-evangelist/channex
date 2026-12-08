# Channex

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

Channex is a white-label hotel channel manager API that gives Property Management Systems and booking engines a single JSON-based REST integration to distribute availability, rates, and restrictions (ARI) to Booking.com, Airbnb, Expedia, and 50+ other OTAs, and to receive bookings back in real time via webhooks.

**Areas:** Hospitality · Channel Manager · Hotel Distribution · OTA · Booking

## Channex on APIs.io

Everything profiled for Channex is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/channex/](https://apis.io/providers/channex/)** — or go straight to one of the APIs or properties below.

### APIs (29)

- [Channex ARI API](https://apis.io/apis/channex/channex-ari-api/) — Availability, Rates, and Inventory (restrictions).
- [Channex Bookings API](https://apis.io/apis/channex/channex-bookings-api/) — Retrieve and manage bookings and booking revisions.
- [Channex Properties API](https://apis.io/apis/channex/channex-properties-api/) — Manage properties (hotels, apartments, vacation rentals).
- [Channex Rate Plans API](https://apis.io/apis/channex/channex-rate-plans-api/) — Manage pricing plans for room types.
- [Channex Room Types API](https://apis.io/apis/channex/channex-room-types-api/) — Manage room types under a property.
- [Channex Webhooks API](https://apis.io/apis/channex/channex-webhooks-api/) — Manage event notification callbacks.
- [Channex Applications API](https://apis.io/apis/channex/channex-applications-api/) — Applications extending Channex (PCI, Messages, payment and PMS integrations): the available catalog and per-property installations.
- [Channex Authentication API](https://apis.io/apis/channex/channex-authentication-api/) — User accounts and sessions: sign-up and confirmation, sign-in with multi-factor verification, OAuth session exchange, token refresh, sign-out, and password…
- [Channex Authorize.net App API](https://apis.io/apis/channex/channex-authorize-net-app-api/) — Authorize.net Application actions: tokenize a booking's card into an Authorize.net customer profile.
- [Channex Booking CRS API](https://apis.io/apis/channex/channex-booking-crs-api/) — Creating and updating bookings from your own system rather than receiving them from a channel, including bookings that originated at an OTA. Requires the…
- [Channex Booking Messages API](https://apis.io/apis/channex/channex-booking-messages-api/) — Chat with guests at the booking level: read and send the messages of a booking, and fetch them from the channel on demand. Requires the Messages & Reviews…
- [Channex Booking Payments API](https://apis.io/apis/channex/channex-booking-payments-api/) — Payments of a booking: list them and process charges, pre-authorizations, settlements, voids, and refunds. Requires the Payments application installed on…
- [Channex Booking Payouts API](https://apis.io/apis/channex/channex-booking-payouts-api/) — What Booking.com pays out for a booking: the payout details, the price breakdown behind them, and the bank transfer payout. Available for bookings that came…
- [Channex Booking Reporting API](https://apis.io/apis/channex/channex-booking-reporting-api/) — Reports sent back to the OTA about what happened with a booking: a guest no-show, invalid credit card details, a cancellation caused by them, a change of…
- [Channex Channel Availability Rules API](https://apis.io/apis/channex/channex-channel-availability-rules-api/) — Availability overrides (stop-sales, offsets, caps) for specific Room Types and Channels over a date range — closing out a channel for a holiday week, or…
- [Channex Facilities API](https://apis.io/apis/channex/channex-facilities-api/) — Read-only dictionary of property- and room-type-level facilities (amenities). Channex maintains both dictionaries; they cannot be added to through the API.…
- [Channex Group Users API](https://apis.io/apis/channex/channex-group-users-api/) — Manage Group Users — a user's membership of a Group, which grants them access to every Property in it. A membership carries a role and, optionally, access…
- [Channex Groups API](https://apis.io/apis/channex/channex-groups-api/) — Manage Groups — sets of Properties you manage together, and the users who may reach them. Every Property belongs to at least one Group and may belong to…
- [Channex Hotel Policies API](https://apis.io/apis/channex/channex-hotel-policies-api/) — Manage Hotel Policies — general property rules: check-in/out windows, guest limits, internet, parking, pets, and smoking. A policy belongs to one property,…
- [Channex Live Feed API](https://apis.io/apis/channex/channex-live-feed-api/) — Feed of notable account events (new bookings, synchronization errors, guest requests): list and read them, and resolve actionable guest requests.
- [Channex Payment App API](https://apis.io/apis/channex/channex-payment-app-api/) — Payment Application actions: connect and manage payment providers, report on transactions, and export them to CSV.
- [Channex Photos API](https://apis.io/apis/channex/channex-photos-api/) — Upload and manage Property and RoomType photos.
- [Channex Property Users API](https://apis.io/apis/channex/channex-property-users-api/) — Manage Property Users — a user's access to a single Property. An access carries a role and, optionally, access policy overrides on top of it, and ownership…
- [Channex Reference Data API](https://apis.io/apis/channex/channex-reference-data-api/) — Static reference lists: time zones and supported currencies.
- [Channex Stripe Tokenization App API](https://apis.io/apis/channex/channex-stripe-tokenization-app-api/) — Stripe Tokenization Application actions: tokenize a booking's card into a Stripe token or payment method.
- [Channex Tasks API](https://apis.io/apis/channex/channex-tasks-api/) — Read-only log of asynchronous tasks processed for a Property (channel syncs, scheduled updates), with timing and outcome.
- [Channex Tax Sets API](https://apis.io/apis/channex/channex-tax-sets-api/) — Manage Tax Sets — named groups of Taxes applied to Rate Plans, with the order the taxes are calculated in. The first set of a Property becomes its default…
- [Channex Taxes API](https://apis.io/apis/channex/channex-taxes-api/) — Manage Taxes — individual charges (VAT, city tax, fees) applicable to a Rate Plan or Property. Taxes reach a Rate Plan grouped in a Tax Set.
- [Channex Webhook Signing Keys API](https://apis.io/apis/channex/channex-webhook-signing-keys-api/) — HMAC keys that sign webhook deliveries, so that a receiving endpoint can tell that a callback came from Channex and that its body was not altered on the…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Channex Webhooks](https://apis.io/asyncapis/channex/channex-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Channex Agentic Access](https://apis.io/agentic-access/channex/channex-agentic-access/)

#### JSON Schema (97)

The data models the API reads and writes.

- [Applications.ApplicationInstallationCreateRequest](https://apis.io/schemas/channex/channex-applications-application-installation-create-request/)
- [Applications.ApplicationInstallationResource](https://apis.io/schemas/channex/channex-applications-application-installation-resource/)
- [Applications.ApplicationResource](https://apis.io/schemas/channex/channex-applications-application-resource/)
- [Applications.InstalledApplicationResource](https://apis.io/schemas/channex/channex-applications-installed-application-resource/)
- [Authentication.CurrentUserResource](https://apis.io/schemas/channex/channex-authentication-current-user-resource/)
- [AuthorizeNet.AuthorizeNetCustomerDocument](https://apis.io/schemas/channex/channex-authorize-net-authorize-net-customer-document/)
- [AuthorizeNet.AuthorizeNetCustomerRequest](https://apis.io/schemas/channex/channex-authorize-net-authorize-net-customer-request/)
- [BookingPayments.PaymentAmountRequest](https://apis.io/schemas/channex/channex-booking-payments-payment-amount-request/)
- [BookingPayments.PaymentDocument](https://apis.io/schemas/channex/channex-booking-payments-payment-document/)
- [BookingPayments.PaymentIdRequest](https://apis.io/schemas/channex/channex-booking-payments-payment-id-request/)
- [BookingPayments.PaymentListDocument](https://apis.io/schemas/channex/channex-booking-payments-payment-list-document/)
- [BookingPayments.RefundPaymentRequest](https://apis.io/schemas/channex/channex-booking-payments-refund-payment-request/)
- [BookingRevisions.BookingRevision](https://apis.io/schemas/channex/channex-booking-revisions-booking-revision/)
- [BookingRevisions.BookingRevisionRelationships](https://apis.io/schemas/channex/channex-booking-revisions-booking-revision-relationships/)
- [Bookings.BookingComBankTransferPayout](https://apis.io/schemas/channex/channex-bookings-booking-com-bank-transfer-payout/)
- [Bookings.BookingComPayoutDetails](https://apis.io/schemas/channex/channex-bookings-booking-com-payout-details/)
- [Bookings.BookingComPriceBreakdown](https://apis.io/schemas/channex/channex-bookings-booking-com-price-breakdown/)
- [Bookings.BookingCreateRequest](https://apis.io/schemas/channex/channex-bookings-booking-create-request/)
- [Bookings.BookingResource](https://apis.io/schemas/channex/channex-bookings-booking-resource/)
- [Bookings.BookingShortResource](https://apis.io/schemas/channex/channex-bookings-booking-short-resource/)
- [Bookings.BookingUpdateRequest](https://apis.io/schemas/channex/channex-bookings-booking-update-request/)
- [Bookings.GuestMisconductRequest](https://apis.io/schemas/channex/channex-bookings-guest-misconduct-request/)
- [Bookings.MisconductCategories](https://apis.io/schemas/channex/channex-bookings-misconduct-categories/)
- [Bookings.NoShowReportRequest](https://apis.io/schemas/channex/channex-bookings-no-show-report-request/)
- [Bookings.StayChangeRequest](https://apis.io/schemas/channex/channex-bookings-stay-change-request/)
- …and 72 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Channex Context](https://apis.io/jsonld/channex/channex-context/)

#### Collections (8)

Postman and Open Collection request collections.

- [Channex API](https://apis.io/collections/channex/open-channex/)
- [Channex ARI API](https://apis.io/collections/channex/open-channex-ari-api/)
- [Channex ARI Bookings API](https://apis.io/collections/channex/open-channex-bookings-api/)
- [Channex ARI Channels API](https://apis.io/collections/channex/open-channex-channels-api/)
- [Channex ARI Properties API](https://apis.io/collections/channex/open-channex-properties-api/)
- [Channex ARI Rate Plans API](https://apis.io/collections/channex/open-channex-rate-plans-api/)
- [Channex ARI Room Types API](https://apis.io/collections/channex/open-channex-room-types-api/)
- [Channex ARI Webhooks API](https://apis.io/collections/channex/open-channex-webhooks-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Channex API Rules](https://apis.io/rules/channex/channex-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Channex Authentication](https://apis.io/security/channex/channex-authentication/)
- [Channex Domain Security](https://apis.io/security/channex/channex-domain-security/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [Channex Plans Pricing](https://apis.io/plans/channex/channex-plans-pricing/)
- [Channex Price Estimates](https://apis.io/plans/channex/channex-price-estimates/)

#### Rate limits (1)

Published request limits.

- [Channex Rate Limits](https://apis.io/rate-limits/channex/channex-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Channex Finops](https://apis.io/finops/channex/channex-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://channex.io/)
- [Documentation](https://docs.channex.io/)
- [Getting started](https://help.channex.io/en/collections/6458415-setup-and-onboarding)
- [API reference](https://docs.channex.io/api-v.1-documentation/api-reference)
- [Pricing](https://channex.io/pricing)
- [Support](https://help.channex.io/en/)
- [Changelog](https://docs.channex.io/changelog)
- [Blog](https://channex.io/blog)
- [Privacy policy](https://channex.io/privacy)
- [GitHub](https://github.com/ChannexIO)

## API Evangelist rating

**Kin Score 40.0** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 68.1 |
| Contract governance | 13.6 |
| Operational transparency | 33.3 |
| Developer ergonomics | 25.0 |
| Access clarity | 34.0 |

**Agent readiness 34.3** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | verified |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | documented (partial credit) |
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
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 5.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/channex/](https://apis.io/providers/channex/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Channex: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/channex/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).

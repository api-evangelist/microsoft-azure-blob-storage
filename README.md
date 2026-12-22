# Azure Blob Storage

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

Microsoft Azure Blob Storage is a service for storing large amounts of unstructured object data, such as text or binary data, that can be accessed from anywhere in the world via HTTP or HTTPS. Its date-versioned REST API (x-ms-version, latest 2027-03-07) manages containers and block, append and page blobs at https://{accountName}.blob.core.windows.net, with official SDKs for .NET, Java, JavaScript, Python, Go and Rust, the Azure CLI, and storage tools in the Azure MCP Server.

**Areas:** Microsoft Azure · Blobs · Cloud Storage · Microsoft · Object Storage · Storage

## Azure Blob Storage on APIs.io

Everything profiled for Azure Blob Storage is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/microsoft-azure-blob-storage/](https://apis.io/providers/microsoft-azure-blob-storage/)** — or go straight to one of the APIs or properties below.

### APIs (8)

- [Azure Data Lake Storage Gen2 REST API](https://apis.io/apis/microsoft-azure-blob-storage/azure-data-lake-storage-gen2-rest-api/) — The Azure Data Lake Storage Gen2 REST APIs allow interaction with Azure Blob Storage through a file system interface. They enable creation and management of…
- [Azure Blob Storage Azure Storage Blob Service API](https://apis.io/apis/microsoft-azure-blob-storage/microsoft-azure-blob-storage-azure-storage-blob-service-api/) — The Azure Storage Blob Service API from Azure Blob Storage — 1 operation(s) for azure storage blob service.
- [Azure Blob Storage Append Blobs API](https://apis.io/apis/microsoft-azure-blob-storage/microsoft-azure-blob-storage-append-blobs-api/) — Operations specific to append blobs including append block
- [Azure Blob Storage Azure Blob Storage REST API](https://apis.io/apis/microsoft-azure-blob-storage/microsoft-azure-blob-storage-azure-blob-storage-rest-api-api/) — The Azure Blob Storage REST API API from Azure Blob Storage, for azure blob storage rest api.
- [Azure Blob Storage Blobs API](https://apis.io/apis/microsoft-azure-blob-storage/microsoft-azure-blob-storage-blobs-api/) — Operations on blobs including get, put, delete, and metadata
- [Azure Blob Storage Block Blobs API](https://apis.io/apis/microsoft-azure-blob-storage/microsoft-azure-blob-storage-block-blobs-api/) — Operations specific to block blobs including put block and put block list
- [Azure Blob Storage Containers API](https://apis.io/apis/microsoft-azure-blob-storage/microsoft-azure-blob-storage-containers-api/) — Operations on blob containers
- [Azure Blob Storage Page Blobs API](https://apis.io/apis/microsoft-azure-blob-storage/microsoft-azure-blob-storage-page-blobs-api/) — Operations specific to page blobs including put page and get page ranges

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Microsoft Azure Blob Storage Events](https://apis.io/asyncapis/microsoft-azure-blob-storage/microsoft-azure-blob-storage-events/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Azure Blob Storage Agentic Access](https://apis.io/agentic-access/microsoft-azure-blob-storage/microsoft-azure-blob-storage-agentic-access/)

#### JSON Schema (15)

The data models the API reads and writes.

- [Blob](https://apis.io/schemas/microsoft-azure-blob-storage/azure-blob-storage-blob/)
- [BlobList](https://apis.io/schemas/microsoft-azure-blob-storage/azure-blob-storage-bloblist/)
- [Container](https://apis.io/schemas/microsoft-azure-blob-storage/azure-blob-storage-container/)
- [ContainerList](https://apis.io/schemas/microsoft-azure-blob-storage/azure-blob-storage-containerlist/)
- [CorsRule](https://apis.io/schemas/microsoft-azure-blob-storage/azure-blob-storage-corsrule/)
- [Metrics](https://apis.io/schemas/microsoft-azure-blob-storage/azure-blob-storage-metrics/)
- [RetentionPolicy](https://apis.io/schemas/microsoft-azure-blob-storage/azure-blob-storage-retentionpolicy/)
- [StorageServiceProperties](https://apis.io/schemas/microsoft-azure-blob-storage/azure-blob-storage-storageserviceproperties/)
- [BlobList](https://apis.io/schemas/microsoft-azure-blob-storage/microsoft-azure-blob-storage-blob-list/)
- [ListBlobsFlatSegmentResponse](https://apis.io/schemas/microsoft-azure-blob-storage/microsoft-azure-blob-storage-list-blobs-flat-segment-response/)
- [ListBlobsHierarchySegmentResponse](https://apis.io/schemas/microsoft-azure-blob-storage/microsoft-azure-blob-storage-list-blobs-hierarchy-segment-response/)
- [ListContainersSegmentResponse](https://apis.io/schemas/microsoft-azure-blob-storage/microsoft-azure-blob-storage-list-containers-segment-response/)
- [QueryRequest](https://apis.io/schemas/microsoft-azure-blob-storage/microsoft-azure-blob-storage-query-request/)
- [StorageServiceProperties](https://apis.io/schemas/microsoft-azure-blob-storage/microsoft-azure-blob-storage-storage-service-properties/)
- [UserDelegationKey](https://apis.io/schemas/microsoft-azure-blob-storage/microsoft-azure-blob-storage-user-delegation-key/)

#### JSON Structure (1)

Data models expressed in JSON Structure.

- [Azure Blob Storage Structure](https://apis.io/json-structure/microsoft-azure-blob-storage/azure-blob-storage-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Microsoft Azure Blob Storage Context](https://apis.io/jsonld/microsoft-azure-blob-storage/microsoft-azure-blob-storage-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Azure Blob Storage Domain Vocabulary](https://apis.io/vocabularies/microsoft-azure-blob-storage/azure-blob-storage-vocabulary/)

#### Collections (23)

Postman and Open Collection request collections.

- [Azure Blob Storage REST API](https://apis.io/collections/microsoft-azure-blob-storage/open-azure-blob-storage-rest/)
- [Azure Blob Storage REST Append Blobs API](https://apis.io/collections/microsoft-azure-blob-storage/open-microsoft-azure-blob-storage-append-blobs-api/)
- [Azure Blob Storage REST Append Blobs Azure Blob Storage REST API API](https://apis.io/collections/microsoft-azure-blob-storage/open-microsoft-azure-blob-storage-azure-blob-storage-rest-api-api/)
- [Azure Blob Storage REST Append Blobs API](https://apis.io/collections/microsoft-azure-blob-storage/open-microsoft-azure-blob-storage-blobs-api/)
- [Azure Blob Storage REST Append Blobs Block Blobs API](https://apis.io/collections/microsoft-azure-blob-storage/open-microsoft-azure-blob-storage-block-blobs-api/)
- [Azure Blob Storage REST Append Blobs ?comp=blobs API](https://apis.io/collections/microsoft-azure-blob-storage/open-microsoft-azure-blob-storage-comp-blobs-api/)
- [Azure Blob Storage REST Append Blobs Containers API](https://apis.io/collections/microsoft-azure-blob-storage/open-microsoft-azure-blob-storage-containers-api/)
- [Azure Blob Storage REST Append Blobs Page Blobs API](https://apis.io/collections/microsoft-azure-blob-storage/open-microsoft-azure-blob-storage-page-blobs-api/)
- [Azure Blob Storage REST Append Blobs ?restype=service&comp=batch API](https://apis.io/collections/microsoft-azure-blob-storage/open-microsoft-azure-blob-storage-restype-service-comp-batch-api/)
- [Azure Blob Storage REST Append Blobs ?restype=service&comp=properties API](https://apis.io/collections/microsoft-azure-blob-storage/open-microsoft-azure-blob-storage-restype-service-comp-properties-api/)
- [Azure Blob Storage REST Append Blobs ?restype=service&comp=stats API](https://apis.io/collections/microsoft-azure-blob-storage/open-microsoft-azure-blob-storage-restype-service-comp-stats-api/)
- [Azure Blob Storage REST Append Blobs ?restype=service&comp=userdelegationkey API](https://apis.io/collections/microsoft-azure-blob-storage/open-microsoft-azure-blob-storage-restype-service-comp-userdelegationkey-api/)
- [Azure Blob Storage REST Append Blobs API](https://apis.io/collections/microsoft-azure-blob-storage/postman-microsoft-azure-blob-storage-append-blobs-api/)
- [Azure Blob Storage REST Append Blobs Azure Blob Storage REST API API](https://apis.io/collections/microsoft-azure-blob-storage/postman-microsoft-azure-blob-storage-azure-blob-storage-rest-api-api/)
- [Azure Blob Storage REST Append Blobs API](https://apis.io/collections/microsoft-azure-blob-storage/postman-microsoft-azure-blob-storage-blobs-api/)
- [Azure Blob Storage REST Append Blobs Block Blobs API](https://apis.io/collections/microsoft-azure-blob-storage/postman-microsoft-azure-blob-storage-block-blobs-api/)
- [Azure Blob Storage REST Append Blobs ?comp=blobs API](https://apis.io/collections/microsoft-azure-blob-storage/postman-microsoft-azure-blob-storage-comp-blobs-api/)
- [Azure Blob Storage REST Append Blobs Containers API](https://apis.io/collections/microsoft-azure-blob-storage/postman-microsoft-azure-blob-storage-containers-api/)
- [Azure Blob Storage REST Append Blobs Page Blobs API](https://apis.io/collections/microsoft-azure-blob-storage/postman-microsoft-azure-blob-storage-page-blobs-api/)
- [Azure Blob Storage REST Append Blobs ?restype=service&comp=batch API](https://apis.io/collections/microsoft-azure-blob-storage/postman-microsoft-azure-blob-storage-restype-service-comp-batch-api/)
- [Azure Blob Storage REST Append Blobs ?restype=service&comp=properties API](https://apis.io/collections/microsoft-azure-blob-storage/postman-microsoft-azure-blob-storage-restype-service-comp-properties-api/)
- [Azure Blob Storage REST Append Blobs ?restype=service&comp=stats API](https://apis.io/collections/microsoft-azure-blob-storage/postman-microsoft-azure-blob-storage-restype-service-comp-stats-api/)
- [Azure Blob Storage REST Append Blobs ?restype=service&comp=userdelegationkey API](https://apis.io/collections/microsoft-azure-blob-storage/postman-microsoft-azure-blob-storage-restype-service-comp-userdelegationkey-api/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Azure Blob Storage Azure Storage Blob Service Api Phrasing Overlay](https://apis.io/overlays/microsoft-azure-blob-storage/microsoft-azure-blob-storage-azure-storage-blob-service-api-phrasing-overlay/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Azure Blob Storage — jsonschema rules](https://apis.io/rules/microsoft-azure-blob-storage/microsoft-azure-blob-storage-jsonschema-spectral-rules/)
- [Azure Blob Storage API Rules](https://apis.io/rules/microsoft-azure-blob-storage/microsoft-azure-blob-storage-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Azure Blob Storage Authentication](https://apis.io/security/microsoft-azure-blob-storage/microsoft-azure-blob-storage-authentication/)
- [Azure Blob Storage Domain Security](https://apis.io/security/microsoft-azure-blob-storage/microsoft-azure-blob-storage-domain-security/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Azure Blob Storage Scopes](https://apis.io/scopes/microsoft-azure-blob-storage/microsoft-azure-blob-storage-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Azure Blob Storage Plans Pricing](https://apis.io/plans/microsoft-azure-blob-storage/microsoft-azure-blob-storage-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Azure Blob Storage Rate Limits](https://apis.io/rate-limits/microsoft-azure-blob-storage/microsoft-azure-blob-storage-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Azure Blob Storage Finops](https://apis.io/finops/microsoft-azure-blob-storage/microsoft-azure-blob-storage-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://azure.microsoft.com/en-us/products/storage/blobs/)
- [Documentation](https://learn.microsoft.com/en-us/azure/storage/blobs/)
- [Getting started](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction)
- [Pricing](https://azure.microsoft.com/en-us/pricing/details/storage/blobs/)
- [Support](https://azure.microsoft.com/en-us/support/options/)
- [Changelog](https://learn.microsoft.com/en-us/rest/api/storageservices/previous-azure-storage-service-versions)
- [Blog](https://azure.microsoft.com/en-us/blog/topics/storage/)
- [Security](https://learn.microsoft.com/en-us/security/benchmark/azure/baselines/storage-security-baseline)
- [Terms of service](https://azure.microsoft.com/en-us/support/legal/)
- [Privacy policy](https://privacy.microsoft.com/en-us/privacystatement)
- [GitHub](https://github.com/Azure)
- [Status](https://status.azure.com/)

## API Evangelist rating

**Kin Score 66.3** — strong · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 76.7 |
| Contract quality | 61.9 |
| Contract governance | 22.0 |
| Operational transparency | 83.3 |
| Developer ergonomics | 81.5 |
| Access clarity | 36.2 |

**Agent readiness 37.9** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | verified |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | documented (partial credit) |
| OpenAPI Examples | documented (partial credit) |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | verified |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 34.3** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/microsoft-azure-blob-storage/](https://apis.io/providers/microsoft-azure-blob-storage/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Azure Blob Storage: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/microsoft-azure-blob-storage/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).

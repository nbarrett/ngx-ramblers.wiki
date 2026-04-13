# Architecture

The canonical architecture documentation lives on the running platform, with full diagrams and worked examples. This page is a signpost.

## Primary reference

- **[NGX-Ramblers Architecture (2026-02-11)](https://www.ngx-ramblers.org.uk/how-to/technical-articles/2026-02-11-ngx-ramblers-architecture)** — the main architecture article with end-to-end diagrams covering request flow, data model, hosting, and external integrations.

## Related deep dives

- **[Single-instance multi-tenant exploration](https://www.ngx-ramblers.org.uk/how-to/technical-articles/2026-03-18-single-instance-multi-tenant-exploration)** — Ramblers HQ rollout investigation. Includes:
  - [Platform overview](https://www.ngx-ramblers.org.uk/how-to/technical-articles/2026-03-18-single-instance-multi-tenant-exploration/platform-overview)
  - [Current architecture](https://www.ngx-ramblers.org.uk/how-to/technical-articles/2026-03-18-single-instance-multi-tenant-exploration/current-architecture)
  - [Proposed architecture](https://www.ngx-ramblers.org.uk/how-to/technical-articles/2026-03-18-single-instance-multi-tenant-exploration/proposed-architecture)
  - [Assessment](https://www.ngx-ramblers.org.uk/how-to/technical-articles/2026-03-18-single-instance-multi-tenant-exploration/assessment)
  - [Brevo email](https://www.ngx-ramblers.org.uk/how-to/technical-articles/2026-03-18-single-instance-multi-tenant-exploration/brevo-email)
  - [Billing and costs](https://www.ngx-ramblers.org.uk/how-to/technical-articles/2026-03-18-single-instance-multi-tenant-exploration/billing-and-costs)
- **[Secrets, deployment and Cloudflare config (2026-04-12)](https://www.ngx-ramblers.org.uk/how-to/technical-articles/2026-04-12-secrets-deployment-and-cloudflare-config)** — how secrets, deployment and DNS fit together.
- **[Privacy, cookies and PECR compliance](https://www.ngx-ramblers.org.uk/how-to/technical-articles/2026-04-04-privacy-cookies-and-compliance)** — what data is collected, where, and why.
- **[Environment setup guide (2026-01-30)](https://www.ngx-ramblers.org.uk/how-to/technical-articles/2026-01-30-environment-setup-guide)** and **[prerequisites (2026-01-29)](https://www.ngx-ramblers.org.uk/how-to/technical-articles/2026-01-29-environment-setup-prerequisites)**.
- **[NGX-Ramblers CLI reference](https://www.ngx-ramblers.org.uk/how-to/technical-articles/2026-01-30-ngx-ramblers-cli-reference)**.

## Stack at a glance

| Layer | Technology |
|---|---|
| Frontend | Angular 21, Bootstrap, ngx-bootstrap, Font Awesome |
| Backend | Node.js, Express, TypeScript, Mongoose |
| Database | MongoDB |
| Object store | AWS S3 |
| Email | Brevo (Sendinblue) |
| Hosting | Fly.io (app), Cloudflare (DNS, routing) |
| Auth | Local credentials; Auth0 SSO planned (#194) |
| External | Ramblers Walks & Events API; Salesforce API (#209, #211) |

For the detailed picture and diagrams, follow the links above.

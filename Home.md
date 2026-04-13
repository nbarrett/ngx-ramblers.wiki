![NGX-Ramblers](https://www.ngx-ramblers.org.uk/api/aws/s3/logos/21b1e74f-f0f0-4ad3-9bf4-6d894ed02fcd.png)

# NGX-Ramblers

NGX-Ramblers is an open-source platform for running complete Ramblers group and area websites. It is a full content management system — pages, rows, fragments, images, albums, navigation, banners, forms, social media, markdown — with end-to-end operational tooling:

- **Content**: CMS with page editor, albums, image resizing, shared fragments, navbar access control.
- **Walks and events**: creation, editing, approval, CSV import/export, leader contact, GPX routes, map and location editing, two-way sync with the Ramblers Walks & Events API, Meetup publishing.
- **Social events and bookings**: lightweight booking system, event navigation, search.
- **Email**: Brevo-backed campaign and transactional email with mailing-list and audience management, banner configuration, archives, subscription flows.
- **Members**: member admin, profiles, annual review, photo uploads.
- **Integrations**: Ramblers Walks Manager, Salesforce, Instagram, Meetup, Cloudflare DNS, AWS S3, Auth0 (in progress).
- **Operations**: per-environment backup and restore (Mongo + S3), environment creation and secrets, release notes, site migration tools, privacy/PECR compliance.

All of this is usable by committee members with no developer skills.

## Living documentation

The canonical, user-facing documentation lives on the running platform and is always up to date:

- **[Committee how-to](https://www.ngx-ramblers.org.uk/how-to/committee)** — the main source of truth for admins and committee members. Every task that can be performed in the UI is documented here.
- **[Technical articles](https://www.ngx-ramblers.org.uk/how-to/technical-articles)** — architecture, deployment, privacy, multi-tenant exploration.
- **[Release notes](https://www.ngx-ramblers.org.uk/how-to/committee/release-notes)** — what shipped and when.

This wiki is a lightweight signpost into that documentation plus a live view of what is being worked on.

## Wiki pages

- **[Roadmap](Roadmap)** — open issues grouped by area, plus recently shipped work. Generated from GitHub.
- **[Architecture](Architecture)** — one-page summary and links to the canonical architecture articles.
- **[Committee Guide](Committee-Guide)** — curated index into the committee how-to, grouped by topic.
- **[Technical Articles](Technical-Articles)** — curated index into the technical articles with one-liners.
- **[Labels & Areas](Labels)** — what each GitHub label means and where the canonical docs for that area live.

## Project board

Live prioritisation and drag-and-drop view: [NGX-Ramblers project board](https://github.com/users/nbarrett/projects/1/views/1).

## Contributing

- Report bugs and propose features via [Issues](https://github.com/nbarrett/ngx-ramblers/issues).
- Submit code via pull request; see [CONTRIBUTING.md](https://github.com/nbarrett/ngx-ramblers/blob/main/CONTRIBUTING.md).
- Discuss direction in [Discussions](https://github.com/nbarrett/ngx-ramblers/discussions).

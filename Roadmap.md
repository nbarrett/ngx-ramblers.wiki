# Roadmap

_This page is generated from GitHub issues and is refreshed periodically. For the live view and drag-and-drop prioritisation, see the [NGX-Ramblers project board](https://github.com/users/nbarrett/projects/1/views/1)._

Snapshot: 66 open issues, 60 recently closed.

## Open work by area

### admin-tooling
- [#114](https://github.com/nbarrett/ngx-ramblers/issues/114) — Consider switching to Docker-based Serenity instead of embedding in ngx-ramblers image
- [#117](https://github.com/nbarrett/ngx-ramblers/issues/117) — Reduce startup noise in development environment
- [#159](https://github.com/nbarrett/ngx-ramblers/issues/159) — Standardise Java-style rich enums across codebase
- [#181](https://github.com/nbarrett/ngx-ramblers/issues/181) — feat: transparent app refresh when new version is deployed
- [#182](https://github.com/nbarrett/ngx-ramblers/issues/182) — feat: in-app deployment info page showing version, build, commit and latest release notes
- [#188](https://github.com/nbarrett/ngx-ramblers/issues/188) — feat(icons): self-host Font Awesome to eliminate Kit pageview limits
- [#218](https://github.com/nbarrett/ngx-ramblers/issues/218) — fix(cli): local dev frontend process stops unexpectedly

### auth
- [#208](https://github.com/nbarrett/ngx-ramblers/issues/208) — Password reset shows misleading error despite succeeding

### backup-and-restore
- [#187](https://github.com/nbarrett/ngx-ramblers/issues/187) — feat(backup): incremental S3 backup aligned with MongoDB backup timestamps
- [#231](https://github.com/nbarrett/ngx-ramblers/issues/231) — feat(environment): migration tool for per-group isolation of AWS S3 and MongoDB with credential rotation

### brevo
- [#127](https://github.com/nbarrett/ngx-ramblers/issues/127) — feat(mail): Email campaign queue management for large recipient lists
- [#168](https://github.com/nbarrett/ngx-ramblers/issues/168) — Upgrade @getbrevo/brevo SDK from v2.0.0-beta.4 to v4.0.1

### cms
- [#55](https://github.com/nbarrett/ngx-ramblers/issues/55) — Add Content Export API for Public Pages
- [#89](https://github.com/nbarrett/ngx-ramblers/issues/89) — Add GitHub-like hover links to any dynamic content headings
- [#100](https://github.com/nbarrett/ngx-ramblers/issues/100) — Metadata changes in content management system need to automatically propagate
- [#144](https://github.com/nbarrett/ngx-ramblers/issues/144) — feat(action-buttons): Add image display options - padding toggle and border
- [#201](https://github.com/nbarrett/ngx-ramblers/issues/201) — feat(area-map): custom group boundaries and parish footpath observer allocations
- [#203](https://github.com/nbarrett/ngx-ramblers/issues/203) — Full-text site search and footer sitemap
- [#205](https://github.com/nbarrett/ngx-ramblers/issues/205) — refactor(cms): rename albumIndex to index, carousel to album, and remove carousel row type
- [#206](https://github.com/nbarrett/ngx-ramblers/issues/206) — feat(admin): extend image migration tool to support all external document types
- [#215](https://github.com/nbarrett/ngx-ramblers/issues/215) — fix(cms): view-source URL paste into CMS text row triggers WebDriver timeout

### email
- [#18](https://github.com/nbarrett/ngx-ramblers/issues/18) — Support for Detecting and Viewing Brevo Unsubscribes
- [#19](https://github.com/nbarrett/ngx-ramblers/issues/19) — Ensure Lists Are Fully Subscribed Before Sending Emails
- [#130](https://github.com/nbarrett/ngx-ramblers/issues/130) — Email replies to forwarded addresses rejected by recipient's email provider
- [#186](https://github.com/nbarrett/ngx-ramblers/issues/186) — fix(email): improve transactional email deliverability across all environments
- [#207](https://github.com/nbarrett/ngx-ramblers/issues/207) — fix(email): add MX records for all ngx-ramblers.org.uk subdomains
- [#209](https://github.com/nbarrett/ngx-ramblers/issues/209) — Ramblers Salesforce integration
- [#211](https://github.com/nbarrett/ngx-ramblers/issues/211) — Phase 2: Salesforce API — additional endpoints and capabilities
- [#212](https://github.com/nbarrett/ngx-ramblers/issues/212) — Unified email composer with transactional sending and stepper UX
- [#223](https://github.com/nbarrett/ngx-ramblers/issues/223) — fix(email): make all Brevo templates fluid, consistent, and legible across clients
- [#238](https://github.com/nbarrett/ngx-ramblers/issues/238) — Email Routing Log admin UI improvements + publish DMARC record for sender domains
- [#240](https://github.com/nbarrett/ngx-ramblers/issues/240) — fix(contact-us): deliver submissions directly to external email addresses without a forwarding rule

### head office
- [#193](https://github.com/nbarrett/ngx-ramblers/issues/193) — Explore: single-instance multi-tenant architecture for Ramblers HQ rollout
- [#194](https://github.com/nbarrett/ngx-ramblers/issues/194) — Integrate with Ramblers Auth0 authentication

### integrations
- [#16](https://github.com/nbarrett/ngx-ramblers/issues/16) — Migrate Instagram Feed to Latest API
- [#134](https://github.com/nbarrett/ngx-ramblers/issues/134) — feat: Online payment processing for merchandise orders
- [#217](https://github.com/nbarrett/ngx-ramblers/issues/217) — Cloudflare Web Analytics integration for per-group cookieless analytics
- [#230](https://github.com/nbarrett/ngx-ramblers/issues/230) — feat(meetup): add manual paste/scrape publishing option to avoid Pro subscription

### maps
- [#83](https://github.com/nbarrett/ngx-ramblers/issues/83) — Add current location detection for maps and google maps driving directions
- [#149](https://github.com/nbarrett/ngx-ramblers/issues/149) — feat(map): System Settings Map tab improvements and bug fixes

### members
- [#101](https://github.com/nbarrett/ngx-ramblers/issues/101) — Self-service Annual Review workflow with PDF export
- [#128](https://github.com/nbarrett/ngx-ramblers/issues/128) — feat(photos): Allow logged-in members to upload photos for albums and front page

### migration
- [#20](https://github.com/nbarrett/ngx-ramblers/issues/20) — Create Migration Facility for Ramblerswebs Sites
- [#153](https://github.com/nbarrett/ngx-ramblers/issues/153) — CLI Site Migration Tool - Complete Implementation
- [#202](https://github.com/nbarrett/ngx-ramblers/issues/202) — Legacy site URL redirect mapping with scraping, auto-mapping, and admin UI

### mobile
- [#151](https://github.com/nbarrett/ngx-ramblers/issues/151) — feat(mobile): Progressive Web App for route following and walk discovery
- [#226](https://github.com/nbarrett/ngx-ramblers/issues/226) — Supress Download the app label in footer

### walks-and-events
- [#98](https://github.com/nbarrett/ngx-ramblers/issues/98) — Feature: Walking Route Calculation with Footpath Routing
- [#99](https://github.com/nbarrett/ngx-ramblers/issues/99) — Automated Export of OS Maps Routes to GPX via Serenity Scenario
- [#123](https://github.com/nbarrett/ngx-ramblers/issues/123) — Avoid no-op updates in Walks Manager cache sync
- [#143](https://github.com/nbarrett/ngx-ramblers/issues/143) — feat(walks): Improve Copy tab UI - filterable dropdowns, correct counts, and OS Maps filter fix
- [#145](https://github.com/nbarrett/ngx-ramblers/issues/145) — Ensure new members have full name in Walks Manager contact name
- [#190](https://github.com/nbarrett/ngx-ramblers/issues/190) — feat(walks): allow editing of Additional Details on walk pages
- [#191](https://github.com/nbarrett/ngx-ramblers/issues/191) — Improve single-column event view layout
- [#200](https://github.com/nbarrett/ngx-ramblers/issues/200) — Events: slug-based navigation matches wrong event when titles collide
- [#216](https://github.com/nbarrett/ngx-ramblers/issues/216) — feat(walks): configurable walk categories by distance and monthly occurrence
- [#224](https://github.com/nbarrett/ngx-ramblers/issues/224) — fix(walks): /go-walking table-view toggle ignored on mobile — cards view persists
- [#227](https://github.com/nbarrett/ngx-ramblers/issues/227) — Repeat walk navigation at bottom of main body
- [#228](https://github.com/nbarrett/ngx-ramblers/issues/228) — Related links box on walks page
- [#229](https://github.com/nbarrett/ngx-ramblers/issues/229) — Error on https://winchester-walking-weekend.ngx-ramblers.org.uk/walks
- [#237](https://github.com/nbarrett/ngx-ramblers/issues/237) — fix(walks): location description prefers Police Force Area over village name

### Uncategorised
- [#233](https://github.com/nbarrett/ngx-ramblers/issues/233) — Error message when attempt to send email
- [#234](https://github.com/nbarrett/ngx-ramblers/issues/234) — Stag Walkers: committee events page title + preserve original file names on download
- [#235](https://github.com/nbarrett/ngx-ramblers/issues/235) — Booking confirmation repeats salutation
- [#236](https://github.com/nbarrett/ngx-ramblers/issues/236) — Booking cancellation logic and labelling PLACEHOLDER
- [#239](https://github.com/nbarrett/ngx-ramblers/issues/239) — fix(walks): date change causes duplicate Ramblers app entries and relink clears walk details

## Recently shipped

- 2026-04-13 — [#221](https://github.com/nbarrett/ngx-ramblers/issues/221) — fix(config,mail): contact-us form broken for non-admin users due to re-blocked Brevo config
- 2026-04-11 — [#214](https://github.com/nbarrett/ngx-ramblers/issues/214) — Privacy Policy
- 2026-04-09 — [#222](https://github.com/nbarrett/ngx-ramblers/issues/222) — feat(contact-us): unify flow across group walks and group events with per-type config
- 2026-04-09 — [#225](https://github.com/nbarrett/ngx-ramblers/issues/225) — Avoid single point of failure
- 2026-04-05 — [#219](https://github.com/nbarrett/ngx-ramblers/issues/219) — Release notes workflow: camera markers stripped on rewrite, and new release notes silently dropped when target page already exists
- 2026-04-05 — [#213](https://github.com/nbarrett/ngx-ramblers/issues/213) — fix(email): welcome email template not mobile-friendly and broken GDPR link
- 2026-04-05 — [#220](https://github.com/nbarrett/ngx-ramblers/issues/220) — Release notes silently dropped when same-day note already exists
- 2026-04-02 — [#176](https://github.com/nbarrett/ngx-ramblers/issues/176) — Info check
- 2026-04-02 — [#210](https://github.com/nbarrett/ngx-ramblers/issues/210) — fix(cms): thumbnail image selection not working on Kent news page
- 2026-03-29 — [#162](https://github.com/nbarrett/ngx-ramblers/issues/162) — feat(cms): add committee documents row type for use on any page
- 2026-03-29 — [#199](https://github.com/nbarrett/ngx-ramblers/issues/199) — CMS: delete protection, release notes fixes, zone rendering fix, and Kent old-site link migration
- 2026-03-29 — [#154](https://github.com/nbarrett/ngx-ramblers/issues/154) — Site Migration: Berkshire Weekend Walkers
- 2026-03-29 — [#197](https://github.com/nbarrett/ngx-ramblers/issues/197) — Navbar access levels, external committee file URLs, and unreferenced page fix
- 2026-03-29 — [#198](https://github.com/nbarrett/ngx-ramblers/issues/198) — CMS column resizer: drag to adjust column widths
- 2026-03-28 — [#204](https://github.com/nbarrett/ngx-ramblers/issues/204) — Migrate Kent Area News newsletter articles to NGX CMS
- 2026-03-27 — [#195](https://github.com/nbarrett/ngx-ramblers/issues/195) — Request: to have leader’s phone number displayed in walk details in Cards view.
- 2026-03-27 — [#196](https://github.com/nbarrett/ngx-ramblers/issues/196) — Remove prompt to log in when clicking leader's name to send them email in walk details in Table view.
- 2026-03-18 — [#177](https://github.com/nbarrett/ngx-ramblers/issues/177) — feat(bookings): follow-up notifications, mailing lists, and member priority
- 2026-03-18 — [#175](https://github.com/nbarrett/ngx-ramblers/issues/175) — feat(Admin) Lightweight booking system
- 2026-03-18 — [#189](https://github.com/nbarrett/ngx-ramblers/issues/189) — fix(walks-export): stale download lock blocks walk upload to Ramblers
- 2026-03-17 — [#179](https://github.com/nbarrett/ngx-ramblers/issues/179) — Walk save fails with 'Notification Config Id has not been configured' error
- 2026-03-17 — [#185](https://github.com/nbarrett/ngx-ramblers/issues/185) — Upgrade Node 24, Angular 21, Vitest, and map/deploy runtime alignment
- 2026-03-17 — [#192](https://github.com/nbarrett/ngx-ramblers/issues/192) — Index filtering, S3 bucket override, and content path editor improvements
- 2026-03-14 — [#171](https://github.com/nbarrett/ngx-ramblers/issues/171) — fix(migration): Brevo template sync fails with 403 when sender not verified
- 2026-03-14 — [#184](https://github.com/nbarrett/ngx-ramblers/issues/184) — fix(walks-sync): guard against missing group code and protect sync-managed fields
- 2026-03-13 — [#178](https://github.com/nbarrett/ngx-ramblers/issues/178) — Suppress view of Related links "On Ramblers" on walks instance page
- 2026-03-13 — [#183](https://github.com/nbarrett/ngx-ramblers/issues/183) — feat(hooks): move lint to pre-commit hook for faster feedback
- 2026-03-13 — [#180](https://github.com/nbarrett/ngx-ramblers/issues/180) — System settings footer tab crashes with TypeError: Cannot read properties of undefined (reading 'apple')
- 2026-03-10 — [#172](https://github.com/nbarrett/ngx-ramblers/issues/172) — feat(admin): migration health monitoring dashboard across all environments
- 2026-03-05 — [#170](https://github.com/nbarrett/ngx-ramblers/issues/170) — Index row type: content path matching, performance, and image resolution issues
- 2026-03-03 — [#173](https://github.com/nbarrett/ngx-ramblers/issues/173) — Request: ability to edit Title and Subtitle on Album Index cards
- 2026-03-03 — [#174](https://github.com/nbarrett/ngx-ramblers/issues/174) — Request: Ability to select cover image and change focal point on Album Index cards
- 2026-03-03 — [#167](https://github.com/nbarrett/ngx-ramblers/issues/167) — feat(admin): align Create and Modify environment options for full parity
- 2026-02-26 — [#169](https://github.com/nbarrett/ngx-ramblers/issues/169) — YouTube videos not displaying in grid layout
- 2026-02-25 — [#165](https://github.com/nbarrett/ngx-ramblers/issues/165) — Environment Setup: DNS resolution error when setting up subdomain before deploying to Fly.io
- 2026-02-25 — [#152](https://github.com/nbarrett/ngx-ramblers/issues/152) — feat(cli): add built-in split log viewer
- 2026-02-25 — [#137](https://github.com/nbarrett/ngx-ramblers/issues/137) — Social Events appearing in the Main Walks Page
- 2026-02-25 — [#150](https://github.com/nbarrett/ngx-ramblers/issues/150) — Image cropper: incorrect aspect ratio selection and premature S3 upload
- 2026-02-25 — [#158](https://github.com/nbarrett/ngx-ramblers/issues/158) — Technical Issue: Social Media Icon Configuration on Website
- 2026-02-25 — [#156](https://github.com/nbarrett/ngx-ramblers/issues/156) — Add subdomain DNS/SSL certificate setup to environment creation
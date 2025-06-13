![](https://camo.githubusercontent.com/8b62ee3dd02de94e52cd184455a0e87ffc72c27847fab41bf78c4dca6e8b433b/68747470733a2f2f6e67782d72616d626c6572732e6f72672e756b2f6170692f6177732f73332f6c6f676f732f32316231653734662d663066302d346164332d396266342d3664383934656430326663642e706e67)

# Welcome to the [NGX-Ramblers](https://github.com/nbarrett/ngx-ramblers) Development Roadmap!

View real-time progress on our [GitHub Project Board: NGX-Ramblers Development Roadmap](https://github.com/users/nbarrett/projects/1/views/1).

Welcome to the NGX-Ramblers development roadmap! This page outlines our planned features, ongoing work, and recently completed tasks to keep the community informed about the project's progress. NGX-Ramblers is an open-source platform for creating group and area websites, enabling the creation, sharing and publishing of [Ramblers events](https://walks-manager.ramblers.org.uk/walks-manager), built with Angular and modern web technologies, but offering a user interface that requires no technical or developer skills.

## Current Status

As of June 2025, the NGX-Ramblers team is focused on standardizing event handling, enhancing user experience with features like a Walks Map View, and upgrading to modern frameworks such as Bootstrap 5 and Luxon. We’ve recently completed key milestones, including upgrading to Angular 19 and migrating to free hosting.

## Roadmap

Below is the prioritized backlog for NGX-Ramblers, detailing planned features and technical improvements. Check out our [GitHub Projects Board](https://github.com/nbarrett/ngx-ramblers/projects) for a dynamic view of task progress.

| Feature/Task | Status | Priority | Notes |
|--------------|--------|----------|-------|
| Events standardisation | In Progress | High | Simplifies event management where local and Ramblers data need to be managed in conjunction with each other. To simplify this, The NGX-Ramblers data model for walks and social events will be standardised to follow the schema for Ramblers Walks and Events API as [documented in the published specification](https://app.swaggerhub.com/apis-docs/abateman/Ramblers-third-parties/1.0.0#/default/get_api_volunteers_walksevents), with any additional fields stored in an extended schema.   |
| Hybrid data for walks | Next | Medium | Supports needs identified by the community to allow historic event data to be imported that predates the go-live of Walks Manager. A CSV import will be offered that matches the format used in the Walks Manager event import facilty |
| Walks Map View | Planned | High | Adds an interactive map to visualise walks. |
| Upgrade to Bootstrap 5 | Planned | Medium | Modernises UI/UX with the latest Bootstrap features. |
| moment -> Luxon conversion | Planned | Medium | Replaces deprecated moment.js with Luxon for better date handling. |
| Instagram Feed migration | Planned | Low | Updates Instagram integration to the latest API. |
| Support for cancelled walks | Planned | Medium | Enables management of cancelled events. |
| Support for detecting and viewing Brevo unsubscribes | Planned | Low | Improves email subscription management. |
| Ensure lists are fully subscribed before emails are sent out | Planned | Medium | Prevents emails being sent out to members that have unsubscribed or have not yet been added to email lists. |
| Create Migration facility for Ramblerswebs sites | Planned | High | Enables migration of Ramblerswebs sites to NGX-Ramblers format. |

### Completed Tasks
- [x] Fixed duplicate content text issue ([Details](https://www.ngx-ramblers.org.uk/how-to/committee/release-notes/2025-04-29))
- [x] Created migration facility for static HTML sites ([Details](https://www.ngx-ramblers.org.uk/how-to/committee/release-notes/2024-11-08))
- [x] Added support for features on local walks ([Details](https://www.ngx-ramblers.org.uk/how-to/committee/release-notes/2025-04-10))
- [x] Added support for assistance dogs on local walks ([Details](https://www.ngx-ramblers.org.uk/how-to/committee/release-notes/2025-04-17))
- [x] Imported images from Walks Manager to Local ([Details](https://www.ngx-ramblers.org.uk/how-to/committee/release-notes/2025-04-09))
- [x] Moved hosting from fly.io to free hosting ([Details](https://www.ngx-ramblers.org.uk/how-to/committee/release-notes/2024-09-26))
- [x] Migrated Serenity to the latest version ([Details](https://www.ngx-ramblers.org.uk/how-to/committee/release-notes/2025-04-02))
- [x] Migrated from osmaps.ordnancesurvey.co.uk to explore.osmaps.com ([Details](https://www.ngx-ramblers.org.uk/how-to/committee/release-notes/2025-01-22))
- [x] Added album bulk image resizing ([Details](https://www.ngx-ramblers.org.uk/how-to/committee/release-notes/2025-02-26))
- [x] Upgraded to Angular 19 ([Details](https://www.ngx-ramblers.org.uk/how-to/committee/release-notes/2025-01-30))

## How to Contribute

We welcome contributions from the NGX-Ramblers community! Here’s how you can get involved:
- **Report Issues or Suggest Features**: Use the [Issues](https://github.com/nbarrett/ngx-ramblers/issues) tab to report bugs or propose new ideas.
- **Submit Pull Requests**: Follow our [Contributing Guidelines](https://github.com/nbarrett/ngx-ramblers/blob/main/CONTRIBUTING.md) to submit code.
- **Join Discussions**: Share feedback or ideas in our [Discussions](https://github.com/nbarrett/ngx-ramblers/discussions) section.

## Updates

This roadmap is updated monthly. For real-time progress, visit our [GitHub Projects Board](https://github.com/nbarrett/ngx-ramblers/projects) or follow the [Issues](https://github.com/nbarrett/ngx-ramblers/issues) tab. Have feedback? Let us know in [Discussions](https://github.com/nbarrett/ngx-ramblers/discussions)!
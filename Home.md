# Ice & Field WordPress Plugin Suite

This wiki is the operating guide for the Ice & Field WordPress plugins and Productions Theme.

## Start here

1. Read [Getting Started](Getting-Started) for installation, dependencies, roles, and initial configuration.
2. Configure [Dash Connector](Dash-Connector) before activating data-dependent plugins.
3. Use [Programming](Programming) to import Dash seasons and publish registration offerings.
4. Use [Productions](Productions) when a Programming season is also a show production.
5. Configure [Rink Displays](Rink-Displays) for schedule, participant, video, pricing, and rules screens.
6. Use the [Productions Theme](Productions-Theme) on the dedicated productions website.
7. Keep everything current with [Updates and Releases](Updates-and-Releases).
8. Set up and maintain Orange Pi signage hardware with [Pi Display Nodes](Pi-Display-Nodes).

## Current components

| Component | Version | Purpose |
| --- | ---: | --- |
| Ice & Field Dash Connector | 1.7.25 | Shared DaySmart/Dash connection, event automation/history, completed-month visibility, data tools, and GitHub updater |
| Ice & Field Programming | 1.9.2.8 | Seasons, levels, programs, camps, per-class Sport, registration, guarded automatic new-offering publication, and public catalogs |
| Ice & Field Productions | 3.7.1 | Production companions, people, groups, participant content, communications, and show data |
| Ice & Field Rink Displays | 2.8.25 | Schedule, field availability, calendar, and full-screen video/slideshow displays |
| Ice & Field Productions Theme | 1.6.8 | Theme for the productions website |

## Dependency order

Install and activate in this order:

1. Dash Connector
2. Programming
3. Productions

Rink Displays requires Dash Connector but not Programming or Productions. The Productions Theme is separate from plugin activation.

## Everyday workflows

- New programming season: **Programming → Season Discovery**
- Update an imported season: **Programming → Season Discovery → Needs Re-sync**
- Turn a season into a production: import it through Programming, mark it as Production, then use **Productions → Dash**
- Update rink event assignments: **Dash Connector → Event Assignment**
- Change screen media: **Displays**
- Check plugin updates: **Dash Connector → Check GitHub Releases**
- Diagnose missing public content: see [Troubleshooting](Troubleshooting)

## Safety principles

- Preview Dash changes before applying them.
- Keep manual WordPress presentation changes intentional.
- Enable automated Connector checks on only one website.
- Test major updates on staging and keep a current backup.
- Never publish private participant information in public pages or shortcodes.

## Reference

- [Shortcode Reference](Shortcode-Reference)
- [Troubleshooting](Troubleshooting)
- [Pi Display Nodes](Pi-Display-Nodes)
- [GitHub releases](https://github.com/sarahspins/wordpress-plugins/releases)

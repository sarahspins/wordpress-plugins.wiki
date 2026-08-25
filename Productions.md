# Productions

Productions adds production-specific records and workflows on top of a Programming season. It requires Dash Connector and Programming.

## Core rule

Import and maintain the season through Programming first. When the season represents a show, mark it as Production-designated. Productions then adds its companion Production, Divisions, Groups, participants, communications, content, and public presentation without replacing Programming's reliable Dash import process.

A past Production can still have valid companion records. “Missing counterpart” means a Programming record is Production-designated but no matching Productions-side Division or Group exists; it is not automatically explained by age.

## Recommended workflow

1. Import or re-sync the season in **Programming → Season Discovery**.
2. Review Sport, Format, Category, Levels, and Programs there.
3. Mark the season as a Production.
4. Open **Productions → Dash**.
5. Review the alignment report.
6. Create or sync the Production companion and its Divisions/Groups.
7. Open Guided Setup for the new or existing Production.
8. Review lifecycle, dates, branding, media, tickets, registration, participant hub, and venue.
9. Publish only after checking public and participant-facing pages.

## Admin sections

- **Dashboard**: setup progress and current production overview.
- **Productions**: list, Guided Setup, manual editor, and Participant Hub.
- **People & Groups**: participants, Divisions, Groups, and roster relationships.
- **Communication**: composer, templates, audiences, and history.
- **Participant Content**: notices, resources, Important Dates, and contacts.
- **Website**: Homepage Builder, sponsors, and site links.
- **Dash**: import, sync, and Programming alignment.
- **Settings**: global presentation and plugin behavior.

Expandable shortcuts beneath these sections lead to the detailed screens.

## Guided Setup

Guided Setup can create a Production or load an existing Draft, Upcoming, or Current Production. Review every tab:

- **General**: title, lifecycle, description, opening date, and production dates.
- **Branding**: featured image, logo, tagline, and colors.
- **Media**: trailer and program PDF. Media fields use the WordPress Media Library while still allowing external URLs.
- **Tickets and registration**: ticket URL and the Programming/Dash-derived registration link.
- **Participant hub**: choose an internal WordPress page or external URL.
- **Venue**: venue and parking/access information.

The setup meter indicates missing recommended items, not necessarily a broken Production.

## Dash and Programming alignment

The alignment tools compare Dash identity and companion records.

- **Exact Dash match** is the strongest result.
- **Missing counterpart** means no Productions-side companion exists.
- Use Programming to refresh the source season first.
- Then use Productions alignment/import tools to create companions.
- Do not create duplicate Programming records to fix a missing companion.

Groups and Programs may match while Divisions and Levels do not. That means the team/program companion exists but the parent league/division companion still needs creation or alignment.

## People, groups, and rosters

People are private operational records. Groups belong to Divisions and Productions and can include linked People plus carefully managed manual roster rows. Review visibility before publishing a Group. Dash sync preserves documented local presentation and privacy settings.

## Communication Center

1. Compose with the WordPress visual editor or load a template.
2. Choose a Production, Division, Group, or individual People.
3. Review resolved names and unique addresses.
4. Send a private copy to each address.
5. Review Communication History.

“Handed to mail service” means WordPress accepted the email. Delivery and open status require a compatible authenticated email provider.

Messages can include up to five Media Library attachments, with a 10 MB per-file and 20 MB combined limit. Configure the reusable sender name, reply-to address, accent color, and footer under Communication settings; sender and reply-to may still be overridden for an individual message.

Use **Retry failed** only after reviewing a completed send. It retries failed recipient handoffs without resending to recipients WordPress already accepted. Authenticated mail-provider integrations may add delivery, bounce, and open events to history; Productions never infers those outcomes from `wp_mail()` alone.

## Public and participant content

Published Production URLs render the Participant Hub for that exact Production. Notices, Important Dates, resources, contacts, artwork, registration, and countdown are scoped to that Production. Use an explicit production_id in shortcodes when embedding a non-current Production elsewhere.

## Before publishing

- Production and companions have the correct lifecycle.
- Registration and ticket links work.
- Hub content belongs to the correct Production.
- Private People data is not exposed.
- Divisions and Groups have the intended visibility.
- Opening date, venue, logo, featured image, and tagline are present.
- Public Production permalink works.

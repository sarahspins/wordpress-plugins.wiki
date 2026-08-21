# Getting Started

## Requirements

- WordPress 6.4 or newer
- PHP 7.4 or newer
- Administrator access for connection, update, and global settings
- A DaySmart/Dash OAuth application and company access
- A GitHub fine-grained token when authenticated updates are required

## Installation order

1. Open **Plugins → Add Plugin → Upload Plugin**.
2. Upload and activate **Ice & Field Dash Connector**.
3. Configure and test the Dash connection.
4. Upload and activate **Ice & Field Programming**.
5. Upload and activate **Ice & Field Productions** only on sites that manage productions.
6. Upload and activate **Ice & Field Rink Displays** on sites that operate screens or the public calendar.
7. Install the Productions Theme under **Appearance → Themes** only on the productions website.

Do not activate Programming or Rink Displays without Dash Connector. Productions requires both Dash Connector and Programming.

## First-time checklist

### Dash Connector

- Enter the Dash company and OAuth credentials in **Dash Connector → Settings**.
- Test the connection.
- Set the WordPress timezone. If Displays is active, set its Display Time Zone.
- Configure the GitHub updater.
- Leave automatic event-assignment checks disabled until one site is chosen to own them.

### Programming

- Open **Programming → Season Discovery**.
- Refresh Discovery.
- Review Sport, Format, Category, and publication choices.
- Import one representative season first.
- Review its Season, Levels, Programs, links, and public catalog.
- Create or adjust Program Groups and Categories.
- Add a Programming shortcode to the appropriate public page.

### Productions

- Confirm Dash Connector and Programming are active.
- Import or sync the season in Programming first.
- Mark the applicable Programming season as Production-designated.
- Open **Productions → Dash** and create or align the companion records.
- Complete Guided Setup, Participant Hub content, people/groups, website content, and links.

### Displays

- Open each page under **Displays**.
- Select the correct timezone.
- Choose media through the Media Library or enter an external URL.
- Place the required shortcode on a dedicated page.
- Test that page in the actual screen browser.

## Roles and access

Administrators manage credentials, global settings, schema, imports, and update configuration. Editors can use selected operational tools, including permitted Display controls and Connector event assignment. If a menu is missing, sign in as an Administrator before diagnosing a plugin problem.

## Staging checklist

- Back up the database and wp-content.
- Confirm the Connector test succeeds.
- Preview an import without applying it.
- Test registration links in a private browser.
- Confirm drafts stay hidden.
- Test screen layouts at their real resolution.
- Verify WordPress cron works.
- Check **Dashboard → Updates** after installing the release.

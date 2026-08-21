# Dash Connector

Dash Connector owns the shared DaySmart/Dash credentials, API client, diagnostics, schema discovery, event assignment, automation, and GitHub updater.

## Settings and connection

Open **Dash Connector → Settings**.

1. Enter the Dash company and OAuth credentials.
2. Save and run the connection test.
3. Do not duplicate credentials in Programming or Displays.
4. If credentials change, test the Connector before troubleshooting another plugin.

## Status

**Dash Connector → Status** summarizes configuration and connection health. Start here when Programming, Productions, or Displays cannot load Dash data.

## Object Explorer

Use **Dash Connector → Object Explorer** to inspect records and relationships.

- Choose a resource type or shortcut.
- Look up the exact record.
- Follow links to related seasons, programs, leagues, teams, events, and registrants.
- Do not treat the explorer as a routine editor.
- Permanent team deletion requires exact ID confirmation, a browser confirmation, empty roster and schedule checks, and post-delete verification.

## Schema

**Dash Connector → Schema** shows fields and relationships learned by the explorer. Clear it only when Dash has changed or discovery data is wrong.

## Event Assignment

Use **Dash Connector → Event Assignment** for roster-only schedule events.

### Standard Monthly Update

This handles Open Freestyle, Stick & Puck, and Private Hockey Coaches Ice.

1. Choose a month.
2. Search for events.
3. Review proposed destination classes and capacities.
4. Select only the groups to change.
5. Confirm.
6. Keep the progress window open until completion.
7. Review assigned, reassigned, updated, skipped, and failed results.

The Connector requires a unique destination and verifies each write. It will not silently apply an ambiguous match.

### Automated checks

Automation is disabled by default.

- Enable it on only one WordPress website.
- It runs hourly from 5:45 AM through 6:45 PM in the rink timezone.
- It inspects the current and following month.
- The rink timezone comes from Displays when available, otherwise WordPress timezone is used.
- Last-run status and manual **Current + Next Month** are on Event Assignment.

## GitHub updates

See [Updates and Releases](Updates-and-Releases). Connector supplies the shared updater for all suite plugins and the theme.

## Troubleshooting order

1. Check Connector Status.
2. Test credentials.
3. Confirm company and facility.
4. Refresh the source record in Object Explorer.
5. Clear schema only if the API shape changed.
6. Review WordPress and Display timezones.
7. Check the affected plugin's log or sync result.

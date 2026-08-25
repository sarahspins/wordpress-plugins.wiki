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

Use **Dash Connector → Event Assignment** for guarded monthly and single-event assignment, capacity, and naming corrections.

### Standard Monthly Update

The monthly preview handles four recurring session groups:

| Session | Matching rule | Default capacity | Automatic naming | Special protection |
| --- | --- | ---: | --- | --- |
| Open Freestyle | Event name contains **Open Freestyle** | 20 | No; existing event names are preserved | None |
| Stick & Puck | Event name contains **Stick & Puck** | 25 | No; existing event names are preserved | None |
| Private Hockey Coaches Ice | Event name contains **Private Hockey Coaches Ice** | 25 | No; existing event names are preserved | None |
| Public Skating | Dash event type **10** | 250 | Yes; standard name is **Public Skating** | Protected Teams and themed titles are excluded |

1. Choose a month and select **Prepare All 4**.
2. Review the proposed destination, assignment changes, capacity corrections, and name differences.
3. Select only the groups to change.
4. To normalize titles manually, enable **Standardize event name** and review each old → new name. Public Skating naming is standardized automatically; the other three session types preserve their existing names unless you explicitly enable renaming in a manual preview.
5. Confirm the summary.
6. Keep the progress window open until completion.
7. Review updated, skipped, and failed results.

The Connector requires a unique destination, checks that data has not changed since preview, and verifies every Dash write.

### Open Freestyle defaults

- Matching name: **Open Freestyle**
- Standard capacity: **20**
- Monthly destination: the unique active Team matching Open Freestyle and the selected month
- Automatic checks may repair Team assignment and capacity.
- Automatic checks preserve the existing event title.

### Stick & Puck defaults

- Matching name: **Stick & Puck**
- Standard capacity: **25**
- Monthly destination: the unique active Team matching Stick & Puck and the selected month
- Automatic checks may repair Team assignment and capacity.
- Automatic checks preserve the existing event title.

### Private Hockey Coaches Ice defaults

- Matching name: **Private Hockey Coaches Ice**
- Standard capacity: **25**
- Monthly destination: the unique active Team matching Private Hockey Coaches Ice and the selected month
- Automatic checks may repair Team assignment and capacity.
- Automatic checks preserve the existing event title.

### Public Skating defaults and protections

Public Skating uses Dash event type **10**. For a complete single-event search, set Event Type ID to 10 and leave **Event name contains** blank so variants such as “Public Ice Skating” and “Public Skating Session” are included.

- Standard event name: **Public Skating**
- Standard capacity: **250**
- Destination rule: the unique active Level named **{year} Public Skating** and Team named **{month} {year}**. Season names are informational and may be changed without breaking matching.
- Public Skating participates in hourly and **Current + Next Month** automation.
- Team **#13** and other ordinary event type 10 assignments may be corrected.
- Teams **#117, #118, #218–221, #328, and #329** are permanently protected special-event teams.
- Any event type 10 title longer than **22 characters** is treated as themed/special and permanently protected.
- Protected events are omitted from both preview paths and rejected again by the update endpoint. Future themed-event team IDs do not need to be added manually.

A 22-character title remains eligible; protection begins at 23 characters. The title-length rule affects only event type 10.

### Single Event Type or Capacity Repair

Use the lower workflow for a focused search or exception:

1. Choose a month.
2. Set Event Type ID, an optional name filter, and whether assigned events are included.
3. Choose a destination when changing assignments.
4. Enter a capacity and/or event name. Event type 10 automatically suggests capacity 250 and name Public Skating.
5. Review already-assigned events whose capacity or name differs.
6. Select and confirm the exact events.

Leaving the name filter blank is important when standardizing inconsistent titles. The new name field controls the replacement value; the search-name field only limits which source events are found.

### Automated checks

Automation is disabled by default.

- Enable it on only one WordPress website.
- It runs hourly from 5:45 AM through 6:45 PM in the rink timezone.
- It inspects the current and following month.
- It repairs Team assignment and capacity for all four standard session types. Public Skating names are also standardized automatically; the other three names are preserved.
- The rink timezone comes from Displays when available, otherwise WordPress timezone is used.
- It makes the previous completed month's recurring-session Teams inactive **and turns off Online Registration (`online_signup`)** so empty registration cards stop appearing online. Both settings are verified after the update; Levels and events are not changed by visibility cleanup.
- Optional notification addresses can be entered beside the automation setting. Email is sent only when a scheduled run actually changes events.
- Last-run status and manual **Current + Next Month** are on Event Assignment.

### Automatic Update History and Undo

Open **Dash Connector → Update History** to review the newest 500 verified event changes made by scheduled runs. Each row records the event, time, session group, and before/after Team, capacity, and name.

**Undo & prevent repeat** first confirms that the live Dash event still exactly matches the recorded automatic result. If someone or a later process changed the event, Undo refuses to overwrite that newer work. A successful Undo restores the recorded previous state, verifies it, and pauses future automatic corrections for that event. Use **Resume automation** when the exception is no longer needed.

Manual Event Assignment remains available for paused events.

### Completed Monthly Visibility

Use **Completed Monthly Visibility** on Event Assignment to remove empty completed-month cards from Dash Customer Portal search results.

1. Choose a completed month.
2. Leave **Include this month and all previous months** unchecked to inspect only that month, or enable it to treat the selected month as a cutoff and include every matching earlier monthly Team.
3. Select **Preview Completed Month**. Previewing does not change Dash.
4. Review each uniquely matched Open Freestyle, Stick & Puck, Private Hockey Coaches Ice, and Public Skating Team.
5. Select the Teams to change and confirm the progress overlay.

Cleanup sets `inactive = 1` and `online_signup = false`, then verifies both values. It changes only Teams; Levels and events remain untouched. Protected Public Skating Teams remain excluded.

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

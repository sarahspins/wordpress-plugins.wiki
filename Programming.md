# Programming

Programming manages Seasons, website-owned Program Groups, Levels, Programs, classifications, registration links, lifecycle, and public catalogs.

## Data model

- **Season**: parent registration period, dates, lifecycle, Sport, Format, display order, and default registration destination.
- **Program Group**: website-owned grouping such as Basic Skills, Adult, Free Skate, Snowplow Sam, or Hockey. Dash never manages these.
- **Level**: usually a Dash League; belongs to one Season and may appear under multiple Program Groups.
- **Program**: usually a Dash Team/class, or a Camp, Clinic, League, Drop-In, or local offering.
- **Sport, Format, Program Category**: classifications used for filtering and presentation.

Camps intentionally import directly beneath their Season without a duplicate Level.

## Discover and import

Open **Programming → Season Discovery**.

1. Use **Refresh Discovery** for fresh Dash data.
2. Review New Seasons, Needs Re-sync, and Imported Seasons.
3. Preview a season.
4. Review the guessed Sport, Format, and Category.
5. Choose Sport per Team/class or standalone Level. Existing local Sports are preselected; otherwise Programming uses mapped Dash values. Individual choices take precedence over bulk Sport, allowing mixed Hockey/Figure Skating Learn to Skate Seasons.
6. Exactly one bulk Sport can resolve otherwise unclassified rows during manual import. Bulk Sport applies to the Season but does not override individual class choices or existing parent Level Sports. Bulk Format and Category still apply to selected records.
7. Choose draft-first or publish immediately.
8. Import and review the records before exposing them publicly.

Use **Never Import** for irrelevant seasons. Exclusions are reversible in All Seasons.

Protected Preview, **Check Changes**, and Import prepare Dash data in separate AJAX stages for Teams, Leagues, Products, registration availability, and Events. Keep the progress overlay open until it finishes. The final review or import reuses those prepared caches rather than loading the complete hierarchy in one PHP request. If a host interrupts a stage, the overlay identifies the failed collection and no import changes are made.

## Import behavior

### Daily publication of new offerings (1.9.2.8)

On an imported Season, enable **Keep up to date automatically**. The existing daily check runs only while Dash registration is open. Names and descriptions remain separate opt-ins, with locally edited descriptions protected.

**Publish newly discovered Levels and classes automatically** defaults on when the Dash Season name contains Learn to Skate, and off for other Seasons, including Productions. Each Season can override the default. Only newly created eligible offerings beneath published parents can publish; existing drafts, private records, and deliberately unpublished offerings retain their status. New unclassified offerings remain draft with Activity Log warnings rather than inheriting a blanket Season Sport. Production companion visibility remains independently protected.

- Teams become Programs under Levels derived from parent Leagues.
- A League without Teams can be a standalone registrable Level.
- An empty Upcoming Season may be imported before offerings exist.
- Camps import directly under the Season, sort by first event date, and show actual first-to-last event dates.
- For every Team-based class, scheduled Events determine the displayed first and last dates when Events are available. Team dates remain the fallback. The protected preview labels Event-derived ranges and warns when the Team boundaries disagree.
- Friday-to-Monday camps are consecutive workdays and display in days, not weeks.
- Re-sync preserves documented local titles, descriptions, status, groups, categories, order, and manual URLs.
- A manually entered registration URL is a protected local override.

## Classification

The importer guesses conservatively. Always review the preview because Dash naming is not uniform.

For bulk correction:

1. Select rows.
2. Choose Sport, Format, and/or Category.
3. Apply the bulk choice.
4. Confirm the preview.
5. Import or update.

Categories can be assigned to a Level or individual Program. Programs inherit Level categories for public filtering.

## Publication and lifecycle

WordPress publication status and registration status are separate. A record must be published and in a visible registration state to appear.

Automatic registration state:

1. Before opening date: Coming Soon
2. During window: Open
3. After closing date: Closed
4. Program dates fall back to Season dates
5. No dates: Coming Soon

Seasons can be Draft, Upcoming, Current, Completed, or Archived. Multiple Seasons can be Current.

## Automatic updates for imported Seasons

Edit a Season that already has a Dash Season ID and enable **Keep up to date automatically**. Programming checks that Season once daily, at approximately 4:15 a.m. in the WordPress site timezone.

The daily sync:

- Runs only while the Dash registration window is open.
- Imports newly added eligible class offerings.
- Refreshes the same protected Dash facts as a manual sync.
- Preserves publication state, classifications, Program Groups, ordering, registration links, and local presentation by default.
- Skips Seasons whose registration is closed, has not opened, or has no reliable registration dates.
- Records completion and warnings in **Programming → Activity Log**.

Two additional per-Season options are off by default:

- **Update Season, Level, and class names automatically from Dash**
- **Update Season, Level, and class descriptions automatically from Dash**

Description updates use the protected source comparison. If WordPress copy was edited locally after adopting the Dash description, automatic sync leaves it alone.

## Public catalog

Add **[if_programming]** or **[if_programs]** to a Shortcode block. Filter by Sport, Format, Category, Group, Level, Season, or Status. See [Shortcode Reference](Shortcode-Reference).

A Season whose registration has closed remains in chronological position while at least one dated class occurrence is still upcoming. Once every dated offering in an older Season has passed, that Season disappears automatically. Seasons with uncertain or incomplete event dates remain visible rather than being hidden speculatively.

## Camps

Camp cards are chronological. Dates & Time comes from Dash schedule events, not registration close. Re-sync the season after schedule changes if the local Program has not received the new snapshot.

## QA after import

- Classification and lifecycle are correct.
- Intended records are published.
- Camps have no redundant Level.
- Buttons lead to the expected Team, League, or Season.
- Ages, dates, times, and prices are correct.
- Public filters include the offering.
- Closed registrations do not show an active button.

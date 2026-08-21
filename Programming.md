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
5. Use bulk classification controls to correct selected Season, Level, and Program rows.
6. Active rows with an unmapped Dash Sport can be selected when Bulk Sport resolves them.
7. Choose draft-first or publish immediately.
8. Import and review the records before exposing them publicly.

Use **Never Import** for irrelevant seasons. Exclusions are reversible in All Seasons.

## Import behavior

- Teams become Programs under Levels derived from parent Leagues.
- A League without Teams can be a standalone registrable Level.
- An empty Upcoming Season may be imported before offerings exist.
- Camps import directly under the Season, sort by first event date, and show actual first-to-last event dates.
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

## Public catalog

Add **[if_programming]** or **[if_programs]** to a Shortcode block. Filter by Sport, Format, Category, Group, Level, Season, or Status. See [Shortcode Reference](Shortcode-Reference).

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

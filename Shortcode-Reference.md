# Shortcode Reference

Place shortcodes in a WordPress Shortcode block. Use straight quotes in attributes.

## Programming catalog

**[if_programming]** and alias **[if_programs]**

Common attributes:

| Attribute | Values / purpose |
| --- | --- |
| sport | One or more Sport slugs |
| format | One or more Format slugs |
| category | One or more Program Category slugs |
| group | Group IDs or slugs |
| level | Level IDs or slugs |
| season | current, upcoming, future, completed, all, slug, ID, or comma-separated values |
| status | coming_soon, open, closed, all |
| heading | Optional heading |
| group_levels | yes/no |
| group_program_groups | yes/no |
| open_sessions, open_groups, open_levels, open_first | yes/no |
| show_dates, show_registration_dates, show_price | yes/no |
| hide_finished | yes/no |
| empty | Custom empty message |

Example: **[if_programming sport="figure-skating" format="camp" open_first="yes"]**

## Compact offerings

**[if_programming_offerings]** and alias **[if_class_offerings]**

Supports sport, format, category, group, level, season, status, heading, show_season, show_dates, show_times, show_unscheduled, combine_seasons, include_show, and empty.

Example: **[if_programming_offerings format="camp" season="current,upcoming" show_dates="yes"]**

Production-designated Programming records are excluded unless include_show is yes.

## Productions

- **[ifp_homepage]**: complete Productions homepage built in the plugin.
- **[ifp_current_production]**: current Production summary.
- **[ifp_countdown]**: countdown to opening date. Attributes: production_id, target.
- **[ifp_registration]**: production registration catalog. Attributes: production_id, show_heading, show_status, open_divisions.
- **[ifp_groups]**: Group cards. Attributes: production_id, visibility (public, participants, all), show_registration.
- **[ifp_sponsors]**: sponsors. Attributes: level, limit, show_tagline, group_by_level, production_id.
- **[ifp_participant_notices]**: participant notices for the current/scoped Production.
- **[ifp_participant_resources]**: resources. Attributes: type, production_id.
- **[ifp_participant_hub]**: complete hub. Attribute: production_id.

When production_id is omitted, current-Production behavior is used. Use an explicit ID when embedding archived or non-current content.

## Displays

- **[rink_schedule_display]**: full schedule screen.
- **[rink_participants_display rink="gold"]**: participant display; rink may be gold or silver.
- **[rink_schedule_calendar]**: public schedule calendar. Attributes: view (day/week), title, subtitle.
- **[rink_schedule_list]**: alias for the public calendar.
- **[field_booking_calendar]**: monthly field-availability calendar. Attributes: resource_id (default 3), title, subtitle, and scale (60–100). Public blocks disclose only occupied times as “Unavailable.”
- **[video_for_screens]**: selected full-screen video.
- **[pricing_page]**: selected pricing video.
- **[public_skating_rules_page]**: selected rules video.

## Troubleshooting shortcodes

- Use a Shortcode block, not a Code block.
- Confirm the page and source records are published.
- Verify slugs under the relevant taxonomy screen.
- Remove filters temporarily to identify an overly narrow attribute.
- Check lifecycle and registration status.
- Clear page/cache plugins after changing settings.
- For Productions, confirm the current Production or pass production_id.

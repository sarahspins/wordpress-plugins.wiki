# Rink Displays

Rink Displays provides operational screen pages and a public schedule calendar. It requires Dash Connector.

## Admin menu

Open **Displays** for:

- Schedule Display
- Participants Display
- Video for Screens
- Pricing Page
- Public Skating Rules Page
- Shortcodes

Administrators control all settings. Editors have limited operational access to approved media and refresh controls.

## Timezone

Set **Display Time Zone** to the rink's local timezone. Schedule parsing, current-day logic, labels, scheduled media, and Connector automation use this value. America/Chicago is the default.

## Schedule Display

Version 2.8.20 adds scheduled full-screen takeovers for the Schedule Display. During a takeover window, the normal two-rink schedule is temporarily replaced by either the current **Video for Screens** content or a separate selected video. The normal schedule returns automatically when the window ends.

To schedule a takeover:

1. Open **Displays → Schedule Display**.
2. Find **Scheduled Schedule Display Takeovers**.
3. Choose the start and end date/time. These use the configured Display Time Zone.
4. Choose **Current Video for Screens content** to reuse that page's current video or slideshow, or choose **A separate video** and select one from the Media Library.
5. Save the Schedule Display settings.

Open schedule TVs check for the start and end transition automatically and normally switch within about 60 seconds. Editors and Administrators can manage takeover windows. If windows overlap, the active window with the latest start time is shown. An incomplete row, an end before its start, or a separate-video row without a video is ignored safely.

Version 2.8.19 marks participant counts with an asterisk. Immediately after **Last updated**, an inline italic note states that API processing delays can make participant counts inaccurate. This does not change count calculation, FULL indicators, or refresh timing.

1. Configure titles, rink labels, colors, refresh timing, and qualifying event keywords.
2. Under **Schedule Banner Media**, choose the current image/video, an image slideshow, or scheduled videos.
3. Choose image/video type manually only when detection is wrong. Schedule banners are display-only and do not link to another URL.
4. Add **[rink_schedule_display]** to a dedicated page.
5. Use **Update Video Now** to signal open screens to reload.

Scheduled banner entries use local date/time in 15-minute increments. Each remains active until the next scheduled entry. Open screens detect changes within about 60 seconds. Superseded scheduled rows are removed after 48 hours.

Starting with version 2.8.25, the 180px lower banner spans the complete screen width. A single image or slideshow uses cover sizing inside the retained subtly rounded, translucent bordered frame. Keep essential text and logos away from an image's extreme edges because cover sizing may crop a small amount on screens with a different aspect ratio.

Image slideshows support multiple Media Library images, per-image expiration date/time, display duration, and fade, slide, or instant transitions. Expired rows are removed from settings after 48 hours. An optional per-item checkbox moves the associated Media Library attachment to Trash during cleanup; external URLs are never deleted.

WordPress refreshes an atomic static JSON snapshot for today's schedule every five minutes. Display browsers read that shared file directly during normal operation, using disposable request cache-busters so browser/CDN caching cannot hold an older snapshot. The AJAX route remains a self-healing fallback. The last successful same-day schedule remains visible during refresh or temporary failure.

The TV layout re-evaluates the loaded schedule against the screen clock every 30 seconds. Expired rows disappear when current or upcoming events remain. The most recently ended event appears with a **PAST** badge only when the complete rink snapshot has expired.

## Participants Display

1. Configure event keywords, colors, logo, fallback video, and banner.
2. Add **[rink_participants_display rink="gold"]** or use silver.
3. Test current and next qualifying sessions.
4. Confirm registrant totals, full wording, public notes, and locker rooms.

Media fields use the Media Library with manual URLs supported.

## Public schedule calendar

Add **[rink_schedule_calendar]**. The alias **[rink_schedule_list]** is also supported.

Features include Day/Week views, date and rink controls, Gold/Silver lanes, combined simultaneous events, session-type filtering, cached weekly data, and optional registration links.

Settings control:

- Default view
- Calendar registration links
- Session Type selector
- Event color strength
- Titles and rink labels
- Refresh interval
- Calendar Closure Dates

Calendar status includes the weekday, date, and time of the most recent cache build, so an older cache is immediately recognizable.

### Closures and facility notices

Dash blackout dates are managed under **Dash Admin → Blackout Dates**, but DaySmart does not currently expose those records through the supported JSON API used by WordPress. Mirror dates under **Displays → Schedule Display → Calendar Closure Dates**, one per line:

```text
2026-11-26|Closed for Thanksgiving
2026-12-25|Closed for Christmas
```

The Day and Week calendars show those dates as full-day closure blocks instead of blank schedules.

The calendar also recognizes time-specific facility notices already scheduled as ordinary Dash events. When Gold and Silver have the same date, start time, end time, and title—and that title contains **closing**, **closed**, or **late**—the two events are combined into one facility-wide notice using the closure color scheme. Other matching two-rink events retain their normal presentation.

Current and next weeks are cached, written to shared static JSON, and warmed every fifteen minutes. A stale copy remains available while background refresh runs.

When logged in as an Editor or Administrator, use **Refresh Displayed Week** to force-rebuild the exact week currently shown in the calendar. This also works for distant future weeks and immediately refreshes the shared Day and Week payload. Public visitors do not see the control.

Starting with version 2.8.23, public calendar reads deliberately omit WordPress login cookies and use a unique static-data URL for each read. This prevents a browser or the host's anonymous static-file cache from continuing to show an older week after an Editor or Administrator rebuilds it. If the static snapshot is temporarily unavailable, the public read-only fallback continues to work even when the surrounding page contains an expired WordPress nonce.

## Field availability calendar

Add **[field_booking_calendar]** to a page that should show monthly field availability. It defaults to Dash resource 3.

The public calendar deliberately labels every occupied block only as **Unavailable**. It does not expose the underlying booking title, customer, team, event ID, or booking relationship. Overlapping or adjacent bookings and bookings separated by less than one hour are combined; gaps of exactly one hour or longer remain visible.

Supported attributes:

- **resource_id**: Dash resource ID; defaults to 3.
- **title** and **subtitle**: optional display text.
- **scale**: calendar scale from 60 through 100.

Visitors can navigate between months. Logged-in Editors and Administrators also receive a **Refresh Month** control for rebuilding the displayed month's cached data.

## Full-screen media pages

- **[video_for_screens]**: main screen video
- **[pricing_page]**: pricing video
- **[public_skating_rules_page]**: rules video

Video for Screens can use a looping video or an expiring image slideshow. Use the Media Library picker or an external URL. Each page has independent automatic/manual refresh behavior. Scheduled Video for Screens entries use 15-minute increments and remain active until superseded; obsolete rows receive the same 48-hour cleanup described above.

## Screen deployment

- Use a dedicated WordPress page with only the shortcode.
- Hide theme headers/footers if the screen must be full-browser.
- Open the public URL on the display device.
- Allow muted autoplay.
- Test at the real screen resolution.
- Keep the device clock and timezone correct.
- After changing media, use the page's refresh control and confirm within about 60 seconds.

## If a display is blank

1. Check Dash Connector Status.
2. Confirm the shortcode and page are published.
3. Confirm the facility/rink setting.
4. Verify timezone.
5. Temporarily test without cache.
6. Confirm browser autoplay and network access.
7. Keep the prior schedule visible while checking the latest refresh error.

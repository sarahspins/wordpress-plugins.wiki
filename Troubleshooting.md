# Troubleshooting

## Completed monthly Teams still appear online

An inactive Team can remain visible in Dash Customer Portal when Online Registration is still enabled. In Object Explorer, inspect the Team and confirm both `inactive` is `1` and `online_signup` is `false`. Dash Connector 1.6.10 verifies both fields during Completed Monthly Visibility cleanup; rerun the preview to repair Teams left in the older half-cleaned state.

## Start with scope

Determine whether the problem affects:

- Dash access everywhere: Connector
- Import/classification/registration catalog: Programming
- Production companions or participant content: Productions
- Screens or public calendar: Displays
- Layout/navigation only: theme or page builder

## Dash data does not load

1. Open **Dash Connector → Status**.
2. Test the connection.
3. Confirm company/facility and credentials.
4. Inspect the source ID in Object Explorer.
5. Refresh the plugin screen.
6. Clear learned schema only if the resource shape changed.

## Programming row says Needs mapping

The guessed source Sport is unknown or ambiguous. Select the row, choose the intended Bulk Sport (and Format/Category as needed), apply it, and confirm the preview. Active unmapped rows are importable when Bulk Sport resolves them.

## A Program does not appear publicly

Check all of these:

- Program is Published.
- Season/Level is published where applicable.
- Lifecycle/status is included by the shortcode.
- Registration state is visible.
- Sport, Format, Category, Group, and Level filters match.
- The season is not excluded as a Production unless include_show is enabled.
- Registration dates have not closed.
- Cache was cleared.

## Camp shows the wrong duration or dates

Re-sync the season after the Programming update so the Program receives actual event dates. Camps should use the first and last Dash schedule events. Consecutive workdays, including Friday to Monday around a weekend, display as days.

## Missing counterpart in Productions

This is not automatically caused by a past Production. It means a Production-designated Programming record lacks a Productions companion.

1. Re-sync the season in Programming.
2. Confirm Dash IDs on the Programming records.
3. Open Productions alignment.
4. Create/sync the missing Division or Group companion.
5. Re-run the comparison.

Do not duplicate a Level or Program to make the warning disappear.

## Production registration says unavailable

- Confirm the Programming Season/Level/Program is published.
- Confirm online signup is enabled in Dash.
- Test the generated link directly.
- Check registration opening/closing dates.
- Confirm the Production is aligned with the correct Programming season.
- Review manual URL overrides.

## Participant Hub missing content

- Confirm the Production is published.
- Confirm each Notice, Resource, Important Date, Contact, or Group is assigned to that Production.
- Confirm its visibility/publication status.
- Use production_id when embedding a non-current Production.
- Test the Production's own permalink.

## Display is blank or stale

- Check Connector Status.
- Confirm shortcode and page publication.
- Verify facility, rink, and timezone.
- Check the device network and autoplay rules.
- Use the manual refresh/update control.
- Wait about 30 seconds for remote screen reload.
- Clear page cache, not the last-successful schedule fallback, while diagnosing.

## Updates do not appear

1. Confirm Connector is active.
2. Re-save the fine-grained token.
3. Confirm repository access and read-only Contents permission.
4. Use **Check GitHub Releases**.
5. Open **Dashboard → Updates**.
6. Confirm the installed plugin folder and version header are correct.
7. Check the latest release contains the ZIP and ice-field-updates.json.

## Time-related problems

Use the rink's actual timezone in Displays and a correct WordPress timezone. Avoid a raw GMT offset because daylight-saving changes can shift schedules and automation.

## Safe escalation information

When reporting a problem, include plugin versions, affected admin page/shortcode, exact Dash IDs, expected vs actual result, timezone, and a screenshot with private data removed. Never include credentials or tokens.

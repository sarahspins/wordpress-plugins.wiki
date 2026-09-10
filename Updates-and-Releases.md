# Updates and Releases

Dash Connector supplies the shared updater for the plugins and Productions Theme.

## WordPress configuration

1. Create a fine-grained GitHub personal access token limited to the wordpress-plugins repository.
2. Grant read-only **Contents** access.
3. In WordPress, open **Dash Connector → Settings → Private GitHub Updates**.
4. Save the token.
5. Open **Dash Connector → Check GitHub Releases**.
6. WordPress checks the release manifest and redirects to **Dashboard → Updates**.
7. Install available updates normally.

Use the minimum token permissions. Never place the token in a page, screenshot, issue, wiki, source file, or support message.

## Release contents

A suite release contains correctly rooted ZIP files plus **ice-field-updates.json**. WordPress uses the manifest to compare installed versions and obtain authenticated download URLs.

Latest published suite: **suite-19**

| Component | Version |
| --- | ---: |
| Dash Connector | 1.7.22 |
| Programming | 1.9.2.7 |
| Productions | 3.7.1 |
| Rink Displays | 2.8.18 |
| Productions Theme | 1.6.8 |

## Recommended update order

When several dependent plugins update together:

1. Dash Connector
2. Programming
3. Productions
4. Rink Displays
5. Productions Theme

Keep all components from the same suite release together when possible.

## Before updating

- Back up database and wp-content.
- Confirm the site can reach GitHub.
- Record current versions.
- Review release notes.
- Prefer staging for changes affecting imports, public registration, or displays.

## After updating

- Confirm Plugins/Themes shows the expected version.
- Test Connector Status.
- Open one Programming catalog.
- Test one Production page and Participant Hub.
- Test each active Display shortcode.
- Confirm scheduled tasks and timezone.
- Check for PHP errors and cache issues.

For Dash Connector 1.7.12 or later, also confirm all three independent recipient settings: automatic event updates, Ice Cut Schedule, and Schedule Gaps. Review **Dash Connector → Update History** after the first scheduled event change, verify the two branded weekly reports, and confirm completed-month cleanup turns off both Team Active status and Online Registration.

## Publishing a maintainer release

The repository workflow **Publish WordPress release** packages all components and generates the manifest. Run it after the intended PR is merged and versions/changelogs are correct. Verify the workflow succeeds and the expected ZIP plus manifest appear in the latest GitHub Release.

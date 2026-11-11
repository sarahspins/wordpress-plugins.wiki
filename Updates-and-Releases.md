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

A combined release contains correctly rooted ZIP files plus **ice-field-updates.json**. WordPress uses the manifest to compare installed versions and obtain authenticated download URLs.

Combined releases use a simple version independent from the individual component versions. New releases begin with **Release 1.0** using the Git tag **release-1.0**, followed by **release-1.1**, **release-1.2**, and so on. A future major milestone can be selected explicitly, such as **release-2.0**. Historical tags such as **suite-20** remain valid and are not renamed.

The Dash Connector updater reads the latest release manifest, so component updates continue to use each plugin or theme's own version—for example, Rink Displays 2.8.25 inside Release 1.3.

Latest published combined release: **release-1.3**

| Component | Version |
| --- | ---: |
| Dash Connector | 1.7.25 |
| Programming | 1.9.2.8 |
| Productions | 3.7.1 |
| Rink Displays | 2.8.25 |
| Productions Theme | 1.6.8 |

Release 1.3 publishes the tested Rink Displays 2.8.25 field-availability calendar and full-width Schedule Display banner. The monthly field calendar discloses occupied times only as “Unavailable,” and the 180px lower banner now reaches the complete screen width while retaining its polished frame. Dash Connector 1.7.25, Programming 1.9.2.8, Productions 3.7.1, and Productions Theme 1.6.8 are unchanged from Release 1.2.

## Recommended update order

When several dependent plugins update together:

1. Dash Connector
2. Programming
3. Productions
4. Rink Displays
5. Productions Theme

Keep all components from the same combined release together when possible.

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

The repository workflow **Publish WordPress release** packages all components and generates the manifest. Leave the Release Version field blank to use the next minor release automatically, or enter a deliberate version such as **2.0** for a major milestone. Run it after the intended changes are merged and versions/changelogs are correct. Verify the workflow succeeds and the expected ZIP plus manifest appear in the latest GitHub Release.

# Updates

Since v0.8.1, Archtoys tells you when a new version is out and can update itself the way you installed it.

## When it checks

A few seconds after Archtoys starts, and then once a day while it runs. It asks GitHub for the newest release, nothing else. With no update, no internet or any error, it shows nothing and does nothing.

When there is one, **Update available** shows in the sidebar, above Settings. Click it to see what's new in every version since yours, in sections, the way the release page has them, then:

- **Update**: updates now (see below).
- **Release page**: opens the new release on GitHub.
- **Later**: closes the dialog, and the bubble stays.
- **Skip this version**: hides it until a newer version comes out.

While it updates, the bubble shows the progress, and clicking it shows the steps. When it's done, **Restart now** starts the new version. When it fails, the dialog says why and **Try again** runs it again.

## How each install updates

| Installed with | What Update does |
| --- | --- |
| **AUR** `archtoys` | Asks for your password, builds the new version from source (as you, never as root), then installs it with pacman. Takes a few minutes. |
| **AUR** `archtoys-bin` | The same steps with the ready-made build. Takes seconds. |
| **Fedora** (COPR) | Asks for your password, then `dnf upgrade archtoys`. |
| **openSUSE** (COPR) | Asks for your password, then `zypper refresh` and `zypper update archtoys`. |
| **APT repository** | Asks for your password, then `apt-get update` and `apt-get install --only-upgrade archtoys`. apt checks the signature. |
| **.deb** | Asks for your password, downloads the new .deb, checks it against the release's `SHA256SUMS`, installs it, and deletes the download. |
| **AppImage** | Downloads the new AppImage next to the old one, checks it the same way, and puts it in its place. No password, the file is yours. |
| Tarball, or built yourself | **Open the download page** takes you to the release. |

Archtoys asks your package manager which package owns it, so it never guesses how it was installed. **Report a problem** shows the same answer ("Installed as").

## Settings

**Settings → Check for updates**

- The switch turns the daily check on or off.
- **Check now** asks right away, even with the switch off or a version skipped, and says "You're up to date" when you are. GitHub allows 60 asks an hour from one internet address: when it's limiting them, Archtoys reads GitHub's release page instead.

## From a terminal

```bash
archtoys --update            # updates the same way the Update button does
archtoys --update --dry-run  # shows what it would do, changes nothing
```

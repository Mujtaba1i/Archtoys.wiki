# Install

| Distribution             | How                                                                                                                                                                  |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Fedora**               | `sudo dnf copr enable mujtaba1i/archtoys && sudo dnf install archtoys`                                                                                               |
| **Arch** and derivatives | `paru -S archtoys-bin` (prebuilt) or `paru -S archtoys` (from source). `yay` works too.                                                                              |
| **Debian, Ubuntu, Mint** | Download `archtoys_<version>_amd64.deb` from [Releases](https://github.com/Mujtaba1i/Archtoys/releases/latest), then `sudo apt install ./archtoys_*_amd64.deb`       |
| **Any distribution**     | Download `Archtoys-<version>-x86_64.AppImage` from [Releases](https://github.com/Mujtaba1i/Archtoys/releases/latest), then `chmod +x Archtoys-*.AppImage` and run it |

## More about each package

- **Fedora, without COPR:** download the `.rpm` for your Fedora version from [Releases](https://github.com/Mujtaba1i/Archtoys/releases/latest) and run `sudo dnf install ./fedora-*-archtoys-*.rpm`.
- **.deb:** apt installs the dependencies for you. It works on Ubuntu 22.04 and newer, and Debian 12 and newer.
- **AppImage:** runs on any distribution from Ubuntu 22.04 onwards, or anything equally recent.
- **Text Extractor:** nothing extra to install. Open it and press **Turn on** (see [Text Extractor](Text-Extractor)).
- **Every release** is listed with a `SHA256SUMS` file, so you can check a download with `sha256sum -c SHA256SUMS`.

## Updating

Archtoys checks for a new version once a day and can update itself the way you installed it (the AUR, AUR-bin, Fedora, the .deb and the AppImage). See [Updates](Updates).

## Running it

After installing, Archtoys is in your app menu. It lives in the tray, and **Settings → Start on login** starts it with your desktop. See [Using Archtoys](Using-Archtoys).

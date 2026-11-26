# Install

| Distribution             | How                                                                                                                                                                  |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Fedora**               | `sudo dnf copr enable mujtaba1i/archtoys && sudo dnf install archtoys`                                                                                               |
| **Arch** and derivatives | `paru -S archtoys-bin` (prebuilt) or `paru -S archtoys` (from source). `yay` works too.                                                                              |
| **Debian, Ubuntu, Mint** | The [APT repository](#the-apt-repository), then `sudo apt install archtoys`. Or the `.deb` from [Releases](https://github.com/Mujtaba1i/Archtoys/releases/latest): `sudo apt install ./archtoys_*_amd64.deb` |
| **Any distribution**     | Download `Archtoys-<version>-x86_64.AppImage` from [Releases](https://github.com/Mujtaba1i/Archtoys/releases/latest), then `chmod +x Archtoys-*.AppImage` and run it |

## The APT repository

Since v0.9.0, for Debian 12+, Ubuntu 22.04+ and their families. Add it once, and new versions come with your system's updates:

```bash
curl -fsSL https://mujtaba1i.github.io/archtoys-apt/archtoys.gpg | sudo tee /usr/share/keyrings/archtoys.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/archtoys.gpg] https://mujtaba1i.github.io/archtoys-apt stable main" | sudo tee /etc/apt/sources.list.d/archtoys.list
sudo apt update
sudo apt install archtoys
```

The repository is signed, so apt checks every download. It keeps the three newest versions. To remove it: `sudo apt remove archtoys`, then delete `/etc/apt/sources.list.d/archtoys.list` and `/usr/share/keyrings/archtoys.gpg`.

## More about each package

- **Fedora, without COPR:** download the `.rpm` for your Fedora version from [Releases](https://github.com/Mujtaba1i/Archtoys/releases/latest) and run `sudo dnf install ./fedora-*-archtoys-*.rpm`.
- **.deb:** apt installs the dependencies for you. It works on Ubuntu 22.04 and newer, and Debian 12 and newer.
- **AppImage:** runs on any distribution from Ubuntu 22.04 onwards, or anything equally recent.
- **Text Extractor** and **Image Resizer:** nothing extra to install first. Each one's **Turn on** installs what it needs (see [Text Extractor](Text-Extractor) and [Micro-toys](Micro-toys)).
- **Every release** is listed with a `SHA256SUMS` file, so you can check a download with `sha256sum -c SHA256SUMS`.

## Updating

Archtoys checks for a new version once a day and can update itself the way you installed it (the AUR, AUR-bin, Fedora, the APT repository, the .deb and the AppImage). See [Updates](Updates).

## Running it

After installing, Archtoys is in your app menu. It lives in the tray, and **Settings → Start on login** starts it with your desktop. See [Using Archtoys](Using-Archtoys).

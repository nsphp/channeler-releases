# Channeler

An app to watch and manage your own Xtream and M3U playlists. It comes without any channels.

The [releases](https://github.com/nsphp/channeler-releases/releases) have the files:

| For | File |
| --- | --- |
| Android phones, tablets and foldables (Android 8 or newer) | `Channeler-<version>.apk` |
| Android TV and Google TV (Android 8 or newer) | `Channeler-TV-<version>.apk` |
| SteamOS: Steam Machine and Steam Deck | `Channeler-SteamOS-<version>.run`, then `sh <file>` in Desktop Mode |
| Windows 10 and 11 (64 bit) | `Channeler-Windows-<version>.exe` |
| Arch Linux | `channeler-<version>-1-x86_64.pkg.tar.zst`, then `sudo pacman -U <file>` |

After that, the app finds newer versions here by itself and asks before it installs one.

`signatures/` has the signatures that the Linux, SteamOS and Windows versions check before an update.

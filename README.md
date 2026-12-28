# Channeler

An app to watch and manage your own Xtream and M3U playlists. It comes without any channels.

The [releases](https://github.com/nsphp/channeler-releases/releases) have the files:

| For | File |
| --- | --- |
| Android phones, tablets and foldables (Android 8 or newer) | `Channeler-<version>.apk` |
| Android TV, Google TV and Fire TV (Android 7.1 or Fire OS 6, or newer; not Vega OS) | `Channeler-TV-<version>.apk` |
| SteamOS: Steam Machine and Steam Deck | `Channeler-SteamOS-<version>.run`, then `sh <file>` in Desktop Mode |
| Other kinds of Linux (Ubuntu 24.04, Debian 13, Fedora 39, or newer) | the same file as SteamOS, in a terminal |
| Mac with Apple silicon (macOS 12 or newer) | `Channeler-macOS-AppleSilicon-<version>.zip` |
| Mac with an Intel processor (macOS 12 or newer) | `Channeler-macOS-Intel-<version>.zip` |
| Windows 10 and 11 (64 bit) | `Channeler-Windows-<version>.exe` |
| Arch Linux | `channeler-<version>-1-x86_64.pkg.tar.zst`, then `sudo pacman -U <file>` |

On a Mac, move Channeler to Applications first. macOS refuses to open it the first time: System Settings → Privacy & Security → Open Anyway.

After that, the app finds newer versions here by itself and asks before it installs one.

`signatures/` has the signatures that the Linux, SteamOS, Windows and macOS versions check before an update.

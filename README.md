# Streamertail releases

Downloads for **Streamertail** by Lignumware, a self-hosted media server for your own movies, TV shows, music and more. Streamertail was called HomeFlix up to version 1.14.

## Latest: 2.0.2

- [Windows](https://github.com/lignumware/streamertail-releases/raw/main/downloads/2.0.2/Streamertail-2.0.2-Setup.exe)
- [Linux Mint / Ubuntu / Debian](https://github.com/lignumware/streamertail-releases/raw/main/downloads/2.0.2/Streamertail-2.0.2-LinuxMint.tar.gz)
- [Other Linux](https://github.com/lignumware/streamertail-releases/raw/main/downloads/2.0.2/Streamertail-2.0.2-Linux.tar.gz)
- [Android app](https://github.com/lignumware/streamertail-releases/raw/main/downloads/2.0.0/Streamertail-2.0.0-Android.apk)
- [Roku app](https://github.com/lignumware/streamertail-releases/raw/main/downloads/2.0.0/Streamertail-2.0.0-Roku.zip) ([how to install](https://github.com/lignumware/streamertail-releases/raw/main/downloads/2.0.0/Streamertail-2.0.0-Roku-INSTALL.txt))
- [Samsung TV app](https://github.com/lignumware/streamertail-releases/raw/main/downloads/2.0.0/Streamertail-2.0.0-Samsung.zip) ([how to install](https://github.com/lignumware/streamertail-releases/raw/main/downloads/2.0.0/Streamertail-2.0.0-Samsung-INSTALL.txt))

The Android, Roku and Samsung apps did not change in 2.0.2, so their latest version is still 2.0.0.

Each version has its own folder under [downloads](downloads).

| File | For |
|---|---|
| `Streamertail-x.y.z-Setup.exe` | Windows 10/11. Run it and follow the steps. If Windows says it does not recognise the app, choose More info, then Run anyway. |
| `Streamertail-x.y.z-LinuxMint.tar.gz` | Linux Mint, Ubuntu and Debian (64-bit PC). Extract, then `sudo ./install.sh`. |
| `Streamertail-x.y.z-Linux.tar.gz` | Other Linux distributions (Fedora, Arch, openSUSE, Raspberry Pi OS…). Extract, then `sudo ./install.sh`. |
| `Streamertail-x.y.z-Android.apk` | The Android app (phones, tablets, Android TV). Your server also offers it under Account → Android app. |
| `Streamertail-x.y.z-Roku.zip` | The Roku app. Install it with Roku's developer mode; see the INSTALL file next to it. |
| `Streamertail-x.y.z-Samsung.zip` | The Samsung TV app (2017 and newer). Sign and install it with Samsung's Tizen Studio; see the INSTALL file next to it. |
| `Streamertail-x.y.z.hfupdate` | One-click update file. Servers install it themselves from Admin → Updates; you don't need to download it. |
| `latest.json` (top folder) | What servers check to find out whether a new version exists. |

## Updating

Streamertail checks this page by itself. Admins see **Update available**, then install it with one click from **Admin → Updates**. A backup is made first, and if the new version doesn't start, the previous one comes back automatically.

Coming from HomeFlix 1.7.0 or newer: update from **Admin → Updates** as usual. Your users, libraries, watch history, settings and license are kept.

Updates are signed: a server only installs `.hfupdate` files signed with the Streamertail release key.

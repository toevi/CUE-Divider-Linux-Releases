# CUE Divider for Linux

Splits one-file albums with a CUE sheet (FLAC, WAV, APE, WavPack) into separate FLAC tracks with tags and cover
art. The Linux edition of CUE Divider for Windows, packaged as a `.deb`. Free, no account, no ads, works offline.

- Cuts at the exact sample; the sound is never changed (no resampling, no dithering, no normalisation).
- Every track is read back and compared with the source before it says "bit-perfect".
- The originals are never modified or deleted.

This repository holds only the releases; the source code is private.

## Get it

| Platform | Where |
|---|---|
| **Linux** (amd64, `.deb`) | [![Download from GitHub Releases](https://img.shields.io/badge/GitHub_Releases-download_.deb-2E9E5B?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/toevi/CUE-Divider-Linux-Releases/releases/latest) |
| **Windows 11** (x64) | [![Get it from the Microsoft Store](https://img.shields.io/badge/Microsoft_Store-get_it-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://apps.microsoft.com/detail/9NPGD35441F4) |

Website: <https://toevi.github.io/CUE-Divider-Site/> · Privacy policy: <https://toevi.github.io/CUE-Divider-Site/#privacy>

The Linux app is distributed **only through this project's Releases page and its APT repository**. A copy from
anywhere else may have been altered.

Tested on Linux Mint 22.3 (MATE, X11). Other Debian-based systems may work but are not tested yet. 64-bit (amd64) only.

### Install

On Linux Mint, double-click the downloaded file and follow the installer. Or in a terminal, in the folder with the
downloaded file:

```sh
sudo apt install ./cue-divider_*_amd64.deb
```

Use `apt` rather than `dpkg -i`: apt also installs what the app needs from your system's repositories (libFLAC and
WavPack).

### Updates

Installing the package also adds this project's APT repository to your system: the source
`/etc/apt/sources.list.d/cue-divider.list` and the signing key `/usr/share/keyrings/cue-divider-archive-keyring.gpg`.
New versions then appear in your Update Manager and in `apt upgrade` like any other package, and apt checks their
signature.

- To turn this off and keep the app, delete the source: `sudo rm /etc/apt/sources.list.d/cue-divider.list`. Later
  upgrades do not bring it back.
- Uninstalling the app removes the source and the key.

### Check the download (recommended)

Every release carries `SHA256SUMS`, its signature `SHA256SUMS.gpg` and the public key `cue-divider-signing-key.asc`.
Key: `tmfgroup <tomek.maselko@gmail.com>` (the same publisher key as RadioA for Linux), fingerprint:

```
7B94 EDA6 999D F3F0 E34A  7D3C 8548 DB28 19D9 7E04
```

```sh
gpg --import cue-divider-signing-key.asc
gpg --show-keys --fingerprint cue-divider-signing-key.asc   # compare with the fingerprint above
gpg --verify SHA256SUMS.gpg SHA256SUMS                      # must say "Good signature"
sha256sum -c SHA256SUMS --ignore-missing                    # must say "OK"
```

## License

Free for private use under the [End User License Agreement](LICENSE.txt). Third-party components and their licenses
are listed in the app (Help) and in `/usr/lib/cue-divider/Licenses` after installation.

![Kodi Logo](docs/resources/banner.png)

<p align="center">
  <strong>
    <a href="https://kodi.tv/">website</a>
    •
    <a href="https://kodi.wiki/view/Main_Page">docs</a>
    •
    <a href="https://forum.kodi.tv/">community</a>
    •
    <a href="https://kodi.tv/addons">add-ons</a>
  </strong>
</p>

<p align="center">
  <a href="LICENSE.md"><img alt="License" src="https://img.shields.io/badge/license-GPLv2-blue.svg?style=flat-square"></a>
  <a href="https://docs.kodi.tv/"><img alt="Documentation" src="https://img.shields.io/badge/code-documented-brightgreen.svg?style=flat-square"></a>
  <a href="https://github.com/xbmc/xbmc/pulls"><img alt="PRs Welcome" src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square"></a>
  <a href="#how-to-contribute"><img alt="Contributions Welcome" src="https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat-square"></a>
  <a href="http://jenkins.kodi.tv/"><img alt="Build" src="https://img.shields.io/badge/CI-jenkins-brightgreen.svg?style=flat-square"></a>
  <a href="https://github.com/xbmc/xbmc/commits/master"><img alt="Commits" src="https://img.shields.io/github/commits-since/xbmc/xbmc/latest.svg?style=flat-square"></a>
</p>

<a href="https://play.google.com/store/apps/details?id=org.xbmc.kodi" target="_blank">
  <img src="https://play.google.com/intl/en_us/badges/images/generic/en-play-badge.png" height="80"/>
</a>

# Kodi on Samsung Tizen TV (WebAssembly)

An experimental build of the WASM port packaged as a Tizen web application (`.wgt`).
It has been run on one TV only: a 2025 model on Tizen 9.0 (Chromium 120).

It needs Tizen 6.5 or newer, which Samsung ships on its TVs from 2022 on. Emscripten
targets Chromium 85, the browser of Tizen 6.5, and Kodi runs multithreaded WebAssembly
and plays audio through an AudioWorklet. Video is decoded through the Tizen WASM
Player, which TVs before 2021 (Tizen 6.0) do not have at all.

## What works

* GUI, remote control, audio through the browser audio worklet.
* HTTP(S) through the browser's `fetch()` (`xbmc/platform/wasm/network`).
* H.264, HEVC, VP8, VP9 and AV1 decoded by the TV through the Tizen WASM Player
  (`xbmc/cores/VideoPlayer/MediaPipelineTizen.cpp`). Other video codecs are decoded in
  software, which is too slow for HD.
* AAC, MP3, AC-3, E-AC-3 and Opus audio decoded by the TV. Other audio, such as DTS,
  TrueHD, FLAC, Vorbis, MP2 or PCM, is decoded by Kodi and handed to the TV as PCM, with
  up to 8 channels.
* HLS, read through Kodi's file layer instead of FFmpeg's network code.
* Unencrypted DASH through InputStream Adaptive, including changes of quality while
  playing.
* DRM protected streams (Widevine, PlayReady, ClearKey), DASH and HLS: an item for
  InputStream Adaptive with DRM settings (`drm_legacy`, `drm` or `license_key`) is played
  by `CWebPlayer` (`xbmc/platform/wasm/player`) instead of VideoPlayer. It hands the
  manifest and the license settings to [Shaka Player](https://github.com/shaka-project/shaka-player)
  in an HTML5 video element under the GUI, so Kodi's OSD and controls stay in use.
  The TV decrypts only in its own media pipeline: packets the Tizen WASM Player gets
  encrypted come out garbled on a Tizen 9 TV, although they decrypt correctly with the
  same key elsewhere, and its tracks refuse a DRM session (`setMediaKeySession()`).
  Kodi's audio settings and subtitle styles do not apply to these streams.
* Binary add-ons linked into the executable (see below).
* Network shares over SMB 2 and 3 (`smb://`) through [libsmb2](https://github.com/sahlberg/libsmb2)
  (`xbmc/filesystem/SMB2File.cpp`), as Samba's libsmbclient does not build for
  WebAssembly. A server has to be given by name or address, with a port if it is not
  445: servers are not discovered on the network. SMB 1 is not supported.
* Python add-ons that open their own connections (`urllib`, `requests`).

## What does not

* The embedded web server, and anything else that has to accept connections.
* NFS and FTP are built in but have not been tried against a server yet.
* Passing audio through to an amplifier: the TV gets DTS and TrueHD as PCM.
* `User-Agent`, `Cookie` and `Referer` request headers, which a browser does not let a
  page set.
* Large add-ons, such as most skins other than Confluence: the TV gives the app 80 MB
  of storage, and Kodi keeps all of its files in memory as well. An add-on that does
  not fit is refused before it is downloaded. For the same reason thumbnails are
  cached only until the app is closed.

## Building

`build.sh` does all of the steps below on a Linux host, starting with the Emscripten
SDK, and links in the PVR add-ons and InputStream Adaptive:

```
tools/wasm/tizen/build.sh <work-dir> [<security-profile>]
```

It needs git, curl, zip, make, a C/C++ compiler, autoconf, automake, libtool,
pkg-config and Python 3.10 or newer. The first run downloads and builds for a long
time; a later run skips what is already built.

By hand: build the dependencies as described in [README.WASM.md](../../../docs/README.WASM.md)
(Emscripten 5.0.6), then configure and build Kodi with the toolchain file that step
installs:

```
cmake <kodi> -DCMAKE_TOOLCHAIN_FILE=<depends>/wasm32-unknown-emscripten-release/share/Toolchain.cmake \
             -DCMAKE_BUILD_TYPE=Release -DCORE_PLATFORM_NAME=wasm
make -j$(getconf _NPROCESSORS_ONLN)
```

### Binary add-ons

A browser cannot load a shared library, so binary add-ons have to be linked in at
build time. List their source directories and, per add-on, the libraries it needs
from the depends prefix and the definitions its own build would set:

```
-DWASM_STATIC_ADDONS="<path>/pvr.iptvsimple;<path>/pvr.demo"
-DWASM_STATIC_ADDON_LIBRARIES_pvr.iptvsimple=pugixml
-DWASM_STATIC_ADDON_DEFINITIONS_pvr.iptvsimple=IPTV_VERSION=22.6.5
-DWASM_STATIC_ADDON_LIBRARIES_pvr.demo=tinyxml2
```

The libraries have to be built for `wasm32-unknown-emscripten` and installed into the
depends prefix first. Each add-on is merged with its libraries into one object whose
symbols, apart from the entry points, are made local
(`tools/wasm/localize_symbols.py`), so add-ons do not collide with each other. An
add-on that is not listed in `system/addon-manifest.xml` starts out disabled. Further
per add-on options (source globs, exclusions, include directories) are described in
`cmake/scripts/wasm/ExtraTargets.cmake`; `build.sh` shows them for InputStream Adaptive.

## PVR add-ons

`build.sh` links in the PVR add-ons of `pvr-addons.txt`, at the revisions pinned there,
and `static_addons.py` derives their build options. All of them compile, link and are
found by Kodi; only the IPTV Simple Client is enabled from the start, the others are
enabled under Add-ons > My add-ons > PVR clients.

Changes an add-on needs here are kept as patches in `addons/<id>`, which `build.sh`
applies. The IPTV Simple Client tells a live MPEG-TS stream by its first bytes instead
of asking the server with a HEAD request, which some IPTV servers never answer.

Only the IPTV Simple Client has been used against a real backend. The others are
untested: an add-on that talks to its backend over a protocol of its own depends on the
sockets of the TV, and those for services with DRM (such as Zattoo, Waipu, Teleboy)
on the DRM support described above.

| Add-on | Name | Version |
|---|---|---|
| `pvr.argustv` | ARGUS TV client | 22.3.5 |
| `pvr.demo` | Demo PVR Client | 22.4.5 |
| `pvr.dvblink` | TVMosaic/DVBLink PVR Client | 22.3.2 |
| `pvr.dvbviewer` | DVBViewer Client | 22.3.2 |
| `pvr.filmon` | Filmon Client | 22.2.5 |
| `pvr.freebox` | PVR Freebox TV | 22.2.1 |
| `pvr.hdhomerun` | HDHomeRun Client | 22.2.7 |
| `pvr.hts` | Tvheadend HTSP Client | 22.9.3 |
| `pvr.iptvsimple` | IPTV Simple Client | 22.6.5 |
| `pvr.mediaportal.tvserver` | MediaPortal PVR Client | 22.2.5 |
| `pvr.mythtv` | MythTV PVR Client | 22.3.19 |
| `pvr.nextpvr` | NextPVR PVR Client | 22.6.2 |
| `pvr.njoy` | Njoy N7 PVR Client | 22.2.4 |
| `pvr.octonet` | Digital Devices Octopus NET Client | 22.2.1 |
| `pvr.pctv` | PCTV Systems Client | 22.2.5 |
| `pvr.plutotv` | Pluto.tv PVR Client | 22.3.2 |
| `pvr.sledovanitv.cz` | Sledovanitv.cz Client (unofficial) | 22.6.1 |
| `pvr.stalker` | Stalker Client | 22.2.7 |
| `pvr.teleboy` | Teleboy PVR Client | 22.2.2 |
| `pvr.vbox` | VBox TV Gateway PVR Client | 22.2.5 |
| `pvr.vdr.vnsi` | VDR VNSI Client | 22.3.3 |
| `pvr.vuplus` | Enigma2 Client | 22.3.7 |
| `pvr.waipu` | waipu.tv PVR Client | 22.10.0 |
| `pvr.wmc` | Windows Media Center Client | 22.2.5 |
| `pvr.zattoo` | Zattoo PVR Client | 22.2.3 |

Only the translations named by `ADDON_LANGUAGES` in `build.sh` are shipped with them,
as all of the data is held in memory.

## Packaging

```
tools/wasm/tizen/package.sh <build-dir> [<security-profile>]
```

Without a security profile this writes an unsigned `Kodi.wgt`. A TV only installs a
widget signed with a Samsung certificate that lists that TV, so everyone has to sign
it themselves: create the certificate with the Tizen Studio Certificate Manager and
pass the profile name. Then install it with `tizen install -n Kodi.wgt -t <tv-name>`.

## Debugging

`sdb shell 0 debug KodiWasmTv.Kodi` starts the app and prints a port; the Chrome
DevTools protocol is then served at `http://<tv-ip>:<port>`, and Kodi logs to its
console. A built-in command can be run from there:

```
Module.ccall('kodi_wasm_execute_builtin', null, ['string'], ['PlayMedia(https://...)'])
```

## Packaging with the CMake targets

Kodi's own Tizen packaging stages the app from the templates in this directory instead
of `package.sh`. SDK, device pairing and certificate setup for it are described in
[`docs/README.Tizen.md`](../../../docs/README.Tizen.md).

### Files

- `icon.png`: application icon shown in the TV's Apps panel; 512x423 24-bit RGB PNG as Samsung requires, rendered from `tools/Linux/packaging/media/iconScalable.svg`.
- `config.xml.in`: CMake-configured Tizen widget metadata. Holds the
  application and package IDs (`kodiplayer.Kodi` / `kodiplayer`), the
  `tv-samsung` profile, the widget version (Kodi's `VERSION_CODE` from
  `version.txt`) and the privileges Kodi needs: `internet`, and the public-level
  Samsung `network.public` and `productinfo` privileges that let the System
  Information window show the TV's network configuration, model and firmware.
  `required_version` is 6.5, the first Tizen TV release on Chromium 85, the
  oldest browser Emscripten targets by default.
- `tizen_web_project.yaml.in`: CMake-configured Tizen web project config. Its
  `signing_profile` is intentionally empty, which makes `tz` sign with whichever
  security profile is active.

The staged `index.html` is copied from the shared browser shell at
`tools/wasm/kodi.html` so browser and Tizen builds use the same entry page.

### Staging

`cmake --build <build-dir> --target package_tizen` assembles a complete Tizen
web project in `<build-dir>/tizen_packaging/Kodi`:

- the template files from this directory
- `config.xml` and `tizen_web_project.yaml`, generated from their CMake
  templates
- `index.html`, the shared web entry page
- `media/splash.jpg`, the splash picture `index.html` shows while Kodi loads
- the build artifacts `kodi.js`, `kodi.wasm` and `kodi.data`

`package_tizen_wgt` then packs and signs that directory into
`<build-dir>/tizen_packaging/Kodi/Release/Kodi.wgt` (`Debug/` for a Debug
CMake build), and `install_tizen_wgt` pushes it to a connected device. Both require the `tz` CLI to have been found
when CMake configured the build; the values that name the staging directory,
output name, profile and API version live in
`cmake/scripts/wasm/TizenTargets.cmake`.

### Profiling

Configure the build with `-DENABLE_WASM_PROFILING=ON` to preserve wasm function
names, then build and install with
`cmake --build <build-dir> --target install_tizen_wgt`.
Close Kodi before running `tools/wasm/tizen/inspect.sh`, then attach DevTools
as described in [`docs/README.WASM.md`](../../../docs/README.WASM.md#74-launch-debug-and-remove).


<h1 align="center">
  Welcome to Kodi Home Theater Software!
</h1>

Kodi is an award-winning **free and open source** software media player and entertainment hub for digital media. Available as a native application for **Android, Linux, BSD, macOS, iOS, tvOS and Windows operating systems**, Kodi runs on most common processor architectures.

Created in 2003 by a group of like minded programmers, Kodi is a non-profit project run by the XBMC Foundation and developed by volunteers located around the world. More than 500 software developers have contributed to Kodi to date, and 100-plus translators have worked to expand its reach, making it available in more than 70 languages.

While Kodi functions very well as a standard media player application for your computer, it has been designed to be the perfect companion for your HTPC. With its **beautiful interface and powerful skinning engine**, Kodi feels very natural to use from the couch with a remote control and is the ideal solution for your home theater.

## Give your media the love it deserves
Kodi can be used to play almost all popular audio and video formats around. It was designed for network playback, so you can stream your multimedia from anywhere in the house or directly from the internet using practically any protocol available.

Point Kodi to your media and watch it **scan and automagically create a personalized library** complete with box covers, descriptions, and fanart. There are playlist and slideshow functions, a weather forecast feature and many audio visualizations. Once installed, your computer or HTPC will become a fully functional multimedia jukebox.

## Getting Started
Kodi's developers work hard to make it support a large range of devices and operating systems. We provide final as well as development builds. To get started, head over to the **[downloads section](https://kodi.tv/download)** and simply select the platform that you want to install it on. A **[quick start guide](https://kodi.wiki/view/quick_start_guide)** to help you get acquainted with Kodi is available in our wiki.

## How to Contribute
Kodi is created by users for users and **we welcome every contribution**. There are no highly paid developers or poorly paid support personnel on the phones ready to take your call. There are only users who have seen a problem and done their best to fix it. This means Kodi will always need the contributions of users like you. How can you get involved?

* **Coding:** Developers can help Kodi by **[fixing a bug](https://github.com/xbmc/xbmc/issues)**, adding new features, making our technology smaller and faster and making development easier for others. Kodi's codebase consists mainly of C++ with small parts written in a variety of coding languages. Our add-ons mainly consist of python and XML. For more information, please have a look at our **[contributing guide](docs/CONTRIBUTING.md)**.
* **Helping users:** Our support process relies on enthusiastic contributors like you to help others get the most out of Kodi. The #1 priority is always answering questions in our **[support forums](https://forum.kodi.tv/)**. Everyday new people discover Kodi, and everyday they are virtually guaranteed to have questions.
* **Localization:** Translate **[Kodi](https://kodi.weblate.cloud/projects/kodi-core/kodi-main/)**, **[add-ons, skins etc.](https://kodi.weblate.cloud/)** into your native language.
* **Add-ons:** **[Add-ons](https://kodi.tv/addons)** are what make Kodi the most extensible and customizable entertainment hub available. **[Get started building an add-on](https://kodi.tv/create-an-addon)**.
* **Documentation:** Kodi's **[wiki pages](https://kodi.wiki/)** are the hub for information about Kodi and surrounding ecosystem. Help make our documentation better by writing new content or correcting existing material.

**Not enough free time?** No problem! There are other ways to help Kodi.

* **Spread the word:** Share Kodi with the world! Tell your friends and family about how Kodi creates an amazing entertainment experience. Stay up to date on the latest stories about Kodi reading our **[news](https://kodi.tv/blog)** section, follow us on **[Twitter](https://twitter.com/koditv)** and **[Facebook](https://www.facebook.com/XBMC/)**, or **star Kodi's repo** if you want to follow development.
* **Donate:** We are always happy to receive a **[donation](https://kodi.tv/contribute/donate)**. Donations are typically used for travel to attend conferences, any necessary paperwork and legal fees, and the yearly XBMC Foundation Developers Conference, where a great deal of coding and planning for the following year occurs. Donations may also be used to purchase necessary hardware and licenses for developers, along with t-shirts, stickers, and other accessories for conferences.
* **Buy Kodi merchandise:** Purchasing Kodi gear helps just as much as a donation, and you get something in return! Checkout our **[store](https://kodi.tv/store)** for Kodi branded gear. We regularly add new products so check back often.

## Building
Kodi uses CMake as its building system but instructions are highly dependent on your operating system and target platform. Fortunately **[we've got you covered](docs/README.md)**.

## Acknowledgements
Kodi couldn't exist without

* All the **[contributors](https://github.com/xbmc/xbmc/graphs/contributors)**. Big or small a change, it does make a difference.
* All the developers that write the fantastic **software and libraries** that Kodi uses. We stand on the shoulders of giants.
* Our **[fantastic community](https://forum.kodi.tv/)** for the never ending support, inspiration, feedback, and for keeping us on our toes when we screw up!
* **[Our sponsors](https://kodi.tv/sponsors)**. Without them, keeping a huge project like this alive would be next to impossible.

## License
Kodi is **[GPLv2 licensed](LICENSE.md)**. You may use, distribute and copy it under the license terms.

<a href="https://github.com/xbmc/xbmc/graphs/contributors"><img src="https://forthebadge.com/images/badges/built-by-developers.svg" height="25"></a>
<a href="https://github.com/xbmc/xbmc"><img src="https://forthebadge.com/images/badges/certified-cousin-terio.svg" height="25"></a>
<a href="https://github.com/xbmc/xbmc"><img src="https://forthebadge.com/images/badges/approved-by-george-costanza.svg" height="25"></a>
<a href="https://kodi.tv/download"><img src="https://forthebadge.com/images/badges/check-it-out.svg" height="25"></a>
<a href="https://github.com/xbmc/xbmc"><img src="https://forthebadge.com/images/badges/winter-is-coming.svg" height="25"></a>

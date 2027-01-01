# Third-party notices

For FMG Launcher 2.0 / FMG Client 2.0.

FMG Client works together with software and content made by other people. This file lists it, with
its authors, licences and sources. None of it is made by FMG-PLUGINS and none of it is covered by the
FMG Client License. Every component remains the property of its authors and is subject only to its
own licence. Nothing in the FMG Client License limits the rights those licences give you, and
nothing in it claims rights in these components for FMG-PLUGINS.

This file distinguishes three things, because they are legally different:

1. **Carried:** files that are inside the FMG Client installer, the FMG Launcher or the FMG Client mod
   (sections 1 to 5c).
2. **Downloaded for you:** files the launcher fetches from their author's own distribution channel
   (Modrinth) onto your PC. FMG Client does not hand out copies of them (section 6).
3. **Offered:** mods the launcher only suggests; nothing is downloaded unless you click (section 7).

## For rights holders

If you hold rights in something listed here, or believe FMG Client contains, downloads or displays
your work in a way your licence does not allow, write to **mgn.frd.nw@gmail.com** with the work
concerned. Justified requests are acted on without undue delay: the component is removed from the
next release, and earlier releases that carry it are withdrawn from the releases page.

So that a request can be handled quickly, it should contain: your name and how to reach you; the
work concerned and the rights you hold in it (or the rights holder you act for); where in FMG Client
the work appears (component, file, screen or item); why the use is not permitted, for example which
licence condition is not met; and what you ask us to do. You will receive a confirmation of receipt
and, after the request has been examined, a reply that explains what was done. Where a request
concerns content that players uploaded (for example a cape picture), the procedure for reporting
content in section 7 f) of the Terms of Service applies as well. If a use turns out to be permitted
after all, you will be told why. We will not use the information in a request for any other purpose.

This file is provided for information and to comply with the licences listed in it. It is not part
of the FMG Client License and does not grant or limit any rights in the components it lists; their
own licences apply. Where this file and a component's licence differ, the licence prevails. Errors
or omissions in this file are corrected as soon as they become known and do not affect the rights
of the rights holders.

Up to FMG Launcher 1.5.1 the installer carried the files of the mods in sections 6 and 7 itself.
Since FMG Launcher 1.6.0 it no longer does: none of those mods is inside the installer, the
launcher or the source archive.

## 1. Fabric API (carried in the installer for Windows)

| Component | Version | Made by | Licence | Source |
| --- | --- | --- | --- | --- |
| Fabric API | 0.161.0+26.2 | FabricMC | Apache-2.0 | https://github.com/FabricMC/fabric |

FMG Client needs Fabric API to start, so the installer carries the unchanged file as FabricMC
published it. The Apache License 2.0 permits this; its text is at
https://www.apache.org/licenses/LICENSE-2.0 and inside the .jar. For other Minecraft versions, and on
macOS and Linux, the launcher downloads Fabric API from Modrinth instead (section 6).

## 2. Fabric Loader's version file (carried in the installer for Windows)

The installer carries Fabric Loader's version file for Minecraft 26.2
(`fabric-loader-0.19.5-26.2.json`, exactly as https://meta.fabricmc.net serves it), so FMG Client
installs without Fabric's own installer. Fabric Loader is made by FabricMC under the **Apache-2.0**
licence (https://github.com/FabricMC/fabric-loader). The loader itself and its libraries are not
carried: the launcher downloads them from Fabric's official servers (for Minecraft 1.12.2 from
Legacy Fabric's, https://legacyfabric.net).

## 3. LZMA SDK (compiled into the launcher)

The FMG Launcher opens .7z mod archives with the C decoder of the
**LZMA SDK** by Igor Pavlov (https://www.7-zip.org/sdk.html, version 25.01), which its author placed
in the **public domain**. Two small changes, both in 7zDec.c: PPMd-packed archives are read too,
and PPMd settings longer than 5 bytes are accepted (as 7-Zip itself does).

## 4. FFmpeg (carried in the installer and in the launcher for macOS and Linux)

Clips uses FFmpeg to record games and save clips as MP4, to trim them and for clip thumbnails. The
installer carries a small build made for FMG Client from the upstream sources - FFmpeg 8.1.2 with
x264 0.165.3223, dav1d 1.5.4, nv-codec-headers 12.1.14.0, oneVPL 2023.3.0, libogg 1.3.5 and libvorbis
1.3.7 - containing only what Clips and the launcher need (Ogg Vorbis is used to turn your own emote sounds
into the format Minecraft plays). It differs from upstream in five places: a version-information
resource; one log line in the screen capture (ddagrab) that says when its first frame was taken, to
line the picture up with the sound; a precise timer in the screen capture, so frames are taken at
even intervals; one filter of our own in two versions, fmghdr and fmghdr_d3d11 (`vf_fmghdr.c` and
`vf_fmghdr_d3d11.c`, published with the sources), that
turns an HDR desktop into normal colours for HDR clips; and the same kind of log line in the window
capture (gfxcapture), which is built with Windows Runtime headers from mingw-w64 (public domain,
published with the sources). It is not packed or compressed.

The FFmpeg in the launcher for macOS and Linux is made from the same source archives with
`unix/build_ffmpeg_unix.sh`, without oneVPL and without the changes above. The one change there is the same
kind of log line in Linux' screen capture (xcbgrab). The Linux build also contains libxcb 1.15, libXau 1.0.9
and libXdmcp 1.1.3 and is made with the headers of libva 2.20.0 (all under **MIT/X11** licences; libva
itself is not carried, the one of your system is used).

- libogg and libvorbis: Copyright (c) Xiph.Org Foundation, **BSD-3-Clause**
  (https://xiph.org/downloads/). Their licence texts are part of the published sources.

- dav1d (plays AV1 clips): Copyright (c) VideoLAN and dav1d authors, **BSD-2-Clause**
  (https://code.videolan.org/videolan/dav1d). Its licence text is part of the published sources.

- Licence: **GPL-2.0-or-later**. FFmpeg itself is LGPL-2.1-or-later, but this build includes
  libx264 (GPL-2.0-or-later), which makes the whole build GPL. nv-codec-headers and oneVPL are MIT.
  Full text: https://www.gnu.org/licenses/old-licenses/gpl-2.0.html
- Complete corresponding source code: the exact source archives, the patches and the build scripts
  (`installer/ffmpeg/build_ffmpeg.sh` and `installer/ffmpeg/unix/build_ffmpeg_unix.sh`) are
  published with every release that carries this build, as
  "FFmpeg sources (GPL).zip" at https://github.com/mgnfrdnw-code/FMG-Client/releases. Upstream:
  https://git.ffmpeg.org/ffmpeg.git, https://code.videolan.org/videolan/x264
- You may copy, modify and redistribute this FFmpeg build under the terms of the GPL. The FMG Client
  License does not restrict that. FFmpeg is a separate program (`ffmpeg.exe`, on macOS and Linux
  `ffmpeg`) that the launcher
  starts; it is not linked into FMG Client.
- On Windows a copy of this notice, `FFMPEG-LICENSE.txt`, is installed next to `ffmpeg.exe`.
- FFmpeg comes with NO WARRANTY, to the extent permitted by law; see the GPL for details.

## 5. Microsoft WebView2 loader (carried in the installer for Windows)

The launcher shows web pages inside its own window (GeoSpotter, and for invited testers the pages
of Steam and Nexus Mods) with Microsoft Edge WebView2, which is part of Windows 10 and 11 (it is not carried). To reach it, the installer puts
Microsoft's `WebView2Loader.dll` (version 1.0.2957.106, signed by Microsoft) next to
`FMG Launcher.exe`. Without it the launcher opens those pages in your browser.

- `WebView2Loader.dll` - Copyright (C) Microsoft Corporation. All rights reserved. Redistributed
  under the licence of the Microsoft WebView2 SDK:

```
Redistribution and use in source and binary forms, with or without modification, are permitted
provided that the following conditions are met:

   * Redistributions of source code must retain the above copyright notice, this list of conditions
     and the following disclaimer.
   * Redistributions in binary form must reproduce the above copyright notice, this list of
     conditions and the following disclaimer in the documentation and/or other materials provided
     with the distribution.
   * The name of Microsoft Corporation, or the names of its contributors may not be used to endorse
     or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR
IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND
FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR
CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER
IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF
THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

- The pages shown belong to their sites and appear as those sites serve them. Signing in there happens on the sites' own pages; the launcher does not read what is
  typed into them. Their sign-ins are kept in `<game folder>\launcher\webview`, the launcher's own
  browser profile - delete that folder to sign out everywhere at once.

## 5b. Twemoji emoji graphics (carried in the launcher and the mod)

The emoji in FMG Friends messages, in the launcher and in the game, are **Twemoji** graphics:
Copyright 2019 Twitter, Inc. and other contributors, and the contributors of the maintained Twemoji
project (https://github.com/jdecked/twemoji), licensed under **CC BY 4.0**
(https://creativecommons.org/licenses/by/4.0/). FMG Client uses 359 of them from Twemoji 15. They
were changed only in form: drawn at small sizes and combined into one picture (the launcher) and into
a font (the game). The emoji picker shows "Emoji by Twemoji". No endorsement by Twitter, X Corp. or
the Twemoji contributors is implied.

## 5c. Libraries and fonts in the launcher for macOS and Linux (carried)

The FMG Launcher for macOS and Linux needs these works of other people to draw its window, text and
pictures and for encrypted connections. The launcher for Windows contains none of them.

| Component | Version | Made by | Licence | Source |
| --- | --- | --- | --- | --- |
| SDL | 3.2.28 | Sam Lantinga and contributors | zlib | https://github.com/libsdl-org/SDL |
| FreeType | 2.13.3 | The FreeType Project | FreeType License | https://freetype.org |
| HarfBuzz | 10.1.0 | Google, Behdad Esfahbod, Red Hat and others | Old MIT | https://github.com/harfbuzz/harfbuzz |
| Mbed TLS | 3.6.2 | The Mbed TLS Contributors | Apache-2.0 | https://github.com/Mbed-TLS/mbedtls |
| libwebp (decoder) | 1.4.0 | Google | BSD-3-Clause | https://chromium.googlesource.com/webm/libwebp |
| stb_image, stb_image_write | - | Sean Barrett and contributors | public domain | https://github.com/nothings/stb |
| Noto Sans, Noto Sans Arabic, Hebrew, Thai and Symbols 2 | 2.015, 2.012, 3.001, 2.002, 2.008 | The Noto Project Authors | OFL-1.1 | https://github.com/notofonts |
| Selawik | 1.01 | Microsoft Corporation | OFL-1.1 | https://github.com/microsoft/Selawik |

- Portions of this software are copyright (C) 2024 The FreeType Project (https://freetype.org). All
  rights reserved. The launcher for macOS and Linux is based in part on the work of the FreeType Team.
- The libraries are used unchanged. SDL contains yuv2rgb, Copyright (c) 2016, Adrien Descamps
  (BSD-3-Clause).
- Noto fonts: Copyright 2022 The Noto Project Authors (https://github.com/notofonts/latin-greek-cyrillic,
  https://github.com/notofonts/arabic, https://github.com/notofonts/thai,
  https://github.com/notofonts/symbols) and Copyright 2024 The Noto Project Authors
  (https://github.com/notofonts/hebrew).
- Selawik: Copyright 2015, Microsoft Corporation (www.microsoft.com), with Reserved Font Name Selawik.
  All Rights Reserved. Selawik is a trademark of Microsoft Corporation in the United States and/or
  other countries.
- The fonts were changed only in form: split into the letters each language needs. They stay under the
  SIL Open Font License and are not sold. Because Selawik is a reserved font name, the parts made from
  it are called "FMG UI" in the launcher.
- The licence texts are in section 12.

## 6. Mods the launcher downloads for you (not carried)

So that the game runs well out of the box, the launcher downloads the mods below from **Modrinth's
own servers** (cdn.modrinth.com) the first time a Minecraft version is started, and checks each file
against the exact version FMG Client was tested with. They are their authors' original, unchanged
files, published there by their authors, and they are used under their authors' licences. FMG Client
does not modify them and does not hand out copies of them. Each is a separate .jar in your `mods`
folder that you can remove, switch off or replace in the launcher's Add-Ons tab.

| Mod | Version (26.4 / 26.3 / 26.2 / 1.21.11) | Made by | Licence | Source | When |
| --- | --- | --- | --- | --- | --- |
| Sodium | 0.9.4 / 0.9.4 / 0.9.2 / 0.8.15 | JellySquid (CaffeineMC) | PolyForm Shield 1.0.0 | https://github.com/CaffeineMC/sodium | first start |
| Lithium | 0.27.1 / 0.26.6 / 0.25.3 / 0.21.4 | JellySquid, 2No2Name | LGPL-3.0-only | https://github.com/CaffeineMC/lithium-fabric | first start |
| FerriteCore | 9.0.0 / 9.0.0 / 9.0.0 / 8.2.0 | malte0811 | MIT | https://github.com/malte0811/FerriteCore | first start |
| EntityCulling | 1.12.3 / 1.12.3 / 1.11.2 / 1.12.3 | tr7zw | tr7zw Protective License (below) | https://github.com/tr7zw/EntityCulling | first start |
| Iris | 1.12.5 / 1.12.3 / 1.11.4 / 1.10.8 | coderbot, IMS212, Justsnoopy30, FoundationGames | LGPL-3.0-only | https://github.com/IrisShaders/Iris | when you first switch a shader on |
| e4mc | newest for your version | Skye | MIT | https://modrinth.com/mod/e4mc | when you first host a world |
| Fabric API | 0.170.1 / 0.170.0 / 0.161.0 (on Windows from the installer) / 0.141.7 | FabricMC | Apache-2.0 | https://github.com/FabricMC/fabric | first start |

FMG Client is free and non-commercial: it is not sold, carries no advertising and earns nothing.
e4mc's relay (e4mc.link) carries the connection while you host a world.

## 7. Mods the launcher offers (nothing is downloaded unless you click)

The Add-Ons tab shows a "Recommended" list. Choosing "Install" there downloads the mod from
Modrinth's own servers, exactly as installing any other mod from the Add-Ons tab does, together with
the libraries its author declares as required. Nothing on this list is carried by the installer or
installed without your click.

| Mod | Made by | Licence | Source |
| --- | --- | --- | --- |
| Mod Menu | Prospector, haykam821, gniftygnome, TerraformersMC | MIT | https://github.com/TerraformersMC/ModMenu |
| Simple Voice Chat | Max Henkel | All Rights Reserved | https://github.com/henkelmax/simple-voice-chat |

Libraries these mods may bring along from Modrinth (their authors' own licences apply), for example
Cloth Config (shedaniel, LGPL-3.0) or YetAnotherConfigLib (isXander, LGPL-3.0-or-later).

"All Rights Reserved" means the author has not given anyone permission to pass on copies. FMG Client
does not pass on copies of these mods: the file you install comes from the author's own Modrinth
page. The same is true of every mod, modpack, pack and shader you install from the Add-Ons tab.

Where FMG Client's installer writes a settings file for a mod (only if none exists yet), that
settings file comes from FMG Client; the mod does not.

## 8. Sounds

- The sounds of emotes, of the launcher's backgrounds and of the games were made for FMG Client and
  are part of it, with the exceptions below.
- **"FAH", "TUNG TUNG" and "67" emotes:** these three emotes play short sound clips of widely shared
  internet memes (about 1, 10 and 6 seconds). They were supplied by the publisher of FMG Client;
  their original creators are not known to FMG-PLUGINS and no licence was obtained. They are kept as
  separate files (`assets/fmgclient/sounds/emote/fah.ogg`, `tung_tung.ogg`, `six_seven.ogg`) and are
  removed on request of a rights holder (see "For rights holders").
- A sound file a player places in the `emote-sounds` folder replaces an emote's sound on that
  player's own PC only. Such files are not part of FMG Client and are never transmitted.

## 9. Online data shown in the launcher and the game

- **Weather data by [Open-Meteo.com](https://open-meteo.com/)**, used under the Creative Commons
  Attribution 4.0 International licence (https://creativecommons.org/licenses/by/4.0/). The weather
  on the Play page's background (rain, snow, hail, fog, thunder, wind) is drawn from it, only when
  you set a town in Settings. Open-Meteo's free service is for non-commercial use; FMG Client is
  free and non-commercial.
- **Add-ons and modpacks on Modrinth:** the names, descriptions, pictures and numbers in the Add-Ons
  tab, its overview window and the game's Modrinth screens come from Modrinth
  (https://modrinth.com) and belong to their authors. They are shown as Modrinth serves them and
  are not part of FMG Client. Modpacks and their mods are downloaded from Modrinth when you install
  them, under their own licences.
- **Minecraft capes and skins:** the pictures of the capes your Minecraft account owns, and skins,
  come from Mojang (textures.minecraft.net) and belong to Mojang or to the players who made them.
- **Tabs for other games (invited testers only):** news, Steam Workshop items and Nexus Mods mods
  (https://www.nexusmods.com) are shown as Steam and Nexus Mods serve them; they belong to the
  game's makers and to the mods' authors and are not part of FMG Client. Mods installed there keep
  their authors' terms.
- **GIFs:** GIFs found with the GIF search come from KLIPY (https://klipy.com, "Powered by KLIPY")
  and GIF links from the sites they are on; they belong to their creators and are shown as served.
- **GeoSpotter:** the street photos come from Mapillary (https://www.mapillary.com) and belong to
  the people who took them (CC BY-SA 4.0); the map comes from OpenFreeMap (https://openfreemap.org)
  with OpenMapTiles (CC BY 4.0) made from OpenStreetMap data ((C) OpenStreetMap contributors, ODbL).
  Both are shown with their attribution. The page uses MapLibre GL JS (BSD-3-Clause) and
  MapillaryJS (MIT), loaded from unpkg.com.
- **Server lists (Discover):** server names and addresses are listed as their operators publish
  them; the servers are not operated by or associated with FMG-PLUGINS.
- **Weather warnings:** for towns in Germany, official warnings of the **Deutscher Wetterdienst**
  (source: Deutscher Wetterdienst, https://www.dwd.de, used under the German Geodata Use Ordinance,
  GeoNutzV); for towns in the United States, alerts of the **US National Weather Service**
  (https://www.weather.gov, public domain). They are shown with their source, shortened and with
  general advice added by FMG Client; the Deutscher Wetterdienst and the National Weather Service
  are not responsible for these changes and do not endorse FMG Client. FMG Client is not an official
  warning service (Terms of Service, section 9 d).

## 10. Built after other mods' ideas

- **Elytra Indicator** (an FMG Client mod) is modelled on **ElytraIndicator** by ItsFlory
  (https://github.com/ItsFlory/ElytraIndicator, **MIT**): the same idea - a small elytra under the
  crosshair while you wear one - in the same place, with the same three settings. FMG Client's code
  is its own. The 16x16 elytra picture of the original is used as it is, under the MIT licence
  reproduced below. Thanks for the idea and the picture.
- **Saturation** (an FMG Client mod) shows hunger and saturation the way **AppleSkin** by squeek502
  (https://github.com/squeek502/AppleSkin, released into the public domain under the Unlicense)
  made familiar. FMG Client's code and pictures are its own; no file of AppleSkin is included.
- **Custom Crosshair**'s "Crosshair Indicator" target indicator works like the mod **Crosshair Indicator** by
  SwimmingDog1 (MGC8) (released into the public domain under **CC0-1.0**): when the crosshair is over a player, the same
  four corner brackets show around it. Its 15x15 picture is used as it is. FMG Client's code is its own. Thanks.
- The **Custom Crosshair** editor reads and writes the crosshair share codes Lunar Client's crosshair mod uses
  ("LCCH-..."), so a crosshair can be moved between the two. No code, picture or preset of Lunar Client is included -
  the presets are FMG Client's own.

## 11. Names and trademarks

Names of games, companies, works and people that appear in FMG Client - for example in the names of
emotes, in patch notes or in server lists - are used only to say what is meant. They belong to their
owners. FMG Client is not associated with, sponsored by or approved by any of them. An owner who
objects to such a use can have it changed (see "For rights holders").

Emote animations are FMG Client's own animations, made for Minecraft's player model. Where an emote
is named after a well-known dance or meme, the name refers to that dance or meme; no recording,
model or animation data of another game or work is included.

## 12. Licence texts

| Licence | Full text |
| --- | --- |
| MIT | below, and https://opensource.org/license/mit |
| Apache-2.0 | below, and https://www.apache.org/licenses/LICENSE-2.0 |
| BSD-3-Clause | below, and https://opensource.org/license/bsd-3-clause |
| OFL-1.1 | below, and https://openfontlicense.org |
| FreeType License | https://freetype.org/license.html |
| MPL-2.0 | https://www.mozilla.org/en-US/MPL/2.0/ |
| LGPL-3.0 | https://www.gnu.org/licenses/lgpl-3.0.html (together with the GPL-3.0 it builds on) |
| GPL-3.0 | https://www.gnu.org/licenses/gpl-3.0.html |
| GPL-2.0 | https://www.gnu.org/licenses/old-licenses/gpl-2.0.html |
| LGPL-2.1 | https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html |
| PolyForm Shield 1.0.0 | https://polyformproject.org/licenses/shield/1.0.0/ |
| zlib | https://zlib.net/zlib_license.html |
| CC0-1.0 | https://creativecommons.org/publicdomain/zero/1.0/ |
| CC BY 4.0 | https://creativecommons.org/licenses/by/4.0/legalcode |
| The Unlicense | https://unlicense.org/ |

### MIT License (ElytraIndicator's elytra picture, Copyright (c) ItsFlory)

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### tr7zw Protective License (EntityCulling)

EntityCulling is not carried by FMG Client (section 6). Its licence is reproduced here for your
information, because the launcher downloads the mod for you:

```
tr7zw Protective License

Copyright (c) tr7zw, 2021

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software (in source or binary form) and associated documentation files
(the "Software"), to use, modify and compile the Software, subject to the
following conditions:

The Software may not be used to get a) a commercial advantage, or b) monetary
compensation.

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

### SDL (Copyright (C) 1997-2025 Sam Lantinga)

```
Copyright (C) 1997-2025 Sam Lantinga <slouken@libsdl.org>

This software is provided 'as-is', without any express or implied
warranty.  In no event will the authors be held liable for any damages
arising from the use of this software.

Permission is granted to anyone to use this software for any purpose,
including commercial applications, and to alter it and redistribute it
freely, subject to the following restrictions:

1. The origin of this software must not be misrepresented; you must not
   claim that you wrote the original software. If you use this software
   in a product, an acknowledgment in the product documentation would be
   appreciated but is not required.
2. Altered source versions must be plainly marked as such, and must not be
   misrepresented as being the original software.
3. This notice may not be removed or altered from any source distribution.
```

### yuv2rgb, a part of SDL

```
Copyright (c) 2016, Adrien Descamps
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notice, this
  list of conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright notice,
  this list of conditions and the following disclaimer in the documentation
  and/or other materials provided with the distribution.

* Neither the name of yuv2rgb nor the names of its
  contributors may be used to endorse or promote products derived from
  this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

### HarfBuzz

```
Copyright © 2010-2022  Google, Inc.
Copyright © 2015-2020  Ebrahim Byagowi
Copyright © 2019,2020  Facebook, Inc.
Copyright © 2012,2015  Mozilla Foundation
Copyright © 2011  Codethink Limited
Copyright © 2008,2010  Nokia Corporation and/or its subsidiary(-ies)
Copyright © 2009  Keith Stribley
Copyright © 2011  Martin Hosken and SIL International
Copyright © 2007  Chris Wilson
Copyright © 2005,2006,2020,2021,2022,2023  Behdad Esfahbod
Copyright © 2004,2007,2008,2009,2010,2013,2021,2022,2023  Red Hat, Inc.
Copyright © 1998-2005  David Turner and Werner Lemberg
Copyright © 2016  Igalia S.L.
Copyright © 2022  Matthias Clasen
Copyright © 2018,2021  Khaled Hosny
Copyright © 2018,2019,2020  Adobe, Inc
Copyright © 2013-2015  Alexei Podtelezhnikov

For full copyright notices consult the individual files in the package.


Permission is hereby granted, without written agreement and without
license or royalty fees, to use, copy, modify, and distribute this
software and its documentation for any purpose, provided that the
above copyright notice and the following two paragraphs appear in
all copies of this software.

IN NO EVENT SHALL THE COPYRIGHT HOLDER BE LIABLE TO ANY PARTY FOR
DIRECT, INDIRECT, SPECIAL, INCIDENTAL, OR CONSEQUENTIAL DAMAGES
ARISING OUT OF THE USE OF THIS SOFTWARE AND ITS DOCUMENTATION, EVEN
IF THE COPYRIGHT HOLDER HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH
DAMAGE.

THE COPYRIGHT HOLDER SPECIFICALLY DISCLAIMS ANY WARRANTIES, INCLUDING,
BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND
FITNESS FOR A PARTICULAR PURPOSE.  THE SOFTWARE PROVIDED HEREUNDER IS
ON AN "AS IS" BASIS, AND THE COPYRIGHT HOLDER HAS NO OBLIGATION TO
PROVIDE MAINTENANCE, SUPPORT, UPDATES, ENHANCEMENTS, OR MODIFICATIONS.
```

### libwebp

```
Copyright (c) 2010, Google Inc. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

  * Redistributions of source code must retain the above copyright
    notice, this list of conditions and the following disclaimer.

  * Redistributions in binary form must reproduce the above copyright
    notice, this list of conditions and the following disclaimer in
    the documentation and/or other materials provided with the
    distribution.

  * Neither the name of Google nor the names of its contributors may
    be used to endorse or promote products derived from this software
    without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

### libxcb, libXau and libXdmcp

```
Copyright (C) 2001-2006 Bart Massey, Jamey Sharp, and Josh Triplett.
All Rights Reserved.

Permission is hereby granted, free of charge, to any person
obtaining a copy of this software and associated
documentation files (the "Software"), to deal in the
Software without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute,
sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so,
subject to the following conditions:

The above copyright notice and this permission notice shall
be included in all copies or substantial portions of the
Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY
KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR
PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS
BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.

Except as contained in this notice, the names of the authors
or their institutions shall not be used in advertising or
otherwise to promote the sale, use or other dealings in this
Software without prior written authorization from the
authors.

Copyright 1988, 1993, 1994, 1998  The Open Group

Permission to use, copy, modify, distribute, and sell this software and its
documentation for any purpose is hereby granted without fee, provided that
the above copyright notice appear in all copies and that both that
copyright notice and this permission notice appear in supporting
documentation.

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.  IN NO EVENT SHALL THE
OPEN GROUP BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN
AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

Except as contained in this notice, the name of The Open Group shall not be
used in advertising or otherwise to promote the sale, use or other dealings
in this Software without prior written authorization from The Open Group.

Copyright 1989, 1998  The Open Group

Permission to use, copy, modify, distribute, and sell this software and its
documentation for any purpose is hereby granted without fee, provided that
the above copyright notice appear in all copies and that both that
copyright notice and this permission notice appear in supporting
documentation.

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.  IN NO EVENT SHALL THE
OPEN GROUP BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN
AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

Except as contained in this notice, the name of The Open Group shall not be
used in advertising or otherwise to promote the sale, use or other dealings
in this Software without prior written authorization from The Open Group.

Author:  Keith Packard, MIT X Consortium
```

### Apache License 2.0 (Mbed TLS, Fabric API, Fabric Loader)

```
                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS
```

### SIL Open Font License 1.1 (Noto and Selawik fonts)

```
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------
PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded,
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```

## 13. Not included

Minecraft itself is not included and is not handed out by FMG Client: you need your own copy of
Minecraft: Java Edition, and the game's files are downloaded from Mojang's servers with your own
account. Fabric Loader (apart from its version file, section 2) and its libraries come from
Fabric's official servers. Other games are not included either: you need your own copy of them.

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.

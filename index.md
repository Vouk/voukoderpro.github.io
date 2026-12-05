---
layout: default
title: Voukoder Pro 2027
---
# Voukoder Pro Documentation

Version 2027.0.0 - Last edited: 04.12.2026 - Last editor: Daniel Stankewitz

## Contents

1. [Introduction](#introduction)
2. [System requirements](#system-requirements)
3. [Installation](#installation)
4. [Licensing and purchase](#licensing-and-purchase)
5. [Quick start](#quick-start)
6. [The Designer](#the-designer)
7. [Nodes and their settings](#nodes-and-their-settings)
8. [Exporting from your NLE](#exporting-from-your-nle)
9. [Scene Test](#scene-test)
10. [Transkoder](#transkoder)
11. [Files, folders and logs](#files-folders-and-logs)
12. [Upgrading from Voukoder Pro 2026](#upgrading-from-voukoder-pro-2026)
13. [Troubleshooting](#troubleshooting)
14. [Uninstalling](#uninstalling)
15. [Support](#support)

---

## Introduction

Welcome to Voukoder Pro! Voukoder Pro lets video editing programs (NLEs) export with almost any encoder, filter and container that FFmpeg offers: x264, x265, SVT-AV1, ProRes, DNxHR, FFV1, HAP, the NVIDIA, AMD and Intel hardware encoders, and many more.

Classic Voukoder uses dropdown boxes. Voukoder Pro uses **scenes** instead. A scene is a graph that describes the whole way from the raw frames your NLE delivers to the finished output: filters, encoders, containers, outputs (a file or a network stream) and commands that run after the export. Because a scene is a graph, it can do things that a dropdown dialog can't, for example one export into several files at once, or a filter chain before the encoder.

### Components

Voukoder Pro 2027 (internally version 4) consists of several parts:

| Component | What it does |
|---|---|
| **Core** (`voukoderpro.dll` on Windows, `libvoukoderpro.dylib` on macOS) | The export engine. It runs the scenes using the FFmpeg libraries. |
| **Designer** | The app in which you create and edit scenes, register your license and run Scene Tests. |
| **Transkoder** | A batch transcoder that converts media files with your scenes, without an NLE. |
| **NLE plugins** | Small plugins for Premiere Pro / Media Encoder, After Effects, DaVinci Resolve Studio, VEGAS Pro and Adobe Audition. They hand frames and audio from the NLE to the Core. |
| **FFmpeg** (installed separately) | The libraries that do the actual encoding. Voukoder Pro never ships FFmpeg itself. |

This diagram shows how the components work together on Windows. On macOS the files have other types (for example `.dylib` instead of `.dll`).

<img width="858" height="955" alt="Voukoder Pro components" src="https://github.com/user-attachments/assets/65744f7b-9f49-4914-b592-633935e25481" />

All scenes are shared between all NLEs, the Designer and the Transkoder. A scene you create once can be used everywhere.

---

## System requirements

### Windows requirements

- Windows 10 or 11, 64 bit. There are two installers:
  - **x64** for Intel and AMD PCs.
  - **ARM64X** for Windows on ARM (for example Snapdragon). The Core is a hybrid ARM64X library, the Premiere Pro and After Effects plugins are native ARM64, and the DaVinci Resolve and VEGAS Pro plugins are ARM64EC builds. The Adobe Audition plugin is not available on ARM.
- **FFmpeg 9** shared libraries (see [Installation](#installation)). FFmpeg 8 or older does **not** work with Voukoder Pro 2027.

### macOS requirements

- **macOS 15 (Sequoia) or newer.**
- **Apple Silicon only.** Intel Macs are not supported.
- **Homebrew FFmpeg 9** (`brew install ffmpeg`).

### Supported NLEs

| Host | Windows x64 | Windows on ARM | macOS |
|---|:---:|:---:|:---:|
| Adobe Premiere Pro and Adobe Media Encoder | yes | yes | yes |
| Adobe After Effects | yes | yes | yes |
| DaVinci Resolve **Studio** (not the free version) | yes | yes | yes |
| VEGAS Pro 18, 19, 20, 21, 22 and 23 | yes | yes | no |
| VEGAS Pro 2026 and 2027 (Boris FX) | yes | yes | no |
| Adobe Audition (audio only) | yes | no | no |

---

## Installation

The installation has two steps: install FFmpeg 9, then install Voukoder Pro.

### Installation on Windows

#### Step 1: Install FFmpeg 9

Download and install **one** of these packages from the [Vouk/ffmpeg releases](https://github.com/Vouk/ffmpeg/releases/tag/autobuild-2026-11-13-20-20) page:

| Package | x64 | Windows on ARM |
|---|---|---|
| **LGPL** (FFmpeg's own encoders plus the hardware encoders) | [ffmpeg-9.0.2-lgpl-x64.msi](https://github.com/Vouk/ffmpeg/releases/download/autobuild-2026-11-13-20-20/ffmpeg-9.0.2-lgpl-x64.msi) | [ffmpeg-9.0.2-lgpl-arm64x.msi](https://github.com/Vouk/ffmpeg/releases/download/autobuild-2026-11-13-20-20/ffmpeg-9.0.2-lgpl-arm64x.msi) |
| **GPL** (adds GPL encoders like x264 and x265) | [ffmpeg-9.0.2-gpl-x64.msi](https://github.com/Vouk/ffmpeg/releases/download/autobuild-2026-11-13-20-20/ffmpeg-9.0.2-gpl-x64.msi) | [ffmpeg-9.0.2-gpl-arm64x.msi](https://github.com/Vouk/ffmpeg/releases/download/autobuild-2026-11-13-20-20/ffmpeg-9.0.2-gpl-arm64x.msi) |

The installers put FFmpeg into `C:\Program Files\FFmpeg 9` and add that folder to the system `PATH`. Different FFmpeg major versions can be installed side by side.

You can also use your own FFmpeg 9 build (for example with `libfdk_aac`). It must be a **shared** build (DLLs `avcodec-63.dll`, `avformat-63.dll`, `avfilter-12.dll`, `avutil-61.dll`, ...), and you must add its folder to the system `PATH` yourself.

> **Important:** Programs only see a changed `PATH` after a restart. Adobe apps that are started from the Creative Cloud app inherit its environment, so quit Creative Cloud completely (or log off / reboot) after installing FFmpeg.

#### Step 2: Install Voukoder Pro

Run `VoukoderPro-x86_64-2027.0.0.msi` (or `VoukoderPro-arm64x-2027.0.0.msi` on Windows on ARM) and select the features you need:

<img width="491" height="384" alt="Installer feature selection" src="https://github.com/user-attachments/assets/76d3b50e-7e76-4fe6-b0fc-7b8a0c5a2227" />

| Feature | Default | Notes |
|---|---|---|
| Voukoder Pro (Core and Designer) | always installed | Default folder `C:\Program Files\VoukoderPro`. |
| Transkoder | selected | Can be deselected. |
| Adobe Premiere Pro | **not selected** | Also used by Adobe Media Encoder. Installs `VoukoderPro.prm` into `C:\Program Files\Adobe\Common\Plug-ins\7.0\MediaCore`. |
| Adobe After Effects | **not selected** | Installs `VoukoderPro.aex` into the same MediaCore folder. |
| Adobe Audition (x64 only) | **not selected** | The installer picks the newest existing `C:\Program Files\Adobe\Adobe Audition <year>\PlugIns\Amio` folder. |
| DaVinci Resolve Studio | **not selected** | Installs into `C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\IOPlugins`. |
| VEGAS Pro 18, 19, 20, 21, 22, 23 | **not selected** | The installation folder is read from the registry. Check it before you continue. |
| VEGAS Pro 2026 / 2027 (Boris FX) | **not selected** | The installation folder is read from the registry. Check it before you continue. |

> **No plugin is installed unless you tick it.** If Voukoder Pro doesn't show up in your NLE, the most common reason is that its plugin was not selected here. Also check the target folder of each plugin: if the installer could not find your NLE, the folder is empty or points to a default location and you must enter the correct one.

The installer also:

- sets the system environment variable `VOUKODERPRO_HOME` to the installation folder (the plugins use it to find the Core),
- creates the desktop shortcuts **Voukoder Pro Designer** and **Voukoder Pro Transkoder** (there are no Start menu entries),
- registers `.scene` files, so double-clicking a scene file imports it into the Designer.

The installer does not check whether FFmpeg is installed. If FFmpeg is missing, the plugins tell you when they start (see [Troubleshooting](#missing-libraries-error)).

### Installation on macOS

#### Step 1: Install FFmpeg 9 with Homebrew

If you don't have [Homebrew](https://brew.sh) yet, install it first. Then run in the Terminal:

```
brew install ffmpeg
```

Voukoder Pro loads FFmpeg from `/opt/homebrew/opt/ffmpeg/lib`, which is where the `ffmpeg` formula installs it. Versioned formulas like `ffmpeg@8` are **not** used. If Homebrew updates FFmpeg to a new major version (10 or later), you need a Voukoder Pro update that matches it.

#### Step 2: Install Voukoder Pro

Run the installer package. It is signed and notarized by Apple. The package contains these components:

| Component | Installed to |
|---|---|
| Voukoder Pro Core (required) | `/Library/VoukoderPro` |
| Designer Application | `/Applications/Designer.app` |
| Transkoder Application | `/Applications/Transkoder.app` |
| DaVinci Resolve Plugin | `/Library/Application Support/Blackmagic Design/DaVinci Resolve/IOPlugins/VoukoderPro.dvcp.bundle` |
| Adobe Plugins (Premiere Pro, Media Encoder, After Effects) | `/Library/Application Support/Adobe/Common/Plug-ins/7.0/MediaCore/` |

Don't move the Designer: the plugins start it from `/Applications/Designer.app`.

If the installer can't find Homebrew FFmpeg 9, it shows the warning **"FFmpeg (Homebrew) is required"**. You can continue the installation and install FFmpeg afterwards. If FFmpeg is already installed and you still see this warning, your FFmpeg has a different major version than this release needs.

---

## Licensing and purchase

### License types

Voukoder Pro is sold in the [Voukoder shop](https://shop.vkdr.eu). After the order you get your license key by email.

| Type | Valid for | Online check |
|---|---|---|
| **Free trial** | 14 days, one trial per email address | none |
| **One-time purchase** (perpetual) | The version you bought (for example Voukoder Pro 2027) without time limit, for the number of seats you bought | A revocation check at each export |
| **Subscription** (monthly) | The current and all future versions, as long as the subscription runs | A subscription check at each export |

The trial is fully functional. There is no watermark.

### Registering the license

1. Open the **Designer**.
2. Choose **Help > Register ...** in the menu bar. On Windows the menu bar is at the top of the Designer window; on a Mac it is at the top of the screen while the Designer is active.
3. Paste the complete license key (including the `--- BEGIN LICENSE ---` and `--- END LICENSE ---` lines) into the **Registration** window. The **OK** button becomes active once the key is valid.
4. Click **OK**.

<img width="351" height="460" alt="Registration dialog" src="https://github.com/user-attachments/assets/106c3a6d-a475-45b6-9505-50970c4a895f" />

The key is stored per user account (see [Files, folders and logs](#files-folders-and-logs)). If your NLE runs under another Windows user, or "as administrator" with a different profile, register the key there as well.

**Help > About ...** shows your license: company, person, licensed versions (∞ = all future versions), maximum seats, validity period, and whether it is a subscription.

### How the license is checked

The license is checked each time an export starts:

- **Signature:** the key must be a genuine, unmodified key.
- **Version:** Voukoder Pro 2027 is internal version 4. The key must cover version 4. Keys for Voukoder Pro 2026 (version 3) don't work with 2027.
- **Validity period:** checked against an internet time server (NTP, UDP port 123). If no time server answers, the computer clock is used.
- **Revocation / subscription:** perpetual keys are checked for revocation, subscriptions for their status, at `api.voukoderpro.com`. If the server can't be reached (offline, firewall), the export still runs. Only an explicit "revoked" or "subscription ended" answer stops it.
- **Seats (Windows only):** Voukoder Pro sends a UDP broadcast on port **47821** into the local network and waits one second for answers from other computers that are exporting with the same key at that moment. If more computers are exporting than you have seats, the export stops with "License is busy!". Several exports on the same computer count as one seat. Firewalls that block the broadcast make the check pass.

### Cancelling a subscription

Subscriptions are managed in your customer account at the shop:

1. Go to [shop.vkdr.eu](https://shop.vkdr.eu) and sign in to your account with the email address you used for the order.
2. Open your Voukoder Pro subscription.
3. Choose **Cancel subscription**.

The license keeps working until the end of the period you already paid for. If you need help, contact [support@voukoder.org](mailto:support@voukoder.org).

---

## Quick start

This section assumes that FFmpeg and Voukoder Pro are installed and your license is registered.

1. **Open the Designer.** Use the desktop shortcut **Voukoder Pro Designer** (Windows) or `/Applications/Designer.app` (macOS). By default the Designer opens with a new **Simple** scene, plus the scenes that were open when you last closed it.
2. **Create a scene.** If no scene is open, choose **Scene > New > Simple**. The Simple scene contains a video and an audio input, a video and an audio encoder (ProRes and ALAC by default), a muxer (MOV) and a file output.
3. **Configure it.** Double-click a node (or right-click it and choose **Properties ...**) to change its settings. Usually you only change the encoders and the muxer, for example to x264 + AAC in MP4.
4. **Save it.** Choose **Scene > Save as ...** and give the scene a name that describes it, for example "H.264 YouTube 1080p".
5. **Open your NLE**, load a project and open its export or render dialog.
6. **Choose "Voukoder Pro"** as the format and select your scene. In VEGAS Pro you first customize a render template (see [VEGAS Pro](#vegas-pro)).
7. **Render** as usual.

---

## The Designer

The Designer is where you build scenes and manage everything that isn't an NLE setting.

<img width="965" height="697" alt="The Designer with a Simple scene" src="https://github.com/user-attachments/assets/e58547ee-ab0f-45fa-8641-2bdf56fce795" />

### Menus

| Menu | Entry | Shortcut |
|---|---|---|
| **Scene** | New > Empty / Simple / Filter | Ctrl+N (Empty) |
| | Open ... | Ctrl+O |
| | Save | Ctrl+S |
| | Save as ... | Ctrl+Alt+S |
| | Close | Ctrl+W |
| | Import ... | Ctrl+I |
| | Export ... | Ctrl+E |
| | Exit | Ctrl+Q |
| **Node** | Add > Input > Video / Audio | F1 / Shift+F1 |
| | Add > Filter > Video / Audio | F2 / Shift+F2 |
| | Add > Encoder > Video / Audio | F3 / Shift+F3 |
| | Add > Muxer | F4 |
| | Add > Output | F5 |
| | Add > Post Processing | F6 |
| | Delete | Ctrl+D |
| | Properties ... | |
| **View** | Center (centers the scene) | |
| **Tools** | Performance Test ... (the [Scene Test](#scene-test)) | |
| | Preferences ... | |
| **Help** | Register ... | |
| | Open log folder | |
| | Open latest log | |
| | About ... | |

The toolbar has buttons for New (Empty), Open, Save, Save as, Center, the Scene Test (play icon) and **Latest news**. The news button flashes when there is news from the Voukoder Pro website.

### Scene templates

| Template | Contents |
|---|---|
| **Empty** | No nodes. |
| **Simple** | Video Input and Audio Input → Video Encoder and Audio Encoder → Muxer → Output. |
| **Filter** | Like Simple, plus a Video Filter (`null`) and an Audio Filter (`anull`) between the inputs and the encoders. Replace them with the filters you need. |

The encoders, muxer and output of new scenes come from the defaults in the [Preferences](#preferences).

### Working with the scene graph

- **Add a node:** use the **Node > Add** menu, its shortcut, or right-click. Right-click on empty space places the new node at the mouse position. Right-click on a node places the new node to its right and connects it automatically if the types match.
- **Connect nodes:** drag from an output port to an input port. Ports must have the same type (video, audio, stream, mux, output). Each input port accepts one connection; an output port can feed many inputs. Drag a connected input port away to remove its connection.
- **Select:** click a node, or hold **Shift** and drag a rectangle. **Esc** clears the selection.
- **Delete:** press **Delete** (or Ctrl+D) to delete the selected nodes and connections.
- **Move the view:** drag the background. Zooming is not available.
- **Edit a node:** double-click it.

| Node | Inputs | Outputs |
|---|---|---|
| Input (video or audio) | none | 1 video or audio |
| Filter | 1 | 1 of the same media type |
| Encoder | 1 video or audio | 1 encoded stream |
| Muxer | up to 10 streams | 1 |
| Output | 1 from a muxer | 1 |
| Post Processing | 1 from an output | none |

Problems are shown as a red bar under the node, for example "Encoder not known: libx264" when a scene uses an encoder that your FFmpeg build doesn't contain. Input nodes that are not connected to any output are ignored when exporting.

Voukoder Pro doesn't check in the Designer whether a container accepts a codec (this check was removed so that combinations like ProRes in MXF work). An invalid combination fails when the export starts, and the reason is in the log. Use the [Scene Test](#scene-test) to find such problems before exporting from your NLE.

### Saving, opening, importing and exporting scenes

- **Save / Save as ...** store the scene in your scene library under a name. If the name exists, you are asked whether to overwrite it. Unsaved tabs have a `*` behind their name. When you close a modified tab or the Designer, you are asked whether to save.
- **Open ...** shows your scene library. You can select several scenes and open or **Delete** them, and **Rename** a single scene. Double-click opens a scene.

  > Renaming or deleting a scene breaks NLE presets and render templates that use it. Premiere Pro, DaVinci Resolve and Audition then stop the export with a message; After Effects uses the first scene instead.

- **Import ...** and **Export ...** read and write single scenes as `.scene` files, for example to share them with other users or computers. An imported scene opens as an unsaved tab; save it to add it to your library.

### Tabs at startup

If **Re-open last open tabs** is enabled in the Preferences (default), the Designer reopens the library scenes that were open when you closed it. Unsaved and imported tabs are not reopened. In addition, the Designer creates the startup scene selected in the Preferences (default: Simple).

### Preferences

**Tools > Preferences ...**

| Tab | Setting | Default |
|---|---|---|
| General | **Language:** System Default, English, German, French, Spanish, Portuguese (Brazil), Russian, Chinese (Simplified), Japanese, Korean. Changes apply immediately. | System Default |
| | **Startup: Open scene:** None, Empty or Simple | Simple |
| | **Re-open last open tabs** | on |
| Nodes | Default **Filter** (video/audio), **Encoder** (video/audio), **Muxer**, **Output** and **Post processing** for new scenes. The lists show the technical IDs (for example `h264_nvenc`), so hardware encoders can be told apart. | `null`, `anull`, `prores_ks`, `alac`, `mov`, `file`, `exec` |
| Settings | **Use technical names for items, their parameters and values** (shows FFmpeg's names instead of friendly names) | off |
| | **Logging** on/off | on |
| | **Logfile retention time:** 1, 2, 3, 7, 14, 31 or 365 days, or Never | 7 days |
| | **Level:** Trace, Debug, Info, Warning, Error. Requires a restart of the app or NLE. | Debug |

---

## Nodes and their settings

Most properties dialogs have the same layout: a list of items on the left (grouped into categories such as General, Nvidia (GPU), AMD (GPU), Intel (GPU), Microsoft Media Foundation, PCM, ADPCM) and a property grid on the right. The grid has the groups:

- **General:** for example the format and the codec tag.
- **Global:** common options that Voukoder Pro always stores.
- **Private:** the item's own FFmpeg options. Only values you change from the default are stored.

Hover over an option to see its description, minimum, maximum and default. A JSON preview below the grid shows exactly what is stored. **Help** opens the FFmpeg documentation of the selected item. **Presets** lists ready-made settings (if there are any) and **Reset options**.

All encoders, filters, muxers and outputs are read from your installed FFmpeg. What you see depends on your FFmpeg build (LGPL or GPL, custom builds) and, for hardware encoders, on your graphics hardware and driver. Experimental encoders are marked "(Experimental)".

### Input

An input node receives frames from the NLE. In most scenes you don't need to change it.

- **General > Track matching:**
  - **Use for all video/audio tracks** (default).
  - **Specific video/audio tracks**, with a comma-separated list of NLE track numbers. The first NLE track is **0**.

  Multiple audio tracks are currently only sent by DaVinci Resolve Studio. To export each Resolve audio track into its own stream, add one audio input node per track and set its track number. Tracks that no input node uses are ignored (the log says "NLE Track #N is not used in this scene.").

- **Colors** (video): **Color range** (Auto / Limited / Full) and **Color space** (Matrix, Primaries, Transfer). On **(Auto)**, Voukoder Pro uses the values the NLE sends. Any other value changes only the color tags (metadata), not the pixels. To actually convert colors, use a filter like `scale`, `zscale` or `colorspace`.
- **Channel layout** (audio): choose the 5.1 variant: "FL, FR, FC, LFE, BL, BR" (5.1) or "FL, FR, FC, LFE, SL, SR" (5.1(side)).

Interlaced material: the field order the NLE sends (top or bottom field first) is written to the encoded file. If the filter chain contains a deinterlacer (for example `yadif` or `bwdif`), the output is marked progressive. Separate field coding (for example `+ildct+ilme` with x264) must be enabled in the encoder options.

### Filter

A filter node applies one FFmpeg filter (for example `scale`, `crop`, `fps`, `yadif`, `loudnorm`, `aresample`). Only filters with exactly one input and one output of the same media type are offered. Chain several filter nodes for multiple filters.

- Enter values as plain text. Voukoder Pro escapes special characters (`:`, `,`, `'`, ...) itself. Don't escape them by hand (`10\:00` would be escaped twice). A value wrapped completely in single quotes (`'...'`) is passed unchanged.
- Colors follow the filter chain: color tags set by `scale`, `zscale`, `setparams` and `colorspace` are written to the file. If filters change the frames' color tags in a way Voukoder Pro can't follow, the log suggests adding a `setparams` filter at the end of the chain.

### Encoder

Choose the encoder on the left and set its options on the right.

- **Rate control:** many encoders (x264, x265, SVT-AV1, libaom, libvpx, NVENC, QSV, AMF, MPEG-2/4, AAC, FDK-AAC, ...) have a **Strategy** option (for example CRF, CQP, VBR, CBR). It shows only the options that belong to the chosen strategy.
- **GOP size and B-frames** default to the encoder's own defaults, like the FFmpeg command line.
- **Codec Tag** (only when the encoder is connected to a muxer): **Automatic** (recommended) or a specific tag (FourCC), for example `hvc1` instead of `hev1` for HEVC in MP4. With Automatic, the encoder's tag is used if the container accepts it, otherwise the container's default. A tag the container doesn't accept is ignored with a warning in the log.
- **Presets:** presets by iAvoe for FFV1, SVT-AV1 (including HDR examples), x264 and x265 are included.
- **Stereo 3D** (video): type (side by side, top bottom, frame sequence, ...), views and primary eye.
- **Spherical** (video): projection (equirectangular, cubemap, ...), yaw, pitch and roll for 360° video.
- **HDR** (video): **Mastering Display Data** (primaries BT.709 / DCI P3 / BT.2020, min. and max. luminance) and **Content Light Levels** (MaxCLL, MaxFALL). These values are written into the container (for example MP4, MOV, MKV). They are not passed into the encoder bitstream; if you need HDR SEI messages, set them in the encoder's private options where the encoder supports them (for example `x265-params`).
- **Metadata:** the stream language (ISO 639-2).

Audio sample rates and channel layouts are converted automatically to ones the encoder supports. For example Opus at 96 kHz is resampled to 48 kHz, and E-AC-3 with 7.1 is downmixed to 5.1.

RGB sources (After Effects, DaVinci Resolve 4:4:4) that go into a YUV encoder are converted with BT.709 (BT.2020 for BT.2020 primaries) in limited range.

### Muxer

The muxer is the container format, for example MP4, MOV, MKV, MXF, WebM or MPEG-TS. It also defines the file extension. All muxers of your FFmpeg build are offered, together with their options (for example **movflags > faststart** for MP4/MOV, so the file can be played while it downloads).

- **Attachments** (Matroska and WebM only): add files such as fonts or cover images. Each needs a file name and a MIME type. Limits: 16 files, 50 MB per file and 50 MB in total.
- **Chapters:** DaVinci Resolve Studio can send timeline markers as chapters (see [DaVinci Resolve Studio](#davinci-resolve-studio)).
- **Stream order:** video streams come first, then audio streams.
- Every file gets the metadata tag `encoding_tool = Voukoder Pro 4.0.0`. Premiere Pro and DaVinci Resolve also pass the source timecode.

### Output

An output node decides where the muxed data goes.

- **File** (default): writes a file. If **Override filename** is off, the file name you entered in the NLE is used. If the NLE's file name ends in `.voukoderpro`, that extension is replaced by the muxer's extension.
- **Network protocols** (for example UDP, TCP, RTP, SRT, RTMP, HTTP; the list depends on your FFmpeg build): enter **Host / IP** and **Port**, plus the protocol's own options.

#### Custom file names

Turn on **Override filename** and enter a name. You can use JavaScript expressions in `${...}` and the placeholder `$(OutputFilename)` (the file name from the NLE). Double-click a row in the variables table to insert it:

| JavaScript | Description | Example |
|---|---|---|
| `OutputFile.Absolute` | Full file name from the NLE | `C:\Users\me\Videos\Clip.mp4` |
| `OutputFile.Path` | Folder | `C:\Users\me\Videos` |
| `OutputFile.Name` | File name without extension | `Clip` |
| `OutputFile.Extension` | Extension with dot | `.mp4` |
| `(new Date()).getFullYear()` | Current year | `2026` |
| `(new Date()).getMonth()` | Current month, **0-based** (January = 0) | `11` |
| `(new Date()).getDate()` | Current day | `21` |
| `(new Date()).getHours()` | Current hour | `17` |
| `(new Date()).getMinutes()` | Current minute | `31` |
| `(new Date()).getSeconds()` | Current second | `59` |
| `(new Date()).toISOString().split('T')[0]` | ISO date (UTC) | `2026-12-04` |
| `(new Date()).toISOString().substr(11,8)` | ISO time (UTC) | `16:54:19` |

Examples:

```
${OutputFile.Path}\${OutputFile.Name}_${(new Date()).toISOString().split('T')[0]}.mp4
D:\Proxies\${OutputFile.Name}_proxy.mov
```

Notes:

- The ISO time contains `:`, which Windows doesn't allow in file names. Use it only for network URLs or on macOS, or replace the colons: `${(new Date()).toISOString().substr(11,8).replace(/:/g,'-')}`.
- Curly braces `{ }` can't be used inside an expression.
- If an expression fails, the export stops with "Unable to evaluate the output url template".
- Two outputs in one scene must not write to the same file name.

#### Several outputs

A scene can contain several outputs, for example a master file and a proxy, or a file plus a live stream. Each output needs its own muxer (and each muxer its own encoders, or encoders shared via fan-out connections).

### Post Processing

A post-processing node runs a command after its output has been closed, for example to copy, upload or open the file.

- **Command line:** the command to run.
- **Wait for termination:** Yes (default) waits until the command has finished; No starts it in the background.

Variables (they are filled in from the output file name):

| Variable | Value | Example |
|---|---|---|
| `$(FilePath)` | Folder | `C:\Users\me\Videos` |
| `$(FileName)` | File name without extension | `Clip` |
| `$(FileExtension)` | Extension with dot | `.mp4` |
| `$(FileFullname)` | File name with extension | `Clip.mp4` |

Voukoder Pro quotes the values itself, so paths with spaces and special characters work. Examples:

```
Windows:  robocopy $(FilePath) \\nas\videos $(FileFullname)
macOS:    open -R $(FilePath)/$(FileFullname)
```

- On Windows the command runs through `cmd.exe`, on macOS through `sh`.
- The variables are safe as direct program arguments. Don't place them inside a nested interpreter (for example inside `powershell -Command "..."` or `sh -c "..."`); call a script file and pass the variables as its arguments instead.
- A command that can't be started is an error. A non-zero exit code is only logged as a warning (some programs like robocopy use non-zero codes for success).

---

## Exporting from your NLE

In every NLE, Voukoder Pro shows a **Scene** selection and a button **Open Scene Designer ...**, which opens the Designer so you can create or edit scenes without leaving the NLE. Settings that belong to the NLE (resolution, frame rate, sample rate, ...) are set in the NLE; everything else comes from the scene.

### Adobe Premiere Pro and Adobe Media Encoder

1. Open **File > Export > Media** (or the Export tab) and choose **Voukoder Pro** as the **Format**.
2. On the **Voukoder Pro** tab, select the **Scene**. If no scenes exist, the list shows "Please create a scene first".
3. Set the **Input Color Format**:
   - **Color Subsampling:** YUV 4:2:0 (default) or YUV 4:2:2.
   - **Max. Bit Depth:** 8 bit (default) or 10 bit. 4:2:2 is always 10 bit.
   - **Color Space:** Rec.709, Rec.2020 PQ (HDR10) or Rec.2020 HLG. **HDR is only available with 4:2:2.** The encoder can still output 4:2:0 (for example 10-bit 4:2:0 for HEVC or AV1 HDR).
4. Set video (size 16-8192, frame rate, field order, pixel aspect) and audio (16-96 kHz, mono, stereo or 5.1) as usual.
5. Export directly or send the job to Media Encoder.

<img width="797" height="689" alt="Voukoder Pro in Premiere Pro" src="https://github.com/user-attachments/assets/5eb4087b-27fb-463c-a34d-77666169cbe0" />

Notes:

- The source timecode is written to the file. Audio-only exports are supported.
- More than 8 bit uses Premiere's maximum render precision, which can be slower.
- Presets store the scene by its name. If the scene is renamed or deleted, the export fails with "Scene not found" instead of using another scene.
- Media Encoder uses the same plugin. Errors are reported in Media Encoder's queue; the startup error dialog appears only once, so unattended queues don't hang.

### Adobe After Effects

1. Add your composition to the **Render Queue**.
2. Open the **Output Module**, choose **Voukoder Pro** as the **Format** and click **Format Options...** to select the scene.
3. Choose the color depth in the Output Module:
   - **Millions of Colors (+)**: 8 bpc
   - **Trillions of Colors (+)**: 16 bpc
   - **Floating Point (+)**: 32 bpc float
   - "+" adds the alpha channel. Straight and premultiplied alpha are passed to the encoder. Use an encoder and pixel format with alpha (for example ProRes 4444, QuickTime Animation, FFV1, HAP Alpha).
4. Render.

Notes:

- Float output is tagged with the composition's color space in After Effects 25.2 and newer.
- Audio: mono or stereo.
- The file extension is adjusted to the scene's container. If you change the scene, open **Format Options...** again and confirm them.
- Maximum frame size 30000 x 30000.
- Render errors appear in After Effects only as "Error Code: 1". The reason is in the Voukoder Pro log (see [Logs](#logs)).

### Adobe Audition (Windows x64)

Audition only passes audio to export plugins.

1. Choose **File > Export > File...** and select **Voukoder Pro (\*.\*)** as the **Format**.
2. Click **Change...** in the format settings and select an **audio-only** scene (a scene without video inputs).
3. Export.

To export video together with Audition's audio, use **File > Export > Export with Adobe Media Encoder** from the multitrack editor. Media Encoder then uses the Premiere Pro plugin.

### DaVinci Resolve Studio

Voukoder Pro works with the paid **DaVinci Resolve Studio** only. The free version doesn't load external encoder plugins.

1. Open the **Deliver** page.
2. Choose **Format: Voukoder Pro** and one of the codecs:
   - YUV 4:2:0 (8 bit)
   - YUV 4:2:2 (8 bit)
   - YUV 4:4:4 (8 bit)
   - YUV 4:4:4 (16 bit)
   - YUVA 4:4:4 (16 bit, Alpha)
3. Select the **Scene**.
4. Optional: choose a **Chapter Marker** color. Timeline markers of that color become chapters in the file (the characters `;` and `,` in marker names are replaced by spaces).
5. Add the job to the render queue and render.

<img width="444" height="715" alt="Voukoder Pro in DaVinci Resolve Studio" src="https://github.com/user-attachments/assets/87d1d98c-504e-4269-b3e9-dc949858c8f8" />

Notes:

- Every Resolve audio track arrives as a separate track (mono, stereo, 5.1, 7.1 or discrete channels; 16, 24 or 32 bit or float). See [Input](#input) for how to map them.
- Drop-frame timecode and interlaced timelines are supported.
- Resolve's two-pass encoding option is not supported.

### VEGAS Pro

Supported: VEGAS Pro 18, 19, 20, 21, 22 and 23, and VEGAS Pro 2026 and 2027 by Boris FX.

1. Open **File > Render As...**. In VEGAS Pro 23, 2026 and 2027, enable **Show all formats** if Voukoder Pro isn't listed.
2. Choose **Voukoder Pro** and one of its templates: "YUV 4:2:0, 8 bit", "YUV 4:2:0, 10 bit" or "YUVA 4:4:4, 10 bit (Alpha)".
3. Click **Customize Template**. Select the **Scene** (and change frame size, frame rate, pixel aspect, field order, sample rate and channels if you don't want to match the source). Save the template under a name.
4. Render.

A template without a selected scene can't render ("No Voukoder Pro scene has been selected yet. Please customize the template and select a scene.").

Notes:

- Audio: mono, stereo or 5.1. Video output is progressive.
- VEGAS Pro renders one Voukoder Pro export at a time. A second simultaneous render is refused with "Voukoder Pro is already rendering another file."
- HDR projects are exported without HDR color tags. Set the color tags in the scene's input node if needed.

---

## Scene Test

The Scene Test runs the scene that is open in the Designer with the real Voukoder Pro engine, but with generated input instead of an NLE. Use it to check settings and to measure the encoding speed. You can watch the full log while it runs.

### Starting the test

Choose **Tools > Performance Test ...** or click the play icon in the toolbar. The **Perform Scene Test** window opens.

<img width="798" height="429" alt="Scene Test window" src="https://github.com/user-attachments/assets/7acf7c3c-39af-401c-9c1a-d73ba6b63c93" />

- **Video Tracks / Audio Tracks:** **Add ...**, **Edit ...** and **Delete** test tracks. At least one track is needed.
- **Frames / Iterations:** how many frames are sent.
- **Output file:** `NUL` (Windows) or `/dev/null` (macOS) discards the result. Enter a real file name (or use **Browse**) to keep the file and play or inspect it.
- **Start** runs the test.

The settings are remembered for the next test.

The test sends **"HD Bars and Tone"**, like Premiere Pro: SMPTE HD color bars with a white frame counter, and a 1 kHz tone at -12 dBFS on all channels. Test tracks that the scene has no input node for are ignored silently. A video-only scene therefore produces no audio, even if you added an audio track.

### Video track settings

| Setting | Description |
|---|---|
| Width / Height | Frame size (default 1920 x 1080). |
| Timebase | The time between two frames, the inverse of the frame rate: `1/30` = 30 fps, `1/25` = 25 fps, `1001/30000` = 29.97 fps, `1001/60000` = 59.94 fps. |
| Pixel Aspect Ratio | Usually 1:1. |
| Field Order | Progressive, Top Field First or Bottom Field First. |
| Format | The pixel format of the generated frames: YUV 4:2:0, 4:2:2 or 4:4:4 at 8 to 16 bit. If the encoder needs another format, it is converted automatically. |
| Color Range | TV / Limited (16-235 in 8 bit) or PC / Full (0-255). YUV encoders usually expect TV / Limited. |
| Color Space, Primaries, Transfer | The color tags of the generated frames (default BT.709). |

### Audio track settings

| Setting | Description |
|---|---|
| Channel Layout | Mono, Stereo, 5.1 or 7.1. |
| Sample Frequency (in Hz) | For example 44100 or 48000. |
| Sample Format | Float, Float Planar, 16, 24 or 32 Bit Integer. Float uses values from -1.0 to 1.0. |

### Reading the log

After **Start**, the **Scene Test Log** window shows the messages of the engine, colored by level (errors red, warnings orange). **Copy to clipboard** copies the whole log, for example for a support request. **Close** stops the test.

An export runs through these phases:

| Phase | What happens |
|---|---|
| PRE-INIT | The filter chains for each input are built. The log shows the input color properties and the filter configuration. |
| INIT | The filter graphs are configured and the encoders are initialized. "Video stream color properties" shows the color tags that will be written. |
| PRE-OPEN | The streams are registered at the muxer (video first, then audio). |
| OPEN | The encoders are opened with their options ("Passing options to encoder ..."), and the output is opened. FFmpeg prints a summary of the output streams. |
| (frames) | "Waiting for frames ..." - the frames are encoded and muxed. |
| PRE-CLOSE | The encoders are flushed, so the remaining frames are written. |
| CLOSE | Encoders and output are closed. Post-processing commands run after this. |

A shortened log of a successful export (log level Info):

```
(info)  [VoukoderPro.cpp:571] Validating license ...
(info)  [VoukoderPro.cpp:580] License is valid!
(info)  [NetworkLicenseChecker.cpp:133] Active seats: 1 / 1 seats
(info)  [Router.cpp:112] ### PHASE: PRE-INIT
(info)  [InputNode.cpp:141] Input color properties - range: tv, matrix: bt709, primaries: bt709, transfer: bt709
(info)  [Router.cpp:122] ### PHASE: INIT
(info)  [EncoderNode.cpp:491] Initializing video encoder: prores_ks
(info)  [EncoderNode.cpp:569] Video stream color properties - range: tv, matrix: bt709, primaries: bt709, transfer: bt709
(info)  [EncoderNode.cpp:491] Initializing audio encoder: alac
(info)  [Router.cpp:171] Initialization succeeded.
(info)  [Router.cpp:183] ### PHASE: PRE-OPEN
(info)  [EncoderNode.cpp:689] Registering 1 video stream(s)
(info)  [EncoderNode.cpp:689] Registering 1 audio stream(s)
(info)  [Router.cpp:194] Pre-open phase succeeded.
(info)  [Router.cpp:195] ### PHASE: OPEN
(info)  [EncoderNode.cpp:772] Opening video encoder plugin 'prores_ks' with params '{}'
(info)  [EncoderNode.cpp:772] Opening audio encoder plugin 'alac' with params '{}'
(info)  [FFmpeg:0] Output #0, mov, to 'C:\Users\me\Videos\test.mov':
(info)  [OutputNode.cpp:336] Successfully opened the output format (2 streams).
(info)  [Router.cpp:208] Open phase succeeded.
(info)  [Router.cpp:209] Waiting for frames ...
(info)  [Router.cpp:222] Executing pre-close phase ...
(info)  [InputNode.cpp:318] Flushing video encoders ...
(info)  [InputNode.cpp:318] Flushing audio encoders ...
(info)  [Router.cpp:235] Pre-close phase succeeded.
(info)  [Router.cpp:237] Executing close phase ...
(info)  [OutputNode.cpp:369] Successfully closed output.
(info)  [Router.cpp:256] Close phase succeeded.
----
Exported 100 frames in 1.34 seconds.
This is a theoretical average export speed of 74.6 fps.
IMPORTANT! Real exports using an NLE might be slower due to the NLE overhead.
```

At the default level Debug, the log also contains FFmpeg's detailed messages and a drawing of each filter graph. If something fails, look for the first `(error)` line; the lines just before it usually explain the cause.

---

## Transkoder

The Transkoder converts media files with your Voukoder Pro scenes, without an NLE. It is installed on Windows (optional feature, selected by default) and macOS. Start it with the desktop shortcut **Voukoder Pro Transkoder** or `/Applications/Transkoder.app`.

### Adding files

- Click **Add Files** (Ctrl+O), double-click the empty queue, or drag files onto the window.
- The file dialog shows `mp4, mkv, avi, mov, wmv, flv, webm, m4v, ts, mxf` and "All Files". Any file FFmpeg can read works. Folders can't be added.

### The queue

| Column | Content |
|---|---|
| # | Position |
| File | Source file. Double-click for media information. |
| Scene | The scene used for this item (the first scene by default). **✎** edits the scene in the Designer, **+** opens the Designer to create a new one. Scenes that were renamed or deleted show "(missing)". The list updates automatically when you save scenes in the Designer. |
| Output | Output folder (the default folder from the Settings) with a **...** button. Double-click opens the folder. |
| Status | Ready, Processing ..., Completed, Failed or Disabled |
| Progress | Progress bar and time. Double-click opens the newest log file. |

Output files are named `<source name>.<container extension>`. Existing files are never overwritten; the Transkoder adds `_1`, `_2`, ... instead.

Toolbar: **Add Files**, **Remove** (Selected / Failed / Completed / All), **Select** (All / Failed / Completed / None), **Reset** (sets items back to Ready so they can be encoded again), **Duplicate** (Ctrl+D), **Start** (Ctrl+Return), **Stop** (Ctrl+.), **Settings** and **About**.

Right-click an item for **Disable/Enable** (skip an item without removing it), **Go to Source**, **Go to Output**, **Duplicate** and **Remove**. Drag items to change their order.

### Running a batch

- **Start** encodes the selected Ready and Failed items, or all of them if nothing is selected. Missing output folders can be created on request.
- The progress bar is green while encoding and when done, red if encoding failed. It shows the elapsed time while encoding and the total encoding time when done.
- While a batch runs, the queue can't be edited, reordered or removed from. You can still drop new files; they are added as Ready for the next batch.
- **Stop** cancels the batch. Partially written files are deleted.
- At the end, "Batch Complete" shows the number of successful and failed items.

### Settings

- **Default Output Directory:** used for files added afterwards (default: your Movies/Videos folder).
- **Task Execution:** Sequential (one at a time, default) or Parallel (multiple at once) with 1-16 **Parallel Tasks** (default 2). Parallel encoding only helps if the encoders don't already use the whole CPU or GPU.

### Limits

- Only the best video stream and the best audio stream of a source are used. Further audio tracks, subtitles and data streams are ignored. Audio-only files work.
- The video goes to video track 0 and the audio to audio track 0. Input nodes that are set to other track numbers get nothing.
- Variable frame rate sources are converted to a constant frame rate. If the frame rate is unknown, 25 fps is used.
- Audio is kept in sync with the video, also for sources with timestamp jumps (for example joined TS recordings).
- Rotation metadata (90°, 180°, 270° and flips) is applied. HDR mastering metadata of the source is not passed on; set it in the encoder node.
- The reason for a failed item is not shown in the queue yet. Check the Voukoder Pro log.

---

## Files, folders and logs

### Data folder

All your settings are stored per user:

| OS | Folder |
|---|---|
| Windows | `%LOCALAPPDATA%\VoukoderPro` (type it into Win+R) |
| macOS | `~/.VoukoderPro` (a hidden folder; press Cmd+Shift+. in Finder to show it) |

| File | Content |
|---|---|
| `scenes.json` | Your scene library. Back it up to keep your scenes. `scenes.json.lock` next to it is normal. |
| `preferences.json` | Designer preferences and Scene Test settings. |
| `license.txt` | Your license key. |
| `logs\` | Log files. |

### Installation folder

- Windows: `C:\Program Files\VoukoderPro` (or the folder chosen in the installer), stored in the environment variable `VOUKODERPRO_HOME`.
- macOS: `/Library/VoukoderPro`.

### Logs

- Open them with **Help > Open log folder** or **Help > Open latest log** in the Designer.
- File names are `YYYY-MM-DD_HH-MM-SS.log`. A new file starts each time an NLE or app loads Voukoder Pro, and at midnight. While an NLE stays open, it keeps writing into the file named after its start time, so the newest error may be in an older-named file.
- Each file begins with the Voukoder Pro version and system information.
- Logs are deleted after the retention time set in the Preferences (default 7 days).
- If you contact support, attach the log from the computer on which the problem happened.

---

## Upgrading from Voukoder Pro 2026

- **FFmpeg 9 is required.** Install the FFmpeg 9 MSI (Windows) or update Homebrew FFmpeg (macOS). FFmpeg 8 can stay installed, but it isn't used.
- **License:** Voukoder Pro 2027 needs a key for version 2027 (internal version 4). Subscription keys cover all future versions. Perpetual keys for 2026 show "This software version has not been licensed."
- **Install all components together.** The NLE plugins and the Core must have the same major version. Mixed versions show "This plugin is not compatible with the Voukoder Pro version you have installed."
- **Scenes** are kept and converted automatically. AAC scenes with the Main or LTP profile switch to AAC-LC.
- **Premiere Pro presets** from 2026 keep their scene selection. Presets saved with 2027 can't be read correctly by older versions.
- **macOS:** macOS 15 and Apple Silicon are now required. The old `VoukoderPro.prm.bundle` is removed by the installer.

---

## Troubleshooting

### Missing libraries error

The NLE shows "Unable to start Voukoder Pro. Most likely one (or more) library dependencies are missing ...". The plugin couldn't load the Core. This almost always means that the right FFmpeg version is missing.

1. Install the **FFmpeg 9** MSI (see [Installation](#installation-on-windows)). An FFmpeg 8 installation doesn't help.
2. Check that `C:\Program Files\FFmpeg 9\avcodec-63.dll` exists, and that `where avcodec-63.dll` in a **new** command prompt finds it.
3. Restart the NLE. For Adobe apps, quit Creative Cloud completely or log off and on again, because they inherit an old `PATH`.
4. Other plugins that bring their own FFmpeg DLLs with the same file names can be loaded first and block Voukoder Pro's FFmpeg. Temporarily move such plugins out of the plugin folder to test this.
5. Reinstall the Microsoft Visual C++ runtime if it still fails.

On macOS, run `brew install ffmpeg` (or `brew upgrade ffmpeg`) and check that `/opt/homebrew/opt/ffmpeg/lib/libavcodec.63.dylib` exists.

### The plugin doesn't show up in the NLE

- Did you select the plugin in the installer? None is selected by default. Run the installer again and choose **Change** if needed.
- Is the plugin's target folder correct (see [Installation](#installation-on-windows))?
- **DaVinci Resolve:** only the Studio version loads plugins.
- **VEGAS Pro:**
  - In VEGAS Pro 23, 2026 and 2027, enable **Show all formats** in the render dialog.
  - Open **Help > About ... > Components** and look for `voukoderproplug-vegas<version>.dll`, for example:
    ```
    voukoderproplug-vegas22.dll
      version: 22.0.0.0
      path: C:\Program Files\VEGAS\VEGAS Pro 22.0\FileIO Plug-Ins\voukoderproplug\voukoderproplug-vegas22.dll
    ```
    If it is missing, the installation path was wrong. If it is listed but Voukoder Pro is not offered, the Core couldn't start (see [Missing libraries error](#missing-libraries-error)).
  - Older manual installations: remove files you copied into the VEGAS folder by hand (for example `VoukoderProVEGAS23-x64.fio2007-config` and `voukoderproplug-vegas23.dll` in a Boris FX folder) before using the installer.
- **After Effects:** if After Effects' log shows "Error while loading AEGP plugin: Voukoder Pro", the Core couldn't start (see [Missing libraries error](#missing-libraries-error)).

### License messages

| Message | Meaning and solution |
|---|---|
| Please license this product! | No valid key is stored for this user. Register it in the Designer (Help > Register ...). |
| This software version has not been licensed. | The stored key is for another version (for example a 2026 key). Register a 2027 key. If you already did, check that the NLE runs under the same user account. |
| License is expired. | The validity period has ended (for example the 14-day trial). Check the date and time of your computer. |
| This subscription is not valid anymore. | The subscription was cancelled or not renewed. |
| This license has been revoked. | Contact support. |
| License is busy! | More computers are exporting with this key at the same time than you have seats. |

### Export errors

The NLE usually shows only a short message (for example "could not encode the video frame", or "Error Code: 1" in After Effects). The real reason is in the Voukoder Pro log, in the lines just before the error.

| Log message | Cause |
|---|---|
| Encoder not known / Format X is not known! | Your FFmpeg build doesn't contain this encoder or muxer (for example x264 needs the GPL build). |
| Opening the encoder plugin failed with error code ... | The encoder rejected its settings, the pixel format or the frame size, or the hardware encoder is not available (driver, GPU). Try the scene with the Scene Test. |
| Unable to write format header ... | The container doesn't accept a stream (for example a codec that MP4 doesn't support). Choose another container. |
| Unable to open output ... | The folder doesn't exist or isn't writable, or the file is open in another program. |
| Unable to evaluate the output url template ... | An expression in the custom file name is invalid. |
| Output filename '...' is already assigned! | Two outputs of the scene write to the same file. |
| Unable to parse/configure filter graph. | A filter setting is invalid. |
| Scene not found / The selected scene was renamed or deleted | Select the scene again in the export settings. |

### Colors look wrong

- Check the "Input color properties" and "Video stream color properties" lines in the log.
- Leave the input node's color settings on (Auto) unless the NLE sends wrong values. Remember that these settings only change tags.
- Premiere Pro HDR: use 4:2:2 with Rec.2020 PQ or HLG; 4:2:0 is always Rec.709.

### No audio in the output

- Does the scene have an audio input, encoder and a connection to the muxer?
- Does the audio input node use the right track numbers (the first track is 0)?
- Look for "NLE Track #N is not used in this scene." in the log.

---

## Uninstalling

- **Windows:** Settings > Apps > Installed apps > **Voukoder Pro** > Uninstall. Your data folder (`%LOCALAPPDATA%\VoukoderPro`) is kept. FFmpeg is uninstalled separately.
- **macOS:** run in the Terminal:
  ```
  sudo /Library/VoukoderPro/uninstall.sh
  ```
  It removes the Core, the Designer, the Transkoder and all plugins, and asks whether to delete your settings (`~/.VoukoderPro`). Use `--remove-settings` or `--keep-settings` to skip the question.

---

## Support

Contact [support@voukoder.org](mailto:support@voukoder.org). To help us help you, please include:

- your operating system, NLE and its version,
- the Voukoder Pro version (Designer: Help > About ...),
- the scene (Designer: Scene > Export ...),
- the log file of the failed export (Designer: Help > Open log folder).

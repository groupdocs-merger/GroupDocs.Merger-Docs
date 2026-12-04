---
id: system-requirements
url: merger/python-net/getting-started/system-requirements
title: System Requirements
linkTitle: System Requirements
weight: 3
description: "System requirements for GroupDocs.Merger for Python via .NET — supported operating systems, Python versions, and the platform packages some formats need."
keywords: GroupDocs.Merger for Python via .NET, system requirements, Windows, Linux, macOS, Python 3.5, Python 3.14, glibc, ICU, fontconfig, libgdiplus
productName: GroupDocs.Merger for Python via .NET
hideChildren: false
toc: true
aliases:
    - /merger/python-net/system-requirements/
---

{{< alert style="info" >}}
GroupDocs.Merger for Python via .NET ships as a self-contained wheel that bundles the .NET runtime it needs. No Microsoft Office, Adobe Acrobat, or Mono install is required.
{{< /alert >}}

## Supported Operating Systems

### Windows

- Windows 10 (x64)
- Windows 11 (x64)
- Windows Server 2016 and later (x64)

Only 64-bit Python is supported: there is no 32-bit Windows wheel.

### Linux

- Any **x86-64** distribution with **glibc 2.27 or newer** — for example Ubuntu 18.04+, Debian 10+, RHEL 8+. The embedded .NET runtime links against glibc 2.27, and the wheel's `manylinux_2_27_x86_64` tag says so, so pip refuses an older system.

### macOS

- macOS 12 (Monterey) and later. Every binary of the embedded .NET runtime requires macOS 12, and the wheels are tagged `macosx_12_0_*` accordingly.
- Both **Intel** (x86_64) and **Apple Silicon** (arm64 / M-series) are supported.

## Python Version

GroupDocs.Merger for Python via .NET supports every Python release from **3.5** through **3.14**.

| Python | Supported |
|---|:---:|
| 3.5 – 3.10 | ✅ |
| 3.11 | ✅ |
| 3.12 | ✅ |
| 3.13 | ✅ |
| 3.14 | ✅ |

Download Python from the [official website](https://www.python.org/downloads/).

## Package Manager

The library is distributed on [PyPI](https://pypi.org/project/groupdocs-merger-net/) under the name **`groupdocs-merger-net`** and ships as four platform-specific wheels per release:

| Platform | Wheel suffix |
|---|---|
| Windows x86-64 | `win_amd64` |
| Linux x86-64 | `manylinux_2_27_x86_64` |
| macOS Apple Silicon (ARM64) | `macosx_12_0_arm64` |
| macOS Intel (x86-64) | `macosx_12_0_x86_64` |
| Any platform | `groupdocs-shared-net`: `py3-none-any`, installed by pip with the product |

Each product wheel holds the .NET runtime 10.0.15 and the engine: about 149 MB on Windows, 164-166 MB on Linux and macOS.

`pip` 20.3 or newer automatically picks the right wheel for your platform; older versions do not recognise these tags, so upgrade with `python -m pip install --upgrade pip`. On an Intel Mac, a Python built against a pre-11 macOS SDK reports its system as macOS 10.16 — there use pip 24.1 or newer, or run `SYSTEM_VERSION_COMPAT=0 pip install groupdocs-merger-net`.

## Platform Dependencies

{{< alert style="info" >}}
**`libgdiplus` is needed only for OneNote documents.** Since version 26.12 the Linux and macOS packages join, split, preview and protect presentations, images and every other format without it; 26.6 needed it for any PowerPoint file. If an existing image or script installs `libgdiplus` or `mono-libgdiplus` for GroupDocs.Merger and you do not process OneNote documents, you can remove it.
{{< /alert >}}

### Linux

The engine needs ICU and fontconfig, and fonts for the documents you process:

```bash
# Debian / Ubuntu — on Debian, enable the "contrib" component first for ttf-mscorefonts-installer
sudo apt install libicu-dev libfontconfig1 ttf-mscorefonts-installer
sudo fc-cache -f

# Fedora / RHEL / Rocky
sudo dnf install libicu fontconfig
```

- **ICU is required.** Without it the process exits with code 134 and `Couldn't find a valid ICU package` at the first Merger call, with no Python exception to catch. Do not set `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` instead: the engine needs ICU.
- **fontconfig is required for presentations** (PPTX, PPT, PPS, POT\*, ODP, OTP). Without `libfontconfig1`, opening one raises `MissingDependencyException` naming `libaspose.slides.drawing.capi`.
- **Some formats need a font.** With no font installed at all, opening an EPUB raises `FileCorruptedException`, and previewing a Visio diagram fails with `Value cannot be null. (Parameter 'trueTypeFont')`. On Debian and Ubuntu, `libfontconfig1` brings the DejaVu fonts.
- **The Microsoft core fonts** give results the layout they have on Windows: without them an EPUB has more pages than on Windows, and previews draw text in a substitute font. Fedora / RHEL do not package them — install the TrueType files separately into `/usr/share/fonts` and run `fc-cache -f`.
- **OneNote documents need `libgdiplus`** (`sudo apt install libgdiplus`). Without it, opening one raises `MissingDependencyException`.

### macOS

No additional packages are required, except for OneNote documents, which need `mono-libgdiplus`:

```bash
brew install mono-libgdiplus
```

If you see a `DllNotFoundException: libSkiaSharp` error, a stale system copy is shadowing the bundled library. Rename it out of the way:

```bash
sudo mv /usr/local/lib/libSkiaSharp.dylib /usr/local/lib/libSkiaSharp.dylib.bak
```

### Windows

No additional system libraries are required.

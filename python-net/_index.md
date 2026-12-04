---
id: home
url: merger/python-net
title: GroupDocs.Merger for Python via .NET
weight: 1
description: "Native Python library that merges, splits, and reorganises documents — PDF, DOCX, XLSX, PPTX, images, and more — entirely on-premise. No Microsoft Office required."
keywords: GroupDocs.Merger, Python via .NET, merge documents, split document, remove pages, rotate pages, password protection, PDF, DOCX, XLSX, PPTX, on-premise, Windows, Linux, macOS
productName: GroupDocs.Merger for Python via .NET
hideChildren: True
toc: True
structuredData:
    showOrganization: True
---

<img src="/logo/128x128/groupdocs-merger-python.png" alt="groupdocs-merger-python-net-home" align="left" style="width:110px; margin: 0 30px 30px 0"/>

<img src="https://img.shields.io/pypi/v/groupdocs-merger-net?label=GroupDocs.Merger%20PyPI" alt="PyPI package">
<img src="https://img.shields.io/pypi/dm/groupdocs-merger-net?label=pypi%20downloads" alt="PyPI downloads">

{{< button style="primary" link="https://releases.groupdocs.com/merger/python-net/release-notes/" >}} <svg class="gdoc-icon gdoc-product-doc__btn-icon"><use xlink:href="/img/groupdocs-stack.svg#document"></use></svg> Release notes {{< /button >}}
{{< button style="primary" link="https://pypi.org/project/groupdocs-merger-net/" >}} {{< icon "gdoc_download" >}} Download from PyPI {{< /button >}}
{{< button style="primary" link="https://products.groupdocs.app/merger/total" >}} <svg class="gdoc-icon gdoc-product-doc__btn-icon"><use xlink:href="/img/groupdocs-stack.svg#app"></use></svg> Online app {{< /button >}}

[GroupDocs.Merger for Python via .NET](https://products.groupdocs.com/merger/python-net/) is a document manipulation API that lets you merge multiple documents into one, split a single document into many, and reorganise pages — all without Microsoft Office, Adobe Acrobat, or any other third-party application.

<div style="clear:left"></div>

## Quick example

{{< tabs "quick-example">}}
{{< tab "Python" >}}
```python
from groupdocs.merger import Merger

# Merge two documents into one
with Merger("document1.docx") as merger:
    merger.join("document2.docx")
    merger.save("merged.docx")
```
{{< /tab >}}
{{< tab "document1.docx" >}}
{{< tab-text >}}
`document1.docx` is a sample file used in this example. Click [here](/merger/python-net/_sample_files/document1.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "document2.docx" >}}
{{< tab-text >}}
`document2.docx` is a sample file used in this example. Click [here](/merger/python-net/_sample_files/document2.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.docx" >}}  
```text
Binary file (DOCX, 12 KB)
```
[Download full output](/merger/python-net/_output_files/_index/quick-example/merged.docx)
{{< /tab >}}
{{< /tabs >}}

## Features

- **Merge and join** — combine multiple documents or selected pages into a single file.
- **Split** — divide a document into individual pages or multi-page segments.
- **Page operations** — extract, remove, swap, move, rotate, or change the orientation of pages.
- **Security** — add, update, remove, or check document passwords.
- **Document inspection** — read file type, page count, dimensions, and other metadata without modifying the file.
- **Page preview** — generate PNG, JPEG, or BMP preview images of document pages.
- **Command line** — merge, split, extract, and remove pages with the `groupdocs-merger` command, without writing a script.

## Supported File Formats

GroupDocs.Merger supports 50+ file formats across documents, spreadsheets, presentations, diagrams, notebooks, eBooks, web pages, images, archives, and audio. For the complete list see [Supported Document Formats]({{< ref "merger/python-net/getting-started/supported-document-formats.md" >}}).

- **Microsoft Word** (DOCX, DOC, DOCM, DOTX, DOT, DOTM, RTF)
- **Microsoft Excel** (XLSX, XLS, XLSB, XLSM, XLTX, XLT, XLTM, XLAM)
- **Microsoft PowerPoint** (PPTX, PPT, PPSX, PPS, PPTM, PPSM, POTX, POTM)
- **Microsoft Visio** (VSDX, VSD, VSDM, VSSX, VSS, VSSM, VSTX, VST, VSTM, VDX, VSX, VTX)
- **Microsoft OneNote** (ONE)
- **PDF and XPS** (PDF, XPS)
- **OpenDocument** (ODT, OTT, ODS, ODP, OTP)
- **eBook** (EPUB)
- **Web** (HTML, MHT, MHTML)
- **Text and LaTeX** (TXT, CSV, TSV, ERR, TEX)
- **Images** (BMP, JPG, JPEG, PNG, GIF, TIF, TIFF, SVG, SVGZ, EMF, EMZ)
- **Archives** (ZIP, TAR, 7Z, and RAR joined into a ZIP)
- **Audio** (MP3, WAV)

## Getting Started

- [System Requirements]({{< ref "merger/python-net/getting-started/system-requirements.md" >}}) — supported platforms and Python versions.
- [Installation]({{< ref "merger/python-net/getting-started/installation.md" >}}) — install from PyPI or a pre-downloaded wheel.
- [Hello, World!]({{< ref "merger/python-net/getting-started/hello-world.md" >}}) — merge two PDF documents in a few lines of code.
- [Quick Start Guide]({{< ref "merger/python-net/getting-started/quick-start-guide" >}}) — merge, extract, and split a document in under five minutes.
- [Command Line Interface]({{< ref "merger/python-net/getting-started/command-line-interface.md" >}}) — merge, split, and trim documents from the terminal.

## Developer Guide

The [Developer Guide]({{< ref "merger/python-net/developer-guide" >}}) provides runnable code examples for every API feature — merging by format, splitting, page-level operations, security, previewing, and loading documents.

## Technical Support

If you experience any issues or have suggestions, visit the [Technical Support]({{< ref "merger/python-net/technical-support" >}}) page. The [free support forum](https://forum.groupdocs.com/c/merger) is also available for questions answered directly by the development team.

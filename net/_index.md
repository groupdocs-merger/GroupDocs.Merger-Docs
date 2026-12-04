---
id: home
url: merger/net
title: GroupDocs.Merger for .NET
weight: 1
description: "GroupDocs.Merger for .NET merges documents into one, splits them, and extracts, removes, moves, swaps and rotates their pages in PDF, Word, Excel, PowerPoint, Visio and 50+ other formats. No Microsoft Office or other third-party software is needed."
keywords: merge files in .NET, merge files in C#, merge PDF in C#, merge Word documents in C#, split documents, extract pages, rotate pages, document merger API
productName: GroupDocs.Merger for .NET
hideChildren: True
toc: True
structuredData:
    showOrganization: True
---
<img src="/logo/128x128/groupdocs-merger-net.png" alt="groupdocs-merger-net-home" align="left" style="width:110px; margin: 0 30px 30px 0"/>

<img src="https://img.shields.io/nuget/v/groupdocs.merger?label=GroupDocs.Merger%20for%20.NET%20NuGet" alt="NuGet package">
<img src="https://img.shields.io/nuget/dt/GroupDocs.Merger?label=nuget%20downloads" alt="NuGet downloads">

{{< button style="primary" link="https://releases.groupdocs.com/merger/net/release-notes/" >}} <svg class="gdoc-icon gdoc-product-doc__btn-icon"><use xlink:href="/img/groupdocs-stack.svg#document"></use></svg> Release notes {{< /button >}}
{{< button style="primary" link="https://releases.groupdocs.com/merger/net/" >}} {{< icon "gdoc_download" >}} Download ZIP or MSI {{< /button >}}
{{< button style="primary" link="https://www.nuget.org/packages/GroupDocs.Merger" >}} {{< icon "gdoc_download" >}} Download from NuGet {{< /button >}}
{{< button style="primary" link="https://products.groupdocs.app/merger/total" >}} <svg class="gdoc-icon gdoc-product-doc__btn-icon"><use xlink:href="/img/groupdocs-stack.svg#app"></use></svg> Online app {{< /button >}}

[GroupDocs.Merger for .NET](https://products.groupdocs.com/merger/net/) is a **.NET document merging API for C#** that lets developers **merge, split, and reorganize documents** without installing Microsoft Office or other third-party software. It works with **50+ file formats**, such as **PDF, DOCX, XLSX, PPTX, VSDX, OneNote, EPUB, HTML, images, archives, and audio**, and can also protect documents with passwords and render page previews.

<div style="clear:left"></div>

## Quick example

The following C# example merges two Word documents into one:

{{< tabs "merge-word-documents">}}
{{< tab "C#" >}}
```csharp
using GroupDocs.Merger;

// Merge two Word documents into one
using (Merger merger = new Merger("document1.docx"))
{
    merger.Join("document2.docx");
    merger.Save("./merged.docx");
}
```
{{< /tab >}}
{{< tab "document1.docx" >}}
{{< tab-text >}}
`document1.docx` is a sample file used in this example. Click [here](/merger/net/_sample_files/document1.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "document2.docx" >}}
{{< tab-text >}}
`document2.docx` is a sample file used in this example. Click [here](/merger/net/_sample_files/document2.docx) to download it.
{{< /tab-text >}}
{{< /tab >}}
{{< tab "merged.docx" >}}  
```text
Binary file (DOCX, 12 KB)
```
[Download full output](/merger/net/_output_files/_index/MergeWordDocuments/merged.docx)
{{< /tab >}}
{{< /tabs >}}

## Features

- **50+ Supported File Formats**: Merge PDF, Microsoft Office, OpenDocument, Visio, OneNote, eBook, web, image, archive, and audio files.
- **Merge Documents and Pages**: Join whole documents or selected pages, and combine documents of different formats into one PDF or Word document.
- **Split Documents**: Save each page as a separate file or start a new file at each listed page, and split text files by lines.
- **Page Operations**: Extract, remove, move, swap, and rotate pages, and change page orientation.
- **Password Protection**: Add, change, or remove a document's password, and set PDF permissions with an owner password.
- **Import Documents**: Embed a document as an OLE object in a Word, Excel, PowerPoint, or Visio document, or attach it to a PDF.
- **Page Previews**: Render document pages to PNG, JPEG, or BMP images.
- **Windows, Linux, and macOS**: One NuGet package for .NET Framework 4.6.2 and later and .NET 6 and later.

## Supported File Formats

GroupDocs.Merger supports 50+ file formats across documents, spreadsheets, presentations, diagrams, notebooks, eBooks, web pages, images, archives, and audio. See the [full list of supported formats]({{< ref "merger/net/getting-started/supported-document-formats.md" >}}).

- **Microsoft Word**: DOCX, DOC, DOCM, DOTX, DOT, DOTM, RTF
- **Microsoft Excel**: XLSX, XLS, XLSB, XLSM, XLTX, XLT, XLTM, XLAM
- **Microsoft PowerPoint**: PPTX, PPT, PPSX, PPS, PPTM, PPSM, POTX, POTM
- **Microsoft Visio**: VSDX, VSD, VSDM, VSSX, VSS, VSSM, VSTX, VST, VSTM, VDX, VSX, VTX
- **Microsoft OneNote**: ONE
- **PDF and XPS**: PDF, XPS
- **OpenDocument**: ODT, OTT, ODS, ODP, OTP
- **eBook**: EPUB
- **Web**: HTML, MHT, MHTML
- **Text and LaTeX**: TXT, CSV, TSV, ERR, TEX
- **Images**: BMP, JPG, JPEG, PNG, GIF, TIF, TIFF, SVG, SVGZ, EMF, EMZ
- **Archives**: ZIP, TAR, 7Z, and RAR joined into a ZIP
- **Audio**: MP3, WAV

## Getting Started

To start merging documents in a .NET application, check the [System Requirements]({{< ref "merger/net/getting-started/system-requirements.md" >}}), [install GroupDocs.Merger]({{< ref "merger/net/getting-started/installation.md" >}}), and review the [Features Overview]({{< ref "merger/net/getting-started/features-overview.md" >}}), the [Supported File Formats]({{< ref "merger/net/getting-started/supported-document-formats.md" >}}), and [How to Run Examples]({{< ref "merger/net/getting-started/how-to-run-examples.md" >}}). Without a license, GroupDocs.Merger works in evaluation mode, whose limits [Licensing and Subscription]({{< ref "merger/net/getting-started/licensing-and-subscription.md" >}}) describes.

## Developer Guide

The [Developer Guide]({{< ref "merger/net/developer-guide" >}}) provides practical C# examples for working with GroupDocs.Merger for .NET. Learn how to [load documents]({{< ref "merger/net/developer-guide/loading" >}}), [merge files]({{< ref "merger/net/developer-guide/merge" >}}) of every supported format, split documents and [manage their pages]({{< ref "merger/net/developer-guide/single-document-operations" >}}), [protect documents with passwords]({{< ref "merger/net/developer-guide/security-operations" >}}), [import documents]({{< ref "merger/net/developer-guide/import-documents" >}}) as OLE objects or attachments, and [render page previews]({{< ref "merger/net/developer-guide/generate-document-pages-preview.md" >}}). The [API Reference](https://reference.groupdocs.com/merger/net/) documents every class and member, and the [GroupDocs.Merger for .NET examples](https://github.com/groupdocs-merger/GroupDocs.Merger-for-.NET) repository holds runnable projects.

## Technical Support

If you encounter an issue while using GroupDocs.Merger for .NET or have a question about merging documents, visit the [Technical Support page]({{< ref "merger/net/technical-support" >}}). It describes the [free support forum](https://forum.groupdocs.com/c/merger), the paid support helpdesk, and what to include when you report an issue.
